---
title: "Ingress에서 Gateway API로 옮긴 뒤 502가 503으로 바뀌었다: LB 오류 코드 체계와 두 개의 Health Check"
date: 2026-12-02 21:30:00 +0900
categories: [Case Study, GKE]
tags: [gke, gateway-api, health-check, readiness-probe, hpa, troubleshooting]
mermaid: true
description: "정각마다 짧은 트래픽 Spike가 오는 GKE 수집 서비스에서, Ingress를 Gateway API로 옮긴 뒤 오류 응답이 502 중심에서 503 중심으로 바뀐 사례입니다. classic Application LB와 Gateway가 만드는 LB의 오류 코드 체계 차이, readinessProbe와 LB Health Check가 서로 다른 판단 주체라는 점, 원인을 하나로 확정하지 못한 이유를 정리합니다."
---

> **Scope:** GKE에서 운영하는 데이터 수집 서비스의 5xx 분석 과정을 정리한 글입니다. 서비스 이름과 수치는 일반화했고, 설정값은 실제 값이 아닌 예시입니다. 최종 설정값은 서비스 성공률 목표와 허용 범위를 정하는 고객사와 협의해 확정했습니다.
{: .prompt-info }

## 1. 상황

* 수집 트래픽이 **정각 직후 짧은 구간에 몰리는** 패턴이 있었습니다.
* Baseline Pod 수가 적은 시간대에 5xx가 늘었고, HPA가 Pod를 늘린 뒤에도 피크 초반의 오류 구간이 바로 사라지지 않았습니다. 특정 시간대에는 HPA가 최대 Replica에 도달했습니다.
* Ingress를 Gateway API로 옮긴 뒤 **오류 응답이 502 중심에서 503 중심으로 바뀌었습니다.**
* 같은 기간 Request 총량은 이전 기간보다 늘지 않았는데도 오류가 반복됐습니다.

"트래픽이 늘어서 Pod가 부족했다"로 끝내기에는 맞지 않는 관찰이 섞여 있었습니다.

---

## 2. 확인한 지표

| 비교 대상 | 확인한 것 | 목적 |
|---|---|---|
| 시간대별 HTTP Request와 5xx | 정각 Spike와 오류 구간의 겹침 | 오류가 피크 초반에 몰리는지 확인 |
| 이전 기간 Request 총량 | 전환 전후, 노드풀 변경 전후 총량 | 단순 트래픽 증가 가능성 검토 |
| Pod 수, CPU 사용률과 HPA Target | Scale-out 시점과 피크 시점의 차이 | Autoscaling 반응 속도 확인 |
| 오류 코드 분포 | Ingress 시기와 Gateway 시기의 502·503 비율 | 전환 전후 응답 양상 비교 |
| Probe 실패 기록과 LB 로그 | Readiness·Liveness Probe 실패 시각과 LB 로그의 Backend 연결 실패·Timeout 기록 | 실패를 어느 쪽이 먼저 판단했는지 대조 |

원인 후보로는 Pod Warm-up 시간, 노드 자원 확보 시간, 같은 노드의 다른 Workload와의 자원 경합, Gateway Health Check 동작을 함께 두고 봤습니다. 이 중 하나로 단정하지 않았습니다.

---

## 3. 먼저 확인할 것: LB 종류마다 오류 코드 체계가 다릅니다

당시에는 Health Check 동작 차이를 중심으로 봤지만, 공식 문서를 다시 확인하면 응답 코드를 비교하기 전에 짚어야 할 차이가 있습니다. **Ingress와 Gateway는 서로 다른 종류의 Application LB를 만들 수 있고, LB 종류마다 LB가 직접 만든 오류에 붙이는 응답 코드가 다릅니다.**

| GKE 리소스 | 만들어지는 LB | LB가 만든 5xx 오류의 응답 코드 |
|---|---|---|
| Ingress (외부) | classic Application LB | 502로 통일 |
| Gateway `gke-l7-gxlb` | classic Application LB | 502로 통일 |
| Gateway `gke-l7-global-external-managed` | global external Application LB | 502, 503, 504 등 원인에 맞는 코드 |
| Gateway `gke-l7-regional-external-managed` | regional external Application LB | 502, 503, 504 등 원인에 맞는 코드 |

