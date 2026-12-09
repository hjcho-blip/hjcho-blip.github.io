---
title: "Kubernetes Storage 및 CSI: PV, PVC, StorageClass의 동작 관계"
date: 2026-11-19 09:00:00 +0900
categories: [Kubernetes, Networking & Storage]
tags: [kubernetes, storage, csi, pv, pvc]
mermaid: true
description: "PV, PVC, StorageClass의 추상화 구조, ReadWriteOnce(RWO) 등 Access Mode의 정확한 의미, WaitForFirstConsumer 바인딩 모드, 그리고 CSI Controller Plugin과 Node Plugin의 협력 구조를 정리합니다."
---

> **Scope:** 본 문서는 Kubernetes Storage 공식 문서와 CSI(Container Storage Interface) 아키텍처 스펙을 기반으로 정리한 **기술 연구(Architecture Study)** 노트입니다. Stateful 워크로드(예: Kafka Broker 등)나 영구 볼륨 장애 분석의 기반이 되는 내부 동작을 다룹니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

컨테이너 파일시스템은 임시적(Ephemeral)입니다. 컨테이너가 재시작되거나 다른 노드로 재스케줄링되면 내부 로컬 디스크의 데이터는 사라집니다. 따라서 데이터베이스, 메시지 브로커(Kafka), 상태 저장형 배치 워크로드를 운영하려면 스토리지 수명주기를 Pod 수명주기와 분리해야 합니다.

스토리지 장애는 주로 **Pod가 다른 AZ(가용 영역)에 스케줄링되어 디스크 Attach가 실패**하거나, **이전 노드에서 Detach가 완료되지 않아 `Multi-Attach error`가 발생**하는 형태로 나타납니다. `PV`/`PVC`/`StorageClass`와 **CSI 드라이버의 Control Plane·Node Plane 분리 구조**, 그리고 `ReadWriteOnce(RWO)` 같은 Access Mode의 정확한 동작 경계를 이해해야 이러한 장애를 안전하게 해결할 수 있습니다.

---

## 2. 전체 아키텍처 및 구성 요소

Kubernetes 스토리지 계층은 **사용자의 요청(PVC)**과 **인프라의 실제 디스크(PV)**를 분리하고, **StorageClass**를 통해 동적 프로비저닝 정책을 선언합니다.

```mermaid
flowchart TB
    SC["StorageClass<br/>(provisioner, parameters, volumeBindingMode)"]
    PVC["PersistentVolumeClaim (PVC)<br/>Namespace-scoped Request"]
    PV["PersistentVolume (PV)<br/>Cluster-scoped Resource"]
    VA["VolumeAttachment<br/>Node <-> PV Attach State"]

    PVC -->|"References"| SC
    PVC <-->|"1:1 Bound"| PV
    PV --> VA

    subgraph CSICP["CSI Controller Plugin (Deployment)"]
        EP["external-provisioner<br/>(CreateVolume / DeleteVolume)"]
        EA["external-attacher<br/>(ControllerPublishVolume)"]
        ER["external-resizer<br/>(ControllerExpandVolume)"]
    end

    subgraph CSINODE["CSI Node Plugin (DaemonSet on each Worker Node)"]
        NP["CSI Node Driver<br/>(NodeStageVolume / NodePublishVolume)"]
        KL["kubelet VolumeManager"]
    end

    CSICP -->|"Cloud Storage API<br/>(GCP PD / AWS EBS)"| CLOUD["Cloud Block Storage"]
    KL -->|"CSI gRPC (Unix Socket)"| NP
    NP -->|"Format & Bind Mount"| POD["Pod MountPath (/var/lib/data)"]
```

| 오브젝트 / 컴포넌트 | 범위 | 역할 |
|---|---|---|
| **StorageClass** | Cluster | 스토리지 유형(예: `pd-balanced`, `pd-ssd`, `gp3`), Reclaim Policy, Volume Binding Mode, 사용할 CSI Provisioner 정의 |
| **PersistentVolumeClaim (PVC)** | Namespace | 워크로드가 필요한 스토리지 크기(`storage`), 접근 모드(`ReadWriteOnce` 등), StorageClass를 선언하는 요청서 |
| **PersistentVolume (PV)** | Cluster | 실제 물리/클라우드 디스크를 추상화한 리소스. PVC와 1:1로 바인딩됨 |
| **VolumeAttachment** | Cluster | 특정 PV가 어느 노드에 Attach되어야 하는지 추적하는 오브젝트 (`attachdetach-controller` 생성) |
| **CSI Controller Plugin** | Deployment | 클라우드 API를 호출해 디스크 생성/삭제/노드 Attach·Detach/용량 확장 수행 |
| **CSI Node Plugin** | DaemonSet | 노드 측 볼륨 마운트 수행(`NodePublishVolume`, 드라이버가 `STAGE_UNSTAGE_VOLUME`을 지원할 경우 `NodeStageVolume` 선행) |

