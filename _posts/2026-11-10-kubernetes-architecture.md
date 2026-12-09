---
title: "Kubernetes Architecture: Control Plane부터 Worker Node까지"
date: 2026-11-10 09:00:00 +0900
categories: [Kubernetes, Architecture]
tags: [kubernetes, architecture, control-plane, etcd, kube-apiserver]
mermaid: true
description: "Kubernetes Control Plane과 Worker Node 컴포넌트의 역할, API Server 중심 통신 구조, etcd 기반 상태 저장 및 List-Watch 제어 루프 동작 원리를 공식 문서 기준으로 정리합니다."
---

> **Scope:** 본 문서는 Kubernetes 공식 아키텍처 문서를 기반으로 클러스터 내부 컴포넌트의 역할과 통신 메커니즘을 정리한 **기술 연구(Architecture Study)** 노트입니다. GKE와 같은 매니지드 환경에서 Control Plane이 추상화되더라도 장애 원인을 정확히 해석하기 위해 필요한 내부 구조를 다룹니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

GKE 같은 매니지드 Kubernetes 서비스를 운영할 때는 Control Plane 프로세스를 직접 설치하거나 관리하지 않습니다. 그럼에도 불구하고 Control Plane과 Worker Node 간 상호작용 구조를 정확히 이해해야 하는 이유는 장애의 징후가 항상 **컴포넌트 경계**에서 드러나기 때문입니다.

* `kubectl apply` 이후 Pod가 `Pending`에 머무른다면 무조건 스케줄링 실패로 단정할 수 없습니다. Pod `Conditions`에서 **`PodScheduled=False`라면 Scheduler 단계의 배치 문제**를 조사해야 하고, **`PodScheduled=True`이면서 `Pending` 상태라면 Volume 마운트·Pod Sandbox/CNI 구성·Image Pull 등 노드 측 준비 과정**을 조사해야 합니다.
* 노드 상태가 `NotReady`로 전환되었다면 **Kubelet의 Node Lease 갱신 실패 또는 네트워크 단절**을 의심해야 합니다.
* 대량의 리소스를 주기적으로 폴링하는 외부 도구가 붙으면서 API 응답이 느려진다면 **API Server의 List-Watch 및 Priority and Fairness(APF)** 관점에서 병목을 파악해야 합니다.

Kubernetes는 명령형(Imperative) 스크립트 실행기가 아니라, **선언적 상태(Desired State)를 etcd에 기록하고 각 컴포넌트가 비동기적으로 현재 상태(Current State)를 수렴시키는 분산 제어 시스템**입니다.

---

## 2. 전체 아키텍처 및 구성 요소

Kubernetes 클러스터는 전역 의사결정과 상태 관리를 담당하는 **Control Plane**과 실제 컨테이너 워크로드를 실행하는 **Worker Node**로 분리됩니다.

```mermaid
flowchart TB
    User["kubectl / CI-CD / Client"] -->|"HTTPS (REST / Watch)"| API["kube-apiserver"]

    subgraph CP["Control Plane"]
        API <-->|"gRPC (Read/Write)"| ETCD[("etcd (Raft Consensus)")]
        SCHED["kube-scheduler"] <-->|"Watch & Bind"| API
        KCM["kube-controller-manager"] <-->|"Watch & Reconcile"| API
        CCM["cloud-controller-manager"] <-->|"Watch & Sync"| API
    end

    CCM -->|"Cloud API (LB, Route, Node)"| CLOUD["Cloud Provider API (GCP / AWS)"]

    subgraph WN["Worker Node"]
        KUBELET["kubelet"] <-->|"HTTPS (Watch / Status / Lease)"| API
        KPROXY["kube-proxy / eBPF Dataplane"] <-->|"Watch Endpoints/Services"| API
        KUBELET -->|"CSI (gRPC)"| CSI["CSI Node Plugin (Volumes)"]
        KUBELET -->|"CRI (gRPC)"| CRI["Container Runtime (containerd)"]
        CRI -->|"CNI (ADD / DEL)"| CNI["CNI Plugin (Pod Network)"]
        CRI -->|"Create Sandbox & Containers"| PODS["Pods & Containers"]
        CNI -->|"Configure NetNS & IP"| PODS
        CSI -->|"Mount Volumes"| PODS
    end
```

### Control Plane 핵심 컴포넌트

