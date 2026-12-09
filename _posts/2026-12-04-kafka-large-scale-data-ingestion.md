---
title: "Kafka 기반 대규모 데이터 수집 아키텍처와 운영 포인트"
date: 2026-12-04 09:00:00 +0900
categories: [Data Platform, Kafka]
tags: [kafka, data-platform, data-ingestion, gcs, architecture]
mermaid: true
description: "대규모 트래픽 데이터 수집 파이프라인에서 Kafka가 완충 계층으로 수행하는 역할, Partition·ISR·acks=all·min.insync.replicas 관계, Page Cache·Zero-Copy 원리, GCS 적재 및 Cloud Composer 연계 구조와 장애 진단 포인트를 정리합니다."
---

> **Scope:** 본 문서는 GCP 기반 대규모 데이터 수집 플랫폼 및 Kafka 파이프라인 운영 경험을 바탕으로 아키텍처 핵심 원리와 운영 점검 포인트를 일반화하고, Apache Kafka 및 Google Cloud 공식 문서 기준으로 기술 사양을 검증해 정리한 문서입니다. 특정 사내 수치나 비공개 구성은 포함하지 않습니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

대규모 트래픽이 유입되는 데이터 수집 시스템에서 수집 API(Collector)가 객체 스토리지(GCS)나 데이터 웨어하우스에 데이터를 직접 동기 저장하는 구조는 트래픽 스파이크나 하위 저장소 지연에 매우 취약합니다.

**Apache Kafka**를 수집 계층과 저장·처리 계층 사이의 분산 커밋 로그(Distributed Commit Log) 버퍼로 배치하면, 생산자(Producer)와 소비자(Consumer)의 처리 속도와 장애 도메인을 완전히 분리(Decoupling)할 수 있습니다. 하지만 Kafka를 단순히 "빠른 메시지 큐"로만 취급하고 **파티션 수, 배치 전송, ISR 복제 정책(`RF`, `min.insync.replicas`, `acks`), Consumer Group 리밸런싱, GCS 적재 파일 크기**를 잘못 설계하면, 브로커 디스크 I/O 병목이나 쓰기 거부, Consumer Lag 폭증으로 파이프라인 전체가 적체됩니다.

---

## 2. 전체 아키텍처 및 구성 요소

GCP 환경에서 GKE 기반 수집 애플리케이션, Kafka 클러스터, GCS 데이터 레이크, 그리고 배치 오케스트레이션(Cloud Composer)이 연계되는 대규모 데이터 수집 아키텍처 구조입니다.

```mermaid
flowchart LR
    SRC["Client / Edge Traffic<br/>(High Throughput Events)"] --> LB["Cloud Load Balancer"]
    LB --> COL["GKE Collector Pods<br/>(Kafka Producers)"]

    subgraph KAFKA["Apache Kafka Cluster"]
        direction TB
        B1["Broker 1<br/>Topic-A P0 (Leader), P1·P2 (Follower)"]
        B2["Broker 2<br/>Topic-A P1 (Leader), P0·P2 (Follower)"]
        B3["Broker 3<br/>Topic-A P2 (Leader), P0·P1 (Follower)"]
        B1 <-->|"Follower Fetch (ISR)"| B2
        B2 <-->|"Follower Fetch (ISR)"| B3
        B1 <-->|"Follower Fetch (ISR)"| B3
    end

    COL -->|"Batched Produce<br/>(acks, compression)"| KAFKA

    subgraph CONSUME["GKE Consumer / Sink Layer"]
        CG1["Consumer Group A<br/>(GCS Sink / Batch Writer)"]
        CG2["Consumer Group B<br/>(Real-time Monitoring / Stream)"]
    end

    KAFKA -->|"Parallel Fetch per Partition"| CG1
    KAFKA -->|"Independent Offset Tracking"| CG2

    CG1 -->|"Time-partitioned Objects<br/>(Parquet / JSONL / Avro)"| GCS[("Google Cloud Storage<br/>Raw / Staging Lake")]
    COMP["Cloud Composer (Airflow)<br/>Scheduled ETL & Validation"] -->|"Orchestrate Downstream Jobs"| GCS
```