Cloud Load Balancing의 5xx 문제 해결 문서는 classic Application LB가 **LB가 직접 만든 오류에 502**를 쓰고, global·regional external Application LB는 503, 504처럼 원인을 드러내는 코드를 쓴다고 설명합니다. 예를 들어 정상 Backend를 고르지 못한 경우(`failed_to_pick_backend`)는 global·regional external LB에서 503으로 보입니다. 따라서 classic이 아닌 GatewayClass로 옮겼다면, 같은 종류의 실패도 Ingress 시기에는 502로, Gateway 시기에는 503으로 보일 수 있습니다.

즉 **502에서 503으로 바뀐 것만으로는 실패 양상이 달라졌다고 말할 수 없습니다.** 전환 전후를 비교하려면 응답 코드가 아니라 LB 로그의 `statusDetails` 분포를 같은 시간대끼리 맞춰 봐야 합니다. 아래는 global external·classic Application LB 로그 기준의 필터 예시입니다(regional external LB는 로그 리소스 유형이 다릅니다).

```text
resource.type="http_load_balancer"
httpRequest.status>=500
(jsonPayload.statusDetails="failed_to_pick_backend"
 OR jsonPayload.statusDetails="failed_to_connect_to_backend"
 OR jsonPayload.statusDetails="backend_timeout")
```

---

## 4. Pod 상태를 판단하는 주체는 둘입니다

코드 체계와 별개로, Gateway로 옮기면 **Backend 상태를 판단하는 기준**도 달라집니다. GKE에서 외부 LB 뒤에 있는 Pod는 서로 다른 두 곳에서 상태를 판단받습니다.

```mermaid
flowchart LR
    subgraph K8s["Kubernetes"]
        KL["kubelet<br/>readinessProbe"] -->|"실패 시 NotReady"| EP["EndpointSlice<br/>ready=false"]
    end
    subgraph LB["Cloud Load Balancing"]
        HC["LB Health Check<br/>(Google Prober)"] -->|"연속 실패 시"| UH["Backend Unhealthy"]
    end
    EP --> NEG["NEG Endpoint"]
    UH --> NEG
    NEG --> POD[Pod]
```

| 구분 | readinessProbe | LB Health Check |
|---|---|---|
| 판단 주체 | 각 노드의 kubelet | Google Cloud Health Check Prober |
| 실패 시 결과 | Pod가 NotReady가 되고 EndpointSlice에서 `ready=false`로 표시되어 트래픽 대상에서 빠짐 | LB가 해당 Backend로 새 요청을 보내지 않음 |
| 설정 위치 | Pod 스펙 | Ingress는 조건이 맞으면 readinessProbe에서 가져옴, Gateway는 `HealthCheckPolicy` 또는 기본값 |

두 판단 모두 실패한 Pod를 트래픽 대상에서 빼는 방식으로 작동합니다. 남은 정상 Pod가 요청을 감당할 수 있다면 Pod 하나가 빠져도 요청은 그쪽으로 가므로 5xx가 생기지 않습니다. 오류는 고를 수 있는 정상 Backend가 남지 않거나 남은 Backend가 요청을 감당하지 못할 때 생깁니다. 차이는 **누가, 어떤 기준으로** 빼느냐입니다.

### Ingress와 Gateway의 차이

* **GKE Ingress:** 조건이 맞으면 Ingress 컨트롤러가 Pod의 readinessProbe를 LB Health Check로 사용합니다. 단, Ingress를 만들 때 Pod가 있어야 하고, 이후 readinessProbe를 바꿔도 이미 만든 Ingress에는 반영되지 않습니다.
* **GKE Gateway:** Health Check 값을 추론하지 않습니다. 서비스가 `GET /`에 200을 돌려주지 않거나 다른 기준이 필요하면 `HealthCheckPolicy`로 명시해야 합니다.

