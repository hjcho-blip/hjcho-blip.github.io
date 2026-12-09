---
title: "HPA와 Cluster Autoscaler의 동작 원리 및 연계 시 고려사항"
date: 2026-11-28 09:00:00 +0900
categories: [Kubernetes, Scheduling & Scaling]
tags: [kubernetes, hpa, cluster-autoscaler, autoscaling, gke]
mermaid: true
math: true
description: "HPA의 메트릭 수집·계산 공식과 Stabilization Window, Cluster Autoscaler의 Pending Pod 시뮬레이션 및 Scale-Down 제약 조건, 두 오토스케일러가 연계될 때 발생하는 스케일아웃 지연 요인과 대응 전략을 정리합니다."
---

> **Scope:** 본 문서는 Kubernetes HPA 및 Cluster Autoscaler(GKE 포함) 공식 아키텍처 문서와 대규모 트래픽 워크로드 운영 관점에서의 스케일링 튜닝 포인트를 정리한 문서입니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

트래픽 변동성이 큰 데이터 수집 플랫폼이나 API 서비스에서 오토스케일링은 가용성과 비용을 동시에 지키는 핵심 장치입니다. 그러나 운영 환경에서는 흔히 다음과 같은 문제를 겪습니다.

* 트래픽 스파이크가 왔는데 Pod는 늘어났으나 **`Pending` 상태로 한동안 대기**하다가 지연이 발생한 뒤에야 노드가 붙는 현상
* 트래픽이 빠졌는데도 **노드 수가 전혀 줄어들지 않아(Scale-down 차단)** 비용이 계속 발생하는 현상
* 짧은 트래픽 요동에 Pod가 반복적으로 늘어났다 줄어드는 **Flapping(Thrashing)** 현상

이 문제들은 대부분 **HPA(Pod 계층)**와 **Cluster Autoscaler(Node 계층)**가 서로 다른 신호와 주기로 동작한다는 사실을 간과할 때 발생합니다.

---

## 2. 전체 아키텍처 및 구성 요소

Kubernetes의 수평 확장은 두 개의 독립된 제어 루프가 **Pending Pod**라는 상태를 매개로 연쇄 동작하는 구조입니다.

```mermaid
flowchart TB
    subgraph POD_LAYER["Pod Autoscaling Layer (HPA)"]
        MS["metrics-server / Custom Metrics Adapter"]
        HPA["HPA Controller<br/>(in kube-controller-manager)<br/>Default Sync: 15s"]
        DEP["Deployment / ReplicaSet<br/>(Update spec.replicas)"]
        MS -->|"CPU / Memory / Custom Metrics"| HPA
        HPA -->|"Scale Replicas"| DEP
    end

    DEP -->|"Create New Pods"| SCHED["kube-scheduler"]
    SCHED -->|"Insufficient Node Capacity"| PENDING["Pod Status: Pending<br/>(FailedScheduling)"]

    subgraph NODE_LAYER["Node Autoscaling Layer (Cluster Autoscaler)"]
        CA["Cluster Autoscaler<br/>(Watch Unschedulable Pods)"]
        MIG["Cloud Node Group<br/>(GKE Managed Instance Group / AWS ASG)"]
        NEWNODE["New Worker Node Ready"]
        PENDING -->|"Trigger Scale-Up Simulation"| CA
        CA -->|"Increase Node Count"| MIG
        MIG --> NEWNODE
    end

    NEWNODE -->|"Re-schedule Pending Pods"| SCHED
```

| 구분 | HPA (Horizontal Pod Autoscaler) | Cluster Autoscaler (CA) |
|---|---|---|
| **확장 대상** | Workload의 Pod 복제본 수 (`replicas`) | 클러스터 Node Pool(MIG/ASG)의 노드 수 |
| **Scale-Up 트리거** | CPU/Memory 사용률(`requests` 대비) 또는 Custom/External Metrics (예: Kafka Consumer Lag) | **리소스 부족으로 `Pending` 상태가 된 Unschedulable Pod 존재 여부** |
| **Scale-Down 트리거** | 메트릭이 목표치 이하로 내려감 (`stabilizationWindowSeconds` 적용) | 노드의 총 `requests` 합계가 임계치(기본 50%) 미만으로 일정 시간(기본 10분) 지속 **및** 해당 노드의 모든 Pod를 다른 노드로 안전하게 이동 가능할 때 |

---

## 3. 내부 동작 원리

### HPA의 계산 공식과 안정화 메커니즘

`kube-controller-manager` 내 HPA 컨트롤러는 기본 **15초 주기**(`--horizontal-pod-autoscaler-sync-period`)로 메트릭을 조회해 목표 복제본 수를 계산합니다.

