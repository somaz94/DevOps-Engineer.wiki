# Kubernetes 심화 면접 질문 및 답변

DevOps 엔지니어를 위한 쿠버네티스 핵심 개념 정리. 상세 내용은 각 링크를 클릭하세요.

<br/>

## 주요 용어 통합 정리

### 아키텍처 & 구성요소

- **kube-apiserver**: 쿠버네티스 API를 제공하는 중앙 서버 — 모든 클러스터 작업의 진입점
- **etcd**: 클러스터 전체 데이터를 저장하는 분산 키-값 저장소 (Raft 합의 알고리즘)
- **kube-scheduler**: Pod를 실행할 최적의 노드를 선택
- **kube-controller-manager**: ReplicaSet, Deployment 등 다양한 컨트롤러 실행
- **kubelet**: 각 노드에서 Pod·컨테이너 상태 관리
- **kube-proxy**: 서비스 추상화 구현 및 네트워크 규칙 관리
- **Container Runtime**: 실제 컨테이너 실행 소프트웨어 (containerd, CRI-O)
- **Leader Election**: 같은 컨트롤러를 여러 개 띄워도 한 번에 하나만 실제로 일하게 하는 방식

### 네트워킹

- **ClusterIP**: 클러스터 내부에서만 접근 가능한 가상 IP (iptables/IPVS 규칙으로만 존재)
- **NodePort**: 각 노드의 특정 포트를 통해 외부에 서비스 노출
- **LoadBalancer**: 클라우드 제공자의 외부 로드밸런서 프로비저닝
- **ExternalTrafficPolicy**: 외부 트래픽 라우팅 방식 (Cluster: 모든 노드, Local: Pod 있는 노드만)
- **CNI**: 컨테이너 네트워크 표준 인터페이스 (Calico, Cilium, Flannel)
- **VXLAN**: Layer 2 프레임을 UDP로 캡슐화하는 오버레이 터널링 프로토콜
- **IPVS**: iptables보다 성능 우수한 Layer 4 로드밸런서 (O(1) 룩업)
- **CoreDNS**: 클러스터 DNS 서버 — Service·Pod DNS 이름 해석
- **NetworkPolicy**: Pod 간 Ingress/Egress 트래픽 제어 리소스
- **Ingress Controller**: HTTP/HTTPS 트래픽 라우팅 수행 (NGINX, Traefik, Istio)

### 스토리지

- **PV (Persistent Volume)**: 클러스터 수준 스토리지 리소스
- **PVC (Persistent Volume Claim)**: 사용자의 스토리지 요청 — PV와 바인딩
- **StorageClass**: 동적 프로비저닝 방식 정의
- **CSI**: 컨테이너 오케스트레이터와 스토리지 시스템 간 표준 인터페이스
- **Retain / Delete**: PVC 삭제 후 PV 보존 여부 (Reclaim Policy)
- **WaitForFirstConsumer**: Pod 스케줄링 시점에 PV 바인딩 (토폴로지 제약 고려)

### 스케줄링 & 리소스 관리

- **Node Affinity**: 노드 레이블 기반 Pod 배치 규칙
- **Taint / Toleration**: 노드에 제약 설정 / Pod에 허용 설정
- **Topology Spread Constraints**: Pod를 토폴로지 도메인에 균등 분산
- **Requests / Limits**: 최소 보장 리소스 / 최대 사용 리소스
- **QoS**: Guaranteed > Burstable > BestEffort (메모리 부족 시 BestEffort부터 종료)
- **HPA**: Pod 수 자동 조정 / **VPA**: 리소스 요청 자동 조정 / **Cluster Autoscaler**: 노드 수 조정
- **PriorityClass / Preemption**: Pod 우선순위 정의 및 낮은 우선순위 Pod 축출
- **Bin-packing**: Pod를 가능한 한 적은 노드에 몰아 배치해 노드 수를 줄이는 전략

### 워크로드 리소스

