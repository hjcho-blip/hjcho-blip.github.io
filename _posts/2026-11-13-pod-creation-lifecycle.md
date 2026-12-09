---
title: "Pod 생성 과정과 내부 동작: API Server, Scheduler, Kubelet, CRI"
date: 2026-11-13 09:00:00 +0900
categories: [Kubernetes, Architecture]
tags: [kubernetes, pod-lifecycle, kubelet, cri, containerd]
mermaid: true
description: "kubectl 요청 이후 API Server 파이프라인, Scheduler 바인딩, Kubelet SyncPod 루프, CRI(containerd)의 Sandbox 및 컨테이너 생성까지 Pod가 Running에 도달하는 전체 내부 시퀀스를 분석합니다."
---

> **Scope:** 본 문서는 Kubernetes 공식 문서와 CRI(Container Runtime Interface) 스펙을 기반으로 Pod 생성 시퀀스를 추적한 **기술 연구(Architecture Study)** 노트입니다. [Kubernetes Architecture](/posts/kubernetes-architecture/)에서 다룬 정적 컴포넌트 구조를 시간축의 실행 흐름으로 확장합니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

실무에서 가장 빈번하게 마주치는 Kubernetes 이슈는 "배포했는데 Pod가 뜨지 않는다"는 상황입니다. 이때 `Pending`, `ContainerCreating`, `ImagePullBackOff`, `CrashLoopBackOff` 같은 상태 문자열은 각각 **Pod 생성 파이프라인의 서로 다른 단계에서 실패했음**을 의미합니다.

Pod 생성 과정을 API Server → Scheduler → Kubelet → CRI 단계로 정확히 머릿속에 그려두면, `kubectl describe pod`의 이벤트 한 줄만 보고도 네트워크(CNI) 문제인지, 스토리지(CSI) 문제인지, 런타임(CRI) 또는 애플리케이션 진입점 문제인지를 즉시 분리할 수 있습니다.

---

## 2. 전체 아키텍처 및 구성 요소

Pod 1개가 실제 리눅스 컨테이너 프로세스로 기동되기까지 관여하는 계층은 크게 **API 인입 파이프라인**, **스케줄링 계층**, **노드 런타임 계층**으로 나뉩니다.

```mermaid
flowchart LR
    REQ["Client (kubectl / Controller)"] --> API["kube-apiserver<br/>AuthN -> AuthZ -> Mutating -> Schema -> Validating"]
    API --> ETCD[("etcd<br/>Pod: Pending")]
    API -.->|"Watch"| SCHED["kube-scheduler<br/>Filter -> Score -> Bind"]
    SCHED -->|"Binding"| API
    API -.->|"Watch (nodeName)"| KUBELET["kubelet<br/>SyncPod / VolumeManager / PLEG"]
    KUBELET -->|"CRI gRPC"| RUNTIME["containerd (CRI Plugin)"]
    RUNTIME -->|"CNI Plugin"| NET["Pod Network Namespace & IP"]
    RUNTIME -->|"runc (OCI)"| PROC["Pause + App Containers"]
```

* **kube-apiserver:** 요청의 유효성 검증과 기본값 주입(Mutation)을 마친 뒤 `spec.nodeName`이 비어 있는 Pod 오브젝트를 etcd에 기록합니다.
* **kube-scheduler:** 아직 노드가 할당되지 않은 Pod를 감지해 최적의 노드를 선택하고 `Binding` 서브 리소스를 기록합니다.
* **kubelet:** 자신의 노드 이름이 지정된 Pod를 감지해 볼륨 마운트(CSI), 이미지 Pull, CRI 호출, 프로브(Probe) 실행을 조율합니다.
* **CRI (containerd + shim + runc):** Kubelet의 gRPC 요청을 받아 Pod Sandbox(`pause` 컨테이너)와 실제 애플리케이션 컨테이너를 리눅스 네임스페이스·cgroups 위에 생성합니다.

---

## 3. 내부 동작 원리

### 단계 1: kube-apiserver 요청 처리 파이프라인

Pod 생성 HTTP `POST` 요청이 API Server에 도달하면 다음 순서로 처리됩니다.