$$\text{desiredReplicas} = \lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \rceil$$

* **Tolerance (기본 10%, `0.1`):** `currentMetricValue / desiredMetricValue` 비율이 `1.0` 기준 $\pm 10\%$ 범위(`0.9 ~ 1.1`) 안에 있으면 스케일링을 수행하지 않습니다. 불필요한 미세 진동을 방지하는 완충 장치입니다.
* **리소스 메트릭 기준:** CPU/Memory 백분율(`averageUtilization`)은 컨테이너 `limits`가 아닌 **`requests` 대비 현재 사용량**입니다. 따라서 컨테이너에 `requests`가 누락되면 HPA가 사용률을 계산하지 못하고 `<unknown>` 상태에 빠집니다.
* **`behavior`와 `stabilizationWindowSeconds`:**
  * `scaleUp` 기본 `stabilizationWindowSeconds`는 `0`초로 트래픽 증가 시 즉각 반응합니다.
  * `scaleDown` 기본 `stabilizationWindowSeconds`는 `300`초(5분)로, 최근 5분간의 권장 복제본 수 중 **최댓값**을 택해 급격한 축소(Flapping)를 방지합니다.

### Cluster Autoscaler의 동작 원리 (중요: 실제 CPU 사용률을 보지 않음)

운영자들이 가장 자주 오해하는 지점은 **"노드 CPU가 90%면 Cluster Autoscaler가 노드를 늘려줄 것"**이라는 생각입니다. **Cluster Autoscaler는 실시간 CPU/Memory 사용률이 아니라 오직 Pod의 `requests`와 스케줄링 실패(`Unschedulable`) 여부만 판단**합니다.

1. **Scale-Up 시뮬레이션:** CA는 스케줄링되지 못한 `Pending` Pod를 감지하면, 각 Node Pool(Node Group)에 가상 노드를 1개 추가했을 때 그 Pod가 배치 가능한지 스케줄러 로직으로 시뮬레이션합니다. 조건을 만족하는 Node Pool 중 Expander 정책에 따라 확장할 풀을 골라 노드 수를 증가시킵니다. 오픈소스 CA는 `--expander`(`random`, `least-waste`, `priority` 등)로 정책을 지정하지만, GKE는 이 설정을 사용자에게 열지 않고 비용이 낮은 풀을 우선 확장하려고 시도합니다.
2. **Scale-Down 조건과 차단 요인(Blockers):** 노드 내 Pod들의 `requests` 합계가 노드 용량의 기본 50% 미만인 상태가 기본 10분(`scale-down-unneeded-time`) 이상 유지되어야 축소 후보가 됩니다. 단, 아래 조건 중 하나라도 해당하면 Scale-Down이 **차단**됩니다.
   * `PodDisruptionBudget(PDB)` 제약 때문에 Pod를 Evict할 수 없는 경우
   * `kube-system` 네임스페이스의 비-DaemonSet Pod가 PDB 없이 해당 노드에 떠 있는 경우
   * `emptyDir` 같은 로컬 스토리지를 사용하는 Pod (명시적 허용 어노테이션이 없는 경우)
   * `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` 어노테이션이 붙은 Pod

---

## 4. 실제 스케일아웃이 처리되는 과정 (End-to-End 지연 요인 분석)

트래픽이 급증했을 때 HPA와 Cluster Autoscaler가 연계되어 신규 Pod가 실제 트래픽을 받기까지 걸리는 시간은 Kubernetes에 고정된 상수가 아니라 **여러 단계의 지연이 누적된 결과**이며, 클러스터 설정과 클라우드 환경에 따라 크게 달라집니다.

### End-to-End Scale-Out 지연을 결정하는 6가지 핵심 요인

1. **Metrics 수집 및 반영 지연:** Kubelet/cAdvisor에서 수집된 지표가 `metrics-server`(또는 외부/커스텀 메트릭 어댑터)에 집계·노출되기까지의 수집 주기 및 지연
2. **HPA Sync Period:** `kube-controller-manager`가 HPA 계산 루프를 실행하는 주기(기본 15초) 및 `scaleUp` 정책
3. **Pod Scheduling 시간:** ReplicaSet의 Pod 생성, API Server 저장, `kube-scheduler` 평가 후 `Unschedulable` 상태 판정까지의 시간
4. **Cluster Autoscaler Scan Interval:** CA가 `Pending` Pod를 감지하고 Node Pool 확장 시뮬레이션을 수행하는 주기(기본 10초 내외, 매니지드 환경별 상이)
5. **VM Provisioning 및 노드 조인 시간:** 클라우드(Compute Engine/EC2 등)의 새 VM 생성, OS 부팅, Kubelet 등록, CNI/CSI 시스템 DaemonSet이 `Ready`가 되기까지의 시간(머신 타입, 리전 용량, Node Pool 설정에 따라 편차 큼)
6. **이미지 Pull 및 컨테이너 초기화 시간:** 컨테이너 이미지 크기, 레지스트리 네트워크 대역폭, Image Streaming 활성화 여부, Init Container 및 애플리케이션 워밍업·`readinessProbe` 통과 시간