Gateway로 옮기면 LB는 readinessProbe와 무관한 자체 기준(Timeout, 간격, 임계 횟수)으로 Backend를 판단합니다. 정각 Spike 구간처럼 여러 Pod의 응답이 함께 늦어지는 때에는 이 기준이 readinessProbe보다 먼저 Backend를 Unhealthy로 돌릴 수 있습니다. 일부 Backend만 빠지면 LB는 남은 정상 Backend로 요청을 보내지만, 같은 시점에 고를 수 있는 정상 Backend가 남지 않으면 요청이 Pod까지 가지 못하고 LB에서 오류(`failed_to_pick_backend`)로 끝납니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Application LB
    participant P as Pod (Spike 구간)
    LB->>P: Health Check
    P--xLB: Timeout (연속 실패)
    Note over LB: 여러 Backend가 함께 Unhealthy 처리
    C->>LB: 요청
    LB-->>C: 고를 수 있는 정상 Backend 부족<br/>(failed_to_pick_backend)
```

이 경로는 Spike 구간 오류의 일부를 설명할 수 있는 가설입니다. 해당 시점에 정상 Backend가 남지 않았는지를 모든 오류 요청에 대해 확인한 것은 아닙니다.

---

## 5. 조정한 것

### Health Check 기준

`HealthCheckPolicy`에서 조정할 수 있는 값은 다음과 같습니다.

| 값 | 의미 | 완화하면 | 강화하면 |
|---|---|---|---|
| `timeoutSec` | 한 번의 Probe 응답을 기다리는 시간 | Spike 중 느린 응답을 실패로 보지 않음 | 느린 Backend를 빨리 실패로 봄 |
| `checkIntervalSec` | Probe 간격 | 판단이 느려짐 | 판단이 빨라지고 Probe 부하 증가 |
| `unhealthyThreshold` | Unhealthy로 바꾸는 연속 실패 횟수 | 일시 지연으로 빠지는 일이 줄어듦 | 장애 Backend를 빨리 제외 |
| `healthyThreshold` | Healthy로 되돌리는 연속 성공 횟수 | 빨리 복귀 | 안정된 뒤에만 복귀 |

두 가지를 함께 봐야 합니다.

* **Timeout은 간격보다 길 수 없습니다.** Google Cloud Health Check는 `timeoutSec`이 `checkIntervalSec` 이하여야 합니다. Timeout만 늘리려 하면 간격도 같이 늘려야 하고, 그만큼 판단이 느려집니다.
* **Unhealthy 판단까지의 시간은 대략 `checkIntervalSec × unhealthyThreshold`입니다.** 완화할수록 일시 지연에는 강해지지만, 실제로 망가진 Backend도 늦게 빠집니다.

```yaml
# 예시 값입니다. 실제 값은 서비스 성공률 목표와 허용 범위에 맞춰 정합니다.
apiVersion: networking.gke.io/v1
kind: HealthCheckPolicy
metadata:
  name: collector-hc
  namespace: collector
spec:
  default:
    checkIntervalSec: 10
    timeoutSec: 10          # checkIntervalSec 이하
    healthyThreshold: 2
    unhealthyThreshold: 3
    config:
      type: HTTP
      httpHealthCheck:
        portSpecification: USE_FIXED_PORT
        port: 8080
        requestPath: /health
  targetRef:
    group: ""
    kind: Service
    name: collector-svc
