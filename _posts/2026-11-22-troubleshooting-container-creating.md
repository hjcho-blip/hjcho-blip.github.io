---
title: "ContainerCreating Troubleshooting: Pod가 생성 단계에서 멈추는 원인과 분석 방법"
date: 2026-11-22 09:00:00 +0900
categories: [Troubleshooting, Kubernetes]
tags: [troubleshooting, kubernetes, container-creating, cni, csi]
mermaid: true
description: "Pod Phase와 Container State의 차이를 명확히 구분하고, ContainerCreating(Waiting Reason) 상태에서 장시간 멈출 때 볼륨(CSI/ConfigMap/Secret), 네트워크(CNI), 런타임(CRI) 계층별로 원인을 분기 진단하는 방법을 정리합니다."
---

> **Scope:** 본 문서는 GKE 및 Kubernetes 클러스터 운영 관점에서의 **트러블슈팅 진단 프레임워크**를 [Pod 생성 과정](/posts/pod-creation-lifecycle/), [Networking/CNI](/posts/kubernetes-networking-cni/), [Storage/CSI](/posts/kubernetes-storage-csi/) 공식 스펙과 연결해 정리한 문서입니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

트래픽이 급증해 오토스케일링이 작동했거나 긴급 배포를 진행하는 상황에서 `kubectl get pods` 출력이 수 분 이상 `ContainerCreating`에 묶여 있다면 서비스 지연이나 장애로 직결됩니다.

실무에서 `ContainerCreating`을 하나의 독립된 에러나 Pod Phase처럼 오해하는 경우가 많지만, 실제로는 **"스케줄링(`PodScheduled=True`)은 완료되었고, 컨테이너를 시작하기 직전의 여러 준비 작업(Volume Mount, Sandbox/CNI 생성, Image Pull) 중 어딘가에서 대기 또는 재시도 중"**이라는 포괄적 신호입니다. `Pod Phase`와 `Container State`의 차이를 정확히 알고 원인 계층을 체계적으로 분기해야 불필요한 Pod 재삭제 없이 근본 원인을 빠르게 찾을 수 있습니다.

---

## 2. 전체 아키텍처 및 구성 요소

### Pod Phase와 Container State의 정확한 구분

Kubernetes API 스펙에서 **`ContainerCreating`은 공식 `Pod Phase`가 아닙니다.** `kubectl get pods`의 `STATUS` 컬럼은 운영 편의를 위해 Pod의 `phase`와 개별 컨테이너의 `state`/`reason`을 조합해 요약 출력할 뿐입니다.

| 구분 | API 필드 경로 | 공식 정의 값 | 설명 |
|---|---|---|---|
| **Pod Phase** | `status.phase` | `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown` | Pod 전체 수명주기에 대한 고수준 요약 단계 |
| **Container State** | `status.containerStatuses[].state` | `Waiting`, `Running`, `Terminated` | Pod 내부 개별 컨테이너의 현재 실행 상태 |
| **`ContainerCreating`** | `status.containerStatuses[].state.waiting.reason` | `Waiting` 상태의 **`Reason`** 문자열 | Pod의 실제 `phase`는 **`Pending`**이며, 컨테이너가 `Waiting` 상태이면서 사유(`Reason`)가 `ContainerCreating`일 때 `kubectl get pods`에 표시됨 |

### `ContainerCreating`만으로 특정 원인을 단정할 수 없는 이유

`Waiting (Reason: ContainerCreating)`은 시간축에서 **Scheduler 바인딩 이후, CRI `StartContainer` 직전**까지의 모든 준비 구간을 포괄합니다. 즉, 아래 4가지 서로 다른 계층 중 어느 하나라도 완료되지 않으면 `kubectl get pods`에는 모두 똑같이 `ContainerCreating`으로 표시됩니다.

1. **Configuration Volume:** `ConfigMap`, `Secret`, `Projected Volume`(ServiceAccount Token 등) 조회 및 마운트
2. **Persistent Storage (CSI):** `VolumeAttachment` 생성, 클라우드 디스크 Attach, 노드 포맷 및 Bind Mount
3. **Pod Sandbox & Networking (CNI):** `RunPodSandbox` 호출, IPAM IP 할당, `veth`/라우팅/정책 설정
4. **Container Runtime & Image Pull (CRI):** 이미지 레이어 다운로드 및 압축 해제(OverlayFS/Snapshotter), 노드 디스크 I/O 병목