1. **Authentication (인증):** X.509 클라이언트 인증서, ServiceAccount JWT(OIDC) 등으로 요청 주체 식별.
2. **Authorization (인가):** RBAC 정책에 따라 해당 주체가 특정 네임스페이스에 `pods`를 `create`할 권한이 있는지 검사.
3. **Mutating Admission Controllers:** 오브젝트를 실제로 변형할 수 있는 단계. 예를 들어 `DefaultStorageClass`, `LimitRanger`(기본 CPU/Memory limits 주입), Istio/Sidecar Injector Webhook 등이 동작합니다.
4. **Object Schema Validation:** 변형된 오브젝트가 OpenAPI/Kubernetes API 스키마에 맞는지 검증합니다.
5. **Validating Admission Controllers:** 최종 검증 단계(예: `ResourceQuota`, `PodSecurity` 표준 검증, 사용자 정의 Validating Webhook). 이 단계에서는 오브젝트를 수정할 수 없고 허용/거부만 결정합니다.
6. **Persistence:** 모든 검증을 통과하면 etcd에 기록되고 Pod의 초기 `status.phase`는 `Pending`이 됩니다.

### 단계 2: kube-scheduler의 Scheduling Cycle과 Binding Cycle

Scheduler는 Watch 이벤트를 통해 `spec.nodeName == ""`인 Pod를 Scheduling Queue에 넣고 두 단계로 처리합니다.

* **Scheduling Cycle (동기 실행):**
  * **Filtering (Predicates):** 노드 리소스(`requests`), Taint/Toleration, NodeAffinity, 포트 충돌 등을 검사해 배치 불가능한 노드를 제외합니다.
  * **Scoring (Priorities):** 남은 후보 노드에 점수를 부여해 가장 적합한 노드를 선정합니다.
  * 후보 노드가 하나도 없으면 Pod는 `Pending` 상태에 남고 `FailedScheduling` 이벤트가 기록됩니다.
* **Binding Cycle (비동기 실행):**
  * 선정된 노드에 대해 API Server로 `Binding` 요청을 전송합니다. 이때 필요한 경우 Volume Binding(CSI `WaitForFirstConsumer`)이 함께 조율됩니다.

### 단계 3: Kubelet `syncPod`와 PLEG

자신의 노드 이름이 기입된 Pod를 Watch로 감지한 Kubelet은 Pod Worker를 통해 `syncPod()`를 실행합니다.

1. **Pod Admission Check:** Kubelet 자체적으로 노드 리소스·보안 제약 재확인.
2. **Volume Mount (VolumeManager):** Pod가 참조하는 `PVC`(CSI), `ConfigMap`, `Secret`, `EmptyDir` 등을 노드 로컬 경로에 준비합니다. (상세 과정은 [Kubernetes Storage 및 CSI](/posts/kubernetes-storage-csi/) 참고)
3. **CRI 호출 (Pod Sandbox → Init Containers → App Containers):** Kubelet은 컨테이너를 직접 실행하지 않고 UNIX 도메인 소켓(`/run/containerd/containerd.sock`)을 통해 CRI gRPC API를 호출합니다.
4. **PLEG (Pod Lifecycle Event Generator):** Kubelet 내부 모듈인 PLEG는 런타임 상태를 주기적(또는 Evented PLEG)으로 확인해 Pod 상태 변화를 감지하고, 이를 API Server의 `status` 서브 리소스에 보고합니다.

### 단계 4: CRI와 `pause` 컨테이너(Pod Sandbox)의 역할

Kubernetes의 최소 배포 단위인 Pod는 **내부 컨테이너들이 동일한 Network Namespace(IP, 포트 공간)와 IPC Namespace를 공유**해야 합니다. 이를 구현하는 핵심이 `RunPodSandbox` 호출로 먼저 생성되는 **`pause` 컨테이너**입니다.