- **Deployment**: ReplicaSet을 관리하며 선언적 업데이트 제공
- **StatefulSet**: 안정적인 네트워크 ID·PVC를 가진 상태 저장 앱용 컨트롤러
- **DaemonSet**: 모든(또는 특정) 노드에 Pod 1개씩 실행
- **CronJob**: Cron 표현식 기반 주기적 Job 실행
- **RollingUpdate**: maxUnavailable·maxSurge로 무중단 점진적 업데이트
- **Blue-Green / Canary**: 전체 전환 / 일부 트래픽으로 새 버전 테스트
- **maxSurge / maxUnavailable**: 롤아웃 중 목표 replica 수보다 추가로 띄울 Pod 수 / 동시에 내릴 수 있는 Pod 수 — maxSurge는 추가 노드 수요를, maxUnavailable은 롤아웃 속도와 용량 감소 폭을 좌우
- **Pod Readiness Gate**: Pod의 Ready 조건에 외부 판정을 추가하는 필드 — 로드밸런서 등록이 끝나야 Ready로 세어 롤아웃이 구 Pod를 먼저 빼지 않게 함
- **preStop Hook**: 컨테이너에 SIGTERM을 보내기 직전 실행되는 훅 — 로드밸런서가 대상을 빼는 동안 Pod를 살려 둬 종료 중 새 요청이 가지 않게 함
- **terminationGracePeriodSeconds**: 종료 시작부터 SIGKILL까지의 총 유예 시간 — preStop 대기와 앱의 in-flight 정리 시간을 모두 포함해야 함

### 보안 & 인증

- **RBAC**: Role/ClusterRole + RoleBinding으로 권한 제어
- **ServiceAccount**: Pod가 API 서버와 통신하는 인증 자격증명
- **PSS (Pod Security Standards)**: Privileged / Baseline / Restricted 보안 레벨
- **PSA (Pod Security Admission)**: enforce / audit / warn 모드로 PSS 적용
- **Sealed Secrets**: 공개키 암호화로 Secret을 Git에 저장 가능
- **External Secrets Operator**: AWS Secrets Manager·Vault 등 외부 저장소와 동기화
- **IRSA**: EKS에서 ServiceAccount에 IAM Role 부여
- **mTLS**: 양방향 TLS 인증 (Service Mesh)

### 모니터링 & 관측성

- **Liveness Probe**: 컨테이너 정상 실행 여부 (실패 시 재시작)
- **Readiness Probe**: 트래픽 수신 준비 여부 (실패 시 Service에서 제거)
- **Startup Probe**: 앱 시작 여부 (성공 전까지 Liveness 비활성화)
- **Prometheus**: Pull 기반 메트릭 수집·모니터링 — Service Discovery + relabel_configs
- **OpenTelemetry**: 통합 관측성 프레임워크 (Metrics, Logs, Traces)
- **Distributed Tracing**: 마이크로서비스 간 요청 추적 (Jaeger, Zipkin)

### 고급 운영

- **etcd Compaction / Defragmentation**: 오래된 revision 삭제 / 실제 디스크 공간 회수
- **PDB (Pod Disruption Budget)**: 자발적 중단 시 최소 가용 Pod 수 보장
- **Admission Webhook**: Mutating(리소스 수정) / Validating(검증)
- **API Priority and Fairness**: 요청 분류 및 공정 처리
- **Finalizer**: 리소스 삭제 전 정리 작업 보장
- **CRD / Operator**: 커스텀 리소스 타입 정의 / 운영 지식을 코드로 자동화
- **GitOps**: Git을 단일 진실 공급원(SSOT)으로 삼아 선언적으로 배포하고, 컨트롤러가 실제 클러스터 상태를 Git 상태와 계속 일치시키는 운영 모델
- **ArgoCD**: Kubernetes용 선언적 GitOps 컨트롤러 — Application CR이 소스(Git)·목적지(cluster/namespace)·sync 정책을 선언
- **App-of-apps**: root Application이 자식 Application·AppProject를 관리 대상으로 두는 계층형 부트스트랩 패턴 — 대규모·멀티클러스터 GitOps를 한 진입점에서 선언 관리
- **AppProject**: Application 그룹의 권한 경계 — 허용 소스 repo, 배포 목적지, 생성 가능한 리소스 kind(`clusterResourceWhitelist`/`namespaceResourceWhitelist`)를 제한
- **Sync wave**: `argocd.argoproj.io/sync-wave` annotation으로 리소스·Application 배포 순서를 제어
- **Drift**: 선언된 구성과 실제 리소스 상태가 어긋난 상태 — GitOps 동기화 이탈, Karpenter 노드 교체 사유