* **Collector (Producer):** 외부 요청을 검증·정규화해 Kafka Topic으로 비동기 배치 전송합니다.
* **Kafka Broker & Topic/Partition:** 데이터를 순서가 보장되는 Append-only 세그먼트 로그 파일로 디스크에 영속화하고, 다수 브로커에 복제(Replication)합니다.
* **Consumer Group (Sink / Processor):** 각 파티션의 데이터를 병렬로 읽어 일정 크기/시간 단위로 묶어 **GCS**에 적재하거나 실시간 스트림 처리를 수행합니다.
* **GCS & Cloud Composer 연계 구조:** GCS에 시간 파티션 경로(예: `dt=YYYY-MM-DD/hr=HH/`)로 적재된 데이터를 Cloud Composer(Airflow) DAG이 주기적으로 감지·검증해 후속 정제/분석 파이프라인으로 연결합니다.

---

## 3. 내부 동작 원리

### Kafka가 디스크 기반임에도 높은 처리량을 내는 이유

1. **Sequential Disk I/O (순차 쓰기):** 파티션 로그는 파일 끝에만 추가(Append-only)됩니다. 현대 OS와 스토리지에서는 순차 디스크 쓰기가 무작위 메모리 접근에 필적하는 높은 대역폭을 냅니다.
2. **OS Page Cache 활용:** Kafka 브로커는 JVM Heap에 대량의 메시지를 캐싱하지 않고 리눅스 커널의 **Page Cache**에 크게 의존합니다. 덕분에 거대한 JVM GC(Stop-the-World) 부담을 줄이고, Producer가 막 쓴 데이터를 Consumer가 읽을 때 디스크 물리 읽기 없이 Page Cache에서 즉시 반환합니다.
3. **Zero-Copy (`sendfile` 시스템 콜):** 일반적인 파일 전송은 `Page Cache → User Space(JVM) → Kernel Socket Buffer → NIC` 경로를 거치며 유저/커널 공간 간 복사와 컨텍스트 스위칭이 발생합니다. `sendfile()`의 핵심은 **커널의 Page Cache 데이터를 User Space(JVM)로 복사하는 과정을 생략**하고, 커널 소켓 경로와 DMA를 통해 **`Page Cache → Kernel Socket Buffer → NIC DMA`**(NIC가 Scatter-Gather DMA를 지원하면 소켓 버퍼에 데이터 대신 디스크립터만 전달)로 전송해 CPU 부하와 메모리 복사를 줄이는 것입니다. 단, **TLS(SSL) 암호화**가 활성화되어 있거나 브로커에서 메시지 포맷 변환·재압축 등 페이로드 가공이 필요한 경우에는 User Space 처리가 개입되어 순수 Zero-Copy 경로를 사용할 수 없거나 데이터 전송 경로가 달라질 수 있습니다.

### 내구성과 가용성의 균형: 복제 계수(Replication Factor), `min.insync.replicas`, `acks=all`

대규모 데이터 수집에서 내구성과 가용성의 트레이드오프를 정확히 설계하려면 세 가지 설정의 역할을 반드시 분리해서 이해해야 합니다.

* **복제 계수 3 (토픽 생성 시 `--replication-factor 3`으로 지정, 브로커 기본값은 `default.replication.factor`):** 파티션당 Replica를 총 3개(Leader 1개 + Follower 2개) 구성해 서로 다른 브로커에 분산 저장합니다.
* **`min.insync.replicas=2` (브로커/토픽 설정):** Producer가 `acks=all`로 쓰기를 요청할 때, 브로커가 쓰기를 **허용하기 위해 필요한 최소 ISR(In-Sync Replica) 개수**를 정의합니다.
* **`acks=all` (또는 `-1`, Producer 설정):** Producer가 전체 Replica 개수(3개)를 고정으로 기다리는 것이 아니라, **현재 ISR 집합에 속한 모든 Replica의 응답을 기다리도록** 지정합니다.