1. `containerd`는 `RunPodSandbox` 요청을 받으면 경량 `pause` 컨테이너를 기동해 Network/IPC Namespace를 고정(Hold)합니다.
2. 이어서 CNI 플러그인을 호출해 이 Sandbox의 Network Namespace에 가상 인터페이스(`eth0`)와 Pod IP를 할당합니다. ([Kubernetes Networking 및 CNI](/posts/kubernetes-networking-cni/) 참고)
3. 이후 생성되는 Init Container와 App Container들은 새로운 네트워크 네임스페이스를 만들지 않고, **`pause` 컨테이너가 소유한 네임스페이스에 조인(Join)**합니다. 덕분에 애플리케이션 컨테이너가 크래시 후 재시작되어도 Pod의 IP와 네트워크 네임스페이스는 유지됩니다.

---

## 4. 실제 요청이 처리되는 과정

단일 Pod가 `Running` 및 `Ready` 상태에 도달하기까지의 CRI 호출 포함 전체 시퀀스입니다.

```mermaid
sequenceDiagram
    participant API as kube-apiserver
    participant K as kubelet
    participant V as VolumeManager / CSI
    participant CRI as containerd (CRI)
    participant CNI as CNI Plugin

    API-->>K: Watch Event (Pod bound to Node)
    K->>V: WaitForAttachAndMount (PVC / Secret / ConfigMap)
    V-->>K: Volumes Mounted on Host Path
    K->>CRI: RunPodSandbox(PodSandboxConfig)
    CRI->>CRI: Create pause container (Network/IPC NS)
    CRI->>CNI: CNI ADD (Attach veth & Assign Pod IP)
    CNI-->>CRI: Pod IP Returned
    CRI-->>K: PodSandboxId
    K->>CRI: PullImage (if needed per imagePullPolicy)
    K->>CRI: CreateContainer (Init Container -> App Container)
    K->>CRI: StartContainer
    CRI-->>K: Container Running
    K->>K: Run startupProbe / readinessProbe / livenessProbe
    K->>API: Update Pod Status (Phase: Running, Ready: True)
```

---

## 5. 주요 설정 및 구성 예시

Pod 생성 수명주기에서 Init Container, `startupProbe`/`readinessProbe`/`livenessProbe`, 그리고 안전한 종료(`preStop`)가 어떻게 결합되는지 보여주는 실무형 매니페스트 예시입니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ingestion-worker
  namespace: data-pipeline
spec:
  initContainers:
    - name: check-config
      image: busybox:1.36
      command: ["sh", "-c", "test -f /etc/app/config.yaml"]
      volumeMounts:
        - name: app-config
          mountPath: /etc/app
  containers:
    - name: worker
      image: asia-northeast3-docker.pkg.dev/example-project/data-pipeline/ingestion-worker:1.4.2
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 8080
      startupProbe:
        httpGet:
          path: /healthz/startup
          port: 8080
        failureThreshold: 30
        periodSeconds: 5
      readinessProbe:
        httpGet:
          path: /healthz/ready
          port: 8080
        periodSeconds: 5
        failureThreshold: 3
      livenessProbe:
        httpGet:
          path: /healthz/live
          port: 8080
        periodSeconds: 10
        failureThreshold: 3
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 10"]
      volumeMounts:
        - name: app-config
          mountPath: /etc/app
          readOnly: true
  terminationGracePeriodSeconds: 45
  volumes:
    - name: app-config
      configMap:
        name: worker-config
```

* **`startupProbe`:** 초기 기동(예: JVM 워밍업, 초기 캐시 로딩)이 오래 걸리는 워크로드가 `livenessProbe`에 의해 조기 재시작되는 현상을 방지합니다. `startupProbe`가 성공하기 전까지 `readinessProbe`와 `livenessProbe`는 비활성화됩니다.
* **`readinessProbe`:** 실패 시 컨테이너를 재시작하지 않고 Service의 `EndpointSlice`에서만 해당 Pod IP를 제외해 트래픽 유입을 차단합니다.

---

## 6. 장애 발생 시 확인해야 할 부분

Pod가 어느 단계에서 멈췄는지는 `status.phase`, `status.conditions`, 그리고 `Events` 타임라인으로 정확히 식별할 수 있습니다.

```bash
# 1. Pod Conditions 및 최근 Events 시간순 확인
kubectl describe pod <pod-name> -n <namespace>

