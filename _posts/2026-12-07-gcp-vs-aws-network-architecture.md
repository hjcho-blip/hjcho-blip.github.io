---
title: "GCP와 AWS 네트워크 아키텍처 비교: VPC, Routing, NAT, Load Balancing"
date: 2026-12-07 09:00:00 +0900
categories: [Cloud Infrastructure, Multi-Cloud]
tags: [gcp, aws, vpc, networking, cloud-architecture]
mermaid: true
description: "GCP의 Global VPC 모델과 AWS의 Regional VPC 모델을 중심으로 Subnet, Routing, Outbound NAT(Cloud NAT vs AWS Zonal/Regional NAT Gateway), Global LB와 Global Accelerator/CloudFront의 차이를 비교 분석합니다."
---

> **Scope:** 본 문서는 GCP 인프라 운영 경험과 AWS 클라우드 네트워크 아키텍처 학습·자격 연구(AWS Certified Advanced Networking – Specialty 등) 및 양사 공식 문서를 기반으로 두 클라우드의 네트워크 설계 철학 차이를 정리한 **멀티클라우드 기술 연구** 문서입니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

GCP에서 AWS로, 혹은 AWS에서 GCP로 아키텍처를 확장하거나 멀티클라우드·하이브리드 네트워크를 설계할 때 가장 많이 발생하는 실수는 **한쪽 클라우드의 네트워크 멘탈 모델을 다른 쪽에 그대로 대입하는 것**입니다.

* AWS의 전통적인 Zonal 패턴에 익숙한 엔지니어가 GCP를 다룰 때: "AZ마다 Public Subnet / Private Subnet과 별도 NAT 리소스를 수동으로 쪼개야 한다"고 오해해 불필요하게 복잡한 서브넷 구조를 설계하는 경우가 많습니다.
* GCP 경험자가 AWS를 다룰 때: "리전 간 사설 라우팅이 자동으로 될 것"이라 가정하거나, AZ를 걸치는 단일 서브넷을 만들려다 설계 단계에서 막히게 됩니다.

두 클라우드의 차이는 단순 용어(Naming) 차이가 아니라 **네트워크 리소스의 지리적 추상화 범위(Global vs Regional vs Zonal)와 장애 격리 모델의 차이**에서 출발합니다.

---

## 2. 전체 아키텍처 및 구성 요소

가장 본질적인 차이는 **VPC와 Subnet의 지리적 범위(Scope)**이며, 아웃바운드 NAT와 글로벌 트래픽 진입점 구성에서도 설계 패턴이 달라집니다.

```mermaid
flowchart TB
    subgraph GCP["GCP Network Model (Global VPC)"]
        GVPC["Single Global VPC (No VPC-level CIDR)"]
        GSUB1["Region A Subnet (Regional: spans Zone a, b, c)<br/>10.10.0.0/20"]
        GSUB2["Region B Subnet (Regional: spans Zone a, b, c)<br/>10.20.0.0/20"]
        GNAT["Cloud NAT (Regional Managed Service)"]
        GLB["Global External Application LB<br/>(Single Anycast IPv4/IPv6)"]

        GVPC --- GSUB1
        GVPC --- GSUB2
        GSUB1 <-->|"Built-in Private Global Routing"| GSUB2
        GSUB1 --> GNAT
        GLB --> GSUB1
        GLB --> GSUB2
    end

    subgraph AWS["AWS Network Model (Regional VPC)"]
        AVPC1["Region A VPC (10.10.0.0/16)"]
        AVPC2["Region B VPC (10.20.0.0/16)"]
        ASUB1A["AZ-a Private Subnet<br/>10.10.1.0/24"]
        ASUB1B["AZ-b Private Subnet<br/>10.10.2.0/24"]
        ANAT["NAT Gateway<br/>(Zonal per AZ OR Regional Mode)"]
        ALB["ALB (Regional per VPC)"]

        AVPC1 --- ASUB1A
        AVPC1 --- ASUB1B
        ASUB1A --> ANAT
        ASUB1B --> ANAT
        ALB --> ASUB1A
        ALB --> ASUB1B
        AVPC1 <-->|"Requires Inter-Region Peering / TGW"| AVPC2
    end
```

### 핵심 아키텍처 요소별 비교 표

