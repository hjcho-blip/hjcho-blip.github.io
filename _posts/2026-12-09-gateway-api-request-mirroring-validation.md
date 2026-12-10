---
title: "운영 트래픽으로 신규 GKE 환경 검증하기: Gateway API RequestMirror 적용기"
date: 2026-12-09 08:40:00 +0900
categories: [Case Study, GKE]
tags: [gke, gateway-api, request-mirroring, neg, migration]
mermaid: true
description: "VM 기반 수집 서비스의 운영 트래픽은 그대로 두고, 같은 요청을 GKE 신규 서비스로 복제해 검증한 과정입니다. HTTPRoute RequestMirror로 GKE 밖 VM을 Backend로 연결하며 겪은 문제, 중단을 줄인 IP 전환 순서, 비율 미러링을 쓸 수 없을 때의 샘플링 방법을 정리합니다."
---

> **Scope:** VM 기반 수집 서비스를 GKE·Managed Kafka 구조로 옮기는 프로젝트에서 운영팀이 함께 진행한 미러링 구성 과정을 정리한 글입니다. 서비스·리소스 이름과 규모는 일반화했습니다. 2025년 여름 당시 GKE 버전 기준이며, 이후 달라졌을 수 있는 부분은 따로 표시했습니다.
{: .prompt-info }

## 1. 왜 요청 단위 미러링이었나

목표는 기존 VM으로 가는 운영 트래픽을 건드리지 않고, **같은 요청을 GKE에 새로 띄운 서비스에도 보내 기능과 처리 성능을 확인**하는 것이었습니다. 복제 방식으로는 두 가지를 비교했습니다.

| 방식 | 복제 단위 | 신규 서비스가 받는 형태 | 판단 |
|---|---|---|---|
| VPC Packet Mirroring | VM의 패킷 | 수집기(collector)로 전달된 패킷. 신규 서비스에 넣으려면 HTTP 요청으로 다시 조립해야 함 | 구성 부담이 큼 |
| LB 요청 미러링 (HTTPRoute `RequestMirror`) | HTTP 요청 | 원본과 같은 HTTP 요청 | **채택** |

LB 요청 미러링에는 검증 방식에 영향을 주는 성질이 몇 가지 있습니다.

* **Fire-and-forget:** LB는 미러 Backend의 응답을 기다리지 않습니다. 클라이언트는 항상 원본 Backend의 응답을 받으므로 미러 쪽 오류가 운영 응답에 영향을 주지 않습니다. 반대로 `curl`로 요청을 보내 보면 미러 서비스가 실패해도 원본 응답(200)만 보이므로, **미러가 동작하는지는 클라이언트 쪽에서 확인할 수 없습니다.**
* **미러 요청은 LB 로그·지표를 남기지 않습니다.** 공식 문서상 미러 Backend로 간 요청은 Cloud Logging·Cloud Monitoring의 LB 로그와 지표를 만들지 않습니다. 미러 쪽 검증은 신규 서비스 자체의 로그·지표로 해야 하며, 이 프로젝트에서는 미러 Pod 로그와 Kafka 메시지 유입량으로 확인했습니다.
* **지원 Backend 유형:** 원본과 미러 Backend가 모두 Managed Instance Group, zonal NEG, hybrid NEG일 때 지원됩니다. internet NEG, serverless NEG, Private Service Connect Backend는 지원하지 않습니다.
* **미러 요청도 실제로 처리됩니다.** 미러 쪽 서비스는 받은 요청을 그대로 처리하므로 하위 시스템에 쓰기가 일어납니다. 이 프로젝트에서는 기존 운영 응답 경로와 미러 처리 경로를 나눠 두었습니다. 미러 요청은 기존 VM 경로가 아니라 신규 구조의 Kafka와 그 Consumer로만 들어갔고, 검증은 유입 Throughput, Consumer 처리량, HTTP 200 응답 건수까지를 대상으로 했습니다. Consumer 이후 하위 저장소에서 미러 데이터를 어떻게 다룰지는 이 글에서 다루지 않습니다. 운영 트래픽을 미러링할 때는 하위 저장소 중복 적재, 외부 API 호출, 알림 발송 같은 부작용이 없는지 데이터를 받는 쪽과 먼저 확인해야 합니다.
* **Host 헤더 변경:** 미러 서버에 도착한 요청의 Host 헤더 끝에 `-shadow`가 붙어 있었습니다. Envoy의 요청 미러링(shadowing)이 Host/Authority 헤더에 `-shadow`를 붙이는 동작과 같습니다. 신규 서비스에 Host 기반 라우팅이나 검증 로직이 있다면 미리 고려해야 합니다.