# 2. Pod 조건(Initialized, Ready, ContainersReady, PodScheduled)만 빠르게 추출
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{" ("}{.reason}{": "}{.message}{")\n"}{end}'

# 3. 직전 크래시된 컨테이너 로그 및 종료 코드(exitCode) 확인
kubectl logs <pod-name> -n <namespace> --previous
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
```

| 멈춘 상태 / 조건 | 실패한 파이프라인 단계 | 주요 원인 |
|---|---|---|
| `PodScheduled=False` (`Pending`) | `kube-scheduler` | 노드 CPU/Memory 부족, Taint 불일치, PVC 바인딩 불가 |
| `Pending` (`Waiting` / Reason: `ContainerCreating`) 장기 정체 | Kubelet VolumeManager / CRI `RunPodSandbox` / CNI | CSI 볼륨 Attach/Mount 실패, ConfigMap/Secret 누락, CNI IP 할당 실패 ([ContainerCreating Troubleshooting](/posts/troubleshooting-container-creating/) 참고) |
| `ImagePullBackOff` / `ErrImagePull` | CRI `PullImage` | 잘못된 이미지 태그, Private Registry 인증(`imagePullSecrets`/IAM) 실패, 레지스트리 네트워크 차단 |
| `CrashLoopBackOff` | 컨테이너 실행 이후 | 앱 기동 오류(Exit Code 1), 메모리 초과 OOMKill(Exit Code 137), 잘못된 `livenessProbe` 설정 |

---

## 7. 운영 관점에서 주의할 점

1. **`Running`과 `Ready`의 구분:** Pod가 `Running` 상태라는 것은 프로세스가 시작되었다는 뜻일 뿐, 트래픽을 받을 준비가 되었다는 뜻이 아닙니다. 트래픽 전환 안정성은 `readinessProbe` 설계에 달려 있습니다.
2. **외부 의존성을 `livenessProbe`에 넣지 않기:** DB나 Kafka 브로커 연결 상태를 `livenessProbe`에 포함시키면, 하위 시스템의 일시적 지연 시 클러스터의 모든 애플리케이션 Pod가 동시에 재시작되는 연쇄 장애(Cascading Failure)가 발생합니다. 외부 의존성 체크가 필요하다면 신중하게 `readinessProbe` 수준에서만 검토해야 합니다.
3. **종료 시퀀스와 `preStop`:** Pod 삭제 시 `EndpointSlice` 제거(비동기)와 컨테이너로의 `SIGTERM` 전달은 **병렬**로 진행됩니다. `kube-proxy` 또는 로드밸런서에 엔드포인트 제거가 전파되기 전 수 초간 들어오는 잔여 트래픽으로 인한 502/Connection Reset을 줄이기 위해 `preStop` 지연과 충분한 `terminationGracePeriodSeconds`를 함께 설계합니다.

---

## 8. 핵심 내용 정리

* Pod 생성은 **API Server(검증·저장) → Scheduler(노드 바인딩) → Kubelet(볼륨·오케스트레이션) → CRI/CNI(Sandbox 및 컨테이너 실행)**의 비동기 파이프라인으로 동작합니다.
* CRI는 실제 컨테이너보다 먼저 **`pause` 컨테이너(Pod Sandbox)**를 생성해 Network/IPC Namespace를 고정하고, CNI를 통해 Pod IP를 부여합니다.
* 트러블슈팅 시 `kubectl describe pod`의 `Conditions`(`PodScheduled` → `Initialized` → `ContainersReady` → `Ready`) 순서대로 어느 경계에서 `False`가 되었는지 확인하면 원인을 빠르게 좁힐 수 있습니다.


### 연관 게시물

* [Kubernetes Architecture: Control Plane부터 Worker Node까지](/posts/kubernetes-architecture/)
* [ContainerCreating Troubleshooting: Pod가 생성 단계에서 멈추는 원인과 분석 방법](/posts/troubleshooting-container-creating/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Kubernetes Official Docs — Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
* [Kubernetes Official Docs — Scheduling Framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
* [Kubernetes Official Docs — Container Runtime Interface (CRI)](https://kubernetes.io/docs/concepts/architecture/cri/)
* [Kubernetes Official Docs — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
