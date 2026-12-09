---
title: "Kubernetes Networking 및 CNI: Pod Network의 동작 원리"
date: 2026-11-16 09:00:00 +0900
categories: [Kubernetes, Networking & Storage]
tags: [kubernetes, networking, cni, kube-proxy, gke]
mermaid: true
math: true
description: "Kubernetes 네트워크 모델 3원칙, Linux Network Namespace와 veth pair, CNI 플러그인 호출 규격, kube-proxy(iptables/nftables/IPVS)와 eBPF 데이터플레인, GKE VPC-native 네트워킹 동작 원리를 분석합니다."
---

> **Scope:** 본 문서는 Kubernetes 공식 네트워킹 문서, CNI 스펙, 그리고 GKE VPC-native / Dataplane V2 공식 가이드를 기반으로 정리한 **기술 연구 + GKE 운영 관점** 문서입니다.
{: .prompt-info }

## 1. 기술을 이해해야 하는 이유

Kubernetes에서 네트워크 이슈는 단순 연결 실패를 넘어 **Pod 생성 지연(`ContainerCreating`), 특정 노드 간 간헐적 타임아웃, Service 로드밸런싱 불균형, 대규모 클러스터에서의 IP 주소 고갈** 같은 형태로 나타납니다.

특히 GCP의 GKE를 운영할 때는 **VPC-native(Alias IP) 클러스터의 서브넷 Secondary IP 범위 설계**가 클러스터 확장 한계를 직접 결정합니다. 리눅스 커널 수준의 `veth`/라우팅과 CNI 플러그인의 역할을 이해해야 IP 고갈이나 패킷 드롭 상황에서 정확한 진단이 가능합니다.

---

## 2. 전체 아키텍처 및 구성 요소

Kubernetes는 특정 네트워크 구현을 강제하지 않고, 모든 클러스터가 충족해야 하는 **네트워크 모델(Network Model)**만 규정합니다.

### Kubernetes 네트워크 모델의 핵심 원칙
1. 모든 Pod는 고유한 IP 주소를 가지며, **NAT 없이** 다른 노드의 모든 Pod와 통신할 수 있어야 합니다.
2. 노드의 에이전트(예: `kubelet`, 시스템 데몬)는 해당 노드의 모든 Pod와 통신할 수 있어야 합니다.
3. Pod가 스스로 인식하는 IP는 다른 Pod가 바라보는 해당 Pod의 IP와 동일해야 합니다.

이 요구사항을 실제로 구현하는 계층이 **CNI(Container Network Interface) 플러그인**과 **Service 라우팅 계층(`kube-proxy` 또는 eBPF)**입니다.

```mermaid
flowchart TB
    subgraph NodeA["Worker Node A (10.0.1.10)"]
        subgraph Pod1["Pod 1 (NetNS: 10.4.0.11)"]
            ETH1["eth0 (10.4.0.11)"]
        end
        subgraph Pod2["Pod 2 (NetNS: 10.4.0.12)"]
            ETH2["eth0 (10.4.0.12)"]
        end
        VETH1["vethA"]
        VETH2["vethB"]
        ROOTA["Root NetNS (Bridge / Route Table / eBPF)"]
        NIC_A["Node NIC (ens4)"]

        ETH1 <--> VETH1
        ETH2 <--> VETH2
        VETH1 <--> ROOTA
        VETH2 <--> ROOTA
        ROOTA <--> NIC_A
    end

    subgraph NodeB["Worker Node B (10.0.1.11)"]
        NIC_B["Node NIC (ens4)"]
        ROOTB["Root NetNS (Bridge / Route Table / eBPF)"]
        VETH3["vethC"]
        subgraph Pod3["Pod 3 (NetNS: 10.4.1.15)"]
            ETH3["eth0 (10.4.1.15)"]
        end

        NIC_B <--> ROOTB
        ROOTB <--> VETH3
        VETH3 <--> ETH3
    end

    NIC_A <-->|"Underlay VPC Routing (Alias IP) or Overlay (VXLAN/Geneve)"| NIC_B
```

---

## 3. 내부 동작 원리

### Linux Network Namespace와 `veth` Pair

리눅스 커널에서 Pod의 격리된 네트워크 스택은 **Network Namespace**로 구현됩니다.
* Pod Sandbox가 생성될 때 새로운 Network Namespace가 만들어지고, 가상 이더넷 케이블 쌍인 **`veth` pair**가 생성됩니다.
* 한쪽 끝(`eth0`)은 Pod의 Network Namespace 내부로 이동해 Pod IP를 부여받습니다.
* 반대쪽 끝(`vethXXXX`)은 호스트의 Root Network Namespace에 남아 가상 브리지(`cbr0` 등)에 연결되거나 호스트 라우팅 테이블·eBPF 프로그램에 직접 연결됩니다.