| 비교 항목 | Google Cloud (GCP) | Amazon Web Services (AWS) |
|---|---|---|
| **VPC 범위 (Scope)** | **Global** (단일 VPC가 전 세계 리전을 포괄, VPC 자체 CIDR 없음) | **Regional** (리전마다 별도 VPC 생성, VPC 단위 CIDR 블록 지정) |
| **Subnet 범위 (Scope)** | **Regional** (하나의 서브넷이 해당 리전의 모든 Zone을 자동 포괄) | **Zonal (Single AZ)** (AZ마다 별도의 서브넷을 생성해야 함) |
| **Public vs Private Subnet 구분** | 별도의 서브넷 유형 구분 없음. VM의 External IP 유무 + Cloud NAT + Firewall로 제어 | Route Table에 **Internet Gateway(IGW)** 경로가 있으면 Public, NAT Gateway 경로면 Private |
| **리전 간 내부 통신** | 동일 Global VPC 내 서브넷 간 **사설 라우팅(Subnet Route) 자동 제공**. 단, 통신 허용 여부는 방화벽이 결정하며 Custom Mode VPC에는 내부 허용 규칙이 기본으로 없어 직접 만들어야 함 | 별도 VPC이므로 **Inter-Region VPC Peering** 또는 **Transit Gateway Peering** 구성 필요 |
| **Outbound NAT** | **Cloud NAT:** 리전 단위 관리형 소프트웨어 정의 서비스(별도 프록시 VM 운영 불필요) | **NAT Gateway:** 기존 **Zonal NAT Gateway**(단일 AZ 배치)와 2025년 11월 19일 출시된 **Regional NAT Gateway**(리전 내 멀티 AZ 자동 확장) 중 아키텍처 요구에 따라 선택 |
| **Firewall / 보안 계층** | **VPC Firewall Rules** (Stateful, 네트워크 태그 / 서비스 계정으로 대상 지정) + **Firewall Policies**(계층형·네트워크, 네트워크 태그 대신 대상 VPC 네트워크·서비스 계정·보안 태그로 지정하며 정책 종류별 지원 범위가 다름) | **Security Group** (Stateful, ENI 단위) + **Network ACL** (Stateless, Subnet 단위) 이중 계층 |
| **L7 Load Balancing 및 글로벌 진입** | **Global External Application LB:** 단일 **Anycast 글로벌 IP** 기반의 글로벌 L7 리버스 프록시·로드밸런서 | **ALB (Regional):** 리전별 L7 로드밸런서. 글로벌 정적 Anycast 진입·네트워크 가속은 **AWS Global Accelerator**, CDN·엣지 캐싱은 **Amazon CloudFront**로 목적 분리 |
| **Multi-VPC / 대규모 연결** | **Shared VPC** (Host-Service 프로젝트 공유), VPC Network Peering(비전이적), **Network Connectivity Center(NCC)** | **Transit Gateway (TGW)** (허브-앤-스포크 전이적 라우팅), VPC Peering(비전이적), **RAM Subnet Sharing** |
| **클라우드 서비스 사설 접근** | Private Google Access / Private Service Connect (PSC) | VPC Gateway Endpoint (S3/DynamoDB) / Interface Endpoint (AWS PrivateLink) |

---

## 3. 내부 동작 원리

### GCP의 Global VPC와 Cloud NAT (공식 사실 · 공개 아키텍처 · 추론 경계 구분)

GCP 네트워크를 설명할 때는 공식 문서가 보장하는 동작과 공개된 아키텍처 자료, 그리고 확인되지 않은 내부 구현 추론을 명확히 구분해야 합니다.

* **공식 문서에서 확인 가능한 사실:**
  * GCP VPC는 Global 리소스, Subnet은 Regional 리소스입니다. 따라서 [GKE VPC-native](/posts/kubernetes-networking-cni/) 클러스터를 Regional 모드로 구축해도 3개 Zone의 노드와 Pod가 하나의 리전 서브넷과 Secondary IP 범위를 공유합니다.
  * **Cloud NAT**는 사용자가 별도의 게이트웨이/프록시 VM 인스턴스를 직접 프로비저닝하거나 이중화(HA)하지 않는 소프트웨어 정의 기반의 리전 관리형 서비스이며, 리전 내 여러 Zone의 Private 워크로드에 대한 아웃바운드 NAT를 제공합니다.
* **공개된 아키텍처 설명:**
  * Google Cloud는 공개 기술 논문 및 아키텍처 문서를 통해 가상 네트워크 제어·데이터플레인 가상화 스택으로 **Andromeda**를 소개한 바 있으며, 이를 통해 중앙 어플라이언스 병목 없이 분산된 가상 네트워킹을 제공한다는 설계 철학을 밝히고 있습니다.
