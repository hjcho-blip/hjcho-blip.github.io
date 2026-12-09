---
title: "Kubernetes Scheduling 및 Resource Management: Requests, Limits, Affinity, Taints & Tolerations"
date: 2026-11-25 09:00:00 +0900
categories: [Kubernetes, Scheduling & Scaling]
tags: [kubernetes, scheduling, resource-management, cgroups, qos]
mermaid: true
description: "kube-scheduler의 Filtering/Scoring 파이프라인, Requests/Limits가 리눅스 cgroups CPU Throttling과 OOMKill 및 QoS Class에 미치는 영향, Affinity와 Taints/Tolerations의 설계 기준을 정리합니다."
---

> **Scope:** 본 문서는 Kubernetes 공식 스케줄링·리소스 관리 문서와 GKE 클러스터 운영 관점에서의 리소스 관리 원칙을 결합해 정리한 문서입니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

Kubernetes 클러스터 운영에서 장애와 비용 낭비의 상당수는 **잘못된 `requests`/`limits` 설정과 부적절한 배치 제약**에서 비롯됩니다.

* CPU `limits`를 지나치게 낮게 설정하면 노드에 유휴 CPU가 남아 있는데도 애플리케이션이 **CPU Throttling**에 걸려 tail latency(P99)가 급격히 악화됩니다.
* Memory `requests`와 `limits`의 격차가 과도하면(Overcommit), 노드 메모리 압박 시 우선순위가 낮은 Pod가 **Eviction**되거나 컨테이너가 **OOMKill(Exit Code 137)**로 종료됩니다.
* 반대로 `requests`를 실제 사용량보다 과하게 잡으면 노드는 빈 리소스가 많아 보이는데도 스케줄러는 더 이상 Pod를 배치하지 못해 노드 비용이 불필요하게 증가합니다.

스케줄러의 배치 메커니즘과 리눅스 커널 `cgroups`의 강제 메커니즘을 분리해서 이해해야 안정성과 비용 효율을 동시에 맞출 수 있습니다.

---

## 2. 전체 아키텍처 및 구성 요소

Pod가 특정 노드에 배치되고 리소스를 할당받는 과정은 **스케줄링 시점의 제어(`kube-scheduler`)**와 **실행 시점의 격리(`kubelet` + Linux `cgroups`)** 두 축으로 나뉩니다.

```mermaid
flowchart TB
    POD["New Unscheduled Pod<br/>(requests, limits, affinity, tolerations)"] --> SCHED

    subgraph SCHED["kube-scheduler (Scheduling Framework)"]
        F["1. Filtering Phase<br/>NodeResourcesFit, TaintToleration,<br/>NodeAffinity, PodTopologySpread"]
        S["2. Scoring Phase<br/>LeastAllocated / BalancedAllocation,<br/>Preferred Affinity, Spread Score"]
        B["3. Binding Phase<br/>Assign spec.nodeName"]
        F --> S --> B
    end

    B --> NODE

    subgraph NODE["Target Worker Node (Runtime Enforcement)"]
        CG_CPU["cgroups CPU<br/>requests -> cpu.weight / cpu.shares<br/>limits -> cpu.max (CFS Quota)"]
        CG_MEM["cgroups Memory<br/>limits -> memory.max (OOMKill 137)"]
        QOS["QoS Class Assignment<br/>Guaranteed / Burstable / BestEffort<br/>(Affects OOM Score & Eviction Order)"]
    end
```

---

## 3. 내부 동작 원리

### `requests` vs `limits`: 스케줄링과 커널 강제의 차이

* **`requests` (스케줄링 보장치):**
  * `kube-scheduler`가 노드의 `Allocatable` 리소스에서 기존 Pod들의 `requests` 합계를 뺀 잔여 용량과 비교할 때 사용하는 기준입니다. **스케줄러는 실제 실시간 사용량이나 `limits`를 기준으로 배치 가능 여부를 판단하지 않습니다.**
  * 런타임에서 CPU `requests`는 리눅스 `cgroups`의 가중치(cgroups v1 `cpu.shares`, v2 `cpu.weight`)로 변환되어 CPU 경합 시 최소 보장 비율을 결정합니다.
* **`limits` (런타임 상한치):**
  * **CPU (압축 가능 리소스 — Compressible):** `cgroups`의 CFS Quota(기본 주기 `100ms`, cgroups v2 `cpu.max`)로 강제됩니다. 예를 들어 `limits.cpu: 500m`이면 100ms 주기 동안 최대 50ms의 CPU 시간만 사용할 수 있습니다. 멀티스레드 앱(예: JVM GC, Go 런타임)이 4코어에서 12.5ms씩 병렬로 실행하면 50ms 쿼터를 순식간에 소진하고 남은 87.5ms 동안 강제 대기(**CPU Throttling**)에 들어갑니다.
  * **Memory (압축 불가능 리소스 — Incompressible):** `cgroups`의 `memory.max`로 강제됩니다. 컨테이너 메모리 사용량이 `limits.memory`를 넘기면 커널 OOM Killer가 즉시 프로세스를 종료(`SIGKILL`, Exit Code 137)합니다.