### 문제 해결

- **ImagePullBackOff / ErrImagePull**: 이미지 pull 실패 상태
- **CrashLoopBackOff**: 컨테이너 반복 실패·재시작
- **OOMKilled**: 메모리 초과로 컨테이너 강제 종료
- **CPU Throttling**: CFS Quota로 인한 CPU 사용 제한
- **Node NotReady**: kubelet 장애·네트워크 파티션 등으로 노드를 쓸 수 없는 상태

<br/>

## Q&A 목록

`개념 N`은 각 페이지의 `### N.` 개념 설명 섹션을, `QN`은 면접 Q&A 번호를 가리킨다. 두 번호 체계는 서로 독립이다.

### 개념 1-3 · Q1-Q10: 기본 개념

쿠버네티스를 사용하는 이유(오케스트레이션, 확장, 고가용성, 자가 치유), Control Plane·Node 구성요소의 역할, 그리고 API Server → etcd → Scheduler → kubelet → Container Runtime으로 이어지는 Pod 생성 전체 흐름을 다룬다. 핵심 개념 면접 Q&A(Q1-Q10) 요약도 함께 정리한다.

→ [상세 보기](KR_K8s_Basics)

---

### 개념 4-5, 11, 13 · Q36-Q40: RBAC · 보안 · Service Account

API Group 구조(Core vs Named), Role/ClusterRole/RoleBinding 기반 RBAC, Secret 관리, Pod 보안 컨텍스트와 Capability, ServiceAccount의 토큰 기반 API 서버 인증을 설명한다. PSS/PSA, NetworkPolicy Egress, IRSA, 이미지 보안 스캔, Sealed Secrets vs External Secrets Operator 등 심화 보안 Q&A(Q36-Q40)를 포함한다.

→ [상세 보기](KR_K8s_RBAC_Security)

---

### 개념 6, 19 · Q11-Q21: 서비스 타입 & 네트워크 심화

Service 타입(ClusterIP/NodePort/LoadBalancer/ExternalName)과 ExternalTrafficPolicy부터, 같은 노드 내 ARP Proxy, VXLAN 캡슐화, iptables vs IPVS, kube-proxy DNAT/SNAT 체인, CoreDNS·ndots, Calico BGP, mTLS, Ingress Controller 비교(NGINX/Traefik/Istio), CNI IPAM, MTU 불일치, NodePort SNAT, Dual-Stack, 외부→Pod 전체 패킷 흐름까지 네트워크 내부 동작을 심층 분석한다.

→ [상세 보기](KR_K8s_Networking)

---

### 개념 7: PV & 스토리지

PV/PVC 바인딩 생명주기, StorageClass 동적 프로비저닝, CSI 드라이버, 접근 모드(RWO/ROX/RWX), Reclaim Policy(Retain/Delete), 볼륨 유형(블록/파일/오브젝트, hostPath/emptyDir)을 다룬다.

→ [상세 보기](KR_K8s_Storage)

---

### 개념 8-10, 12, 14-15 · Q26-Q28: 워크로드 & 스케줄링

HPA/VPA/CA 오토스케일링, Liveness/Readiness/Startup Probe 구성, Affinity/Anti-Affinity/Taint/Toleration 스케줄링, Operator 패턴, CRD 정의, Owner Reference·Finalizer 기반 Garbage Collection을 다룬다. StatefulSet·CronJob·DaemonSet 운영 Q&A를 함께 정리한다.

→ [상세 보기](KR_K8s_Workloads)

---

### 개념 16-18 · Q22-Q25, Q29-Q30, Q51-Q53: 운영 & 배포

Graceful Shutdown(SIGTERM → preStop Hook → terminationGracePeriodSeconds → SIGKILL), imagePullPolicy(Always/IfNotPresent/Never), 배포 전략(RollingUpdate/Recreate)을 설명한다. etcd Compaction·Defragmentation, Control Plane HA, PDB, QoS·OOMKilled, Cluster Autoscaler vs Karpenter, Admission Webhook, API Priority & Fairness 등 인프라 운영 Q&A(Q22-Q25, Q29-Q30)와 ALB + Karpenter 노드 회수, Graceful Shutdown 시간 값 측정, blue-green 배포 503 등 실전 사례 Q&A(Q51-Q53)를 포함한다.

