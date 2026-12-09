---
icon: fas fa-info-circle
order: 4
---

## Cloud Platform & DevOps Engineer

> **Name / Handle:** `HJ Cho` (`@hjcho-blip`)  
> **Focus:** Cloud Infrastructure, Kubernetes/GKE Internals, Large-Scale Data Ingestion Platform & Production Troubleshooting  
> **Links:** [GitHub](https://github.com/hjcho-blip) · `whguswns852@gmail.com`

---

## Profile Summary

**GCP·GKE 기반 대규모 데이터 수집 플랫폼을 운영**하는 Cloud Platform & DevOps Engineer입니다.

트래픽 변동성이 큰 데이터 수집 환경에서 HTTP Request·Pod·CPU·Kafka 지표를 분석해 운영 변경 필요 사항을 도출하고, 고객사와 협의해 적용·검증합니다. 503 증가나 Alert 오탐 같은 문제는 Load Balancer 로그·Probe 실패 기록·메트릭을 대조해 원인을 분석합니다.

이 블로그(**Infra Internals**)는 단순한 사용법 요약이 아니라, **인프라 구성 요소의 내부 동작 원리, 컴포넌트 간 상호작용, 그리고 실제 운영 환경에서 마주할 수 있는 트레이드오프와 장애 대응 기준**을 정리하는 기술 아카이브입니다.

---

## Experience vs. Technical Research

엔지니어로서의 이력을 투명하게 전달하기 위해 **실무 운영 경험**과 **개인 기술 연구 영역**을 명확히 구분해 표기합니다.

### Production Experience (실무 운영 영역)

* **GCP & GKE 플랫폼 운영**
  * GCP·GKE 기반 대규모 데이터 수집 플랫폼 운영
  * VM 기반 수집 시스템의 GKE·Managed Kafka 전환 공동 수행: 운영 트래픽 미러링으로 신규 환경을 사전 검증, 운영 전환 절차 정리와 단계별 진행 담당
  * 트래픽 급증 구간 분석을 바탕으로 한 HPA 설정 변경, Node Pool 전환과 Spot·On-Demand 혼합 Node Pool 운영
* **데이터 수집 파이프라인 운영**
  * Managed Kafka 기반 수집 파이프라인 운영 지원, Consumer 처리량 모니터링과 편차 분석
  * Cloud Composer 버전 업그레이드 공동 수행, BigQuery 집계 기반 Alert 흐름 운영 참여
* **관측성과 장애 분석**
  * Gateway API 전환 후 503 증가를 Load Balancer 로그와 Probe 실패 기록 대조로 분석
  * MQL에서 PromQL로의 모니터링 전환과 Alert 오탐 원인 분석
* **배포 자동화**
  * GitHub Actions·ArgoCD·Helm 기반 이미지 빌드와 GitOps 배포 운영

### Technical Research & Expansion (기술 연구 영역)

* **Kubernetes 내부 메커니즘 심화**
  * Control Plane(API Server, etcd, Scheduler, Controller Manager)과 Worker Node(Kubelet, CRI, CNI, CSI) 내부 동작 및 인터페이스 규격 분석
* **AWS 및 멀티클라우드 아키텍처 연구**
  * AWS 네트워크(VPC, Transit Gateway, Load Balancing), 데이터 분석 및 보안 아키텍처 학습
  * GCP 운영 경험을 바탕으로 한 GCP-AWS 아키텍처 구조 비교 연구

---

## Certifications

| Vendor | Certification | 영역 |
|---|---|---|
| **Google Cloud** | Google Cloud Certified: Professional Cloud Architect | 클라우드 아키텍처 설계 및 운영 |
| **Google Cloud** | Google Cloud Certified: Professional Cloud Database Engineer | 클라우드 데이터베이스 설계 및 관리 |
| **AWS** | AWS Certified Advanced Networking – Specialty | 대규모 클라우드·하이브리드 네트워크 설계 |
| **AWS** | AWS Certified Data Analytics – Specialty | 대규모 데이터 수집·저장·분석 아키텍처 |
| **AWS** | AWS Certified Generative AI Developer – Professional | 생성형 AI 애플리케이션 설계·구현 |
| **Naver Cloud** | NAVER Cloud Platform Certified Professional | 클라우드 인프라 구성 및 운영 |

---

## Engineering Writing Principles

이 블로그의 모든 게시물은 아래 원칙을 기준으로 작성합니다.

1. **공식 문서 기반 검증:** Kubernetes, Google Cloud, AWS, Apache Kafka 공식 문서를 1차 근거로 삼으며, 공식 스펙과 개인적 해석·운영 견해를 명확히 구분합니다.
2. **동작 원리와 인과관계 중심:** 개념 나열이나 단순 명령어 암기를 지양하고, 컴포넌트 간 통신 흐름과 리소스 상태 전이 과정을 중심으로 정리합니다.
3. **경험의 진위성 유지:** 모든 글 상단에 `Scope`를 명시하여 실무 운영 경험에서 도출한 관점과 공식 문서 기반 기술 연구를 분리합니다. 특정 회사나 고객사의 비공개 정보·내부 수치는 일절 다루지 않습니다.