따라서 `RF=3`, `min.insync.replicas=2`, `acks=all` 조합의 실제 동작은 **그 시점의 ISR 개수**에 따라 다음과 같이 달라집니다.

| 현재 ISR 개수 | 쓰기 허용 여부 (`min.insync.replicas=2`) | `acks=all`의 실제 대기 대상 및 동작 |
|---|---|---|
| **ISR = 3** (정상) | 허용 | **현재 ISR에 속한 3개 Replica 모두**의 복제 응답을 기다림 |
| **ISR = 2** (브로커 1대 장애 또는 Follower 1대 지연으로 ISR 축소) | 허용 | **현재 ISR에 남아 있는 2개 Replica 모두**의 복제 응답을 기다림 |
| **ISR = 1** (브로커 2대 장애 또는 Follower 2대 동기화 지연) | **거부** | `acks=all` 쓰기는 Leader가 기록하기 전에 거부됨(`NotEnoughReplicasException`). Leader에 이미 기록된 뒤 ISR이 줄어 조건을 채우지 못하면 `NotEnoughReplicasAfterAppendException`이 반환됨. `acks=0`/`acks=1` 쓰기는 이 검사를 받지 않음 |

`acks` 옵션별 기본 동작 비교는 다음과 같습니다.

| `acks` 값 | 동작 방식 | 특징 및 주의점 |
|---|---|---|
| `acks=0` | 브로커 응답을 기다리지 않음 | 가장 낮은 지연·높은 처리량. 네트워크 오류나 브로커 장애 시 데이터 유실 가능 |
| `acks=1` | Leader 파티션 로컬 로그 기록 완료 시 응답 | Follower 복제 완료 전 Leader 장애가 발생하면 데이터 유실 가능 (`min.insync.replicas` 검사 대상 아님) |
| `acks=all` (`-1`) | 현재 ISR에 속한 모든 Replica의 기록 확인 후 응답 | `min.insync.replicas`와 함께 동작해 복제된 쓰기 내구성을 높임. ISR 상태·복제 지연에 따라 지연 증가 또는 쓰기 거부 발생 가능 |

> **정확한 해석:**
> `RF=3`, `min.insync.replicas=2`, `acks=all` 조합은 **ISR이 최소 2개 유지되는 동안 복제된 쓰기 내구성을 확보하기 위한 구성**입니다. 단, **Leader 장애 시 새 Leader 재선출(Election)과 메타데이터 전파 과정에서 일시적인 가용성 저하와 재시도가 발생할 수 있으며, Replica 동기화 지연(`replica.lag.time.max.ms` 초과)으로 인한 ISR 축소 상태에 따라 브로커 프로세스가 살아 있더라도 쓰기 가능 여부가 달라집니다.** 또한 OS Page Cache 플러시 전 다수 노드의 동시 전원 장애나 `unclean.leader.election.enable=true` 설정 등에 따라 데이터 손실 가능성이 완전히 0이 되는 것은 아닙니다.
{: .prompt-info }

#### Apache Kafka 버전별 기본값 차이 주의
* **Apache Kafka 3.0 이상:** Producer의 `enable.idempotence` 기본값이 `true`로 변경되었고, 이에 따라 `acks` 기본값도 `all`로 동작합니다. (`enable.idempotence=true`는 네트워크 재시도로 인한 파티션 내 메시지 중복 저장을 Producer ID와 Sequence Number로 방지합니다.)
* **Apache Kafka 3.0 미만:** `enable.idempotence=false`, `acks=1`이 기본값이었습니다.
* 운영 환경에서는 클라이언트 라이브러리 버전에 따른 기본값 차이에 의존하지 말고, `acks`와 `enable.idempotence`를 설정 파일에 **명시적으로 선언**하고 사용 중인 Kafka 버전의 공식 문서를 기준으로 검증하는 것이 안전합니다.

