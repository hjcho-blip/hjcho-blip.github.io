---
title: "GKE Node Pool 설계와 Spot VM 운영 시 고려사항"
date: 2026-12-01 09:00:00 +0900
categories: [Kubernetes, GKE]
tags: [gke, node-pool, spot-vm, pdb, graceful-shutdown]
mermaid: true
description: "GKE Node Pool 역할별 분리 전략, Spot VM 선점 시 GKE Graceful Node Shutdown의 15초/15초 분배 구조와 preStop·SIGTERM·SIGKILL 흐름, Affinity/Taint/Cluster Autoscaler의 정확한 동작 차이를 정리합니다."
---

> **Scope:** 본 문서는 GKE Node Pool 및 Spot VM 운영 경험에서 정리한 운영 관점과 Google Cloud GKE·Kubernetes 공식 문서를 바탕으로 작성했습니다. 특정 클러스터 버전 및 기능 옵션은 사용 중인 GKE 버전의 공식 문서와 함께 대조해야 합니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

대규모 데이터 수집 플랫폼이나 트래픽이 큰 GKE 클러스터를 운영할 때 인프라 비용의 가장 큰 비중을 차지하는 항목은 **Worker Node(Compute Engine VM)**입니다.

GCP의 **Spot VM**은 Standard(온디맨드) VM 대비 대폭 낮은 비용으로 동일한 머신 스펙을 사용할 수 있지만, **GCP의 유휴 용량이 회수될 때 사전 통지 후 선점(Preemption)될 수 있으며 가용성 SLA가 제공되지 않는다**는 명확한 제약이 있습니다.

따라서 Spot VM을 클러스터 기본 풀에 무작정 섞어 쓰면 시스템 컴포넌트 중단이나 처리 중인 데이터 유실 위험이 커집니다. **Node Pool 격리, GKE Graceful Node Shutdown의 실제 시간 분배 구조 이해, 애플리케이션 수준의 안전한 Flush 설계, 그리고 스케줄러와 Cluster Autoscaler의 정확한 동작 이해**를 바탕으로 아키텍처를 설계해야 비용 효율과 운영 안정성을 균형 있게 맞출 수 있습니다.

---

## 2. 전체 아키텍처 및 구성 요소

GKE 클러스터에서는 장애 도메인과 비용 특성을 분리하기 위해 Node Pool을 최소 3개 역할로 구분해 운영하는 패턴이 일반적입니다.

```mermaid
flowchart TB
    subgraph GKE["GKE Cluster (Regional / Multi-Zone)"]
        subgraph SYS["1. System Node Pool (Standard VM)"]
            SYSPOD["kube-dns / CoreDNS<br/>Metrics / Ingress / Monitoring Agents"]
        end

        subgraph STD["2. Core / Stateful Node Pool (Standard VM)"]
            STDPOD["Stateful Workloads (Kafka, DB)<br/>Minimum Baseline Replicas"]
        end

        subgraph SPOT["3. Burst / Stateless Node Pool (Spot VM)"]
            SPOTPOD["Stateless Collectors / Batch Workers<br/>Fault-Tolerant Replicas"]
        end
    end

    PREEMPT["GCP Spot Preemption Notice<br/>(Default 30s Window: 15s Normal + 15s Critical)"] -.->|"Graceful Node Shutdown"| SPOT
    SPOT -.->|"Fallback Requires Separate<br/>Scheduling & CA Design"| STD
```

| Node Pool 유형 | VM 종류 | 배치 대상 워크로드 | 격리 수단 |
|---|---|---|---|
| **System Pool** | Standard (On-Demand) | `kube-system` 애드온, 모니터링·로깅 에이전트, Ingress Controller, Webhook 서버 | 전용 Taint(`components.gke.io/gke-managed-components` 또는 커스텀 `dedicated=system:NoSchedule`) |
| **Core / Stateful Pool** | Standard (On-Demand) | Kafka 브로커 등 Stateful 워크로드, 핵심 API의 **최소 보장 복제본(Baseline)** | 전용 레이블 + Taint/NodeAffinity |
| **Spot Pool** | **Spot VM** | Stateless 데이터 수집 워커, 비동기 컨슈머, 재시도 가능한 배치/ETL, 장애 허용 Burst 복제본 | GKE Spot 레이블 및 Taint (`cloud.google.com/gke-spot=true:NoSchedule`) |