---

## 2. 목표 구조

GKE 밖에 있는 기존 VM을 원본 Backend로, GKE 안의 신규 서비스를 미러 Backend로 두는 구조입니다.

```mermaid
flowchart LR
    C[Client] --> GW["Gateway<br/>(External Application LB)"]
    GW --> RT[HTTPRoute]
    RT -->|"backendRef (원본)"| SVM["VM용 Service<br/>(selector 없음)"]
    SVM -.->|NEG 연결| NEG["Zonal NEG<br/>GCE_VM_IP_PORT · Zone별"]
    NEG --> VM["기존 VM 수집 서버"]
    RT -->|"RequestMirror (복제)"| SM["미러 Service"]
    SM --> POD["GKE 신규 서비스 Pod"]
    POD --> K[Managed Kafka]
```

HTTPRoute에서는 원본 `backendRefs`와 `RequestMirror` 필터를 같은 규칙에 둡니다.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: collector-route
  namespace: collector
spec:
  parentRefs:
  - name: external-gateway
  hostnames:
  - "collect.example.com"
  rules:
  - backendRefs:
    - name: legacy-vm-svc        # GKE 밖 VM을 가리키는 Service (원본)
      port: 8443
    filters:
    - type: RequestMirror
      requestMirror:
        backendRef:
          name: new-collector-svc  # GKE 신규 서비스 (미러)
          port: 8080
```

Gateway는 HTTPRoute가 가리키는 Service에 연결된 NEG를 LB Backend로 씁니다. 그런데 GKE가 Service용으로 만드는 NEG는 클러스터 Subnet 기준이고, NEG에 넣는 VM은 **NEG를 만들 때 지정한 Network·Subnet에 속해 있어야** 합니다. 그래서 Service에 연결된 NEG를 지우고 VM Subnet을 지정해 같은 NEG를 다시 만든 뒤 VM을 Endpoint로 넣었습니다. VM은 Zone 단위 리소스이므로 Zone마다 `GCE_VM_IP_PORT` 유형으로 만들었습니다.

> **주의:** GKE가 공식으로 안내하는 구성이 아니라, 당시 조건에서 택한 우회 방법입니다. GKE 컨트롤러가 관리하지 않는 리소스가 섞이므로 동기화 과정에서 예상과 다르게 바뀔 수 있습니다(6절 참고). 같은 목적이라면 먼저 사용 중인 GKE 버전에서 지원하는 방법이 있는지 확인하는 편이 좋습니다.
{: .prompt-warning }

```bash
# Zone마다 하나씩, VM이 있는 Subnet을 지정해 다시 생성
gcloud compute network-endpoint-groups create legacy-vm-neg \
  --zone=asia-northeast3-a \
  --network=prod-vpc --subnet=vm-subnet \
  --network-endpoint-type=gce-vm-ip-port \
  --default-port=8443

# --add-endpoint는 여러 번 쓸 수 있어, VM이 많으면 묶어서 처리
gcloud compute network-endpoint-groups update legacy-vm-neg \
  --zone=asia-northeast3-a \
  --add-endpoint="instance=collector-vm-001" \
  --add-endpoint="instance=collector-vm-002"
```

GKE Gateway는 Ingress와 달리 Health Check 값을 추론하지 않으므로, VM Backend의 Health Check는 `HealthCheckPolicy`로 명시했습니다.

```yaml
apiVersion: networking.gke.io/v1
kind: HealthCheckPolicy
metadata:
  name: legacy-vm-hc
  namespace: collector
spec:
  default:
    config:
      type: HTTP
      httpHealthCheck:
        portSpecification: USE_FIXED_PORT
        port: 8443                 # VM 서비스 포트 기준
        requestPath: /healthcheck  # 기존 VM의 Health Check 경로
  targetRef:
    group: ""
    kind: Service
    name: legacy-vm-svc