```mermaid
flowchart TD
    START["Pod Phase: Pending<br/>Container State: Waiting (Reason: ContainerCreating)"] --> DESC["kubectl describe pod<br/>Inspect State, Reason & Events"]
    DESC -->|"FailedMount / Unable to attach or mount"| VOL["Volume / Storage Branch"]
    DESC -->|"FailedCreatePodSandBox / networkPlugin cni failed"| NET["CNI / Network Branch"]
    DESC -->|"Pulling image (long delay) / Failed"| IMG["Image / Runtime Branch"]
    DESC -->|"No obvious Pod events"| NODE["Node / Kubelet Health Branch"]

    VOL --> V1["ConfigMap / Secret missing?"]
    VOL --> V2["Multi-Attach Error (RWO)?"]
    VOL --> V3["CSI Attach / Quota / Device Limit?"]

    NET --> N1["Node Pod CIDR / Secondary IP exhausted?"]
    NET --> N2["CNI DaemonSet pod unhealthy?"]
    NET --> N3["Firewall / Cloud API rate limit?"]

    IMG --> I1["Large image / Registry network throttle?"]
    IMG --> I2["Node DiskPressure / high Disk I/O wait?"]

    NODE --> K1["kubelet PLEG unhealthy / containerd hang?"]
    NODE --> K2["Node conditions (PID/Disk/MemoryPressure)?"]
```

---

## 3. 내부 동작 원리

Kubelet의 `syncPod()` 루프는 순차적 의존성을 가지고 동작합니다.

1. **볼륨 준비 선행:** Kubelet의 `VolumeManager`는 Pod에 선언된 모든 필수 볼륨이 호스트에 마운트될 때까지 컨테이너 생성 단계로 넘어가지 않습니다. `ConfigMap`이나 `Secret`이 존재하지 않으면(`optional: true`가 아닌 경우) 지수 백오프(Exponential Backoff)로 재시도하며 Pod는 `Pending`, 컨테이너는 `Waiting (Reason: ContainerCreating)`에 머뭅니다.
2. **Sandbox 및 CNI 생성:** 볼륨 준비와 연계되어 CRI의 `RunPodSandbox`가 실행됩니다. CNI 플러그인이 IP 할당이나 네트워크 설정에 실패해 비정상 종료 코드를 반환하면 Sandbox가 생성되지 못하고 재시도 루프에 빠집니다.
3. **Image Pull 병렬성/직렬성:** 노드의 `serializeImagePulls` 설정(및 최대 동시 Pull 설정)에 따라 이미지 Pull이 직렬 또는 제한된 동시성으로 처리됩니다. 대용량 이미지를 사용하는 Pod 다수가 새 노드에 동시에 스케줄링되면, 명시적인 에러 이벤트 없이 `Pulling` 단계가 길어지며 `ContainerCreating` 상태가 오래 유지될 수 있습니다.

---

## 4. 실제 장애 진단이 처리되는 과정

실무에서 `ContainerCreating` 알림이나 배포 지연을 확인했을 때 따르는 4단계 진단 시퀀스입니다.

```mermaid
sequenceDiagram
    participant ENG as Engineer
    participant API as kube-apiserver
    participant K as Target Node / Events
    participant SYS as System Pods (CNI / CSI)

    ENG->>API: 1. kubectl describe pod <pod> (Check Phase, Container State/Reason, Events)
    API-->>ENG: Identify Failure Category (Mount / Sandbox / Pulling)
    ENG->>API: 2. Check Associated Resources (PVC, VolumeAttachment, Secret/CM)
    API-->>ENG: Verify missing object or RWO conflict
    ENG->>K: 3. kubectl describe node <node> (Conditions, Allocated Pods, PodCIDR)
    K-->>ENG: Check DiskPressure, PIDPressure, Pod count limit
    ENG->>SYS: 4. Inspect CNI / CSI DaemonSet Logs on the same Node
    SYS-->>ENG: Pinpoint Root Cause (IP exhaustion, Cloud API error, Runtime lag)
```