```

### Baseline Pod와 HPA

* **Baseline Pod 확대:** HPA는 지표가 오른 뒤에 반응합니다. 과거 같은 시간대의 패턴을 보고 미리 늘리지 않으므로, 매 정각 반복되는 Spike는 최소 Replica로 받아 두는 편이 안정적입니다. 시간대별로 최소 Replica를 바꾸려면 별도 스케줄링이 필요합니다.
* **Scale-up 속도 제한:** 짧은 Spike마다 Pod가 한꺼번에 크게 늘지 않도록 Scale-up 속도(HPA `behavior.scaleUp`)를 제한했습니다. 관련 동작은 [HPA와 Cluster Autoscaler](/posts/hpa-and-cluster-autoscaler/) 글에 정리했습니다.
* **Probe 값:** readinessProbe·livenessProbe도 Spike 구간의 응답 지연을 고려해 함께 검토했습니다. livenessProbe 경고는 한 번의 실패에도 기록될 수 있지만, 실제 재시작은 `failureThreshold`를 채운 뒤에 일어납니다. 경고 수만 보고 재시작 문제로 판단하지 않아야 합니다.

---

## 6. 결과와 한계

* 일부 시간대에서 503 발생량이 줄었습니다.
* Baseline Pod를 늘린 뒤에는 CPU 사용률이 HPA Target 아래인 상태로 피크를 처리한 구간이 확인됐습니다.
* Scale-up 속도 제한으로 불필요한 Autoscaling이 줄어든 구간도 확인됐습니다.

하지만 **Health Check 완화와 Pod 규모 확대가 같은 시기에 적용돼, 503 감소가 어느 조치의 효과인지 따로 나눌 수 없었습니다.** 모든 시간대의 5xx가 사라진 것도 아닙니다. 그래서 이 건은 단일 원인으로 확정하지 않고, Autoscaling 반응 시간과 Health Check 기준이 겹친 복합 문제로 관리했습니다.

---

## 7. 핵심 내용 정리

* Ingress(classic Application LB)에서 classic이 아닌 Gateway로 옮기면 **LB가 만든 오류의 응답 코드 체계가 바뀝니다.** 502→503 변화만으로 실패 양상이 달라졌다고 판단하지 말고, `statusDetails`를 전환 전후로 비교합니다.
* readinessProbe와 LB Health Check는 **판단 주체가 다릅니다.** Probe 실패는 Endpoint 제외로, LB Health Check 실패는 Backend 제외로 이어집니다.
* GKE Ingress는 조건이 맞으면 readinessProbe를 Health Check로 가져오지만 **GKE Gateway는 추론하지 않습니다.** Ingress에서 Gateway로 옮길 때는 Health Check 기준을 `HealthCheckPolicy`로 명시적으로 옮겨야 합니다.
* Health Check 기준은 `timeoutSec ≤ checkIntervalSec` 제약 안에서, 일시 지연에 대한 내성과 장애 Backend 제외 속도 사이의 균형으로 정합니다.
* 효과를 확인하려면 **한 번에 한 가지씩 바꾸는 것**이 좋습니다. 여러 조치를 동시에 적용하면 결과는 좋아져도 원인은 남습니다.

### 연관 게시물

* [HPA와 Cluster Autoscaler의 동작 원리 및 연계 시 고려사항](/posts/hpa-and-cluster-autoscaler/)
* [Pod 생성 과정과 내부 동작](/posts/pod-creation-lifecycle/)
* [GKE Node Pool 설계와 Spot VM 운영 시 고려사항](/posts/gke-node-pool-spot-vm/)

---

## 8. 공식 레퍼런스

* [Google Cloud Docs — Troubleshoot external Application Load Balancers (status codes by load balancer mode)](https://cloud.google.com/load-balancing/docs/https/troubleshooting-ext-https-lbs)
* [Google Cloud Docs — External Application Load Balancer logging and monitoring (statusDetails)](https://cloud.google.com/load-balancing/docs/https/https-logging-monitoring)
* [Google Cloud Docs — GKE Ingress for external Application Load Balancers](https://cloud.google.com/kubernetes-engine/docs/concepts/ingress-xlb)
* [Google Cloud Docs — Gateway API in GKE (GatewayClasses)](https://cloud.google.com/kubernetes-engine/docs/concepts/gateway-api)
* [Google Cloud Docs — Deploying Gateways (Gateway does not infer health check parameters)](https://cloud.google.com/kubernetes-engine/docs/how-to/deploying-gateways)
* [Google Cloud Docs — Configure Gateway resources using Policies (HealthCheckPolicy)](https://cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources)
* [Google Cloud Docs — Health checks overview](https://cloud.google.com/load-balancing/docs/health-check-concepts)
* [Kubernetes Official Docs — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
* [Kubernetes Official Docs — Horizontal Pod Autoscaling (Configurable scaling behavior)](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#configurable-scaling-behavior)