### CNI 플러그인 호출 규격 (`ADD` / `DEL` / `CHECK`)

CNI는 컨테이너 런타임(CRI)과 네트워크 플러그인 사이의 표준 인터페이스입니다. `containerd`는 `/etc/cni/net.d/`의 설정 파일과 `/opt/cni/bin/`의 바이너리를 이용해 CNI 플러그인을 호출합니다.

* **`ADD`:** `RunPodSandbox` 시 호출. IPAM(IP Address Management) 모듈에서 IP를 할당하고, `veth` 생성 및 라우트/네트워크 정책 설정 후 할당된 IP 정보를 JSON으로 반환합니다.
* **`DEL`:** Pod 삭제 시 호출. 할당된 IP를 IPAM 풀에 반환하고 `veth` 및 관련 규칙을 정리합니다.
* **`CHECK`:** 네트워크 상태가 예상대로 구성되어 있는지 검증합니다.

### 노드 간(Cross-Node) 통신 방식: Overlay vs Underlay(VPC-native)

| 방식 | 대표 구현 | 동작 원리 | 장단점 |
|---|---|---|---|
| **Overlay (Encapsulation)** | Flannel(VXLAN), Calico(VXLAN/IPIP), Cilium(Geneve) | Pod 패킷을 노드 IP 기반의 외부 패킷으로 캡슐화해 전송 | 하부 네트워크가 Pod CIDR을 몰라도 동작. 단, 캡슐화/역캡슐화 CPU 오버헤드 및 MTU 감소 발생 |
| **Underlay / Cloud Native Routing** | **GKE VPC-native (Alias IP)**, AWS VPC CNI, Calico BGP | 클라우드 VPC 자체가 Pod IP 대역을 라우팅 가능한 IP로 직접 인지 | 캡슐화 오버헤드 없음, 클라우드 방화벽·로드밸런서(NEG)가 Pod IP로 직접 트래픽 전달 가능. 단, VPC IP 대역 계획이 중요 |

> **GKE VPC-native 및 Dataplane V2:** GKE의 기본 모드인 VPC-native 클러스터는 VPC 서브넷의 **Secondary IP Range**를 노드별 Pod CIDR(기본 `/24`, 노드당 최대 110 Pod 기준 256 IP 할당)로 Alias IP 형태로 배정합니다. 여기에 **GKE Dataplane V2**를 활성화하면 Cilium 기반 eBPF 데이터플레인이 `kube-proxy`와 NetworkPolicy 처리를 커널 레벨에서 직접 수행합니다.
{: .prompt-info }

### Service 추상화와 `kube-proxy` (iptables / nftables / IPVS) 및 eBPF 데이터플레인

Pod IP는 재시작·스케일링에 따라 수시로 바뀌므로, 안정적인 진입점으로 **Service(ClusterIP)**를 사용합니다. ClusterIP는 실제 인터페이스에 바인딩된 IP가 아니라 **가상 IP(VIP)**입니다.

1. `EndpointSlice Controller`가 Service의 Label Selector와 일치하고 `Ready` 상태인 Pod IP 목록을 `EndpointSlice` 오브젝트로 유지합니다.
2. 각 노드의 `kube-proxy`(또는 kube-proxy를 대체하는 eBPF 에이전트)가 Service와 EndpointSlice를 Watch하며 노드의 패킷 변환 규칙을 갱신합니다. Linux에서 kube-proxy 모드는 `iptables`(기본값), `nftables`, `ipvs` 세 가지입니다.
   * **iptables 모드:** 패킷이 목적지 ClusterIP로 향하면 `PREROUTING`/`OUTPUT` 체인의 DNAT 규칙을 순차 평가해 랜덤 확률로 특정 Pod IP로 목적지 주소를 변환합니다. Service 수가 수천 개 이상으로 늘어나면 선형 탐색($O(N)$) 비용이 커집니다.
   * **nftables 모드 (v1.33 GA, 커널 5.13 이상):** iptables의 후속 API인 `nftables`로 규칙을 구성합니다. 엔드포인트 변경을 iptables 모드보다 빠르고 효율적으로 반영하고, 수만 개 Service 규모의 클러스터에서는 커널의 패킷 처리도 더 효율적입니다. Kubernetes는 향후 기본값을 nftables로 바꿀 예정이라고 안내합니다.
   * **IPVS 모드 (v1.35부터 Deprecated):** 커널의 해시 테이블 기반 L4 로드밸런서를 사용해 $O(1)$로 룩업하고 Round-Robin, Least Connections 등의 알고리즘을 지원하지만, v1.40부터 기본 비활성화, v1.43에서 제거될 예정이므로 신규 구성에는 권장되지 않습니다.