### Partition과 Consumer Group 병렬 처리 원리

* Kafka에서 **하나의 Partition은 동일 Consumer Group 내의 최대 1개 Consumer 인스턴스에만 할당**됩니다.
* 따라서 **Consumer Group의 최대 병렬 처리 수 = Topic의 Partition 수**입니다. 파티션이 12개인 토픽에 Consumer Pod를 20개로 늘려도 8개는 유휴(Idle) 상태로 남습니다.
* **메시지 순서 보장 범위:** Kafka는 토픽 전체가 아니라 **동일 Partition 내부**에서만 순서를 보장합니다. 특정 Key(예: 사용자 ID, 디바이스 ID) 기준 순서가 필요하면 해당 값을 Message Key로 지정해 같은 파티션으로 해시 라우팅해야 합니다. 단, 특정 Key에 트래픽이 몰리는 **Hot Partition(Data Skew)** 위험을 반드시 함께 점검해야 합니다.

---

## 4. 실제 데이터가 처리되는 과정

Producer의 배치 생성부터 현재 ISR 복제, Consumer의 오프셋 커밋 및 GCS 적재까지의 데이터 흐름입니다.

```mermaid
sequenceDiagram
    participant P as Collector (Producer)
    participant L as Partition Leader Broker
    participant F as In-Sync Follower Broker(s)
    participant C as Sink Consumer (GKE Pod)
    participant GC as Group Coordinator Broker
    participant GCS as Google Cloud Storage

    P->>P: Accumulate Records in RecordAccumulator<br/>(until batch.size or linger.ms) & Compress (lz4/zstd)
    P->>L: ProduceRequest (acks=all)
    L->>L: Check ISR >= min.insync.replicas & Append to Log (Page Cache)
    F->>L: FetchRequest (Pull Replication, fetchOffset)
    L-->>F: Record Batch
    F->>F: Append & Update LEO
    F->>L: Next FetchRequest (fetchOffset = new LEO)
    L->>L: All Current ISR Reached Offset -> HW Advances
    L-->>P: ProduceResponse (Success)
    C->>L: FetchRequest (Up to High Watermark)
    L-->>C: Record Batch (Zero-Copy)
    C->>C: Buffer Records by Size / Time Flush Window
    C->>GCS: Upload Partitioned Object (e.g., Parquet/JSONL)
    GCS-->>C: 200 OK
    C->>GC: OffsetCommit (stored in __consumer_offsets)
```

**주의할 점:** Follower는 별도의 ACK를 보내지 않고, 다음 FetchRequest의 `fetchOffset`으로 복제 진행 상황을 Leader에 알립니다. 오프셋 커밋은 파티션 Leader가 아니라 Consumer Group을 담당하는 **Group Coordinator 브로커**로 보내져 `__consumer_offsets`에 저장됩니다. 자동 커밋(`enable.auto.commit=true`)은 `poll()`을 호출할 때 `auto.commit.interval.ms`(기본 5초) 간격으로 직전 `poll()`이 반환한 레코드까지의 오프셋을 커밋하므로, 여러 번의 `poll()`에 걸쳐 버퍼링한 뒤 GCS에 올리는 구조에서는 GCS 업로드가 실패하거나 Pod가 [Spot VM 선점](/posts/gke-node-pool-spot-vm/) 등으로 중단되었을 때 **실제 저장은 안 됐는데 오프셋만 넘어간 데이터 유실**이 발생할 수 있습니다. 안전한 적재를 위해서는 **GCS 업로드 성공 확인 후 수동 오프셋 커밋(At-least-once)**을 수행하고, 다운스트림(Composer/DW)에서 중복 제거(Idempotent 처리)를 고려하는 것이 일반적입니다.

---

## 5. 주요 설정 및 구성 예시

### 대규모 수집용 Producer / Consumer 핵심 설정 가이드 예시