---

## 3. 내부 동작 원리

### 정적 프로비저닝 vs 동적 프로비저닝

* **정적 프로비저닝(Static):** 관리자가 미리 클라우드 디스크와 PV 오브젝트를 생성해 두고, PVC가 조건에 맞는 기존 PV에 바인딩됩니다.
* **동적 프로비저닝(Dynamic):** 사용자가 `storageClassName`을 지정해 PVC를 생성하면, CSI의 `external-provisioner` 사이드카가 PVC 생성을 감지해 클라우드 API(`CreateVolume`)로 디스크를 즉시 생성하고 PV를 자동으로 만들어 바인딩합니다.

### Access Modes의 정확한 이해: `ReadWriteOnce(RWO)` vs `ReadWriteOncePod(RWOP)` vs `ReadWriteMany(RWX)`

운영 현장에서 `ReadWriteOnce(RWO)`를 "단일 Pod만 접근할 수 있는 모드"로 오해하는 경우가 많지만, Kubernetes 공식 스펙상 Access Mode의 기본 단위는 **Pod가 아니라 Node**입니다.

| Access Mode | 약어 | 공식 동작 의미 | 대표 스토리지 유형 및 비고 |
|---|---|---|---|
| **ReadWriteOnce** | `RWO` | **단일 Node**에서 읽기/쓰기(Read-Write)로 마운트 가능 | GCP Persistent Disk, AWS EBS 등 블록 스토리지. **동일 Node에 배치된 여러 Pod가 같은 RWO 볼륨을 공유 마운트하는 것은 가능할 수 있음** |
| **ReadWriteOncePod** | `RWOP` | 클러스터 전체에서 **단일 Pod**만 읽기/쓰기로 마운트 가능 | Kubernetes 1.29 GA. CSI 드라이버가 `SINGLE_NODE_SINGLE_WRITER` 기능을 지원해야 사용 가능 |
| **ReadOnlyMany** | `ROX` | 여러 Node에서 동시에 읽기 전용(Read-Only) 마운트 가능 | 읽기 전용 공유 디스크, NFS 등 |
| **ReadWriteMany** | `RWX` | **여러 Node**에서 동시에 읽기/쓰기(Read-Write) 마운트 가능 | GCP Filestore, AWS EFS, NFS 등 분산 파일 스토리지 계열 |

* **RWO에서 주의할 경계:**
  * **단일 Node 기준 Read-Write 마운트:** `ReadWriteOnce(RWO)`는 단일 Node에서 Read-Write로 마운트할 수 있음을 의미하며, **동일 Node에 배치된 복수 Pod가 같은 볼륨을 공유하는 것이 가능할 수 있습니다.**
  * **Access Mode의 강제 범위 한계:** Kubernetes 공식 문서에 따르면 Access Mode는 PV/PVC 매칭 및 일부 마운트 위치 제약에 사용되지만, **마운트 이후의 쓰기 보호를 Access Mode 자체가 강제하지는 않습니다.** 다른 Node에서의 동시 접근 제한 역시 **스토리지 백엔드와 CSI Driver의 실제 동작에 함께 의존**합니다.
  * **동시 쓰기 및 데이터 정합성 미보장:** Access Mode만으로 애플리케이션의 동시 쓰기 제어나 데이터 정합성을 보장하지 않습니다. 동일 Node의 복수 Pod가 하나의 RWO 볼륨에 동시 접근하는 구조라면 애플리케이션 레벨의 락(Lock) 또는 분산 정합성 설계를 별도로 검토해야 합니다.

### `volumeBindingMode`: `Immediate` vs `WaitForFirstConsumer`

멀티 AZ(Multi-Zone) 클러스터에서 가장 중요한 설정 중 하나가 `volumeBindingMode`입니다.

* **`Immediate`:** PVC가 생성되자마자 Pod가 어디에 스케줄링될지 알지 못한 상태에서 임의의 AZ에 디스크를 먼저 생성합니다. 이후 Pod가 다른 AZ의 노드에 스케줄링되어야 할 경우 **Zonal Disk(예: GCP Zonal PD, AWS EBS)는 타 AZ 노드에 Attach할 수 없어 스케줄링 실패**가 발생합니다.
* **`WaitForFirstConsumer` (권장):** PVC 생성 시점에 디스크를 만들지 않고, 해당 PVC를 사용하는 **첫 번째 Pod가 Scheduler에 의해 특정 노드(AZ)에 배치될 때까지 바인딩을 지연**합니다. Scheduler가 노드 토폴로지(AZ)를 확정한 뒤 그 AZ에 맞춰 디스크를 프로비저닝하므로 토폴로지 불일치를 근본적으로 방지합니다.