3. **kube-proxy 대체 데이터플레인 (Cilium / GKE Dataplane V2):** kube-proxy의 한 모드가 아니라 kube-proxy를 대신하는 별도 구현입니다. 소켓 연결(`connect()`) 시점에 eBPF 맵을 조회해 목적지 주소를 Pod IP로 바로 바꾸는 소켓 레벨 로드밸런싱을 사용하므로 `iptables` 체인 순회 비용이 없고, 연결 추적도 커널 `nf_conntrack` 대신 자체 eBPF CT 맵을 사용합니다.

---

## 4. 실제 요청이 처리되는 과정

Node A의 Pod 1(`10.4.0.11`)이 `http://api-svc:80`으로 요청을 보내 Node B의 Pod 3(`10.4.1.15:8080`)에 도달하는 패킷 흐름입니다.

```mermaid
sequenceDiagram
    participant P1 as Pod 1 (10.4.0.11)
    participant DNS as CoreDNS / kube-dns
    participant KP as Node A kube-proxy (iptables / nftables)
    participant VPC as VPC Network (Underlay)
    participant P3 as Pod 3 (10.4.1.15)

    P1->>DNS: DNS Query: api-svc.ns.svc.cluster.local
    DNS-->>P1: ClusterIP (10.96.10.20)
    P1->>KP: TCP SYN (Src: 10.4.0.11 -> Dst: 10.96.10.20:80)
    KP->>KP: DNAT via EndpointSlice (10.96.10.20:80 -> 10.4.1.15:8080)<br/>Record conntrack entry
    KP->>VPC: Route Packet (Dst: 10.4.1.15 -> Node B Alias IP Range)
    VPC->>P3: Deliver TCP SYN to Node B -> veth -> Pod 3 eth0
    P3-->>KP: TCP SYN-ACK (Src: 10.4.1.15 -> Dst: 10.4.0.11)
    KP->>KP: Reverse NAT via conntrack (Src: 10.96.10.20:80)
    KP-->>P1: Deliver TCP SYN-ACK
```

응답 패킷이 Pod 1로 돌아올 때 Linux 커널의 **`conntrack`(Connection Tracking)** 테이블을 참조해 출발지 IP를 다시 ClusterIP로 복원(Reverse NAT)해야 Pod 1의 TCP 스택이 정상 세션으로 인식합니다.

> 위 흐름과 아래 `nf_conntrack` 점검 항목은 **kube-proxy(netfilter 기반) 노드** 기준입니다. Cilium·GKE Dataplane V2 같은 eBPF 데이터플레인에서 소켓 레벨 변환이 적용되는 경로는 패킷 단위 DNAT·Reverse NAT 단계가 생략되고, 연결 추적도 eBPF CT 맵에서 이뤄지므로 Cilium 측 지표로 점검합니다.

---

## 5. 주요 설정 및 구성 예시

### Service와 NetworkPolicy 구성 예시

```yaml
apiVersion: v1
kind: Service
metadata:
  name: collector-api
  namespace: data-pipeline
spec:
  type: ClusterIP
  selector:
    app: collector-api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-collector
  namespace: data-pipeline
spec:
  podSelector:
    matchLabels:
      app: collector-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-gateway
      ports:
        - protocol: TCP
          port: 8080
```

### 노드 및 클러스터 네트워크 상태 점검 명령어