```properties
# --- Producer (High Throughput + Safe Durability) ---
acks=all
enable.idempotence=true
compression.type=lz4
# 배치를 모아 네트워크 왕복과 브로커 요청 수를 줄임
linger.ms=20
batch.size=65536
buffer.memory=67108864
delivery.timeout.ms=120000

# --- Consumer (Stable Rebalancing + Safe Offset Commit) ---
enable.auto.commit=false
# Stop-the-world 리밸런싱 대신 점진적 협력 리밸런싱 사용
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
# 한 번의 poll() 배치 처리 시간이 길어 리밸런싱이 반복될 때:
# 배치 크기를 줄이고(기본 500) poll() 간 최대 허용 시간을 늘림(기본 300000)
max.poll.records=200
max.poll.interval.ms=600000
# session.timeout.ms(기본 45000)는 처리 시간이 아니라 Heartbeat 스레드 기반 생존 감지용이므로
# 처리 지연 대응에는 위 두 값을 조정하고, 이 값은 기본값을 유지
```

### 실무 상태 점검 CLI 예시

```bash
# 1. 토픽 파티션 분포, Leader, ISR 상태 점검 (Under-Replicated Partition 확인)
kafka-topics.sh --bootstrap-server <broker:9092> --describe --topic <topic-name>

# 2. Under-Replicated Partition이 있는 토픽만 빠르게 필터링
kafka-topics.sh --bootstrap-server <broker:9092> --describe --under-replicated-partitions

# 3. Consumer Group별 파티션 단위 Lag(CURRENT-OFFSET vs LOG-END-OFFSET) 확인
kafka-consumer-groups.sh --bootstrap-server <broker:9092> --describe --group <consumer-group-id>
```

---

## 6. 장애 발생 시 확인해야 할 부분

| 장애 징후 | 핵심 모니터링 지표 | 원인 분석 및 점검 방향 |
|---|---|---|
| **Consumer Lag 지속 증가** | `records-lag-max`, 파티션별 Lag 편차 | ① 전체 파티션 Lag 증가: 다운스트림(GCS/DB) 쓰기 지연, Consumer CPU/Memory 부족, GC 정지 확인<br/>② 특정 파티션만 Lag 증가: **Hot Partition(Key Skew)** 또는 특정 Consumer Pod 장애 확인 |
| **반복적인 Consumer Group Rebalancing** | `rebalance-rate-per-hour`, Consumer 로그(`Revoking previously assigned partitions`) | 단일 `poll()` 배치를 처리하는 시간이 `max.poll.interval.ms`를 초과했거나, OOM/네트워크 지연으로 `session.timeout.ms` 내 하트비트 실패. `max.poll.records` 축소 및 `CooperativeStickyAssignor` 적용 검토 |
| **Under-Replicated Partitions(URP) > 0 지속** | `UnderReplicatedPartitions`, `IsrShrinksPerSec` | 특정 브로커의 디스크 I/O 포화, 네트워크 대역폭 병목, JVM GC 지연으로 Follower가 Leader를 따라가지 못해 ISR 축소 진행 중 |
| **Producer 전송 거부 / 타임아웃** | `record-error-rate`, `bufferpool-wait-ratio`, `NotEnoughReplicasException` | ISR이 `min.insync.replicas` 미만으로 축소되었거나, Leader 재선출 지연, 브로커 처리량 한계로 백프레셔(Backpressure)가 Producer 버퍼까지 전파됨 |

---

## 7. 운영 관점에서 주의할 점