### CSI의 노드 마운트 단계: `NodeStageVolume` (조건부) → `NodePublishVolume`

노드 측 마운트 과정은 **모든 CSI 드라이버가 반드시 2단계로 수행하는 것은 아닙니다.** CSI 스펙에서 `NodeStageVolume`은 드라이버의 Node Service가 **`STAGE_UNSTAGE_VOLUME` 기능(Capability)을 지원하는 경우**에 사용하는 단계입니다(예: GCP Persistent Disk, AWS EBS 등 블록 디바이스 포맷과 전역 마운트가 필요한 드라이버).

1. **`NodeStageVolume` (`STAGE_UNSTAGE_VOLUME` 지원 드라이버):** 노드에 Attach된 블록 디바이스(예: `/dev/sdb`)에 파일시스템이 없다면 포맷(ext4/xfs)하고, 노드의 전역 스테이징 경로(`/var/lib/kubelet/plugins/kubernetes.io/csi/.../globalmount`)에 마운트합니다.
2. **`NodePublishVolume` (필수 마운트 단계):** 스테이징 경로를 실제 Pod의 볼륨 경로(`/var/lib/kubelet/pods/<pod-uid>/volumes/...`)로 **Bind Mount**합니다. (`STAGE_UNSTAGE_VOLUME`을 지원하지 않는 드라이버는 `NodeStageVolume` 없이 `NodePublishVolume`만으로 볼륨을 직접 마운트할 수 있습니다.)

`STAGE_UNSTAGE_VOLUME`을 지원하는 드라이버에서는 이 2단계 분리 덕분에 동일 노드의 여러 Pod가 같은 볼륨을 마운트할 때도 디바이스 포맷·글로벌 마운트는 한 번만 수행하고 Bind Mount만 안전하게 반복할 수 있습니다.

---

## 4. 실제 요청이 처리되는 과정

`WaitForFirstConsumer`가 적용된 StorageClass에서 PVC와 Pod가 생성되어 볼륨이 마운트되기까지의 전체 흐름입니다.

```mermaid
sequenceDiagram
    participant API as kube-apiserver
    participant SCHED as kube-scheduler
    participant PROV as CSI external-provisioner
    participant ATT as attachdetach-controller & external-attacher
    participant K as kubelet & CSI Node Plugin
    participant CLOUD as Cloud API (GCP PD / AWS EBS)

    Note over API: PVC Created (Pending, WaitForFirstConsumer)
    Note over API: Pod Created referencing PVC
    SCHED->>SCHED: Select Node-A (Zone: asia-northeast3-a)
    SCHED->>API: Annotate PVC (volume.kubernetes.io/selected-node: Node-A)
    PROV->>CLOUD: CreateVolume (Zone: asia-northeast3-a)
    CLOUD-->>PROV: Disk Created (volumeHandle)
    PROV->>API: Create PV & Bind to PVC
    SCHED->>API: Bind Pod to Node-A
    ATT->>API: Create VolumeAttachment (PV -> Node-A)
    ATT->>CLOUD: ControllerPublishVolume (Attach Disk to Node-A VM)
    CLOUD-->>ATT: Attached
    K->>K: Wait for VolumeAttachment.status.attached == true
    K->>K: NodeStageVolume (If STAGE_UNSTAGE_VOLUME Supported)
    K->>K: NodePublishVolume (Bind Mount to Pod Path)
    Note over K: Start Container with Mounted Volume
```

---

## 5. 주요 설정 및 구성 예시

GKE의 Compute Engine Persistent Disk CSI 드라이버(`pd.csi.storage.gke.io`) 기준 StorageClass와 PVC 예시입니다.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd-retain
provisioner: pd.csi.storage.gke.io
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
parameters:
  type: pd-ssd
  replication-type: none
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: broker-data-0
  namespace: data-pipeline
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd-retain
  resources:
    requests:
      storage: 100Gi
```

* **`reclaimPolicy: Retain`:** 운영 데이터를 담는 스토리지는 PVC가 실수로 삭제되더라도 클라우드 디스크가 즉시 파기(`Delete`)되지 않도록 `Retain` 정책을 신중히 검토합니다.
* **`allowVolumeExpansion: true`:** 디스크 용량이 부족할 때 PVC의 `spec.resources.requests.storage` 값을 올려 온라인 확장(`ControllerExpandVolume` + `NodeExpandVolume`)을 수행할 수 있게 합니다. (축소는 대부분의 블록 스토리지에서 지원하지 않습니다.)

---

## 6. 장애 발생 시 확인해야 할 부분

```bash
# 1. PVC 및 PV 바인딩 상태 확인
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>

# 2. 노드 Attach 상태(VolumeAttachment) 확인 — Attach 지연/충돌 진단의 핵심
kubectl get volumeattachments
kubectl describe volumeattachment <va-name>