---

## 3. 내부 동작 원리

### Spot VM 선점과 GKE Graceful Node Shutdown의 실제 시간 분배

Spot VM이 선점될 때 Compute Engine이 기본적으로 제공하는 사전 통지(Preemption Notice) 창은 **최대 30초**이지만, **이 30초가 일반 애플리케이션 Pod에 전부 주어지는 것은 아닙니다.**

GKE는 노드가 종료 신호를 감지했을 때 Kubelet의 **Graceful Node Shutdown**을 통해 전체 종료 유예 시간을 **일반 Pod(Non-critical Pod) 종료 단계**와 **시스템/Critical Pod(`system-node-critical`, `system-cluster-critical`) 종료 단계**로 나누어 순차적으로 처리합니다.

GKE 공식 Node System Config(Kubelet 설정)의 Graceful Node Shutdown 필드와 허용 범위는 다음과 같습니다.

| GKE 설정 필드 | 기본값 | 허용값 및 제약 조건 |
|---|---|---|
| `shutdownGracePeriodSeconds` | `30` | `0`, `30`, `120` (노드 전체 종료 유예 시간, 초) |
| `shutdownGracePeriodCriticalPodsSeconds` | `15` | `0` ~ `120`, 반드시 `shutdownGracePeriodSeconds`보다 작아야 함 |

* **기본 설정(30초 창) 기준 분배:**
  * **일반 Pod(Non-critical Pod) 할당 유예 시간:** **15초** (`shutdownGracePeriodSeconds`(30) - `shutdownGracePeriodCriticalPodsSeconds`(15))
  * **시스템/Critical Pod 할당 유예 시간:** **15초** (`shutdownGracePeriodCriticalPodsSeconds: 15`)
  * 즉, 기본 GKE Graceful Node Shutdown 환경에서는 일반 워크로드 Pod에 할당되는 노드 종료 유예 시간이 **최대 15초**입니다.
* **전체 노드 종료 유예 시간 vs 개별 Pod의 `terminationGracePeriodSeconds`:**
  * 두 값은 서로 다른 계층의 설정입니다.
  * Kubelet은 노드 종료 시 **노드 측에서 해당 Pod 우선순위 계층에 할당한 종료 유예 시간**과 **개별 Pod Spec의 `terminationGracePeriodSeconds`** 중 **더 짧은 시간**의 제약을 받습니다.
  * 따라서 Pod 매니페스트에 `terminationGracePeriodSeconds: 25`를 설정하더라도, 기본 GKE Graceful Node Shutdown(일반 Pod 15초 할당) 환경에서는 **25초가 자동으로 보장되지 않으며**, 일반 Pod 단계 유예 시간(15초)이 만료되면 Kubelet이 `SIGKILL`로 컨테이너를 강제 종료할 수 있습니다.
* **`preStop` Hook 실행 시간은 종료 유예 시간에 포함됨:**
  * `preStop` Hook은 `SIGTERM` 이전에 실행되지만, 별도의 추가 시간이 아니라 **Pod에 허용된 종료 유예 시간(노드 할당 시간과 `terminationGracePeriodSeconds` 중 짧은 값) 내부에서 차감**됩니다.
  * 예를 들어 기본 15초 환경에서 `preStop`에 `sleep 5`를 넣으면, 컨테이너가 `SIGTERM`을 받은 뒤 실제 요청 드레인과 데이터 Flush에 사용할 수 있는 시간은 최대 약 10초 내외로 줄어듭니다.