```

---

## 3. 구성하면서 부딪힌 문제

개발 환경에서 Gateway를 처음 구성할 때부터 운영 전환 전까지 확인한 문제와 대응입니다.

| 증상 | 확인한 원인 | 대응 |
|---|---|---|
| Backend 연결 실패 | NEG 포트가 신규 서비스 포트로 만들어져 기존 VM 포트와 달랐고, Health Check 경로도 기존·신규 서비스가 서로 달랐음 | NEG 포트와 Health Check 경로를 VM 기준으로 맞춤 |
| 자동 생성된 Health Check 값을 직접 고칠 수 없음 | GKE가 관리하는 리소스라 직접 수정하는 대상이 아님 | `HealthCheckPolicy`로 지정 |
| Annotation으로 만든 NEG에 VM을 넣을 수 없음 | NEG가 GKE 클러스터의 Subnet을 기준으로 생성됨 | Service 생성 → 자동 생성 NEG 삭제 → VM Subnet을 지정해 NEG 재생성 → VM Endpoint 연결 순서로 작업 (위 주의 참고) |
| Helm 차트 재배포 후 `no healthy upstream` | VM용 `HealthCheckPolicy` 누락, 차트 리소스와 수동 리소스의 생성 순서가 꼬여 NEG가 Gateway에 인식되지 않음 | 아래 "GitOps와 수동 리소스의 경계" 참고 |
| 차트 삭제 시 Namespace가 지워지지 않음 | 리소스에 남은 Finalizer | Finalizer 제거. 이때 정리되지 않은 클라우드 리소스(NEG, Backend)가 남았는지 함께 확인 |
| POST 요청의 Body가 전달되지 않고 `unconditional drop overload`가 반복됨 | **원인을 확정하지 못함** | 구성을 다시 잡는 쪽으로 진행 |

### GitOps와 수동 리소스의 경계

Gateway·HTTPRoute는 Helm 차트로 만들어 ArgoCD로 배포했습니다. 하지만 VM용 NEG는 위처럼 수동으로 다시 만들어야 했기 때문에, 모든 리소스를 차트에 넣으면 생성 순서와 소유권이 충돌했습니다. 다음과 같이 경계를 나눴습니다.

* **차트 밖(수동):** VM용 Service, 수동으로 다시 만든 Zonal NEG, VM용 `HealthCheckPolicy`. 먼저 만들어 두고 차트가 참조만 합니다.
* **ArgoCD 정리 대상에서 제외:** 차트 밖 리소스가 ArgoCD의 정리(prune) 대상으로 잡히지 않도록 Label을 정리했습니다.
* **차트 안:** Gateway, HTTPRoute, 미러 서비스. 다른 Namespace의 Route를 붙이는 조건인 `allowedRoutes`는 차트에 명시했습니다.

### 수동 LB로 먼저 확인한 것

Gateway 구성이 막혔을 때, 수동으로 만든 Application LB·URL Map·Zonal NEG 조합으로 개발 환경 미러링을 먼저 성공시켰습니다. URL Map의 `requestMirrorPolicy`는 `EXTERNAL_MANAGED` 방식의 LB에서 쓰는 고급 트래픽 관리 기능이라, 기존 LB와 기본 Backend를 재사용하지 못하고 LB를 새로 만들어야 했습니다. 동작은 확인했지만 이후 GKE 중심 구조와 GitOps 관리를 고려해 Gateway API 방식으로 다시 구성하기로 결정했습니다.

---

## 4. 중단을 줄인 IP 전환 순서

외부 클라이언트는 기존 LB의 고정 IP로 데이터를 보내고 있었기 때문에, 같은 IP를 Gateway로 옮겨야 했습니다. 기존 IP를 먼저 떼고 Gateway를 새로 만들면 LB 리소스가 준비되는 시간 전체가 중단 구간이 됩니다. 그래서 **Gateway를 임시 IP로 먼저 완성해 두고, IP만 바꿔 다는 순서**를 택했습니다.

```mermaid
sequenceDiagram
    autonumber
    participant Ops as 운영팀
    participant OLD as 기존 LB
    participant GW as Gateway
    Ops->>GW: VM용 Service·NEG·HealthCheckPolicy 생성 후<br/>임시 IP로 Gateway 배포
    Ops->>GW: Backend 정상 확인
    Ops->>OLD: 기존 IP 할당 해제 (예약은 유지)
    Ops->>GW: Gateway 주소를 기존 IP로 변경해 재배포
    Ops->>GW: 트래픽 유입 재확인
    Ops->>OLD: 기존 Backend 제거, 잔여 리소스 정리