* **구현 방식에 대한 기술적 추론의 한계:**
  * 다만 실제 Google Cloud 프로덕션 데이터센터 호스트 내부의 정확한 패킷 처리 파이프라인, 하드웨어 오프로드 비중, 최신 내부 구현 세부 사항은 외부에 완전히 공개되지 않습니다. 따라서 실무 설계와 장애 분석에서는 내부 구현을 추론으로 단정하기보다 **공식 문서가 명시하는 Cloud NAT의 리전 범위, 동적 포트 할당(Dynamic Port Allocation), 외부 IP 풀 제약, Cloud NAT 로깅 및 모니터링 지표**를 근거로 판단해야 합니다.

### AWS의 명시적 AZ 격리 철학과 NAT Gateway (Zonal vs Regional)

AWS 네트워크는 전통적으로 **AZ(Availability Zone)를 명시적 장애 격리 단위**로 다루며, Subnet과 Route Table을 AZ 단위로 세밀하게 제어합니다. 한편 **2025년 11월 19일 AWS가 Regional NAT Gateway를 출시**하면서, Outbound NAT 구성에서는 기존 Zonal 방식과 Regional 방식을 목적에 맞게 비교 선택할 수 있게 되었습니다.

| 구분 | Zonal NAT Gateway (기존 방식) | Regional NAT Gateway (2025년 11월 출시) |
|---|---|---|
| **배치 범위** | 단일 AZ의 Public Subnet에 배치되는 **Zonal 리소스** | 단일 VPC 내 여러 AZ에 걸쳐 동작하는 **Regional 리소스** |
| **고가용성 및 확장 방식** | AZ 장애 격리와 Cross-AZ 트래픽 비용 방지를 위해 **AZ마다 별도 NAT Gateway + 개별 Private Route Table**을 수동 구성하는 것이 일반적 패턴 | VPC 내 워크로드가 활성화된 AZ의 트래픽 사용량에 맞춰 **AZ별로 자동 확장**되도록 설계됨 |
| **서브넷 및 라우팅 구성** | AZ별 Public Subnet 생성 + AZ별 NAT Gateway 배치 + AZ별 Private Route Table 분기 필요 | NAT를 위한 Public Subnet 없이 VPC 단위 Regional NAT Gateway로 여러 AZ에 걸쳐 자동 확장되며(인터넷용 ALB 같은 퍼블릭 리소스를 둘 Public Subnet은 별도로 필요), AZ별 라우트 복제 복잡도를 크게 줄임 (세부 라우팅·고정 IP 할당 정책은 최신 AWS 공식 문서 확인 필요) |
| **장애 격리 및 비용·운영 트레이드오프** | 타 AZ가 단일 Zonal NAT을 공유하면 Cross-AZ 과금 및 단일 AZ 장애 영향이 발생하므로 멀티 AZ 구성 시 관리 대상 증가. 단, **AZ별 고정 EIP 제어, AZ 단위 명시적 트래픽 격리, 기존 IaC/감사 체계 유지**가 필요할 때 유리 | 멀티 AZ 환경의 **운영 단순성과 자동 확장**에 강점. 단, Regional NAT Gateway가 기존 Zonal NAT Gateway를 **무조건 대체하는 것은 아니며**, 워크로드의 트래픽 패턴·AZ 수에 따른 **비용 구조, 지원 리전, 외부 허용목록(Allowlist)용 고정 IP 관리 요건**을 공식 문서 기준으로 비교해 선택해야 함 |

### AWS Global Accelerator와 Amazon CloudFront의 명확한 구분

GCP의 **Global External Application Load Balancer**와 AWS의 글로벌 진입 아키텍처를 비교할 때, **AWS Global Accelerator**와 **Amazon CloudFront**를 동일한 Anycast 기반 서비스처럼 묶어 설명해서는 안 됩니다. 두 서비스는 목적과 동작 계층이 분명히 다릅니다.