* **GKE `1.35.0-gke.1171000` 이상에서의 종료 유예 시간 확장(`shutdownGracePeriodSeconds: 120`):**
  * **GKE Control Plane `1.35.0-gke.1171000` 이상**에서 `shutdownGracePeriodSeconds: 120` 설정이 지원되며, 해당 Kubelet 시스템 설정을 Node Pool에 적용하려면 **Standard Upgrade Strategy**가 필요합니다.
  * 120초로 확장하더라도 일반 Pod에 항상 120초가 주어지는 것은 아니며, **`shutdownGracePeriodCriticalPodsSeconds` 설정 값에 따라 일반 Pod에 할당되는 시간(`120 - shutdownGracePeriodCriticalPodsSeconds`)이 달라집니다.** (예: Critical Pod를 15초로 두면 일반 Pod 최대 105초, Critical Pod를 30초로 두면 일반 Pod 최대 90초).
  * 실제 프로덕션에 적용할 때는 지원 리전·머신 타입 및 Node Pool 구성 플래그 등 최신 Google Cloud GKE 공식 문서의 세부 적용 조건을 반드시 확인해야 합니다.

### Scheduling 및 Node Pool 선택 개념 구분 (Affinity, Taint/Toleration, Cluster Autoscaler)

Spot Node Pool과 Standard Node Pool을 함께 운영할 때는 아래 5가지 개념의 역할과 한계를 명확히 구분해야 합니다.

| 메커니즘 | 주체 및 방향 | 핵심 동작과 제약 |
|---|---|---|
| **`Taint` & `Toleration`** | Node → Pod (밀어냄/허용) | Taint가 걸린 노드에 일치하는 Toleration이 없는 Pod의 배치를 차단합니다. 단, Toleration을 가진 Pod가 **반드시 그 노드에만 배치되도록 강제하지는 않습니다.** |
| **`Node Affinity` — `requiredDuringSchedulingIgnoredDuringExecution`** | Pod → Node (필수 제약, Hard) | 조건에 맞는 레이블을 가진 노드에만 배치됩니다. 조건을 만족하는 노드가 없으면 Pod는 `Pending`에 머무릅니다. |
| **`Node Affinity` — `preferredDuringSchedulingIgnoredDuringExecution`** | Pod → Node (선호 가중치, Soft) | **이미 존재하는 Ready 노드들 사이에서** 조건에 맞는 노드에 스케줄링 점수(Weight)를 더 부여할 뿐입니다. |
| **`Cluster Autoscaler` Node Pool 선택** | Pending Pod → Node Group 확장 | 스케줄링 실패(`Pending`)한 Pod를 배치할 수 있는 후보 Node Pool들을 시뮬레이션한 뒤, 설정된 Expander 정책(GKE 기본 `least-waste` 등)에 따라 확장할 풀을 선택합니다. |

> **중요 — `preferredDuringSchedulingIgnoredDuringExecution`의 오해 주의:**
> `preferred` Node Affinity는 **스케줄러의 선호 조건(Soft Scoring)**일 뿐, **Cluster Autoscaler가 Spot Node Pool을 우선 확장하도록 강제하거나, Spot 용량 부족(Stockout) 시 Standard Node Pool로 자동 폴백하도록 보장하는 설정이 아닙니다.**
> 예를 들어 Standard Node Pool에 유휴 자원이 남아 있다면 스케줄러가 Standard 노드에 배치할 수 있고, 반대로 클러스터 자원이 부족해 Pod가 `Pending`이 되었을 때 Cluster Autoscaler는 `preferred` 가중치만으로 Spot 우선 확장·Standard 폴백 순서를 보장하지 않습니다. Spot 우선 확장 및 Standard 자동 폴백이 필요하다면 **Cluster Autoscaler의 Node Pool 구성(예: Priority 기반 확장 정책, GKE의 Node Pool 분리·Provisioning 전략)과 스케줄링 규칙을 별도로 검토·설계**해야 합니다.
{: .prompt-warning }

---

## 4. 실제 선점 이벤트가 처리되는 과정

GKE 기본 Graceful Node Shutdown(총 30초 창: 일반 Pod 15초 + 시스템/Critical Pod 15초) 환경에서 Spot VM 선점이 발생했을 때의 시간 순서 흐름입니다.