| 컴포넌트 | 핵심 책임 | 비고 |
|---|---|---|
| **kube-apiserver** | 클러스터의 유일한 프론트엔드. 인증(AuthN), 인가(AuthZ), Admission Control, 스키마 검증 및 etcd 접근 중계 | 수평 확장 가능한 Stateless 컴포넌트 |
| **etcd** | 클러스터의 모든 리소스 상태(Desired & Current State)를 저장하는 분산 Key-Value 스토어 | Raft 합의 알고리즘 기반. 홀수(3 또는 5) 멤버 권장 |
| **kube-scheduler** | `spec.nodeName`이 비어 있는 새 Pod를 감지해 리소스·제약 조건을 평가하고 적합한 노드에 바인딩 | 실제 컨테이너를 생성하지 않고 Binding 정보만 API Server에 기록 |
| **kube-controller-manager** | Deployment, ReplicaSet, Node, EndpointSlice 등 다수의 내장 컨트롤러를 단일 바이너리 프로세스로 실행 | Control Loop(Reconciliation) 수행 |
| **cloud-controller-manager** | 클라우드 벤더 종속 로직(Node 수명주기, Route, LoadBalancer Service 프로비저닝) 분리 실행 | 온프레미스 환경에서는 생략 가능 |

### Worker Node 핵심 컴포넌트

| 컴포넌트 | 핵심 책임 | 비고 |
|---|---|---|
| **kubelet** | 각 노드에서 실행되는 에이전트. 자신에게 할당된 PodSpec을 감시하고 CRI(컨테이너 런타임) 및 CSI(볼륨) 호출을 조율하며 Pod 상태를 보고 | Pod 네트워크(CNI) 구성은 Container Runtime이 Sandbox 생성 시 CNI 플러그인을 호출해 수행 |
| **Container Runtime** | OCI 표준 이미지를 가져와 컨테이너 프로세스를 생성·격리·실행 (`containerd`, `CRI-O`) | CRI(Container Runtime Interface) gRPC로 kubelet과 통신 |
| **kube-proxy** | Service 추상화를 노드 레벨의 네트워크 규칙(`iptables`, `nftables`, `IPVS`)으로 구현. 기본값은 `iptables`, `nftables` 모드는 v1.33 GA, `IPVS` 모드는 v1.35부터 Deprecated | Cilium/GKE Dataplane V2 환경에서는 kube-proxy 대신 eBPF 데이터플레인이 Service를 처리 |

---

## 3. 내부 동작 원리

### API Server 중심의 Hub-and-Spoke 통신

Kubernetes에서 **etcd와 직접 통신하는 컴포넌트는 오직 `kube-apiserver`뿐**입니다. Scheduler, Controller Manager, Kubelet 등 모든 컴포넌트는 서로 직접 RPC를 호출하지 않고 반드시 API Server를 경유합니다.

이 구조의 이점은 명확합니다.
1. 모든 상태 변경이 단일 진입점을 통과하므로 인증·인가·감사 로그(Audit Log)·Admission Policy를 일관되게 강제할 수 있습니다.
2. 컴포넌트 간 강한 결합(Tight Coupling)이 제거되어, 특정 컨트롤러가 일시 중단되어도 다른 컴포넌트가 독립적으로 동작합니다.

### 낙관적 동시성 제어 (`resourceVersion`)

여러 컨트롤러가 동시에 같은 오브젝트를 갱신할 때 데이터 유실(Lost Update)을 막기 위해 Kubernetes는 락(Lock) 대신 **Optimistic Concurrency Control(낙관적 동시성 제어)**을 사용합니다.

* 모든 오브젝트의 `metadata.resourceVersion`은 etcd의 내부 Revision 값에 매핑됩니다.
* 클라이언트가 오브젝트를 수정(`PUT`/`PATCH`)할 때 자신이 읽었던 `resourceVersion`을 함께 제출합니다.
* 그사이 다른 주체가 오브젝트를 변경해 etcd의 버전이 올라갔다면, API Server는 `409 Conflict`를 반환하고 클라이언트는 최신 상태를 다시 조회해 재시도합니다.

### List-Watch와 Informer 메커니즘

컴포넌트가 매초 전체 리소스를 `GET`으로 폴링하면 API Server와 etcd 부하가 급증합니다. 이를 해결하기 위해 `client-go` 기반 컨트롤러들은 **List-Watch + SharedInformer** 패턴을 사용합니다.