### QoS Class와 Eviction(축출) 우선순위

Kubernetes는 Pod 내 모든 컨테이너의 `requests`/`limits` 조합에 따라 자동으로 **QoS Class**를 부여합니다.

| QoS Class | 부여 조건 | 커널 OOM Killer 점수 (`oom_score_adj`) |
|---|---|---|
| **Guaranteed** | 모든 컨테이너에 CPU/Memory `requests`와 `limits`가 모두 설정되어 있고, `requests == limits`인 경우 | `-997`: OOM Killer가 가장 나중에 선택 |
| **Burstable** | Guaranteed 조건은 아니지만, 최소 1개 컨테이너에 CPU 또는 Memory `requests`/`limits` 중 하나 이상 설정된 경우 | `min(max(2, 1000 - 1000 × memory requests ÷ 노드 메모리 용량), 999)`: 컨테이너 생성 시 정해지며, `requests.memory`가 클수록 점수가 낮아 늦게 선택 |
| **BestEffort** | 모든 컨테이너에 `requests`와 `limits`가 전혀 설정되지 않은 경우 | `1000`: OOM Killer가 가장 먼저 선택 |

> **Kubelet의 노드 압박 축출(Node-pressure Eviction)은 위 점수와 별개입니다.** Kubelet은 ① 사용량이 `requests`를 넘는지, ② Pod Priority, ③ `requests` 대비 초과 사용량 순으로 축출 대상을 고릅니다. 그래서 BestEffort Pod와 `requests`를 넘겨 쓰는 Burstable Pod가 먼저 축출되고, `requests` 이하로 쓰는 Burstable Pod와 Guaranteed Pod는 같은 단계에서 Priority 순으로 가장 나중에 축출됩니다.

### Node Placement 제약: Affinity, Taints/Tolerations, TopologySpreadConstraints

실무에서 자주 혼동하는 세 가지 배치 제어 도구는 방향성이 서로 다릅니다.

* **`nodeSelector` / `nodeAffinity` (Pod → Node 끌어당김):** Pod가 특정 레이블을 가진 노드를 선호(`preferredDuringSchedulingIgnoredDuringExecution`)하거나 필수 요구(`requiredDuringSchedulingIgnoredDuringExecution`)합니다. 단, 다른 Pod가 그 노드에 들어오는 것을 막지는 못합니다.
* **`Taints` & `Tolerations` (Node → Pod 밀어냄):** 노드에 Taint(`NoSchedule`, `PreferNoSchedule`, `NoExecute`)를 걸어 해당 Toleration이 없는 Pod의 진입을 차단합니다. 단, Toleration을 가진 Pod가 반드시 그 노드에만 배치되도록 보장하지는 않습니다.
  * 따라서 **특정 워크로드 전용 Node Pool을 완전히 격리하려면 `Node Taint` + `Pod Toleration` + `NodeAffinity`(또는 `nodeSelector`)를 반드시 함께 사용**해야 합니다.
* **`topologySpreadConstraints`:** `podAntiAffinity`보다 유연하게 AZ(`topology.kubernetes.io/zone`)나 노드(`kubernetes.io/hostname`) 간 Pod 편중(`maxSkew`)을 제어합니다.

---

## 4. 실제 요청이 처리되는 과정

새 Pod가 생성되어 노드에 배치되고 런타임에서 리소스 제약을 적용받기까지의 흐름입니다.

```mermaid
sequenceDiagram
    participant S as kube-scheduler
    participant N1 as Node-1 (Taint: spot=true)
    participant N2 as Node-2 (General, Allocatable 4 vCPU)
    participant K as Node-2 kubelet
    participant CG as Linux Kernel cgroups

    S->>N1: Filter: TaintToleration Check -> Reject (No matching Toleration)
    S->>N2: Filter: TaintToleration OK, NodeResourcesFit OK, Affinity OK
    S->>S: Score Node-2 & Bind Pod to Node-2
    K->>CG: Configure cgroup (cpu.weight from requests, cpu.max from limits)
    K->>CG: Configure memory.max from limits & set oom_score_adj (QoS)
    Note over CG: Runtime: CPU excess -> Throttled / Memory excess -> OOMKilled (137)
```

---

## 5. 주요 설정 및 구성 예시

전용 Node Pool 격리(`tolerations` + `nodeAffinity`), AZ 균등 분산(`topologySpreadConstraints`), 그리고 안정적인 리소스 설정을 조합한 예시입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stream-processor
  namespace: data-pipeline