| 서비스 | 핵심 역할 및 동작 계층 | GCP Global External Application LB와의 비교 관점 |
|---|---|---|
| **GCP Global External Application LB** | 단일 글로벌 Anycast IP로 HTTP(S) 요청을 엣지에서 수신·TLS 종단한 뒤 구글 글로벌 백본을 통해 가장 가까운 정상 리전 백엔드로 라우팅하는 **글로벌 L7 로드밸런서** (캐싱은 Cloud CDN 연동) | 로드밸런싱과 글로벌 Anycast 진입점이 단일 서비스에 통합 |
| **AWS Global Accelerator** | 정적 **Anycast IP**를 제공해 TCP/UDP(L4) 트래픽을 가장 가까운 AWS 엣지 로케이션으로 인입시키고, AWS 글로벌 백본을 거쳐 리전 엔드포인트(ALB, NLB, EC2 등)로 라우팅하는 **네트워크 가속·페일오버 서비스** | **고정 Anycast IP 기반의 글로벌 네트워크 진입점·빠른 리전 페일오버**가 목적일 때 ALB 앞단에 배치 (HTTP 캐싱 서비스가 아님) |
| **Amazon CloudFront** | 전 세계 엣지 로케이션에서 HTTP/HTTPS 콘텐츠를 캐싱·배포하고 TLS 종단·WAF 연계를 수행하는 **CDN 및 엣지 캐싱 중심 서비스** | **정적/동적 콘텐츠 캐싱, 엣지 보안(WAF), HTTP(S) 전송 최적화**가 목적일 때 사용. 방화벽 허용 목록용 고정 IP가 필요하면 **CloudFront Anycast Static IP** 목록을 배포에 연결할 수 있지만, L4 가속·리전 페일오버가 목적인 Global Accelerator와는 여전히 역할이 다름 |

---

## 4. 실제 요청(트래픽)이 처리되는 과정

외부 클라이언트가 글로벌 HTTP(S) 서비스에 접속해 Private Subnet 내 백엔드(Kubernetes Pod 등)에 도달하는 진입 경로 비교입니다. AWS 흐름에서는 **DNS 이름 해석(Route 53)**과 **실제 HTTP/TCP 데이터 패킷 전달 경로(Global Accelerator / CloudFront / ALB)**를 명확히 분리해 보아야 합니다.

```mermaid
sequenceDiagram
    participant C as Global Client
    participant GCP_E as GCP Edge PoP (Anycast IP)
    participant GCP_B as GCP Backend (GKE NEG)
    participant R53 as AWS Route 53 (DNS Only)
    participant AWS_GA as AWS Global Accelerator<br/>(Static Anycast IP, L4)
    participant AWS_CF as Amazon CloudFront<br/>(CDN Edge, L7)
    participant AWS_ALB as AWS Regional ALB
    participant AWS_B as AWS Backend (Private Subnets)

    rect rgba(56, 189, 248, 0.12)
        Note over C,GCP_B: GCP Global External Application LB Flow
        C->>GCP_E: HTTPS Request to Single Anycast IP (TLS Termination at Edge)
        GCP_E->>GCP_B: Google Global Backbone -> Direct to Pod IP (NEG)
    end

    rect rgba(251, 146, 60, 0.12)
        Note over C,AWS_B: AWS Multi-Region Flow (DNS Resolution vs Data Path Separated)
        C->>R53: 1. DNS Query (Domain Name Resolution Only)
        R53-->>C: Return Target Endpoint (ALB, Global Accelerator IP, or CloudFront)
        alt Direct to Regional ALB (via Route 53 Latency/Geo Routing)
            C->>AWS_ALB: 2a. HTTPS Request directly to Regional ALB
        else Via Global Accelerator (L4 Network Acceleration)
            C->>AWS_GA: 2b. TCP/UDP to Static Anycast IP
            AWS_GA->>AWS_ALB: Forward over AWS Backbone to Healthy Regional Endpoint
        else Via CloudFront (CDN, L7)
            C->>AWS_CF: 2c. HTTPS Request to CDN Edge (Cache Hit -> Respond at Edge)
            AWS_CF->>AWS_ALB: Cache Miss -> Forward to Origin (ALB)
        end
        AWS_ALB->>AWS_B: 3. L7 Load Balancing over VPC to Target Group
    end
```

* **Route 53:** 도메인 이름 해석(DNS)만 수행하며 실제 HTTP/TCP 트래픽을 프록시하지 않습니다.
* **Global Accelerator:** 정적 Anycast IP 기반의 트래픽 진입점 및 AWS 글로벌 백본 라우팅을 담당합니다.
* **CloudFront:** CDN 엣지에서 HTTP(S) 요청 처리·캐싱 및 오리진(ALB 등) 전달을 담당합니다.
* **ALB:** 리전 내부에서 L7 로드밸런싱을 수행해 Private Subnet의 백엔드 타깃으로 트래픽을 전달합니다.

---

## 5. 주요 설정 및 구성 예시

### GCP: Custom Mode VPC + Regional Subnet + Cloud NAT 기본 구성 (gcloud CLI)