1. **Initial List:** 시작 시 리소스 목록과 현재 `resourceVersion`을 한 번 조회해 로컬 인메모리 캐시(Indexer)에 적재합니다.
2. **Watch Stream:** 해당 `resourceVersion` 이후의 변경 이벤트(`ADDED`, `MODIFIED`, `DELETED`)만 HTTP chunked 스트림으로 수신합니다.
3. **Workqueue & Reconcile:** 이벤트 핸들러는 오브젝트 키(`<namespace>/<name>`)만 Workqueue에 넣고, 워커 고루틴이 로컬 캐시를 읽어 실제 상태와 목표 상태의 차이를 조정(Level-triggered Reconciliation)합니다.

> **Edge-triggered vs Level-triggered:** 단순히 "Pod 삭제 이벤트가 왔다"는 찰나의 이벤트(Edge)에만 의존하면 네트워크 단절 시 이벤트를 놓쳐 상태가 어긋납니다. Kubernetes 컨트롤러는 현재 스냅샷(Level)을 목표 상태와 지속적으로 대조하므로 일시적 장애 후에도 최종 일관성(Eventual Consistency)을 회복합니다.
{: .prompt-tip }

---

## 4. 실제 요청이 처리되는 과정

예를 들어 사용자가 `Deployment`의 `replicas`를 2에서 3으로 변경하는 흐름은 컴포넌트 간 비동기 연쇄 반응으로 진행됩니다.

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as kube-apiserver
    participant E as etcd
    participant KCM as Deployment/RS Controller
    participant S as kube-scheduler
    participant K as kubelet

    U->>A: PATCH Deployment (replicas: 3)
    A->>A: AuthN / AuthZ / Admission / Validation
    A->>E: Save updated Deployment (new resourceVersion)
    A-->>U: 200 OK
    A-->>KCM: Watch Event (Deployment MODIFIED)
    KCM->>A: Update ReplicaSet (replicas: 3)
    A->>E: Save ReplicaSet
    A-->>KCM: Watch Event (ReplicaSet MODIFIED)
    KCM->>A: POST New Pod (spec.nodeName = "")
    A->>E: Save Pending Pod
    A-->>S: Watch Event (Pod ADDED, unscheduled)
    S->>A: POST Binding (Pod -> Node-A)
    A->>E: Update Pod (spec.nodeName = "Node-A")
    A-->>K: Watch Event (Pod assigned to Node-A)
    K->>K: Pull Image & Start Container via CRI
    K->>A: PATCH Pod Status (Running / Ready)
```

핵심은 `kubectl`이 `200 OK`를 받는 시점이 **컨테이너 실행 완료 시점이 아니라 etcd에 Desired State가 기록된 시점**이라는 점입니다. 이후의 스케줄링과 컨테이너 실행 단계의 상세 흐름은 [Pod 생성 과정과 내부 동작](/posts/pod-creation-lifecycle/)에서 구체적으로 다룹니다.

---

## 5. 주요 설정 및 구성 예시

클러스터 아키텍처 관점에서 API Server 상태, Node Lease, 컴포넌트 구성을 직접 확인하는 기본 명령어입니다.

```bash
# 1. API Server의 liveness / readiness 헬스 엔드포인트 확인
kubectl get --raw='/livez?verbose'
kubectl get --raw='/readyz?verbose'

# 2. 현재 클러스터에서 활성화된 API 그룹 및 버전 확인
kubectl api-resources --sort-by=name | head -n 20

# 3. Worker Node의 Heartbeat 역할을 하는 Lease 오브젝트 확인
kubectl get leases -n kube-node-lease