```mermaid
sequenceDiagram
    participant T as Traffic Spike
    participant MS as metrics-server / Adapter
    participant HPA as HPA Controller
    participant CA as Cluster Autoscaler
    participant CLOUD as Cloud VM / Node Join
    participant POD as New Pod

    T->>MS: 1. Metric Scrape & Aggregation Delay
    MS->>HPA: 2. HPA Sync Period (default 15s) -> Update Replicas
    HPA->>CA: 3. Pod Scheduling -> Pending -> CA Scan Interval
    CA->>CLOUD: 4. Cloud VM Provisioning, OS Boot & Node Ready
    CLOUD->>POD: 5. Re-schedule + Image Pull + App Init + Readiness Probe
    Note over T,POD: Cumulative Cold Scale-Out Latency (Varies by Environment;<br/>often tens of seconds to several minutes as a practical reference)
```

> **참고:** 실제 운영 환경에서 신규 노드 추가가 동반되는 Cold Scale-Out은 위 6개 요인이 겹치면서 수십 초에서 수 분(참고 예시로 2~4분 이상이 관측되는 경우도 있음)까지 늘어날 수 있습니다. 다만 이는 환경·이미지 크기·VM 타입·메트릭 어댑터 구성에 따른 **참고 범위**이며, Kubernetes가 고정된 지연 시간을 갖는 것은 아닙니다. 정확한 확장 소요 시간은 운영 중인 클러스터에서 부하 테스트로 직접 측정해야 합니다.
{: .prompt-info }

---

## 5. 주요 설정 및 구성 예시

### `autoscaling/v2` HPA 설정 예시 (Scale-Up 가속 + Scale-Down 완만화)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: collector-api-hpa
  namespace: data-pipeline
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: collector-api
  minReplicas: 4
  maxReplicas: 40
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      selectPolicy: Max
      policies:
        - type: Percent
          value: 100
          periodSeconds: 30
        - type: Pods
          value: 4
          periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300
      selectPolicy: Min
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
```

### Headroom 확보용 Pause Pod (Low-Priority Overprovisioning 패턴)

트래픽 급증 시 **VM 프로비저닝 대기 구간**을 단축하기 위해, 음수 PriorityClass를 가진 경량 `pause` Pod로 클러스터에 일정량(예: 노드 1~2대 분량)의 유휴 공간(Buffer)을 미리 확보해 두는 기법입니다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: overprovisioning
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: overprovisioning
value: -10
globalDefault: false
description: "Low priority class for buffer pause pods to pre-warm nodes."
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-overprovisioner
  namespace: overprovisioning
spec:
  replicas: 2
  selector:
    matchLabels:
      app: overprovisioner
  template:
    metadata:
      labels:
        app: overprovisioner
    spec:
      priorityClassName: overprovisioning
      terminationGracePeriodSeconds: 0
      containers:
        - name: reserve-resources
          image: registry.k8s.io/pause:3.9
          resources:
            requests:
              cpu: "2000m"
              memory: "4Gi"
```

> Pause Pod는 `kube-system`이 아닌 전용 네임스페이스에 둡니다. PDB 없는 `kube-system`의 비-DaemonSet Pod는 Cluster Autoscaler의 Scale-Down 차단 조건(위 3절)에 해당해, 버퍼용 노드가 줄어들지 않는 원인이 됩니다.

실제 서비스 Pod(기본 Priority `0`)가 스케일아웃되면 즉시 `overprovisioner` Pod를 **선점(Preempt)**해 이미 떠 있는 노드에 빠르게 배치되고, 밀려난 `overprovisioner` Pod가 `Pending` 상태가 되어 **백그라운드에서 Cluster Autoscaler의 노드 확장을 트리거**합니다.

---

## 6. 장애 발생 시 확인해야 할 부분

```bash
# 1. HPA 현재 메트릭, 목표치, Conditions(AbleToScale, ScalingActive) 및 이벤트 확인
kubectl get hpa -n <namespace>
kubectl describe hpa <hpa-name> -n <namespace>

# 2. Cluster Autoscaler 상태 ConfigMap 확인 (자체 관리/GKE Standard 환경에서 Scale-Up/Down 상태 확인)
kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml

# 3. Cluster Autoscaler 관련 이벤트 확인
kubectl get events --all-namespaces --field-selector source=cluster-autoscaler --sort-by='.metadata.creationTimestamp'

# 4. (GKE) Cloud Logging의 Cluster Autoscaler 가시성 로그에서 Scale-Up/Down 결정과 차단 사유(messageId) 확인
#    log_id("container.googleapis.com/cluster-autoscaler-visibility")
```