# 3. CSI 컨트롤러 / 노드 드라이버 Pod 상태 확인 (GKE 환경에서 레이블은 버전에 따라 다를 수 있음)
kubectl get pods -n kube-system | grep -iE "pdcsi|csi"
```

| 장애 증상 / 이벤트 | 원인 계층 | 점검 및 조치 방향 |
|---|---|---|
| PVC가 계속 `Pending` (`WaitForFirstConsumer`) | 정상 대기 또는 Pod 미스케줄링 | 소비하는 Pod의 `kubectl describe pod`에서 `FailedScheduling` 원인 확인 |
| `Multi-Attach error for volume "pvc-..."` | `attachdetach-controller` / `RWO` 노드 충돌 | `ReadWriteOnce` 디스크가 아직 이전 노드에서 Detach되지 않았는데 새 Pod가 **다른 노드**에 배치됨. `Deployment`의 `RollingUpdate` 전략 대신 `Recreate` 사용 또는 `StatefulSet` 전환, 비정상 종료 노드 상태 확인 |
| `AttachVolume.Attach failed` / `MountVolume.MountDevice failed` | CSI Attacher 또는 Node Plugin | 클라우드 디스크 쿼터(Quota) 초과, 노드의 최대 Attach 가능 디스크 수 제한 도달, 파일시스템 손상 여부 확인 |

---

## 7. 운영 관점에서 주의할 점

1. **Deployment + RWO PVC 조합의 위험성:** `Deployment`의 기본 업데이트 전략인 `RollingUpdate`는 기존 Pod가 종료되기 전에 새 Pod를 먼저 띄우려 합니다. 이때 `ReadWriteOnce`(단일 노드 읽기/쓰기) PVC를 연결해 두면 새 Pod가 **다른 노드**에 배치되는 순간 `Multi-Attach` 데드락에 빠집니다. 영구 볼륨이 필요한 워크로드는 `StatefulSet`을 사용하거나, 불가피하게 Deployment를 쓸 경우 `strategy.type: Recreate`를 명시해야 합니다.
2. **Zonal vs Regional Persistent Disk 트레이드오프:** GKE에서 Regional PD(`replication-type: regional-pd`)는 2개 AZ 간 동기 복제를 제공해 AZ 장애 시 페일오버가 가능하지만, 쓰기 지연 시간과 스토리지 비용이 증가합니다. 반면 Kafka처럼 애플리케이션 레벨에서 자체 복제(Replication Factor ≥ 3)를 수행하는 분산 시스템은 **Zonal Disk + Pod Anti-Affinity(AZ 분산)** 조합이 성능과 비용 측면에서 일반적으로 더 합리적입니다.
3. **디스크 용량 모니터링과 사전 확장:** 영구 디스크가 100% 가득 차면 프로세스가 크래시할 뿐 아니라 메타데이터 기록 실패로 정상 복구 자체가 어려워질 수 있습니다. `kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes` 지표에 75~80% 경고 알람을 반드시 설정해야 합니다.

---

## 8. 핵심 내용 정리

* Kubernetes 스토리지는 **PVC(요청) — PV(실제 자원) — StorageClass(동적 생성 정책)**로 추상화되며, 실제 벤더 작업은 **CSI Controller Plugin(생성·Attach)**과 **CSI Node Plugin(포맷·마운트)**이 분담합니다.
* **`ReadWriteOnce(RWO)`는 단일 Node 기준의 Read-Write 마운트 모드**로 동일 Node 내 복수 Pod 공유가 가능할 수 있습니다. 타 Node 동시 접근 제한은 스토리지 백엔드와 CSI 드라이버 동작에 함께 의존하며, Access Mode만으로 애플리케이션의 동시 쓰기나 데이터 정합성이 보장되지 않습니다.
* 멀티 AZ 환경에서는 디스크와 Pod의 AZ 불일치를 막기 위해 **`volumeBindingMode: WaitForFirstConsumer`** 설정이 표준이며, 장애 시 `VolumeAttachment` 오브젝트로 Attach/Mount 단계를 즉시 분리할 수 있습니다.


### 연관 게시물

* [ContainerCreating Troubleshooting: Pod가 생성 단계에서 멈추는 원인과 분석 방법](/posts/troubleshooting-container-creating/)
* [Kafka 기반 대규모 데이터 수집 아키텍처와 운영 포인트](/posts/kafka-large-scale-data-ingestion/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Persistent Volumes (Access Modes)](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)
* [Kubernetes Official Docs — Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
* [Kubernetes Official Docs — Container Storage Interface (CSI)](https://kubernetes.io/docs/concepts/storage/volumes/#csi)
* [Google Cloud Docs — Use the Compute Engine Persistent Disk CSI Driver](https://cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/gce-pd-csi-driver)