→ [상세 보기](KR_K8s_Operations)

---

### Q31-Q35: 트러블슈팅 실전

CPU Throttling(CFS Quota), DNS 해석 지연(ndots=5), ImagePullBackOff·Private Registry 인증, Node NotReady 복구 절차, PV Terminating 상태 해제 등 현장에서 자주 발생하는 장애를 원인부터 해결까지 단계별로 정리한다. Pod 장애 상태(ImagePullBackOff/CrashLoopBackOff/CreateContainerConfigError/Pending) 종합 정리를 포함한다.

→ [상세 보기](KR_K8s_Troubleshooting)

---

### Q41-Q45: 모니터링 & 관측성

Prometheus Service Discovery·relabel_configs, OpenTelemetry Collector 구성, Kubernetes Events 장기 보관, Metrics Server vs Custom Metrics API 비교, Grafana Dashboard as Code(Jsonnet) 등 클러스터 관측성 확보 전략을 다룬다.

→ [상세 보기](KR_K8s_Monitoring)

---

### Q46-Q50: 고급 스케줄링

Pod Priority·Preemption, Topology Spread Constraints vs Pod Anti-Affinity, Taint Effect(NoSchedule/PreferNoSchedule/NoExecute), Scheduler Profile·Multiple Schedulers, 1000+ 노드 대규모 클러스터 성능 튜닝 포인트를 실무 관점에서 정리한다.

→ [상세 보기](KR_K8s_Scheduling)

---

### Q: App-of-apps 패턴이란? 대규모 GitOps를 어떻게 안전하게 운영하나?

- **App-of-apps 계층**: root → projects → appsets(ApplicationSet) → leaf Applications. sync-wave로 컨트롤플레인(project/appset)을 먼저, leaf를 나중에 부트스트랩한다. 단, ArgoCD v1.8부터 Application kind에는 기본 health 판정이 없어 wave는 적용 순서만 정하고 앞 Application이 Healthy가 되기를 기다리지 않는다. 기다리게 하려면 argocd-cm에 Application health Lua 판정을 다시 넣는다.
- **AppProject 최소권한(least-privilege)**: `clusterResourceWhitelist`/`namespaceResourceWhitelist`를 `*`(전체 허용) 대신 차트가 실제 렌더하는 리소스 kind만 명시한다. 클러스터 스코프는 `Namespace`·`PersistentVolume`만 허용하고 `ClusterRole`/`CRD`는 부여하지 않아 테넌트가 클러스터 스코프 리소스를 만들 수 없게 한다. CRD/ClusterRole/Webhook 설치가 필요한 인프라 전용 프로젝트만 `*/*`로 분리한다. 효과: 영향 범위(blast radius) 축소 + 신규 kind 추가 시 `disallowed-resource` sync 실패로 조기 검출.
- **resource.exclusions**: 컨트롤플레인이 대량 생성하는 리소스(`Endpoints`/`EndpointSlice`/`coordination.k8s.io` Lease/Authz·Authn)를 ArgoCD 추적에서 제외 → 감시 이벤트 수·UI 혼잡·컨트롤러 부하를 줄인다.
- **prune-cascade 안전장치**: 컨트롤플레인 레이어는 `prune: false + selfHeal: true`, leaf Application만 `prune: true`로 분리하여 app-of-apps에서 상위 레이어의 실수가 하위 리소스 대량 삭제로 번지는 것을 차단한다.
- **실무 메모**: 테넌트 앱 프로젝트는 최소권한, 인프라 전용 프로젝트만 광범위 권한으로 분리하는 것이 실무 패턴이다.

<br/>

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/concepts/)
- [etcd 공식 문서](https://etcd.io/docs/)
- [Calico 네트워킹](https://docs.tigera.io/calico/latest/about/)
- [ArgoCD 공식 문서](https://argo-cd.readthedocs.io/)
- [ArgoCD Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [ArgoCD Projects (AppProject)](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [Prometheus 공식 문서](https://prometheus.io/docs/)