```bash
# 1. Service에 매핑된 실제 Ready Pod IP(EndpointSlice) 확인
kubectl get endpointslices -n data-pipeline -l kubernetes.io/service-name=collector-api

# 2. 각 노드에 할당된 Pod CIDR 확인
kubectl get nodes -o custom-columns=NAME:.metadata.name,POD_CIDR:.spec.podCIDR

# 3. DNS 해석 및 Service 연결 테스트 (임시 진단 Pod)
kubectl run net-debug --rm -i --tty --image=nicolaka/netshoot -- \
  dig +short collector-api.data-pipeline.svc.cluster.local

# 4. (노드 접근 가능 시) CNI 설정 및 conntrack 테이블 사용량 확인
# ls /etc/cni/net.d/
# sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

---

## 6. 장애 발생 시 확인해야 할 부분

1. **Pod가 `ContainerCreating`에서 멈추고 `FailedCreatePodSandBox` 발생:**
   * 노드의 Pod IP 풀(Secondary CIDR)이 고갈되었거나, CNI 데몬셋(예: `anetd`, `calico-node`)이 `NotReady` 상태일 가능성이 높습니다. ([ContainerCreating Troubleshooting](/posts/troubleshooting-container-creating/) 참고)
2. **Service 호출 시 `Connection Refused` 또는 타임아웃:**
   * 먼저 `kubectl get endpointslices`로 대상 Pod IP가 실제로 등록되어 있는지 확인합니다. 비어 있다면 Service의 `selector` 오타 또는 Pod의 `readinessProbe` 실패가 원인입니다.
   * Endpoint는 정상인데 통신이 차단된다면 `NetworkPolicy` 적용 여부를 확인합니다.
3. **고트래픽 환경에서의 간헐적 DNS 타임아웃 또는 패킷 드롭:**
   * kube-proxy 노드라면 리눅스 `conntrack` 테이블 포화(`nf_conntrack: table full, dropping packet`) 여부를 노드 메트릭/커널 로그로 확인합니다. eBPF 데이터플레인이라면 eBPF CT 맵 사용량을 함께 봅니다.
   * 짧은 수명의 UDP DNS 질의가 많다면 **NodeLocal DNSCache** 도입 및 `ndots:5`로 인한 불필요한 search domain 질의 폭증을 점검해야 합니다.

---

## 7. 운영 관점에서 주의할 점

* **GKE Pod CIDR 사이징은 초기 설계가 결정적입니다:** GKE VPC-native에서 기본 노드당 `max-pods-per-node`가 110이면 노드당 `/24`(256 IP)를 예약합니다. 클러스터 생성 시 Secondary Pod IP 대역이 너무 작으면(예: `/20` = `/24` 16개), 노드 수가 16개를 넘는 순간 클러스터 오토스케일링 자체가 차단됩니다. 대규모 트래픽 환경에서는 노드 풀별 `max-pods-per-node` 조정과 넉넉한 Secondary CIDR(또는 Discontinuous Multi-Pod CIDR) 설계가 필수입니다.
* **VPC-native + Container-native Load Balancing(NEG):** GKE에서 Ingress/Gateway와 NEG(Network Endpoint Group)를 사용하면 클라우드 로드밸런서가 노드 kube-proxy의 불필요한 추가 홉(Extra Hop)을 거치지 않고 Pod IP로 직접 트래픽을 전달해 지연 시간과 네트워크 비용을 줄일 수 있습니다.
* **`externalTrafficPolicy: Local` 트레이드오프:** LoadBalancer Service에서 클라이언트 원본 IP를 보존하고 노드 간 불필요한 홉을 없애기 위해 `Local`을 쓰면, 해당 노드에 Pod가 없을 때 트래픽이 드롭되지 않도록 헬스체크가 정확히 동작해야 하며 Pod 배치 불균형 시 트래픽 쏠림이 생길 수 있습니다.

---

## 8. 핵심 내용 정리

* Kubernetes 네트워킹은 **모든 Pod에 NAT 없이 통신 가능한 고유 IP 부여**를 전제로 하며, CNI 플러그인이 `veth` pair·Network Namespace·IPAM을 통해 이를 구현합니다.
* Service의 ClusterIP는 가상 IP이며, `EndpointSlice`를 기반으로 `kube-proxy`(iptables/nftables/IPVS)가 DNAT과 `conntrack`으로, 또는 kube-proxy를 대체하는 **eBPF 데이터플레인(Cilium / GKE Dataplane V2)**이 소켓 레벨 주소 변환으로 트래픽을 실제 Pod IP로 전달합니다.
* GKE 운영 시에는 **VPC-native Secondary IP 대역(노드당 Pod CIDR 크기)**, `conntrack` 한계, DNS 질의 부하(NodeLocal DNSCache)를 핵심 모니터링 지표로 관리해야 합니다.


### 연관 게시물

* [ContainerCreating Troubleshooting: Pod가 생성 단계에서 멈추는 원인과 분석 방법](/posts/troubleshooting-container-creating/)
* [GCP와 AWS 네트워크 아키텍처 비교: VPC, Routing, NAT, Load Balancing](/posts/gcp-vs-aws-network-architecture/)

---

## 9. 공식 레퍼런스

* [Kubernetes Official Docs — Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
* [Kubernetes Official Docs — Service & EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/service/)
* [Kubernetes Official Docs — Network Plugins (CNI)](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
* [Google Cloud Docs — GKE VPC-native Clusters](https://cloud.google.com/kubernetes-engine/docs/concepts/alias-ips)
* [Google Cloud Docs — About GKE Dataplane V2](https://cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2)