1. **GCS 적재 시 작은 파일 문제(Small File Problem) 방지:** Consumer가 이벤트를 몇 건 단위로 너무 자주 GCS에 쓰면 수십만 개의 초소형 파일이 쌓여 GCS Class A 작업 비용이 급증하고, 이후 Cloud Composer가 실행하는 배치 분석 쿼리(BigQuery/Spark 등)의 메타데이터 스캔 성능이 심각하게 저하됩니다. Consumer 버퍼의 **Flush 크기(예: 수십~수백 MB)와 최대 대기 시간(예: 1~5분)**을 균형 있게 설정해야 합니다.
2. **파티션 수는 늘릴 수 있지만 줄일 수 없음:** 파티션을 무작정 크게 잡으면 브로커의 파일 디스크립터, 리더 선출 시간, 메모리 오버헤드와 Rebalancing 비용이 증가합니다. 반면 Key 기반 해시 파티셔닝을 쓰는 토픽에서 나중에 파티션을 늘리면 기존 Key의 파티션 매핑이 바뀌어 순서 보장이 깨지므로, 초기 설계 시 향후 트래픽 성장률을 반영한 신중한 사이징이 필요합니다.
3. **Kubernetes(GKE) 환경에서의 Consumer 오토스케일링:** Consumer Pod의 HPA를 CPU 사용률로만 잡으면 Lag가 쌓여도 네트워크 I/O 대기로 인해 CPU가 낮아 확장이 지연될 수 있습니다. 또한 Consumer 수가 파티션 수를 초과해 스케일아웃되어도 의미가 없으므로 **`maxReplicas <= Partition Count`**로 상한을 맞추고, 잦은 스케일링으로 인한 리밸런싱 폭풍을 막기 위해 `scaleDown.stabilizationWindowSeconds`를 넉넉히 두어야 합니다.
4. **메타데이터 아키텍처 전환(KRaft):** Apache Kafka는 3.3+에서 KRaft(Kafka Raft) 프로덕션 지원을 시작했고 4.0에서는 ZooKeeper 모드가 제거되었습니다. 신규 클러스터 구축이나 업그레이드 계획 시 사용 중인 버전의 공식 마이그레이션 문서를 기준으로 KRaft 아키텍처를 검토해야 합니다.

---

## 8. 핵심 내용 정리

* 대규모 데이터 수집 파이프라인에서 Kafka는 **수집(Producer)과 적재/처리(Consumer·GCS·Composer)를 분리**하는 영속적 완충 계층이며, 순차 디스크 I/O·OS Page Cache·Zero-Copy로 높은 처리량을 달성합니다.
* **`RF=3`, `min.insync.replicas=2`, `acks=all`** 조합은 ISR이 최소 2개 유지되는 동안 현재 ISR 전체(ISR 3개면 3개, 2개면 2개)에 복제된 쓰기 내구성을 확보하기 위한 구성이며, ISR이 1개로 축소되면 `acks=all` 쓰기가 거부되고 Leader 장애 시 일시적인 가용성 저하가 발생할 수 있습니다.
* 운영 장애 분석 시에는 **파티션별 Lag 분포(전체 vs Skew), Rebalancing 빈도(`max.poll.interval.ms`), URP(Under-Replicated Partitions) 및 ISR 변동** 지표를 가장 먼저 확인해야 합니다.


### 연관 게시물

* [Kubernetes Storage 및 CSI: PV, PVC, StorageClass의 동작 관계](/posts/kubernetes-storage-csi/)
* [HPA와 Cluster Autoscaler의 동작 원리 및 연계 시 고려사항](/posts/hpa-and-cluster-autoscaler/)
* [GKE Node Pool 설계와 Spot VM 운영 시 고려사항](/posts/gke-node-pool-spot-vm/)

---

## 9. 공식 레퍼런스

* [Apache Kafka Official Docs — Introduction & Design (Persistence, Efficiency, Zero-Copy)](https://kafka.apache.org/documentation/#design)
* [Apache Kafka Official Docs — Replication & In-Sync Replicas (ISR)](https://kafka.apache.org/documentation/#replication)
* [Apache Kafka Official Docs — Producer & Consumer Configurations](https://kafka.apache.org/documentation/#configuration)
* [Apache Kafka Official Docs — Operations & Monitoring Metrics](https://kafka.apache.org/documentation/#monitoring)
* [Google Cloud Docs — Cloud Storage Best Practices](https://cloud.google.com/storage/docs/best-practices)
* [Google Cloud Docs — Cloud Composer Overview](https://cloud.google.com/composer/docs/concepts/overview)