```mermaid
sequenceDiagram
    participant GCE as Compute Engine
    participant K as Spot Node kubelet
    participant API as kube-apiserver / EndpointSlice
    participant POD as Normal Workload Pod
    participant SYS as Critical / System Pods

    GCE->>K: T=0s: Preemption Notice (ACPI G2, Default 30s Total Window)
    K->>API: Mark Node NotReady / Begin Graceful Node Shutdown
    rect rgba(56, 189, 248, 0.12)
        Note over K,POD: Phase 1 — Normal Pods Window (Default 15s: T=0s ~ T=15s)
        K->>POD: Run preStop Hook (Time counts against grace period)
        API-->>API: Async: Remove Pod IP from EndpointSlice / NEG
        K->>POD: Send SIGTERM (After preStop completes)
        POD->>POD: Stop new intake -> Flush buffer / Commit offsets
        alt Finished within effective grace period (min of 15s & pod spec)
            POD-->>K: Clean Exit (Exit 0)
        else Exceeds effective grace period
            K->>POD: Send SIGKILL (Force Termination — Potential Data Loss)
        end
    end
    rect rgba(251, 146, 60, 0.12)
        Note over K,SYS: Phase 2 — Critical/System Pods Window (Default 15s: T=15s ~ T=30s)
        K->>SYS: Graceful Shutdown for System/Critical Pods
    end
    GCE->>K: T=30s: Hard Power Off (ACPI G3)
```

### 종료 유예 시간만으로 데이터 무손실을 보장할 수 없는 이유

종료 유예 시간 설정을 아무리 정교하게 맞춰도, **유예 시간만으로 무중단이나 데이터 무손실을 보장할 수는 없습니다.**

1. **비동기 트래픽 차단 지연:** `EndpointSlice`와 로드밸런서(NEG/`kube-proxy`)에서 해당 Pod IP가 제거되는 과정은 비동기적이므로, 전파가 늦어지면 `preStop` 종료 이후에도 신규 요청이 유입될 수 있습니다.
2. **외부 I/O 및 GC 지연:** `SIGTERM` 수신 후 메모리 버퍼를 Kafka/GCS로 Flush하는 도중 일시적인 네트워크 지연, 대상 브로커 응답 지연, JVM GC 정지가 겹치면 제한 시간 내에 끝나지 않아 `SIGKILL`로 강제 종료될 수 있습니다.
3. **동시 선점 및 인프라 예외:** 동일 존·머신 타입에서 여러 Spot 노드가 동시에 선점되거나 호스트 장애가 발생하면 정상적인 종료 시퀀스 자체가 완수되지 못할 수 있습니다.

### 장애·선점 상황에서도 안전하게 Flush하기 위한 애플리케이션 설계 방향

* **작은 버퍼와 짧은 주기적 Flush:** 메모리에 수십 초치 데이터를 쌓아두지 않고, 작은 배치 크기·짧은 Flush 주기를 유지해 `SIGTERM` 시점에 남은 잔여 데이터를 수 초 내에 비울 수 있게 설계합니다.
* **즉각적인 신규 소비/수신 중단:** `SIGTERM` 핸들러에서 즉시 헬스체크(`readinessProbe`)를 실패로 전환하고, HTTP 리스너/Kafka Consumer의 신규 폴링을 중단한 뒤 진행 중인 요청과 버퍼만 마무리합니다.
* **At-least-once 처리와 멱등성(Idempotency):** Kafka 컨슈머·수집 워커는 다운스트림(예: GCS/DB) 쓰기가 확인된 뒤에만 오프셋을 커밋하고, `SIGKILL`로 인해 동일 메시지가 재처리되더라도 문제가 없도록 다운스트림에서 멱등 처리·중복 제거를 고려합니다.

---

## 5. 주요 설정 및 구성 예시

### 예시 1: Spot Node Pool 배치 및 기본 15초 유예 창을 고려한 보수적 Pod 설정