---

## 5. 주요 설정 및 구성 예시

현장에서 즉시 활용할 수 있는 단계별 진단 명령어 세트입니다.

```bash
# 1단계: Pod Phase와 개별 컨테이너의 State / Reason / Events 확인
POD="<pod-name>"
NS="<namespace>"
kubectl describe pod "$POD" -n "$NS"

# (참고) Status(Phase)와 Container Waiting Reason을 API 필드에서 직접 확인
kubectl get pod "$POD" -n "$NS" \
  -o jsonpath='Phase={.status.phase} WaitingReason={.status.containerStatuses[0].state.waiting.reason}{"\n"}'

NODE=$(kubectl get pod "$POD" -n "$NS" -o jsonpath='{.spec.nodeName}')
echo "Scheduled Node: $NODE"

# 2단계: 해당 Pod의 이벤트를 시간순으로 확인 (kubectl v1.26 이상)
kubectl events -n "$NS" --for "pod/$POD"

# 3단계: 배치된 노드의 상태(Pressure, Allocatable vs Allocated, PodCIDR) 확인
kubectl describe node "$NODE" | sed -n '/Conditions:/,/Events:/p'   # Conditions, Allocatable, PodCIDR, Allocated resources 포함
# 종료된(Succeeded/Failed) Pod를 빼고 노드의 실행 중 Pod 수 집계 (max-pods 한도와 비교)
kubectl get pods --all-namespaces --field-selector "spec.nodeName=$NODE,status.phase!=Succeeded,status.phase!=Failed" --no-headers | wc -l

# 4단계: 스토리지 이슈 의심 시 PVC 및 VolumeAttachment 확인
kubectl get pvc -n "$NS"
kubectl get volumeattachments | grep "$NODE"

# 5단계: 해당 노드에서 실행 중인 CNI / CSI 시스템 Pod 확인
kubectl get pods -n kube-system --field-selector "spec.nodeName=$NODE"
```

`kubectl describe pod` 출력에서는 아래와 같이 **Pod 전체 `Status`(Phase)**와 **개별 컨테이너의 `State` 및 `Reason`**이 분리되어 표시됩니다.

```text
Status:           Pending
...
Containers:
  worker:
    State:        Waiting
      Reason:     ContainerCreating
```

### 예방을 위한 방어적 Pod 설정 예시

비필수 설정 파일 누락으로 인한 배포 차단을 막거나, 배포 시 `RWO` 볼륨 충돌을 피하기 위한 패턴입니다.

```yaml
# 예 1) 선택적 ConfigMap은 optional: true 명시
volumes:
  - name: optional-overrides
    configMap:
      name: runtime-overrides
      optional: true

# 예 2) ReadWriteOnce PVC를 사용하는 단일 인스턴스 Deployment는 Recreate 전략 사용
spec:
  replicas: 1
  strategy:
    type: Recreate
```

---

## 6. 장애 발생 시 확인해야 할 부분 (유형별 패턴 표)

| `describe pod` 핵심 이벤트 메시지 | 근본 원인 | 구체적 검증 및 해결 방법 |
|---|---|---|
| `MountVolume.SetUp failed for volume "...": configmap "..." not found` | 참조하는 ConfigMap 또는 Secret 누락 (또는 네임스페이스 불일치) | 해당 네임스페이스에 리소스 존재 여부 및 이름 오타 확인 |
| `Multi-Attach error for volume "pvc-..." Volume is already exclusively attached to one node` | `ReadWriteOnce` 볼륨이 이전 노드에서 아직 Detach되지 않았는데 다른 노드에 배치됨 | 이전 Pod가 `Terminating`에 걸려 있는지 확인, `VolumeAttachment` 확인, `Deployment` 전략을 `Recreate` 또는 `StatefulSet`으로 재설계 |
| `FailedCreatePodSandBox` + `failed to allocate for range 0: no IP addresses available` | 노드의 Pod IP 풀(CNI IPAM) 고갈 | 노드 `podCIDR` 크기 및 종료되지 않은 Pod/IP 누수 확인. GKE에서는 서브넷 Secondary IP 범위 고갈 여부 확인 |
| `FailedCreatePodSandBox` + `rpc error: code = DeadlineExceeded` | `containerd` 응답 지연 또는 CNI 데몬 장애 | 해당 노드의 CNI DaemonSet 로그, 노드 CPU/Disk I/O 포화, `PLEG is not healthy` 이벤트 여부 확인 |
| `Pulling image "..."` 이후 수 분간 무응답 (에러 없음) | 대용량 이미지, 레지스트리 대역폭 제한, 노드 디스크 I/O 병목 | 이미지 크기 점검, 멀티스테이지 빌드·경량 베이스 이미지 적용, GKE Image Streaming 활성화 여부 및 노드 디스크 타입/크기 점검 |
| `MountVolume.SetUp failed ... context deadline exceeded` (Projected SA Token) | API Server 지연 또는 노드-Control Plane 네트워크 단절 | API Server 응답 지연 및 노드 방화벽/라우팅 점검 |