```

Gateway에서는 예약된 고정 IP를 이름으로 지정합니다.

```yaml
spec:
  addresses:
  - type: NamedAddress
    value: collector-static-ip   # 예약된 고정 IP 리소스 이름
```

개발 환경 연습에서는 몇 분 정도의 순단이 있었고, 운영 전환에서도 몇 분 안에 유입이 다시 확인됐습니다. 전환 중에는 VM 쪽 Alert를 잠시 끄고, 전환이 끝난 뒤 다시 켰습니다.

> **주의:** 연습 중 기존 IP를 "할당 해제"가 아니라 **삭제(release)** 해 버려 같은 IP로 다시 예약하지 못했고, DNS를 고쳐 복구했습니다. 예약 IP 삭제는 되돌릴 수 없으므로, 운영 절차에는 "할당만 해제하고 IP 리소스는 지우지 않는다"를 명시했습니다.
{: .prompt-warning }

---

## 5. 비율 미러링을 쓸 수 없을 때: 더미 Pod 샘플링

운영 전환 뒤에는 운영 트래픽의 일부만 미러로 보내 신규 서비스를 점검하려 했습니다.

### `percent` 필드를 쓸 수 없었던 이유

Gateway API v1.3부터 `requestMirror`에 `percent` 또는 `fraction`을 지정해 일부 요청만 미러링할 수 있습니다(Standard 채널). 둘 다 지정하지 않으면 100%가 미러링됩니다.

당시 클러스터의 Gateway API CRD는 v1.2.1이라 이 필드가 인식되지 않았습니다. GKE는 `--gateway-api=standard` 설정에 따라 Gateway API CRD를 직접 설치·관리하기 때문에, v1.3 CRD를 수동으로 설치해도 다시 v1.2.1로 돌아갔습니다. GKE의 Gateway API 기능을 끄고 CRD를 직접 설치하는 방법은 `GCPGatewayPolicy` 같은 GKE 전용 리소스가 사라져 ArgoCD 동기화가 실패했습니다. v1.3 CRD가 포함된 GKE 버전은 당시 사용 중인 Release Channel에서 아직 제공되지 않아 이 방법은 접었습니다. CRD가 v1.3이 되더라도 GKE Gateway가 `percent`를 실제 LB 설정에 반영하는지는 따로 확인해야 하는 부분이었습니다.

> Compute Engine URL Map API의 `requestMirrorPolicy`에는 `mirrorPercent` 필드가 있습니다. 하지만 이는 LB 자체의 기능이고, GKE Gateway가 HTTPRoute의 `percent`를 이 설정으로 바꿔 주는지는 별개입니다. 사용하는 GKE 버전의 GatewayClass 기능 표에서 먼저 확인해야 합니다.
{: .prompt-tip }

### 대안: 미러 Service 뒤에 더미 Pod 두기

Service Mesh를 도입하는 방법도 거론됐지만, 확인 목적에 비해 구성이 커서 더 단순한 방법을 택했습니다. **미러 Service가 가리키는 Pod 중 일부만 실제 서비스이고 나머지는 요청을 받기만 하는 더미 Pod**가 되도록 구성하는 방식입니다.

```mermaid
flowchart LR
    RT[HTTPRoute] -->|"RequestMirror 100%"| SM[미러 Service]
    SM --> R["실제 미러 Pod × N"]
    SM --> D["더미 Pod × M<br/>(응답만 반환)"]
    R --> K[Managed Kafka]