아래 예시는 **GKE 기본 Graceful Node Shutdown(일반 Pod 15초 할당)**을 전제로 `preStop`과 `terminationGracePeriodSeconds`를 보수적으로 맞춘 예시입니다. Spot 전용 강제 배치가 필요하면 `requiredDuringSchedulingIgnoredDuringExecution`을 사용하고, 별도 폴백이 필요하다면 아래 설명처럼 Cluster Autoscaler 구성을 함께 검토해야 합니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stateless-collector
  namespace: data-pipeline
spec:
  replicas: 6
  selector:
    matchLabels:
      app: stateless-collector
  template:
    metadata:
      labels:
        app: stateless-collector
    spec:
      # 주의: 기본 GKE Graceful Node Shutdown에서는 일반 Pod 유예 시간이 15초이므로
      # 이 값을 25초 이상으로 늘려도 기본 설정에서는 25초가 자동 보장되지 않음.
      # (확장 유예 시간 기능 적용 시 공식 문서 기준에 맞춰 별도 조정 필요)
      terminationGracePeriodSeconds: 15
      tolerations:
        - key: "cloud.google.com/gke-spot"
          operator: "Equal"
          value: "true"
          effect: "NoSchedule"
      affinity:
        nodeAffinity:
          # 참고: preferred 조건은 기존 노드 간 스케줄러 선호 점수일 뿐,
          # Spot 우선 확장이나 Standard 자동 폴백을 보장하지 않음.
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              preference:
                matchExpressions:
                  - key: cloud.google.com/gke-spot
                    operator: In
                    values:
                      - "true"
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: stateless-collector
      containers:
        - name: collector
          image: gcr.io/example-project/collector:1.8.0
          lifecycle:
            preStop:
              exec:
                # preStop 시간(3초)은 전체 유예 시간(15초)에서 차감됨 -> SIGTERM 처리에 최대 ~12초 잔여
                command: ["sh", "-c", "sleep 3"]
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              memory: "1Gi"
```

### 예시 2: 자발적 중단 보호를 위한 PodDisruptionBudget (PDB)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: stateless-collector-pdb
  namespace: data-pipeline
spec:
  minAvailable: 4
  selector:
    matchLabels:
      app: stateless-collector
```

> **PDB의 한계:** PDB는 **자발적 중단(Voluntary Disruption — 노드 업그레이드, `kubectl drain`, Cluster Autoscaler 축소)**에서 최소 가용 Pod 수를 보호하지만, **Spot VM 선점 같은 비자발적 중단(Involuntary Disruption)은 막지 못합니다.** 따라서 Spot 환경의 가용성은 PDB 단독이 아니라 **Standard Baseline 분리, Multi-Zone 분산, 복수 머신 패밀리 구성**으로 보완해야 합니다.
{: .prompt-tip }

---

## 6. 장애 발생 시 확인해야 할 부분

```bash
# 1. Node Pool별 노드 분포 및 Spot 레이블/존 확인
kubectl get nodes -L cloud.google.com/gke-nodepool,cloud.google.com/gke-spot,topology.kubernetes.io/zone

# 2. 특정 워크로드의 Pod가 Spot / Standard 풀에 어떻게 분포되어 있는지 확인
kubectl get pods -n data-pipeline -l app=stateless-collector -o wide

# 3. Cloud Logging에서 Spot VM 선점 이벤트 추적 (gcloud CLI 예시)
gcloud logging read \
  'protoPayload.methodName="compute.instances.preempted"' \
  --limit=20 \
  --format="table(timestamp, resource.labels.zone, resource.labels.instance_id)"

# 4. Cluster Autoscaler의 Scale-Up 실패(Stockout) 이벤트 확인
kubectl get events --all-namespaces --field-selector source=cluster-autoscaler \
  | grep -iE "failed|stockout|scale"
```

---

## 7. 운영 관점에서 주의할 점