```bash
# 1. Auto Mode 대신 CIDR 충돌을 방지하는 Custom Mode Global VPC 생성
gcloud compute networks create prod-vpc --subnet-mode=custom

# 2. 서울 리전(asia-northeast3) 서브넷 생성 (Primary + GKE용 Secondary Range 포함)
gcloud compute networks subnets create seoul-gke-subnet \
  --network=prod-vpc \
  --region=asia-northeast3 \
  --range=10.10.0.0/20 \
  --secondary-range=pods-range=10.40.0.0/14,services-range=10.44.0.0/20 \
  --enable-private-ip-google-access

# 3. Cloud Router 및 Cloud NAT 생성 (리전 내 모든 Zone 커버)
gcloud compute routers create seoul-nat-router \
  --network=prod-vpc \
  --region=asia-northeast3

gcloud compute routers nats create seoul-cloud-nat \
  --router=seoul-nat-router \
  --region=asia-northeast3 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

### AWS: Regional VPC 설계 구조 요약 (Zonal NAT 패턴 vs Regional NAT 검토)

* **VPC:** `10.10.0.0/16` (Region `ap-northeast-2`)
* **Private Subnets:** `10.10.16.0/20` (AZ-a), `10.10.32.0/20` (AZ-c)
* **Outbound NAT 선택지:**
  * **Zonal NAT Gateway 패턴:** Public Subnets(`10.10.0.0/24` AZ-a, `10.10.1.0/24` AZ-c)에 AZ별 NAT Gateway를 각각 배치하고, AZ-a Private RT → `nat-gw-az-a`, AZ-c Private RT → `nat-gw-az-c`로 명시적 분리.
  * **Regional NAT Gateway 패턴:** 단일 Regional NAT Gateway 리소스를 통해 멀티 AZ 아웃바운드 확장 및 라우팅 관리 단순화 검토 (단, 대상 리전 지원 여부·요금·고정 EIP 정책은 최신 AWS 문서로 확인 후 적용).
* **VPC Endpoint:** S3/DynamoDB 접근은 Gateway Endpoint, ECR/STS/CloudWatch 등 AWS API 사설 호출은 Interface Endpoint(AWS PrivateLink) 연결.

---

## 6. 장애 발생 시 확인해야 할 부분

| 문제 상황 | GCP 진단 도구 / 포인트 | AWS 진단 도구 / 포인트 |
|---|---|---|
| **특정 IP/포트로 통신 차단** | **Connectivity Tests (Network Intelligence Center)**, VPC Firewall Logs, Service Account/Tag 일치 여부 확인 | **VPC Reachability Analyzer**, Security Group(Stateful) 및 NACL(Stateless — Ephemeral Port `1024-65535` 반환 규칙 누락 주의) 확인 |
| **Private VM의 외부 아웃바운드 실패** | Cloud NAT 로그(Translation Errors / Out of Ports), Dynamic Port Allocation 설정, `0.0.0.0/0` Default Internet Gateway 경로 존재 여부 | Private Subnet Route Table의 NAT Gateway 경로, Zonal 모드 시 NAT Gateway가 Public Subnet에 있고 IGW 경로를 갖는지 여부, `ErrorPortAllocation` CloudWatch 지표 확인 |
| **사설 IP로 클라우드 API(GCS/S3) 호출 실패** | 서브넷의 **Private Google Access** 활성화 여부 및 `restricted.googleapis.com` / `private.googleapis.com` 라우트·DNS 확인 | S3 Gateway Endpoint의 Route Table Prefix List 연결 및 Endpoint Policy / Bucket Policy 확인 |
| **멀티 VPC 간 통신 불가** | VPC Peering은 **비전이적(Non-transitive)**임을 확인 (A-B, B-C 피어링만으로 A-C 통신 불가), Custom Route Export/Import 옵션 확인 | VPC Peering 비전이성 확인, Transit Gateway Route Table의 **Association**과 **Propagation** 설정 누락 여부 확인 |

---

## 7. 운영 관점에서 주의할 점

1. **초기 CIDR 설계 시 IP 중첩(Overlap) 방지:** GCP Auto Mode VPC(`10.128.0.0/9` 자동 생성)나 AWS 기본 VPC(`172.31.0.0/16`)를 운영 환경에 그대로 쓰면, 추후 타 VPC Peering, 멀티클라우드 VPN/전용선(Cloud Interconnect ↔ Direct Connect), 온프레미스 연동 시 IP 대역 충돌로 대규모 마이그레이션이 불가피해집니다. 반드시 사전에 전사 IPAM 계획을 세우고 **Custom Mode VPC**로 구축해야 합니다.
2. **Outbound NAT 포트 고갈(SNAT Port Exhaustion):** 대규모 데이터 수집 환경에서 외부 API나 SaaS로 동시 연결이 폭증하면 단일 NAT IP당 사용 가능한 포트 수가 고갈되어 연결 드롭이 발생합니다. GCP Cloud NAT에서는 **Dynamic Port Allocation**과 충분한 외부 IP 풀을, AWS NAT Gateway에서는 추가 Elastic IP 연결·모드별 확장 특성 파악 및 `ErrorPortAllocation` 알람을 구성해야 합니다.
3. **Cross-AZ 및 Inter-Region 데이터 전송 비용(Data Transfer Cost) 인지:** GCP Global VPC가 리전 간 사설 라우팅을 자동으로 제공하더라도 **리전 간 트래픽과 Zone 간 트래픽에는 네트워크 전송 비용**이 부과됩니다. AWS 역시 Cross-AZ 트래픽 과금이 발생하므로, 대규모 데이터 수집 트래픽이 불필요하게 Zone/Region을 넘나들지 않도록 설계해야 합니다. 이때 Kubernetes Service의 Topology Aware Routing(`trafficDistribution: PreferSameZone`)은 Service를 거치는 일반 Pod 간 통신에만 적용됩니다. Kafka 클라이언트는 Service를 거치지 않고 파티션 Leader 브로커에 직접 연결하므로, Consumer의 Zone 간 읽기는 Kafka의 Rack-aware Follower Fetching(브로커 `broker.rack`, `replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector`, Consumer `client.rack`)으로 같은 Zone의 Replica에서 읽도록 줄입니다. Producer 쓰기는 항상 Leader로 가므로 이 방식으로 줄어들지 않습니다.
4. **GCP Shared VPC vs AWS Transit Gateway 선택 맥락:** GCP는 여러 팀의 프로젝트를 하나의 중앙 Host VPC에 붙이는 **Shared VPC** 모델이 주류인 반면, AWS는 팀/서비스별 독립 VPC를 만들고 **Transit Gateway**로 허브-앤-스포크 연결(또는 RAM Subnet Sharing)을 구성하는 패턴이 일반적입니다. 조직의 거버넌스와 보안 경계 모델에 맞춰 클라우드 네이티브 패턴을 따르는 것이 유지보수 비용을 줄입니다.

---

## 8. 핵심 내용 정리

* **GCP**는 **Global VPC + Regional Subnet + 관리형 리전 Cloud NAT + 글로벌 Anycast L7 LB**를 통해 단일 네트워크 공간의 단순성과 글로벌 진입점 통합에 강점을 가집니다.
* **AWS**는 **Regional VPC + Zonal Subnet + Security Group/NACL + Transit Gateway** 기반의 명시적 AZ 격리에 강점을 가지며, Outbound NAT는 전통적인 **Zonal NAT Gateway**와 **Regional NAT Gateway(2025년 11월 출시)** 중 장애 격리·비용·운영 복잡도 요구에 맞춰 선택합니다.
* 글로벌 트래픽 진입 설계 시 AWS에서는 **정적 Anycast 네트워크 진입점(Global Accelerator)**과 **CDN·엣지 캐싱(CloudFront)**의 목적을 구분해야 하며, GCP 내부 구현 세부 사항은 공개 문서에서 확인 가능한 사양과 추론을 혼동하지 않는 것이 중요합니다.


### 연관 게시물

* [Kubernetes Networking 및 CNI: Pod Network의 동작 원리](/posts/kubernetes-networking-cni/)
* [GKE Node Pool 설계와 Spot VM 운영 시 고려사항](/posts/gke-node-pool-spot-vm/)

---

## 9. 공식 레퍼런스

* [Google Cloud Docs — VPC Network Overview](https://cloud.google.com/vpc/docs/vpc)
* [Google Cloud Docs — Cloud NAT Overview](https://cloud.google.com/nat/docs/overview)
* [Google Cloud Docs — External Application Load Balancer Overview](https://cloud.google.com/load-balancing/docs/https)
* [AWS Official Docs — Amazon VPC Architecture & Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
* [AWS Official Docs — NAT Gateways (Zonal & Regional)](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
* [AWS Official Docs — AWS Global Accelerator](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
* [AWS Official Docs — Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
* [AWS Official Docs — AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