---

## 7. 운영 관점에서 주의할 점

1. **원인 확인 전 무작정 `kubectl delete pod --force --grace-period=0` 금지:** 특히 `Multi-Attach` 상황에서 기존 Pod를 강제 삭제하면, API Server에서만 오브젝트가 사라지고 실제 노드에서는 볼륨 Unmount/Detach가 완료되지 않아 **파일시스템 손상(Data Corruption) 위험**이 생깁니다. 노드 상태와 `VolumeAttachment` 정리를 먼저 확인해야 합니다.
2. **특정 노드에만 집중 발생하는지 클러스터 전역인지 구분:** 같은 Deployment의 Pod 중 특정 노드(`Node-X`)에 배치된 Pod만 `ContainerCreating`에 걸린다면 애플리케이션 설정 문제가 아니라 **해당 노드의 CNI/CSI DaemonSet, `containerd`, 로컬 디스크 I/O 또는 `PLEG` 이상**일 가능성이 매우 높습니다. 이 경우 노드를 `cordon`해 신규 스케줄링을 차단하고 원인 로그를 확보한 뒤 `drain`/교체하는 것이 안전합니다.
3. **스케일아웃 시점의 Image Pull 폭증 대비:** 트래픽 급증 시 HPA와 Cluster Autoscaler로 새 노드가 추가되어도 이미지 크기가 크면 `ContainerCreating` 구간이 길어져 지연이 커질 수 있습니다. 이미지 경량화와 동일 리전 내 Artifact Registry 배치(또는 GKE Image Streaming 검토)는 트러블슈팅 이전의 아키텍처 예방책입니다.

---

## 8. 핵심 내용 정리

* `ContainerCreating`은 공식 Pod Phase가 아니라 **Pod Phase가 `Pending`인 상태에서 컨테이너가 `Waiting` 상태일 때 표시되는 `Reason`**입니다.
* 단일 문자열 뒤에 **Volume(ConfigMap/Secret/CSI) → Sandbox/CNI → Image Pull/CRI → Node Health** 4개 계층이 숨어 있으므로 `STATUS`만 보고 원인을 단정할 수 없습니다.
* 진단의 1원칙은 **`kubectl describe pod`에서 Container State/Reason과 Events를 확인해 실패 계층을 분기**하고, **단일 노드 이슈인지 클러스터/매니페스트 이슈인지 범위를 좁히는 것**입니다.


### 연관 게시물

* [Pod 생성 과정과 내부 동작: API Server, Scheduler, Kubelet, CRI](/posts/pod-creation-lifecycle/)
* [Kubernetes Networking 및 CNI: Pod Network의 동작 원리](/posts/kubernetes-networking-cni/)
* [Kubernetes Storage 및 CSI: PV, PVC, StorageClass의 동작 관계](/posts/kubernetes-storage-csi/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Pod Lifecycle (Pod Phase & Container States)](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Kubernetes Official Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
* [Kubernetes Official Docs — Volumes & Projected Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
* [Google Cloud Docs — Troubleshoot deployed workloads](https://cloud.google.com/kubernetes-engine/docs/troubleshooting/deployed-workloads)
* [Google Cloud Docs — GKE Image Streaming](https://cloud.google.com/kubernetes-engine/docs/how-to/image-streaming)