spec:
  replicas: 4
  selector:
    matchLabels:
      app: stream-processor
  template:
    metadata:
      labels:
        app: stream-processor
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: workload-pool
                    operator: In
                    values:
                      - ingestion
      tolerations:
        - key: "workload-pool"
          operator: "Equal"
          value: "ingestion"
          effect: "NoSchedule"
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: stream-processor
      containers:
        - name: processor
          image: asia-northeast3-docker.pkg.dev/example-project/data-pipeline/stream-processor:2.1.0
          resources:
            requests:
              cpu: "1000m"
              memory: "2Gi"
            limits:
              memory: "2Gi"
              # CPU limits 생략 여부는 워크로드 특성과 멀티테넌트 노이지 네이버 리스크를 고려해 결정
```

---

## 6. 장애 발생 시 확인해야 할 부분

```bash
# 1. 노드별 실제 Allocatable 대비 Pod requests 총합 확인 (스케줄링 실패 원인 진단)
kubectl describe node <node-name> | sed -n '/Allocated resources:/,$p'

# 2. Pod의 QoS Class 및 마지막 종료 사유(OOMKilled 여부) 확인
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='QoS={.status.qosClass} Reason={.status.containerStatuses[0].lastState.terminated.reason} ExitCode={.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'

# 3. 네임스페이스 내 Evicted 된 Pod 확인
kubectl get pods -n <namespace> --field-selector=status.phase=Failed
```

### 모니터링 메트릭 확인 포인트
* **CPU Throttling 확인:** `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` 비율이 높다면(`> 10~20%` 지속) CPU `limits`가 과도하게 낮아 latency 병목이 발생하고 있을 가능성이 큽니다.
* **Memory 압박 확인:** `container_memory_working_set_bytes`와 `limits.memory`의 근접도를 추적합니다. `working_set`은 전체 사용량에서 `inactive_file`(비활성 페이지 캐시)을 뺀 값으로 Kubelet의 축출 판단(`memory.available`)에 쓰이지만, `active_file` 캐시를 포함하므로 컨테이너 OOMKill이 임박했는지는 `container_memory_rss` 같은 익명 메모리 지표와 함께 판단합니다.

---

## 7. 운영 관점에서 주의할 점

1. **Memory는 `requests == limits`를 기본 원칙으로 검토:** 메모리는 압축 불가능한 리소스이므로 `requests`보다 `limits`를 크게 열어두면 여러 Pod가 동시에 피크를 칠 때 노드 전체 메모리 압박과 연쇄 OOM/Eviction으로 이어집니다. 핵심 워크로드는 `requests.memory == limits.memory`로 예측 가능성을 높이는 편이 운영에 유리합니다.
2. **CPU `limits` 설정의 트레이드오프:** 최근 실무에서는 불필요한 CFS Throttling을 피하기 위해 CPU `requests`는 정확히 설정하되 CPU `limits`를 제거하거나 충분히 여유 있게 잡는 전략이 널리 논의됩니다. 단, **노드 내 멀티테넌트 환경에서 특정 버그성 워크로드가 전체 CPU를 독점(Noisy Neighbor)**할 위험이 있다면 적절한 상한이나 Node Pool 격리를 병행해야 합니다.
3. **JVM 워크로드의 메모리 여유 마진 확보:** JVM 기반 서비스(Kafka 컨슈머/프로듀서, Spring 등)는 Heap(`-Xmx`) 외에 Metaspace, Thread Stack, Direct Buffer(Off-heap), Native 메모리를 사용합니다. `-Xmx`를 컨테이너 `limits.memory`와 동일하게 잡으면 Heap은 여유가 있는데 컨테이너가 OOMKill되는 전형적인 장애가 발생하므로 보통 전체 `limits.memory`의 65~75% 수준 이내로 Heap 상한을 제한하고 프로파일링으로 조정합니다.
4. **HPA 연동 시 `requests` 기준 주의:** HPA의 CPU/Memory 사용률(%)은 `limits`가 아니라 **`requests` 대비 현재 사용량**으로 계산됩니다. ([HPA와 Cluster Autoscaler](/posts/hpa-and-cluster-autoscaler/) 참고)

---

## 8. 핵심 내용 정리

* **`requests`는 스케줄러 배치와 HPA 기준·CPU 최소 가중치**를 결정하고, **`limits`는 커널 `cgroups`의 상한(CPU Throttling / Memory OOMKill)**을 강제합니다.
* 전용 노드 풀 격리는 `Taint/Toleration`(밀어냄)과 `NodeAffinity`(끌어당김)를 **세트로 조합**해야 완성됩니다.
* 리소스 트러블슈팅은 단순 CPU/Memory 평균 사용률이 아니라 **CFS Throttling 비율, `working_set_bytes`, QoS Class, JVM Off-heap 구조**까지 함께 봐야 정확합니다.


### 연관 게시물

* [HPA와 Cluster Autoscaler의 동작 원리 및 연계 시 고려사항](/posts/hpa-and-cluster-autoscaler/)
* [GKE Node Pool 설계와 Spot VM 운영 시 고려사항](/posts/gke-node-pool-spot-vm/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
* [Kubernetes Official Docs — Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
* [Kubernetes Official Docs — Assigning Pods to Nodes (Affinity & Anti-Affinity)](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
* [Kubernetes Official Docs — Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
* [Kubernetes Official Docs — Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