# 4. 특정 오브젝트의 resourceVersion 및 상태 전이 확인
kubectl get deployment <deployment-name> -n <namespace> -o jsonpath='{.metadata.resourceVersion}{"\n"}'
```

`kube-node-lease` 네임스페이스의 `Lease` 오브젝트는 Kubelet이 주기적(기본 10초)으로 갱신하는 경량 하트비트 리소스입니다. 과거 `Node` 오브젝트 전체(`status` 포함)를 매번 갱신하던 방식에서 분리되어 etcd 쓰기 부하를 크게 줄였습니다.

---

## 6. 장애 발생 시 확인해야 할 부분

클러스터 레벨의 이상 징후가 발생하면 **어느 컴포넌트의 제어 루프가 멈췄는지** 계층적으로 좁혀 나가야 합니다.

| 증상 | 우선 의심 계층 | 확인 명령어 및 점검 포인트 |
|---|---|---|
| `kubectl` 명령 자체가 타임아웃 또는 `503`/`429` 반환 | Control Plane (`kube-apiserver`, `etcd`, APF) | API Server 응답 지연 메트릭, `kubectl get --raw='/readyz?verbose'`, APF(API Priority and Fairness) 요청 거부 카운터 확인 |
| Deployment를 수정했으나 ReplicaSet/Pod가 생성되지 않음 | `kube-controller-manager` 또는 Admission Webhook | `kubectl describe deployment` Events 확인, Validating/Mutating Webhook 타임아웃 및 실패 정책(`failurePolicy: Fail`) 점검 |
| Pod가 `Pending`에서 넘어가지 않음 | `PodScheduled=False`: `kube-scheduler`·노드 리소스<br/>`PodScheduled=True`: Worker Node (`kubelet`, CSI, CNI, CRI) | `PodScheduled=False`이면 `FailedScheduling` 이벤트 확인 ([Scheduling 및 Resource Management](/posts/kubernetes-scheduling-resource-management/) 참고), `PodScheduled=True`이면 Volume·Sandbox·Image Pull 등 노드 측 준비 과정 점검 ([ContainerCreating Troubleshooting](/posts/troubleshooting-container-creating/) 참고) |
| 노드가 `NotReady` 또는 `Unknown` 상태로 전환 | Worker Node (`kubelet`, 네트워크, OS 리소스 고갈) | `kubectl describe node <node>`의 `Conditions`(`MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready`), `kube-node-lease` 갱신 시각, 노드 OS 로그(`journalctl -u kubelet`) 확인 |

---

## 7. 운영 관점에서 주의할 점

1. **대규모 List 요청 및 비효율적 클라이언트 주의:** 모니터링 에이전트나 자체 운영 스크립트가 페이지네이션(`limit`/`continue`) 없이 대량의 리소스를 빈번하게 `LIST`하면 API Server 메모리 사용과 부하가 크게 늘 수 있습니다. `resourceVersion`을 지정하지 않거나 `""`로 두면 최신 상태를 보장하는 일관된 읽기(Most Recent)가 되므로, 반복 조회 대신 Informer(List-Watch) 패턴을 사용하고, 약간 오래된 데이터를 허용할 수 있을 때만 `resourceVersion="0"`(API Server 캐시에서 조회)을 검토합니다.
2. **매니지드 Control Plane(GKE 등)의 책임 경계 이해:** GKE는 Control Plane의 가용성과 업그레이드를 관리해 주지만, 사용자가 설치한 **Mutating/Validating Admission Webhook**의 장애(예: Webhook 서버 Pod 다운 + `failurePolicy: Fail`)는 클러스터 전체의 Pod 생성이나 노드 갱신을 마비시킬 수 있습니다. 시스템 네임스페이스(`kube-system`)는 `namespaceSelector`로 제외하는 방어 설계가 필수적입니다.
3. **etcd 크기 및 오브젝트 누적 관리:** 완료된 `Job`/`Pod`나 오래된 `Event`, 거대한 `ConfigMap`/`Secret`이 정리되지 않고 누적되면 etcd 스냅샷 및 압축(Compaction) 부담이 커집니다. Job에는 `ttlSecondsAfterFinished`를 지정하는 습관이 필요합니다.

---

## 8. 핵심 내용 정리

* Kubernetes는 **API Server를 단일 진실 공급원(etcd)의 관문**으로 삼아 모든 컴포넌트가 비동기적으로 통신하는 선언적 분산 제어 시스템입니다.
* 상태 정합성은 `resourceVersion` 기반의 **낙관적 동시성 제어**로 보장하며, 컨트롤러들은 **List-Watch + Level-triggered Reconciliation**으로 최종 일관성을 달성합니다.
* 트러블슈팅의 출발점은 "현재 상태가 멈춘 지점이 **API 저장(Admission) / 스케줄링(Scheduler) / 노드 실행(Kubelet·CRI·CNI·CSI)** 중 어디인가"를 Events와 컴포넌트 경계로 분리하는 것입니다.


### 연관 게시물

* [Pod 생성 과정과 내부 동작: API Server, Scheduler, Kubelet, CRI](/posts/pod-creation-lifecycle/)
* [Kubernetes Networking 및 CNI: Pod Network의 동작 원리](/posts/kubernetes-networking-cni/)
* [Kubernetes Storage 및 CSI: PV, PVC, StorageClass의 동작 관계](/posts/kubernetes-storage-csi/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
* [Kubernetes Official Docs — Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
* [Kubernetes Official Docs — Kubernetes API Concepts (Resource Versions, Efficient Detection of Changes)](https://kubernetes.io/docs/reference/using-api/api-concepts/)
* [Kubernetes Official Docs — Nodes & Node Heartbeats (Lease)](https://kubernetes.io/docs/concepts/architecture/nodes/)
* [Kubernetes Official Docs — API Priority and Fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/)