| 증상 | 점검 포인트 |
|---|---|
| HPA `TARGETS`가 `<unknown>/60%` 표시 | 대상 Pod의 `resources.requests` 누락 여부, `metrics-server` 정상 동작 여부 확인 |
| Pod가 `Pending`인데 노드가 늘어나지 않음 | Node Pool의 `max-nodes` 상한 도달, 클라우드 VPC IP/CPU Quota 초과, `PodAntiAffinity`/Taint로 인해 새 노드를 추가해도 배치 불가능한 제약 조건 여부 확인 |
| 유휴 노드가 많은데 Scale-Down이 안 됨 | `cluster-autoscaler-status`와 CA 이벤트에서 PDB·로컬 스토리지 등 차단 사유 확인. GKE에서는 가시성 로그의 `noScaleDown` 이벤트 messageId(예: `no.scale.down.node.pod.kube.system.unmovable`)로 원인 Pod를 확인 |

---

## 7. 운영 관점에서 주의할 점

1. **HPA와 VPA(Vertical Pod Autoscaler)를 동일 메트릭(CPU/Memory)에 동시 적용 금지:** HPA가 복제본을 늘리려는 시점에 VPA가 `requests`를 변경하면 서로의 제어 루프가 충돌합니다. VPA는 `Off` 모드(권장값 추천용)로 사용하거나, HPA를 Custom/External Metric(예: Kafka Lag, RPS) 기반으로 분리할 때만 조합해야 합니다.
2. **HPA 목표 사용률(`averageUtilization`) 설정 기준:** 목표치를 80~90%처럼 너무 높게 잡으면 신규 노드와 Pod가 준비되는 동안 기존 Pod들이 CPU 포화 상태에 빠져 장애로 이어질 수 있습니다. 트래픽 상승 기울기와 실제 측정된 Scale-Out 소요 시간을 고려해 **50~65% 선**에서 여유 헤드룸을 두는 것이 안전합니다.
3. **데이터 수집 파이프라인에서의 메트릭 선택:** I/O 대기나 Kafka Consumer 처리처럼 CPU 사용률과 실제 적체량(Backlog)이 비례하지 않는 워크로드는 CPU 기반 HPA만으로는 제때 확장되지 않습니다. 이 경우 KEDA나 Custom Metrics Adapter를 통한 **Kafka Consumer Group Lag 기반 확장**이 훨씬 정확합니다. ([Kafka 기반 대규모 데이터 수집 아키텍처](/posts/kafka-large-scale-data-ingestion/) 참고)

---

## 8. 핵심 내용 정리

* **HPA**는 `requests` 대비 사용률(또는 Custom Metric)을 주기적으로 계산해 Pod 수를 조절하고, **Cluster Autoscaler**는 오직 **Unschedulable Pending Pod**와 노드 `requests` 합계 기반으로 노드 수를 조절합니다.
* HPA + CA 연계 시의 End-to-End Scale-Out 시간은 고정값이 아니라 **메트릭 수집 지연, HPA Sync 주기, 스케줄링, CA 스캔 주기, VM 프로비저닝, 이미지 Pull·앱 초기화 시간**의 누적 결과입니다.
* 급격한 트래픽 변동에 대비하려면 적절한 HPA 목표치, 이미지 경량화, 그리고 필요 시 **Low-Priority Pause Pod Overprovisioning**으로 VM 프로비저닝 대기를 완충해야 합니다.


### 연관 게시물

* [Kubernetes Scheduling 및 Resource Management](/posts/kubernetes-scheduling-resource-management/)
* [GKE Node Pool 설계와 Spot VM 운영 시 고려사항](/posts/gke-node-pool-spot-vm/)
* [Kafka 기반 대규모 데이터 수집 아키텍처와 운영 포인트](/posts/kafka-large-scale-data-ingestion/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
* [Kubernetes Official Docs — HPA Algorithm Details & Scaling Policies](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#algorithm-details)
* [Kubernetes SIG Autoscaling — Cluster Autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md)
* [Google Cloud Docs — GKE Cluster Autoscaler](https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)
* [Google Cloud Docs — Best practices for running cost-effective Kubernetes applications on GKE (Overprovisioning)](https://cloud.google.com/architecture/best-practices-for-running-cost-effective-kubernetes-applications-on-gke)