```

미러 요청이 Endpoint에 고르게 분산된다면 실제 서비스로 가는 비율은 대략 `N / (N + M)`입니다. 예를 들어 실제 Pod 1개, 더미 Pod 99개면 약 1%입니다.

* LB의 분산 방식에 따라 비율은 **근사치**입니다. 정확한 샘플링이 필요한 검증에는 맞지 않습니다.
* 더미 Pod도 Health Check를 통과해야 Endpoint로 들어가므로 Health Check 경로에 200을 돌려줘야 합니다.
* 더미 Pod도 클러스터 자원을 쓰므로 가벼운 이미지와 작은 Request를 씁니다.

운영 환경 PoC에서는 차트 값으로 미러 연결을 켜고 실제 미러 Pod와 더미 Pod를 배포해 약 1% 수준으로 샘플링했습니다. 미러 Pod의 요청 수신과 Kafka 메시지 유입을 확인한 뒤 차트를 원복하고 미러·더미 Pod가 삭제된 것까지 확인했습니다.

---

## 6. 운영하며 알게 된 것

* **컨트롤러가 관리하지 않는 리소스는 사라질 수 있습니다.** 미러만 연결한 구성을 하루 정도 유지하자, LB Backend에 붙어 있던 수동 NEG가 빠졌습니다. GKE 컨트롤러가 관리하는 대상이 아니어서 동기화 과정에서 정리된 것으로 판단했습니다. 수동 리소스를 섞은 구성은 오래 유지하지 않고, 유지하는 동안 Backend 구성을 주기적으로 확인해야 합니다.
* **LB 로그도 비용입니다.** 원복 뒤 LB 로깅이 켜진 상태로 운영 트래픽을 받으면서 로그 비용이 크게 늘었습니다. 로깅을 끄고 예산 알림을 검토했습니다. 대량 트래픽이 지나가는 Gateway라면 `GCPBackendPolicy`의 `logging.sampleRate`로 기록 비율을 정해 두는 편이 안전합니다.
* **같은 경로를 이후 검증에도 썼습니다.** 이후 신규 처리 구조의 기능·성능 검증에서는 운영 중인 같은 HTTPRoute의 미러 연결을 이용해 미러 대상을 바꾸고, 운영 트래픽 전체(100%)를 미러로 보냈습니다. 미러 쪽은 1절에서 설명한 것처럼 운영 경로와 분리된 Kafka·Consumer로만 처리했습니다.

---

## 7. 핵심 내용 정리

* LB 요청 미러링은 응답을 기다리지 않고 LB 로그·지표도 남기지 않습니다. **미러 쪽 검증 지표는 신규 서비스 안에서 따로 준비**해야 합니다.
* GKE 밖 VM을 Gateway Backend로 붙이기 위해 VM Subnet 기준으로 NEG를 다시 만드는 우회 방법을 썼습니다. 컨트롤러가 관리하지 않는 리소스가 섞이므로, GitOps 차트와 경계를 나누고 오래 유지하지 않는 편이 안전했습니다.
* IP를 옮길 때는 **새 LB를 임시 IP로 먼저 완성하고 IP만 바꿔 다는 순서**가 중단을 줄입니다. 예약 IP는 할당만 해제하고 삭제하지 않습니다.
* 비율 미러링 필드는 Gateway API 버전과 GKE 지원 여부에 묶여 있습니다. 쓸 수 없다면 Endpoint 비율을 이용한 더미 Pod 샘플링으로 근사할 수 있습니다.

### 연관 게시물

* [Kafka 기반 대규모 데이터 수집 아키텍처와 운영 포인트](/posts/kafka-large-scale-data-ingestion/)
* [Kubernetes Networking 및 CNI](/posts/kubernetes-networking-cni/)
* [GCP와 AWS 네트워크 아키텍처 비교](/posts/gcp-vs-aws-network-architecture/)

---

## 8. 공식 레퍼런스

* [Google Cloud Docs — Traffic management overview for global external Application Load Balancers (Traffic mirroring)](https://cloud.google.com/load-balancing/docs/https/traffic-management-global)
* [Google Cloud Docs — Packet Mirroring overview](https://cloud.google.com/vpc/docs/packet-mirroring)
* [Google Cloud Docs — Deploying Gateways](https://cloud.google.com/kubernetes-engine/docs/how-to/deploying-gateways)
* [Google Cloud Docs — Configure Gateway resources using Policies](https://cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources)
* [Google Cloud Docs — GatewayClass capabilities](https://cloud.google.com/kubernetes-engine/docs/how-to/gatewayclass-capabilities)
* [Google Cloud SDK — gcloud compute network-endpoint-groups update](https://cloud.google.com/sdk/gcloud/reference/compute/network-endpoint-groups/update)
* [Google Cloud Docs — URL maps REST reference (requestMirrorPolicy)](https://cloud.google.com/compute/docs/reference/rest/v1/urlMaps)
* [Kubernetes Gateway API — v1.3 Changelog (Percentage-based request mirroring)](https://github.com/kubernetes-sigs/gateway-api/blob/main/CHANGELOG/1.3-CHANGELOG.md)
* [Envoy Docs — Route components: RequestMirrorPolicy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto)