1. **System Node Pool은 반드시 Standard VM으로 격리:** CoreDNS(`kube-dns`), `metrics-server`, Ingress Controller, 모니터링 에이전트 등 클러스터 제어·관측에 직결되는 워크로드가 Spot VM에서 선점되면 DNS 해석 실패나 메트릭 공백(HPA 오동작)으로 클러스터 전체에 영향을 줍니다.
2. **Baseline과 Burst의 명확한 분리:** 서비스 최소 처리량에 필요한 기본 복제본(Baseline)은 Standard Node Pool에 배치하고, 재시도 가능하거나 트래픽 급증 시 추가되는 Stateless 워크로드만 Spot Node Pool에 배치하는 편이 Spot 동시 선점이나 Stockout 상황에서의 가용성 리스크를 크게 낮춥니다.
3. **PID 1 `SIGTERM` 전달 검증 필수:** Dockerfile에서 `CMD sh -c "java ..."` 같은 셸 형식으로 프로세스를 실행하면 PID 1인 셸이 `SIGTERM`을 자식 애플리케이션 프로세스에 전달하지 못해, 유예 시간 내내 종료 처리를 못 하다가 `SIGKILL`을 맞게 됩니다. 반드시 `exec` 형식(`CMD ["java", ...]`) 또는 적절한 init 프로세스로 시그널 전달을 실제 테스트로 검증해야 합니다.
4. **단일 존·단일 머신 타입 집중 회피:** Regional GKE 클러스터로 여러 Zone에 노드를 분산하고, 필요 시 서로 다른 머신 패밀리(예: `e2`, `n2`, `n2d`)를 별도 Spot Node Pool로 나누어 단일 머신 타입의 용량 회수(Stockout/동시 선점) 영향을 줄이는 전략을 검토합니다.

---

## 8. 핵심 내용 정리

* GKE 클러스터는 **System(Standard) / Core·Stateful(Standard) / Burst·Stateless(Spot)** 역할별로 Node Pool을 격리하는 것이 기본 원칙입니다.
* 기본 GKE Graceful Node Shutdown(`shutdownGracePeriodSeconds: 30`, `shutdownGracePeriodCriticalPodsSeconds: 15`)에서는 **일반 Pod 15초 + 시스템/Critical Pod 15초**로 나뉘며, `preStop` 시간이 이 유예 시간에 포함되므로 Pod의 `terminationGracePeriodSeconds`를 크게 잡아도 노드 할당 시간을 초과해 보장되지 않습니다. `120`초 확장은 GKE Control Plane `1.35.0-gke.1171000` 이상과 Standard Upgrade Strategy 등 공식 조건을 확인해 적용해야 하며, 일반 Pod 할당 시간은 `shutdownGracePeriodCriticalPodsSeconds` 설정에 따라 달라집니다.
* `preferredDuringSchedulingIgnoredDuringExecution`은 스케줄러 선호 점수일 뿐 Spot 우선 확장이나 Standard 자동 폴백을 보장하지 않으므로, 폴백 아키텍처는 Cluster Autoscaler 및 Deployment 분리 전략과 함께 설계해야 합니다.
* 종료 유예 시간만으로는 데이터 무손실을 보장할 수 없으므로 **짧은 Flush 주기, `SIGTERM` 즉각 대응, 멱등적 처리**가 필수입니다.


### 연관 게시물

* [Kubernetes Scheduling 및 Resource Management](/posts/kubernetes-scheduling-resource-management/)
* [HPA와 Cluster Autoscaler의 동작 원리 및 연계 시 고려사항](/posts/hpa-and-cluster-autoscaler/)

---

## 9. 공식 레퍼런스

* [Google Cloud Docs — About GKE Node Pools](https://cloud.google.com/kubernetes-engine/docs/concepts/node-pools)
* [Google Cloud Docs — Use Spot VMs in GKE](https://cloud.google.com/kubernetes-engine/docs/how-to/spot-vms)
* [Google Cloud Docs — Graceful Node Shutdown on GKE](https://cloud.google.com/kubernetes-engine/docs/how-to/graceful-node-shutdown)
* [Google Cloud Docs — Compute Engine Spot VMs Preemption Process](https://cloud.google.com/compute/docs/instances/spot#preemption)
* [Kubernetes Official Docs — Graceful Node Shutdown](https://kubernetes.io/docs/concepts/architecture/nodes/#graceful-node-shutdown)
* [Kubernetes Official Docs — Specifying a Disruption Budget for your Application (PDB)](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
