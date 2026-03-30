# Kubernetes 심화 면접 질문 및 답변

<br/>

## 주요 용어 통합 정리

<br/>

### 아키텍처 & 구성요소

#### Control Plane
- **kube-apiserver**: 쿠버네티스 API를 제공하는 컴포넌트로, 모든 클러스터 작업의 중심점
- **etcd**: 분산 키-값 저장소로 클러스터의 모든 데이터를 저장하며 Raft 합의 알고리즘 사용
- **kube-scheduler**: Pod를 실행할 최적의 노드를 선택하는 컴포넌트
- **kube-controller-manager**: ReplicaSet, Deployment 등 다양한 컨트롤러를 실행하는 컴포넌트

#### Node 컴포넌트
- **kubelet**: 각 노드에서 실행되며 Pod와 컨테이너의 상태를 관리
- **kube-proxy**: 서비스 추상화를 구현하고 네트워크 규칙을 관리
- **Container Runtime**: 실제 컨테이너를 실행하는 소프트웨어 (containerd, CRI-O 등)

<br/>

### 네트워킹

#### Service 관련
- **ClusterIP (Virtual IP)**: 클러스터 내부에서만 접근 가능한 가상 IP 주소로, 실제 네트워크 인터페이스에 바인딩되지 않고 iptables/IPVS 규칙으로만 존재
- **NodePort**: 각 노드의 특정 포트를 통해 서비스를 외부에 노출
- **LoadBalancer**: 클라우드 제공자의 외부 로드밸런서를 프로비저닝
- **Endpoints**: Service에 연결된 실제 Pod들의 IP 주소와 포트 목록으로, Pod 생성/삭제 시 자동 업데이트
- **ExternalTrafficPolicy**: 외부 트래픽 라우팅 방식 제어 (Cluster: 모든 노드 분산, Local: Pod 있는 노드만)
- **InternalTrafficPolicy**: 클러스터 내부 트래픽 라우팅 방식 제어 (K8s 1.22+)

#### 네트워크 변환 및 라우팅
- **DNAT (Destination Network Address Translation)**: 목적지 IP 주소를 변환하는 NAT 기술로, Service의 ClusterIP를 실제 Pod IP로 변환
- **SNAT (Source Network Address Translation)**: 소스 IP 주소를 변환하는 NAT 기술
- **iptables**: 리눅스 커널의 패킷 필터링 및 NAT 기능을 제공하는 방화벽 도구
- **iptables KUBE-SERVICES 체인**: kube-proxy가 생성하는 iptables 규칙의 시작점으로, 모든 Service 트래픽이 통과
- **IPVS (IP Virtual Server)**: 리눅스 커널의 Layer 4 로드밸런서로, iptables보다 성능 우수하고 O(1) 시간복잡도로 룩업 수행

#### CNI (Container Network Interface)
- **CNI**: 컨테이너 네트워크를 구성하기 위한 표준 인터페이스로, Pod에 IP 할당 및 네트워크 연결 설정
- **Calico**: BGP 라우팅 기반 CNI로 NetworkPolicy 지원 및 확장성 우수
- **Flannel**: 간단한 오버레이 네트워크를 제공하는 CNI
- **Cilium**: eBPF 기반의 고성능 CNI

#### 가상 네트워크 기술
- **veth pair (Virtual Ethernet Pair)**: 두 개의 가상 네트워크 인터페이스가 쌍으로 연결된 구조로, 한쪽은 Pod 네임스페이스, 다른 쪽은 호스트 브리지에 연결
- **Bridge**: 여러 네트워크 인터페이스를 연결하는 가상 스위치
- **ARP Proxy (Address Resolution Protocol Proxy)**: IP 주소를 MAC 주소로 변환하는 ARP 요청을 대신 응답하여 같은 노드 내 Pod 간 통신 단순화
- **Overlay Network**: 물리 네트워크 위에 구성되는 가상 네트워크로, 서로 다른 노드의 Pod 간 통신에 사용

#### 터널링 프로토콜
- **VXLAN (Virtual Extensible LAN)**: Layer 2 이더넷 프레임을 UDP 패킷(포트 4789)으로 캡슐화하는 터널링 프로토콜로, 최대 1600만 개의 논리 네트워크 지원
- **IPIP (IP in IP)**: IP 패킷을 다른 IP 패킷 안에 캡슐화하는 터널링 프로토콜로, VXLAN보다 오버헤드가 적지만 Layer 3만 지원
- **캡슐화 (Encapsulation)**: 원본 패킷을 새로운 헤더로 감싸는 과정으로, 목적지 노드에서 디캡슐화하여 원본 패킷 추출
- **MTU (Maximum Transmission Unit)**: 한 번에 전송할 수 있는 최대 패킷 크기

#### DNS 및 서비스 디스커버리
- **CoreDNS**: 쿠버네티스 클러스터의 DNS 서버로, Service와 Pod의 DNS 이름 해석 제공
- **ndots**: /etc/resolv.conf의 설정으로, FQDN이 아닌 경우 search 도메인을 순차적으로 조회하는 기준 (기본값 5)
- **FQDN (Fully Qualified Domain Name)**: 전체 도메인 이름 (예: my-service.namespace.svc.cluster.local)

#### 네트워크 보안
- **NetworkPolicy**: Pod 간 네트워크 트래픽을 제어하는 쿠버네티스 리소스로, Ingress(들어오는)와 Egress(나가는) 규칙 정의
- **Ingress**: 클러스터 외부에서 내부 서비스로 들어오는 HTTP/HTTPS 트래픽 라우팅 규칙
- **Ingress Controller**: Ingress 리소스를 감시하여 실제 트래픽 라우팅을 수행 (NGINX, Traefik, Istio Gateway 등)

#### BGP 및 라우팅
- **BGP (Border Gateway Protocol)**: 네트워크 간 라우팅 정보를 교환하는 프로토콜
- **Route Reflector**: BGP에서 중앙 집중식 라우팅 정보 관리를 위한 노드
- **Full-mesh**: 모든 노드가 서로 직접 연결되는 토폴로지

#### 로드밸런싱 및 프록시
- **X-Forwarded-For**: HTTP 헤더로 클라이언트 원본 IP 전달 (Layer 7)
- **Proxy Protocol**: TCP 연결 시작 시 바이너리 헤더로 클라이언트 IP 전달 (Layer 4)
- **Client IP Preservation**: 클라이언트의 원본 IP 주소를 유지하는 기술

<br/>

### 스토리지

#### Persistent Volume 관련
- **PV (Persistent Volume)**: 클러스터 수준의 스토리지 리소스로, 관리자가 프로비저닝하거나 StorageClass를 통해 동적 생성
- **PVC (Persistent Volume Claim)**: 사용자의 스토리지 요청으로, PV와 바인딩되어 Pod에서 사용
- **StorageClass**: 스토리지 프로비저닝 방식을 정의하는 클래스로, 동적 프로비저닝 지원
- **CSI (Container Storage Interface)**: 컨테이너 오케스트레이터와 스토리지 시스템 간의 표준 인터페이스

#### Reclaim Policy
- **Retain**: PVC 삭제 후 PV를 보존하여 데이터 유지 (수동 정리 필요)
- **Delete**: PVC 삭제 시 PV와 연결된 스토리지도 자동 삭제
- **Recycle** (Deprecated): 기본 데이터 삭제 후 PV 재사용

#### Volume Binding Mode
- **Immediate**: PVC 생성 즉시 PV 바인딩
- **WaitForFirstConsumer**: Pod 스케줄링 시점에 PV 바인딩하여 토폴로지 제약 고려

#### Access Mode
- **ReadWriteOnce (RWO)**: 단일 노드에서 읽기-쓰기 마운트
- **ReadOnlyMany (ROX)**: 여러 노드에서 읽기 전용 마운트
- **ReadWriteMany (RWX)**: 여러 노드에서 읽기-쓰기 마운트

<br/>

### 스케줄링 및 리소스 관리

#### 스케줄링 정책
- **nodeSelector**: 레이블 기반의 간단한 노드 선택
- **Node Affinity**: 노드의 레이블을 기반으로 Pod 배치 규칙 정의
- **Pod Affinity**: 다른 Pod의 위치를 기반으로 Pod 배치
- **Pod Anti-Affinity**: 특정 Pod와 떨어져서 배치
- **Topology Spread Constraints**: 토폴로지 도메인에 걸쳐 Pod를 균등 분산
- **Taint**: 노드에 설정하여 특정 Pod만 스케줄되도록 제한
- **Toleration**: Taint가 설정된 노드에 스케줄될 수 있도록 Pod에 설정

#### Taint Effect
- **NoSchedule**: Toleration 없는 Pod는 스케줄 안 됨
- **PreferNoSchedule**: 가능하면 스케줄 안 하지만 리소스 부족 시 허용
- **NoExecute**: 기존 Pod도 축출

#### 리소스 관리
- **Requests**: Pod가 최소한 보장받아야 하는 리소스 양 (스케줄링 기준)
- **Limits**: Pod가 사용할 수 있는 최대 리소스 양
- **QoS (Quality of Service) 클래스**:
  - **Guaranteed**: Requests = Limits (최우선 보호)
  - **Burstable**: Requests < Limits (중간 보호)
  - **BestEffort**: 미설정 (먼저 종료)
- **OOM (Out Of Memory) Killer**: 메모리 부족 시 낮은 QoS 클래스부터 종료
- **CPU Throttling**: CPU Limits 도달 시 프로세스 실행 제한
- **CFS (Completely Fair Scheduler) Quota**: CPU 사용량을 제어하는 리눅스 커널 기능

#### 오토스케일링
- **HPA (Horizontal Pod Autoscaler)**: Pod 개수를 자동 조정 (Scale Out)
- **VPA (Vertical Pod Autoscaler)**: Pod의 리소스 요청을 자동 조정 (Scale Up)
- **Cluster Autoscaler**: 노드 개수를 자동 조정
- **Karpenter**: AWS 전용의 빠르고 효율적인 노드 프로비저닝 솔루션
- **KEDA (Kubernetes Event-Driven Autoscaling)**: 이벤트 기반 0→N 스케일링

#### Priority 및 Preemption
- **PriorityClass**: Pod의 우선순위를 정의하는 클러스터 수준 리소스
- **Preemption**: 높은 우선순위 Pod를 위해 낮은 우선순위 Pod 축출

<br/>

### 워크로드 리소스

#### 컨트롤러
- **ReplicaSet**: 지정된 수의 Pod 복제본 유지
- **Deployment**: ReplicaSet을 관리하며 선언적 업데이트 제공
- **StatefulSet**: 상태를 가진 애플리케이션을 위한 컨트롤러로, Pod에 안정적인 네트워크 ID와 영구 스토리지 제공
- **DaemonSet**: 모든(또는 특정) 노드에 정확히 1개 Pod 실행
- **Job**: 한 번 실행되고 완료되는 작업
- **CronJob**: 주기적으로 실행되는 Job

#### 배포 전략
- **RollingUpdate**: 점진적으로 Pod 업데이트 (무중단 배포)
  - **maxUnavailable**: 업데이트 중 사용 불가능한 최대 Pod 수
  - **maxSurge**: 초과 생성 가능한 최대 Pod 수
- **Recreate**: 기존 Pod를 모두 삭제 후 새로운 Pod 생성 (다운타임 발생)
- **Blue-Green**: 새 버전을 완전히 배포 후 트래픽 전환
- **Canary**: 일부 트래픽만 새 버전으로 라우팅하여 테스트

#### StatefulSet 관련
- **Headless Service**: clusterIP가 None인 서비스로, 개별 Pod DNS 제공
- **volumeClaimTemplates**: 각 Pod에 독립적인 PVC 자동 생성
- **podManagementPolicy**: OrderedReady(순차) vs Parallel(병렬)
- **partition**: Canary 업데이트를 위한 파티션 설정

<br/>

### 보안 및 인증

#### 인증 (Authentication)
- **ServiceAccount**: Pod가 API 서버와 통신하기 위한 인증 자격증명
- **X.509 Client Certs**: kubeconfig의 인증서 기반 인증
- **Token**: JWT(JSON Web Token) 형식의 인증 토큰
- **OIDC (OpenID Connect)**: 표준 인증 프로토콜

#### 인가 (Authorization)
- **RBAC (Role-Based Access Control)**: 역할 기반 접근 제어
- **Role**: 네임스페이스 수준의 권한 정의
- **ClusterRole**: 클러스터 수준의 권한 정의
- **RoleBinding**: Role과 사용자/그룹/ServiceAccount 연결
- **ClusterRoleBinding**: ClusterRole과 사용자/그룹/ServiceAccount 연결

#### API Groups 및 리소스
- **API Group**: 관련 API 리소스를 그룹화 (예: apps, batch, networking.k8s.io)
- **Core Group**: 기본 리소스 그룹 (apiGroup이 "")
- **Named Group**: 특정 이름을 가진 API 그룹
- **verbs**: API 작업 (get, list, create, update, patch, delete, watch)

#### 보안 정책
- **Pod Security Standards (PSS)**: Pod 보안 정책의 표준화된 레벨
  - **Privileged**: 제한 없음
  - **Baseline**: 알려진 권한 상승 방지
  - **Restricted**: 강력한 보안
- **Pod Security Admission (PSA)**: PSS를 적용하는 admission controller
  - **enforce**: 위반 시 Pod 생성 거부
  - **audit**: 위반 로그 기록
  - **warn**: 사용자에게 경고
- **PodSecurityPolicy (PSP)** (Deprecated): Pod 보안 정책 (K8s 1.25에서 제거)

#### Secrets 관리
- **Secret**: 민감한 정보를 base64로 인코딩하여 저장
- **etcd 암호화**: etcd에 저장 시 Secret 암호화
- **Sealed Secrets**: 공개키로 암호화된 Secret을 Git에 저장 가능
- **External Secrets Operator**: 외부 Secret 저장소(AWS Secrets Manager, Vault 등)와 동기화
- **IRSA (IAM Roles for Service Accounts)**: AWS EKS에서 ServiceAccount에 IAM Role 부여

#### 네트워크 보안
- **mTLS (mutual TLS)**: 양방향 TLS 인증
- **Service Mesh**: Istio, Linkerd 등 서비스 간 통신 보안 및 관리
- **Cert-Manager**: TLS 인증서 자동 발급 및 갱신

<br/>

### 모니터링 및 로깅

#### Health Check
- **Liveness Probe**: 컨테이너가 정상 실행 중인지 확인 (실패 시 재시작)
- **Readiness Probe**: 컨테이너가 트래픽 수신 준비되었는지 확인 (실패 시 Service에서 제거)
- **Startup Probe**: 컨테이너 애플리케이션이 시작되었는지 확인 (성공 전까지 Liveness 비활성화)

#### Probe 메커니즘
- **HTTP GET**: HTTP 엔드포인트로 GET 요청 (200-399 응답 시 성공)
- **TCP Socket**: TCP 소켓 연결 시도
- **exec**: 컨테이너 내부에서 명령 실행 (종료 코드 0이면 성공)

#### Probe 설정
- **initialDelaySeconds**: 첫 probe까지 대기 시간
- **periodSeconds**: probe 실행 주기
- **timeoutSeconds**: probe 타임아웃
- **failureThreshold**: 연속 실패 허용 횟수
- **successThreshold**: 실패 후 성공으로 간주할 연속 성공 횟수

#### 메트릭
- **Metrics Server**: 리소스 사용량(CPU/메모리) 수집
- **Prometheus**: 풀스택 모니터링 시스템
- **Custom Metrics API**: 커스텀 메트릭을 HPA에서 사용
- **Resource Metrics**: CPU, 메모리 사용량
- **Custom Metrics**: 애플리케이션별 메트릭
- **External Metrics**: 외부 시스템 메트릭

#### 로깅
- **kubectl logs**: Pod의 로그 확인
- **Fluentd/Fluent Bit**: 로그 수집 및 전달
- **Elasticsearch**: 로그 저장 및 검색
- **Kibana**: 로그 시각화
- **Grafana Loki**: 로그 집계 시스템

#### 추적
- **Distributed Tracing**: 마이크로서비스 간 요청 추적
- **OpenTelemetry**: 통합 관측성 프레임워크
- **Jaeger**: 분산 추적 시스템
- **Zipkin**: 분산 추적 시스템

<br/>

### 고급 운영

#### etcd 관리
- **MVCC (Multi-Version Concurrency Control)**: 다중 버전 동시성 제어
- **Compaction**: 오래된 revision 삭제
- **Defragmentation**: 실제 디스크 공간 회수
- **Snapshot**: etcd 백업
- **Quorum**: 과반수 합의 (Raft 알고리즘)

#### 고가용성
- **Leader Election**: Active-Standby 구성을 위한 리더 선출
- **Control Plane HA**: 다중 마스터 노드 구성
- **Multi-AZ**: 여러 가용 영역에 노드 분산 배치
- **PodDisruptionBudget (PDB)**: 자발적 중단 시 최소 가용 Pod 수 보장

#### 노드 관리
- **Cordon**: 노드를 스케줄 불가능 상태로 표시
- **Drain**: 노드에서 모든 Pod 제거 (유지보수용)
- **Node NotReady**: kubelet 장애, 네트워크 파티션 등으로 노드 사용 불가
- **Node Condition**: DiskPressure, MemoryPressure, PIDPressure 등

#### Admission Control
- **Admission Webhook**: 리소스 생성/수정 시 검증/변환 수행
- **Mutating Webhook**: 리소스를 수정 (sidecar 주입, label 추가 등)
- **Validating Webhook**: 리소스 검증 (naming 규칙, 보안 정책 등)
- **OPA (Open Policy Agent) Gatekeeper**: 정책 기반 리소스 검증

#### API 서버 관리
- **API Priority and Fairness (APF)**: 클라이언트 요청을 분류하여 공정하게 처리
- **FlowSchema**: 요청 분류 규칙
- **PriorityLevelConfiguration**: 동시 실행 수와 큐 길이 정의
- **Rate Limiting**: API 서버 과부하 방지

#### 리소스 정리
- **Garbage Collection**: 사용되지 않는 리소스 자동 제거
- **Finalizer**: 리소스 삭제 전 정리 작업 보장
- **Owner Reference**: 리소스 간 소유 관계 정의

<br/>

### 개발 및 확장

#### Custom Resources
- **CRD (Custom Resource Definition)**: 커스텀 리소스 타입 정의
- **Custom Controller**: 커스텀 리소스의 동작을 구현하는 컨트롤러
- **Operator**: 애플리케이션 관리를 자동화하는 커스텀 컨트롤러
- **Operator Pattern**: 운영 지식을 소프트웨어로 코드화

#### API 확장
- **API Aggregation**: 추가 API를 쿠버네티스 API에 통합
- **Webhook**: 외부 시스템과 통합
- **kubectl 플러그인**: kubectl 기능 확장

#### 개발 도구
- **Operator SDK**: Operator 개발 프레임워크
- **Kubebuilder**: 쿠버네티스 API 확장 개발 도구
- **Helm**: 쿠버네티스 패키지 관리자
- **Kustomize**: YAML 구성 관리 도구

<br/>

### 클라우드 통합

#### AWS 통합
- **AWS LoadBalancer Controller**: ALB/NLB 네이티브 지원
- **EBS CSI Driver**: EBS 볼륨을 PV로 사용
- **EFS CSI Driver**: EFS를 PV로 사용
- **IAM Roles for Service Accounts (IRSA)**: ServiceAccount에 IAM Role 부여

#### 클라우드 리소스
- **Cloud Provider**: 클라우드별 통합 기능 제공
- **CSI (Container Storage Interface)**: 스토리지 플러그인 표준
- **CCM (Cloud Controller Manager)**: 클라우드 특화 컨트롤러

<br/>

### 문제 해결

#### 일반 문제
- **ImagePullBackOff**: 이미지 pull 실패 후 재시도 중 백오프 상태
- **ErrImagePull**: 첫 번째 이미지 pull 실패
- **CrashLoopBackOff**: 컨테이너가 반복적으로 실패하여 재시작
- **Pending**: Pod가 스케줄되지 않음
- **Terminating**: Pod 종료 중
- **OOMKilled**: 메모리 부족으로 컨테이너 종료

#### 디버깅 도구
- **kubectl describe**: 리소스 상세 정보 및 이벤트 확인
- **kubectl logs**: Pod 로그 확인
- **kubectl exec**: 컨테이너 내부 명령 실행
- **tcpdump**: 네트워크 패킷 캡처
- **iptables-save**: iptables 규칙 확인
- **conntrack**: 연결 추적 정보 확인

<br/>

### 기타 중요 개념

#### Graceful Shutdown
- **terminationGracePeriodSeconds**: SIGTERM과 SIGKILL 사이의 유예 시간
- **preStop Hook**: 컨테이너 종료 전 실행할 명령
- **SIGTERM**: 정상 종료 요청 신호
- **SIGKILL**: 강제 종료 신호

#### Image 관리
- **imagePullPolicy**: 이미지를 가져오는 정책
  - **Always**: 항상 레지스트리에서 가져옴
  - **IfNotPresent**: 로컬에 없을 때만 가져옴
  - **Never**: 레지스트리에서 가져오지 않음
- **imagePullSecrets**: Private 레지스트리 인증 정보

#### 설정 관리
- **ConfigMap**: 설정 데이터를 키-값 쌍으로 저장
- **Environment Variable**: 컨테이너 환경 변수
- **Volume Mount**: 파일로 마운트

#### CronJob 관련
- **Schedule**: Cron 표현식으로 실행 주기 정의
- **concurrencyPolicy**: 동시 실행 정책 (Allow, Forbid, Replace)
- **startingDeadlineSeconds**: 스케줄 놓쳤을 때 재시도 기한
- **timeZone**: 시간대 설정 (K8s 1.25+)

---

## 핵심 개념 (1~10번)

<br/>

### Q1. Kubernetes의 주요 구성요소와 Pod 생성 전체 흐름을 설명하세요.
- Control Plane(kube-apiserver, etcd, kube-scheduler, kube-controller-manager)과 Node 컴포넌트(kubelet, kube-proxy, Container Runtime, CoreDNS)로 구성된다. 

#### Pod 생성 흐름: 
- kubectl 요청 → 
- kube-apiserver가 etcd에 저장 → 
- kube-controller-manager가 Pod 리소스 생성 → 
- kube-scheduler가 적합한 노드 선택 → 
- 해당 노드의 kubelet이 CRI 데몬 호출 → 
- 컨테이너 생성 → 
- kubelet이 상태를 kube-apiserver에 업데이트 → 
- etcd에 최종 상태 저장된다.

<br/>

### Q2. RBAC과 API Group의 관계를 설명하고, ServiceAccount의 동작 원리는?
- RBAC은 API Group(Core Group, Named Group)별로 세밀한 권한 제어를 제공한다. 
- Role은 특정 API Group의 리소스에 대한 verbs(get, list, create 등)를 정의하고, RoleBinding으로 ServiceAccount에 할당한다. 
- ServiceAccount는 Pod가 API 서버와 통신하기 위한 인증 자격증명으로, Token(JWT), ca.crt(CA 인증서), Namespace를 포함하며, K8s 1.24 이후 자동 토큰 생성이 비활성화되어 명시적 생성이 필요하다.

<br/>

### Q3. Secret 관리 시 보안 강화 방법과 External Secrets Operator의 역할은?
- Secret은 base64 인코딩(암호화 아님)되므로 etcd 암호화 활성화, RBAC 권한 최소화, 필요시에만 Pod 마운트가 필수다. 
- External Secrets Operator는 AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager 등 외부 시크릿 저장소와 연동하여 K8s Secret을 동기화하며, 중앙 집중식 관리와 자동 로테이션을 지원한다.

<br/>

### Q4. Service의 ExternalTrafficPolicy와 InternalTrafficPolicy의 차이와 사용 시나리오는?
- ExternalTrafficPolicy는 외부 트래픽 라우팅을 제어한다. Cluster(기본값)는 모든 노드로 분산하지만 소스 IP가 손실되고, Local은 Pod 있는 노드로만 라우팅하여 소스 IP를 유지하지만 불균형이 발생한다. 
- InternalTrafficPolicy(K8s 1.22+)는 클러스터 내부 트래픽에 동일한 정책을 적용하며, Local 설정 시 같은 노드 내 Pod로만 트래픽을 보내 네트워크 홉을 줄인다.

<br/>

### Q5. PV Reclaim Policy와 Storage Class의 Volume Binding Mode를 설명하세요.
- `Reclaim Policy` 는 PVC 삭제 후 PV 처리 방식이다. 
- `Retain` (수동 정리, 데이터 보존), Delete(자동 삭제, 동적 프로비저닝 기본값), Recycle(Deprecated, 기본 삭제 후 재사용). 
- `Volume Binding Mode` 는 Immediate(PVC 생성 즉시 바인딩)와 WaitForFirstConsumer(Pod 스케줄링 후 바인딩, 토폴로지 제약 고려)가 있다. 
- `WaitForFirstConsumer` 는 멀티 AZ 환경에서 Pod와 같은 AZ에 볼륨을 생성하여 성능을 최적화한다.

<br/>

### Q6. HPA의 메트릭 타입과 스케일링 알고리즘을 설명하세요.
- HPA는 Resource Metrics(CPU/Memory), Custom Metrics(Prometheus 등), External Metrics(외부 시스템)을 지원한다. 

#### 스케일링 알고리즘: 
- desiredReplicas = ceil[currentReplicas * (currentMetricValue / targetMetricValue)]. 
- stabilizationWindowSeconds로 플래핑 방지, behavior 설정으로 scale up/down 속도 제어, 여러 메트릭 사용 시 가장 큰 replica 수를 선택한다. 

- KEDA(Kubernetes Event-Driven Autoscaling)는 이벤트 기반 0→N 스케일링을 지원한다.

<br/>

### Q7. Liveness, Readiness, Startup Probe의 최적 설정 전략은?
- Startup Probe는 느린 시작 애플리케이션용으로 initialDelaySeconds를 길게 설정하며, 성공 전까지 Liveness 비활성화한다. 
- Liveness Probe는 애플리케이션 데드락 감지용으로 failureThreshold를 3 이상으로 설정하여 오탐을 방지한다. 
-  Readiness Probe는 트래픽 수신 준비 확인용으로 즉시 실패 처리(failureThreshold=1)하여 불량 Pod으로 트래픽이 가지 않도록 한다. 
- 모든 Probe는 timeoutSeconds를 애플리케이션 응답 시간보다 길게 설정한다.

<br/>

### Q8. Node Affinity의 requiredDuringSchedulingIgnoredDuringExecution vs preferredDuringSchedulingIgnoredDuringExecution의 실무 활용은?
- required는 하드 제약으로 조건 불만족 시 Pod가 Pending 상태로 남는다. GPU 노드, 특정 인스턴스 타입, 규제 준수가 필요한 경우 사용한다. 
- preferred는 소프트 제약으로 조건 불만족 시에도 다른 노드에 스케줄되며, weight로 우선순위를 정한다. 
- 비용 최적화(Spot 인스턴스 선호), 성능 최적화(SSD 노드 선호), 지역 선호도에 사용한다. 
- Pod Anti-Affinity와 함께 사용하여 고가용성을 보장한다.

<br/>

### Q9. Deployment의 RollingUpdate 전략에서 maxUnavailable과 maxSurge의 최적값은?
maxUnavailable은 업데이트 중 사용 불가한 Pod 비율이고, maxSurge는 초과 생성 가능한 Pod 비율이다. 기본값(25%, 25%)은 일반적 상황에 적합하다. 

빠른 배포: maxSurge=100%, maxUnavailable=0 (리소스 2배 필요, 무중단). 리소스 제약: maxSurge=0, maxUnavailable=1 (느리지만 추가 리소스 불필요). 
- Blue-Green 유사: maxSurge=100%, maxUnavailable=0 후 완료되면 이전 버전 종료. 
- Canary: replica 수 조정과 progressDeadlineSeconds로 문제 감지 시 롤백한다.

<br/>

### Q10. Graceful Shutdown에서 preStop Hook과 terminationGracePeriodSeconds의 관계는?

#### Pod 종료 흐름: 
- ① preStop Hook 실행(블로킹) → 
- ② SIGTERM 전송 → 
- ③ terminationGracePeriodSeconds(기본 30초) 대기 → 
- ④ 시간 초과 시 SIGKILL 강제 종료. preStop Hook은 로드밸런서 등록 해제, 진행 중 요청 완료 대기, 연결 정리 등에 사용한다. 

preStop 실행 시간도 terminationGracePeriodSeconds에 포함되므로, 전체 정리 시간을 고려하여 60초 이상으로 설정한다. sleep을 추가하여 Endpoint 업데이트 전파 시간을 확보한다.

> **💡 용어 설명**: 
> - 핵심 개념 질문들(Q1-Q10)에서 사용된 용어들(Control Plane, etcd, RBAC, ServiceAccount, API Group, Secret, ExternalTrafficPolicy, PV/PVC, StorageClass, HPA, VPA, Probe, Node Affinity, RollingUpdate, Graceful Shutdown 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리](#주요-용어-통합-정리)** 각 섹션을 참고하세요.

<br/>

## 네트워크 심화 (11~20번)

<br/>

### Q11. 같은 노드 내 Pod 통신에서 ARP Proxy의 동작 원리는?
- Pod의 veth pair는 호스트의 caliXXX 인터페이스와 연결되는데, caliXXX는 IP 없이 MAC 주소만 가진다. 
- Pod가 목적지 Pod의 MAC 주소를 알기 위해 ARP 요청을 보내면, 호스트 커널의 ARP Proxy가 자신의 MAC 주소로 응답한다. 
- Pod는 호스트 MAC으로 패킷을 보내고, 호스트의 라우팅 테이블이 목적지 Pod의 veth 인터페이스로 패킷을 전달한다. 이를 통해 L2 브리지 없이도 효율적인 Pod 간 통신이 가능하다.

<br/>

### Q12. Overlay Network의 VXLAN 캡슐화 과정과 성능 영향은?
VXLAN은 L2 over L3 터널링으로 동작한다. 
- ① Pod의 원본 패킷(Inner Ethernet + IP) → 
- ② VXLAN 헤더 추가(VNID 포함) → 
- ③ 외부 UDP 헤더(포트 4789) 추가 → 
- ④ 외부 IP 헤더(노드 IP) 추가 → 
- ⑤ 외부 Ethernet 헤더. 

MTU는 1500에서 50바이트 감소하여 1450이 되며, CPU 오버헤드(캡슐화/역캡슐화)와 대역폭 오버헤드(약 3%)가 발생한다. AWS VPC CNI는 이를 해결하기 위해 Pod가 VPC IP를 직접 사용한다.

<br/>

### Q13. iptables vs IPVS 모드의 성능 차이와 선택 기준은?
- iptables는 순차 검색으로 O(n) 복잡도를 가지며, 1000개 이상 Service에서 성능 저하가 발생한다. Rule 업데이트 시 전체 재작성이 필요하다. 
- IPVS는 해시 테이블로 O(1) 복잡도를 가지며, 대규모 클러스터에 적합하다. rr(라운드 로빈), lc(최소 연결), sh(소스 해싱) 등 다양한 로드밸런싱 알고리즘을 지원한다. 
- 100개 이하 Service는 iptables, 그 이상은 IPVS를 권장한다. IPVS는 ipvsadm으로 실시간 연결 상태를 확인할 수 있다.

<br/>

### Q14. kube-proxy의 iptables 체인 구조와 DNAT/SNAT 과정은?
Service 생성 시 kube-proxy가 iptables 규칙을 생성한다. 
- PREROUTING → KUBE-SERVICES → KUBE-SVC-XXX → KUBE-SEP-XXX (각 Pod Endpoint). ClusterIP 트래픽: DNAT로 Pod IP로 변환.
- NodePort 트래픽: KUBE-MARK-MASQ로 마킹 후 SNAT로 노드 IP로 변환(externalTrafficPolicy: Cluster), Local 설정 시 SNAT 생략. 
- conntrack으로 연결 추적하여 응답 패킷도 올바르게 라우팅한다. iptables-save로 전체 규칙을 확인하고, KUBE-SERVICES 체인부터 추적한다.

<br/>

### Q15. CoreDNS의 캐싱 전략과 ndots 설정의 영향은?
- CoreDNS는 `/etc/resolv.conf` 의 ndots(기본값 5) 설정에 따라 DNS 쿼리를 처리한다. 
- FQDN이 아닌 경우 search 도메인을 순차적으로 붙여 조회하므로, my-service 조회 시 최대 6번의 쿼리가 발생할 수 있다. 
- ndots를 낮추거나 FQDN(`my-service.namespace.svc.cluster.local`)을 사용하여 쿼리 수를 줄인다. 
- CoreDNS는 cache plugin으로 TTL 기반 캐싱을 하며, 응답 시간을 ms 단위로 단축한다. autopath plugin은 search 순서를 최적화한다.

<br/>

### Q16. Calico의 BGP 라우팅과 Route Reflector의 역할은?
- Calico는 BGP로 Pod CIDR 정보를 노드 간 광고한다. 
- Full-mesh 모드는 모든 노드가 서로 피어링하여 N(N-1)/2 개의 연결이 생성되므로, 100개 이상 노드에서는 확장성 문제가 발생한다. 
- Route Reflector 모드는 중앙 RR 노드가 라우팅 정보를 집중 관리하여 N개의 연결만 필요하다. 
- RR은 SPOF 방지를 위해 다중화하며, Kubernetes Node를 RR로 설정하거나 전용 RR을 구성한다. calicoctl node status로 BGP 피어 상태를 확인한다.

<br/>

### Q17. Service Mesh 없이 Pod 간 mTLS 구현 방법은?
- ① Cert-Manager로 CA 인증서 생성 → 
- ② 각 Pod에 TLS Secret 마운트 → 
- ③ 애플리케이션에서 TLS 핸드셰이크 구현. 

NetworkPolicy로 특정 Label Pod만 통신 허용하고, PSP(Pod Security Policy) 또는 PSA(Pod Security Admission)로 권한 제한한다. 

Linkerd/Istio 같은 Service Mesh는 이를 자동화하여 애플리케이션 코드 수정 없이 mTLS를 제공하며, 트래픽 암호화, 인증, 인가, Observability를 통합 관리한다.

<br/>

### Q18. Ingress Controller의 동작 원리와 NGINX vs Traefik vs Istio Gateway 비교는?
- Ingress Controller는 Ingress 리소스를 감시하여 리버스 프록시 설정을 자동 생성한다. NGINX Ingress: 가장 성숙하고 안정적, annotation 기반 설정, ConfigMap으로 글로벌 설정. 
- Traefik: 동적 설정, 자동 SSL(Let's Encrypt), 미들웨어 체인, Kubernetes CRD 지원. 
- Istio Gateway: Service Mesh 통합, L7 라우팅, 트래픽 분할(Canary), mTLS, Observability 내장. 
- 단순한 L7 라우팅은 NGINX, 동적 환경은 Traefik, 마이크로서비스 고급 기능은 Istio를 선택한다.

<br/>

### Q19. AWS LoadBalancer Controller vs Legacy Cloud Provider의 차이는?
Legacy(in-tree)는 K8s 코어에 포함되어 업데이트가 느리고, Classic LB만 지원한다. 

AWS LoadBalancer Controller(out-of-tree)는 ALB/NLB를 네이티브 지원하고, IP 모드, TargetGroupBinding, WAF 통합, Subnet Discovery(태그 기반), NLB의 Client IP 보존을 제공한다. 

Ingress로 ALB 생성 시 annotation으로 세밀한 제어가 가능하며, Service로 NLB 생성 시 Instance/IP 타입을 선택할 수 있다. IP 타입은 Pod IP를 직접 등록하여 노드 홉을 제거한다.

<br/>

### Q20. 외부 클라이언트 Source IP 확인 방법과 X-Forwarded-For vs Proxy Protocol 차이는?
- **AWS**: `externalTrafficPolicy: Local` + NLB(Proxy Protocol v2)로 클라이언트 IP 유지. ALB는 X-Forwarded-For 헤더 사용. 
- **On-Premise**: `externalTrafficPolicy: Local` + MetalLB(Layer2/BGP 모드). 
- **X-Forwarded-For**: HTTP 헤더, L7에서만 동작, 애플리케이션 파싱 필요, 여러 프록시 거칠 때 체인 형성. 
- **Proxy Protocol**: TCP 연결 시작 시 바이너리 헤더 전송, L4에서 동작, NGINX/HAProxy 지원, 성능 우수. `externalTrafficPolicy: Local` 은 불균형 문제가 있으므로 Pod가 모든 노드에 고르게 분산되도록 Anti-Affinity 설정이 필요하다.

> **💡 용어 설명**: 
> - 네트워크 심화 질문들(Q11-Q20)에서 사용된 용어들(ARP Proxy, Overlay Network, VXLAN, IPIP, iptables, IPVS, CNI, Calico, BGP, CoreDNS, Ingress Controller, X-Forwarded-For, Proxy Protocol 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 네트워킹](#네트워킹)** 섹션을 참고하세요.

<br/>

### Q21. 외부에서 Pod까지 전체 패킷 흐름을 단계별로 설명하세요.
- ① **External Traffic** → Ingress Controller/LoadBalancer(AWS ELB, NLB, ALB) 진입 → 
- ② **Service ClusterIP**(Virtual IP, Endpoints 관리) → 
- ③ **kube-proxy**(iptables KUBE-SERVICES 체인, DNAT로 Pod IP 변환, IPVS 모드는 해시 테이블 사용) → 
- ④ **CNI Network**(Calico/Flannel이 라우팅, 같은 노드는 veth pair + ARP Proxy) → 
- ⑤ **Overlay Network**(다른 노드는 VXLAN/IPIP 캡슐화, 터널링 인터페이스) → 
- ⑥ **Pod Container Port** 도착. 디버깅: kubectl logs, tcpdump, iptables-save, Endpoints 확인, NetworkPolicy 검증.

> **💡 용어 설명**: 
> - 위 답변에 사용된 네트워크 관련 용어들(ClusterIP, Endpoints, DNAT, IPVS, CNI, veth pair, ARP Proxy, Overlay Network, VXLAN, IPIP, 캡슐화, NetworkPolicy 등)에 대한 
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 네트워킹](#네트워킹)** 섹션을 참고하세요.

<br/>

### Q21-1. CNI Plugin이 Pod 네트워크를 설정하는 전체 과정과 IPAM의 역할은?
CNI(Container Network Interface)는 kubelet과 네트워크 플러그인 간의 표준 인터페이스다. 

#### Pod 네트워크 설정 흐름:
- ① kubelet이 CRI(Container Runtime Interface)를 통해 컨테이너 생성 요청 →
- ② CRI가 네트워크 네임스페이스 생성 →
- ③ kubelet이 CNI Plugin 호출(ADD 커맨드) →
- ④ **IPAM(IP Address Management)** Plugin이 사용 가능한 IP 주소 할당 →
- ⑤ CNI Plugin이 veth pair 생성(한쪽은 Pod 네임스페이스, 다른쪽은 호스트) →
- ⑥ Pod쪽 인터페이스에 IP 설정 및 기본 라우트 추가 →
- ⑦ 호스트쪽 인터페이스를 브리지 또는 라우팅 테이블에 연결 →
- ⑧ CNI가 결과(IP, Gateway, DNS)를 kubelet에 반환.

#### IPAM 역할:
- **host-local**: 로컬 파일에 IP 할당 정보 저장, 간단하지만 노드 간 동기화 없음.
- **Calico IPAM**: etcd 기반 분산 IP 관리, IP Pool 개념으로 효율적 할당.
- **Whereabouts**: etcd/Kubernetes API로 멀티 네트워크 IP 관리.

#### 디버깅:
- CNI 로그: `/var/log/pods/` 또는 `/opt/cni/bin/` 실행 로그
- IP 할당 상태: Calico의 경우 `calicoctl ipam show`
- 네트워크 네임스페이스: `ip netns list`, `nsenter` 명령으로 접근

<br/>

### Q21-2. Service Mesh에서 Sidecar Proxy가 트래픽을 가로채는 iptables 규칙 원리는?
Istio/Linkerd 같은 Service Mesh는 Envoy/Linkerd-proxy를 sidecar로 주입하여 모든 트래픽을 가로챈다.

#### Sidecar Injection 과정:
- ① Mutating Admission Webhook이 Pod Spec 수정 →
- ② Init Container(`istio-init`)가 iptables 규칙 설정 →
- ③ Sidecar Proxy 컨테이너 추가 →
- ④ 애플리케이션 컨테이너와 함께 실행.

#### iptables 규칙 구조:
```bash
# Outbound 트래픽 가로채기
-A OUTPUT -p tcp -j ISTIO_OUTPUT
-A ISTIO_OUTPUT ! -d 127.0.0.1/32 -j ISTIO_REDIRECT
-A ISTIO_REDIRECT -p tcp -j REDIRECT --to-ports 15001

# Inbound 트래픽 가로채기
-A PREROUTING -p tcp -j ISTIO_INBOUND
-A ISTIO_INBOUND -p tcp --dport 80 -j REDIRECT --to-ports 15006
```

#### 동작 원리:
- **Outbound**: 애플리케이션이 외부로 보내는 트래픽을 Envoy의 15001 포트로 리다이렉트
- **Inbound**: Pod로 들어오는 트래픽을 Envoy의 15006 포트로 리다이렉트
- Envoy가 mTLS, 라우팅, 로드밸런싱, Retry, Circuit Breaker 적용 후 실제 목적지로 전달

#### 예외 처리:
- Envoy 자신의 트래픽은 무한 루프 방지를 위해 제외
- Prometheus 메트릭 수집 포트(15090) 제외
- `traffic.sidecar.istio.io/excludeOutboundPorts` annotation으로 특정 포트 제외

<br/>

### Q21-3. Kubernetes에서 MTU 불일치로 인한 패킷 단편화 문제와 해결 방법은?
MTU(Maximum Transmission Unit)는 한 번에 전송 가능한 최대 패킷 크기다.

#### 문제 상황:
- 일반 Ethernet MTU: 1500 bytes
- VXLAN Overlay 오버헤드: 50 bytes (VXLAN header 8 + Outer IP 20 + Outer UDP 8 + Outer Ethernet 14)
- Pod의 실제 사용 가능 MTU: 1450 bytes
- 애플리케이션이 1500 byte 패킷 전송 시 단편화(fragmentation) 발생

#### 증상:
- 대용량 데이터 전송 시 성능 저하
- TCP 연결이 중간에 끊김
- `PMTUD (Path MTU Discovery)` 실패 시 통신 불가

#### 해결 방법:

**1. Pod MTU 자동 설정:**
```yaml
# Calico CNI 설정
apiVersion: projectcalico.org/v3
kind: FelixConfiguration
metadata:
  name: default
spec:
  mtuIfacePattern: "^((en|wl|ww|sl|ib)[opsx].*|(eth|wlan|wwan).*)"
  vxlanMTU: 1450  # VXLAN 사용 시
```

**2. CNI에서 자동 감지:**
- Calico: `FELIX_IPINIPMTU`, `FELIX_VXLANMTU` 환경변수
- Cilium: `tunnel-protocol` 설정에 따라 자동 계산
- AWS VPC CNI: ENI MTU 기반 자동 설정 (Jumbo Frame 지원 시 9001)

**3. TCP MSS Clamping:**
```bash
# iptables로 MSS 조정
iptables -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

**4. 물리 인터페이스 Jumbo Frame 활성화:**
```bash
# 호스트 네트워크에서 MTU 증가
ip link set dev eth0 mtu 9000
```

#### 확인 방법:
```bash
# Pod 내부 MTU 확인
kubectl exec -it <pod> -- ip link show eth0

# PMTUD 테스트 (Don't Fragment 플래그로 ping)
ping -M do -s 1472 <destination>  # 성공하면 MTU 1500 OK
ping -M do -s 1422 <destination>  # VXLAN 환경에서 테스트
```

<br/>

### Q21-4. NodePort Service의 SNAT 동작과 Session Affinity 문제를 설명하세요.
NodePort Service는 모든 노드의 특정 포트로 외부 접근을 허용한다.

#### 기본 동작 (externalTrafficPolicy: Cluster):
- ① 외부 클라이언트가 Node1:30080으로 요청 →
- ② Node1의 kube-proxy가 랜덤하게 Node2의 Pod B 선택 →
- ③ **SNAT(Source NAT)** 발생: 클라이언트 IP → Node1 IP로 변경 →
- ④ Pod B는 Node1을 클라이언트로 인식 (원본 IP 손실) →
- ⑤ 응답 패킷도 Node1을 거쳐 돌아감 (추가 홉)

#### SNAT 발생 이유:
- Node2의 Pod B가 클라이언트 IP로 직접 응답하면, 클라이언트는 Node1으로 요청했는데 Node2에서 응답이 와서 연결이 끊김 (비대칭 라우팅)
- SNAT로 Node1 IP를 유지하여 응답 경로 보장

#### Session Affinity 문제:
```yaml
apiVersion: v1
kind: Service
spec:
  sessionAffinity: ClientIP  # 같은 클라이언트 IP는 같은 Pod로
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800  # 3시간
```

**문제점:**
- SNAT로 인해 모든 요청이 Node IP에서 오는 것처럼 보임
- 여러 클라이언트가 같은 Node를 통하면 모두 같은 Pod로 라우팅 (불균형)

#### 해결 방법:

**1. externalTrafficPolicy: Local 사용:**
```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Local  # SNAT 제거, 원본 IP 유지
```
- 장점: 클라이언트 IP 유지, Session Affinity 정상 동작, 홉 감소
- 단점: Pod 없는 노드로 요청 시 실패, 불균형 가능성

**2. LoadBalancer + Proxy Protocol:**
```yaml
service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"
```

**3. Ingress Controller 사용:**
- L7에서 X-Forwarded-For 헤더로 원본 IP 전달
- Ingress가 Session Affinity 관리 (Cookie 기반)

#### 디버깅:
```bash
# conntrack 테이블 확인
conntrack -L | grep <service-ip>

# iptables SNAT 규칙 확인
iptables -t nat -L KUBE-POSTROUTING -n -v

# Session Affinity 동작 확인
kubectl get endpoints <service> --watch
```

<br/>

### Q21-5. Dual-Stack (IPv4/IPv6) Kubernetes 클러스터 구성과 고려사항은?
Dual-Stack은 IPv4와 IPv6를 동시에 지원하는 네트워크 구성이다 (K8s 1.23+ GA).

#### 클러스터 설정:
```yaml
# kube-apiserver 플래그
--service-cluster-ip-range=10.96.0.0/12,fd00:1234::/112
--feature-gates=IPv6DualStack=true

# kube-controller-manager 플래그
--cluster-cidr=10.244.0.0/16,fd00:5678::/104
--service-cluster-ip-range=10.96.0.0/12,fd00:1234::/112
--node-cidr-mask-size-ipv4=24
--node-cidr-mask-size-ipv6=120
```

#### Pod 네트워크:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dual-stack-pod
spec:
  containers:
  - name: app
    image: nginx
status:
  podIPs:
  - ip: 10.244.1.5      # IPv4
  - ip: fd00:5678::5    # IPv6
```

#### Service 구성:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  ipFamilyPolicy: PreferDualStack  # SingleStack | PreferDualStack | RequireDualStack
  ipFamilies:
  - IPv4
  - IPv6
  clusterIPs:
  - 10.96.100.200      # Primary (IPv4)
  - fd00:1234::200     # Secondary (IPv6)
```

#### CNI 지원:
- **Calico**: Dual-Stack 완전 지원, IPv6 BGP 피어링
- **Cilium**: Native IPv6 지원, eBPF 기반 고성능
- **Flannel**: 제한적 지원 (VXLAN 모드만)

#### 고려사항:

**1. DNS 해석:**
```yaml
# CoreDNS가 AAAA 레코드 자동 생성
my-service.default.svc.cluster.local.  # A + AAAA 반환
```

**2. 애플리케이션 호환성:**
- `0.0.0.0:8080` → `::/0:8080` 또는 `[::]:8080` (IPv6 바인딩)
- Go: `net.Listen("tcp", ":8080")` 자동 Dual-Stack
- Python: `socket.AF_INET6` + `IPV6_V6ONLY=0`

**3. NetworkPolicy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
spec:
  ingress:
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8      # IPv4
    - ipBlock:
        cidr: fd00::/8        # IPv6
```

**4. Cloud Provider 제약:**
- AWS: VPC IPv6 CIDR 필요, ELB는 Dual-Stack NLB만 지원
- GCP: Dual-Stack GKE 베타, 추가 설정 필요
- Azure: AKS Dual-Stack 프리뷰

#### 마이그레이션 전략:
- ① IPv4 Single-Stack 클러스터 구성
- ② `ipFamilyPolicy: PreferDualStack`으로 점진적 IPv6 추가
- ③ 애플리케이션별 IPv6 호환성 검증
- ④ `ipFamilyPolicy: RequireDualStack`으로 강제
- ⑤ Primary IP Family를 IPv6로 전환 (ipFamilies 순서 변경)

#### 디버깅:
```bash
# Pod IPv6 주소 확인
kubectl get pod <pod> -o jsonpath='{.status.podIPs}'

# IPv6 연결 테스트
kubectl exec -it <pod> -- curl -6 http://[fd00:1234::200]:80

# CNI IPv6 라우팅 확인
ip -6 route show
```

<br/>

## 고급 운영 (22~31번)

<br/>

### Q22. etcd의 Compaction과 Defragmentation을 자동화하는 방법은?
etcd는 revision 기반 MVCC로 모든 변경 이력을 저장하여 디스크가 증가한다. Compaction은 오래된 revision을 삭제하고, Defragmentation은 실제 디스크 공간을 회수한다. 

#### CronJob으로 주기적 실행: 
  - ① etcdctl endpoint status로 DB 크기 확인 → 
  - ② etcdctl compact로 3시간 이전 revision 삭제 → 
  - ③ etcdctl defrag로 모든 멤버 defrag → 
  - ④ etcd_quota_backend_bytes를 8GB로 증설. `--auto-compaction-retention=1h` 옵션으로 자동 compaction 활성화. 

Prometheus로 `etcd_mvcc_db_total_size_in_bytes` 모니터링한다.

<br/>

### Q22. Kubernetes Control Plane HA 구성과 etcd 쿼럼 전략은?
- etcd는 Raft 합의 알고리즘으로 쿼럼(과반수)이 필요하다. 3노드(장애 허용 1), 5노드(장애 허용 2)가 일반적이며, 짝수는 홀수보다 장애 허용이 낮아 비권장이다. 
- kube-apiserver는 여러 개 실행하고 LoadBalancer로 분산한다. 
- kube-scheduler와 kube-controller-manager는 리더 선출(leader election)로 Active-Standby 구성한다. 
- 멀티 AZ 배치 시 etcd는 홀수 AZ에 배치하고, 네트워크 지연이 낮은 AZ를 선택한다.
- etcd 백업은 etcdctl snapshot save로 주기적 실행하고 S3에 저장한다.

<br/>

### Q23. Pod Disruption Budget(PDB)의 실무 설정 전략은?
- PDB는 자발적 중단(voluntary disruption) 시 최소 가용 Pod 수를 보장한다. 
- minAvailable vs maxUnavailable: `minAvailable=2` 는 항상 2개 이상 유지, `maxUnavailable=1` 은 최대 1개만 중단 허용. 
- 중요 서비스는 `minAvailable=replicas-1` 로 설정하여 최소한의 중단만 허용한다. Drain 중 PDB 위반 시 Pod가 eviction되지 않아 Drain이 block된다. 
- 이때 `--disable-eviction` 옵션으로 강제 삭제하거나, PDB를 임시로 수정한다. 클러스터 업그레이드 시 PDB를 고려하여 노드를 순차적으로 Drain한다.

<br/>

### Q24. Resource Requests vs Limits의 QoS 클래스와 OOMKilled 문제 해결은?

#### QoS 클래스: 
- ① Guaranteed(Requests=Limits) - 최우선 보호, 
- ② Burstable(Requests<Limits) - 중간 보호, 
- ③ BestEffort(미설정) - 먼저 종료. 메모리 부족 시 OOM Killer가 낮은 QoS 클래스부터 종료한다. 

#### OOMKilled 해결: 
- ① Requests를 실제 사용량 기준으로 설정(VPA 권장값 참고) → 
- ② Limits를 여유있게 설정하여 spike 허용 → 
- ③ LimitRange로 네임스페이스 기본값 설정 → 
- ④ ResourceQuota로 전체 리소스 제한. 
- JVM은 `-XX:MaxRAMPercentage`로 컨테이너 메모리 인식하도록 설정한다.

<br/>

### Q25. Cluster Autoscaler vs Karpenter의 차이와 선택 기준은?
Cluster Autoscaler는 Node Group 단위로 스케일하며, Pending Pod 감지 후 10초마다 확인하여 느리다. 
- 특정 인스턴스 타입만 사용하고, 다운스케일은 10분 후 발생한다. 

Karpenter는 Pod 요구사항(CPU, 메모리, GPU)을 보고 최적의 인스턴스를 즉시 프로비저닝한다. 
- Spot/On-Demand 혼합, 다양한 인스턴스 타입 자동 선택, Consolidation으로 리소스 최적화, 빠른 스케일(초 단위)을 제공한다. 
- 소규모는 CA, 대규모/복잡한 워크로드는 Karpenter를 권장한다.

<br/>

### Q26. StatefulSet의 Headless Service와 Persistent Volume 관리는?
- Headless Service(clusterIP: None)는 개별 Pod DNS(pod-0.service.namespace.svc.cluster.local)를 제공하여 StatefulSet Pod를 직접 접근한다. 
- volumeClaimTemplates는 각 Pod에 독립적인 PVC를 자동 생성하고, Pod 재시작 시 동일한 PVC를 재연결한다. 
- Pod 삭제 시 PVC는 보존되며, StatefulSet 삭제 시에도 수동 삭제가 필요하다. 
- 순서 보장: pod-0부터 순차 생성, 역순 삭제. podManagementPolicy: OrderedReady(순차) vs Parallel(병렬). partition을 사용한 Canary 업데이트가 가능하다.

<br/>

### Q27. CronJob의 시간대 문제와 실패 처리 전략은?
- CronJob은 UTC 기준으로 동작하므로 한국 시간(KST, UTC+9) 고려가 필요하다. timeZone 필드(K8s 1.25+)로 명시적 설정 가능하다. 
- concurrencyPolicy: Allow(중복 실행 허용), Forbid(이전 Job 완료 전 skip), Replace(이전 Job 종료 후 실행). 
- startingDeadlineSeconds는 스케줄 놓쳤을 때 재시도 기한이다. 실패 처리: backoffLimit으로 재시도 횟수 제한, 
- restartPolicy: OnFailure로 Pod 재시작. 멱등성 보장이 중요하며, 분산 락(Redis, etcd)으로 중복 실행 방지한다.

<br/>

### Q28. DaemonSet의 업데이트 전략과 노드 선택 방법은?
- DaemonSet은 모든(또는 특정) 노드에 정확히 1개 Pod를 실행한다. 
- updateStrategy: RollingUpdate(순차 업데이트, maxUnavailable로 제어) vs OnDelete(수동 삭제 시 업데이트). 
- RollingUpdate는 한 번에 하나씩 업데이트하여 안전하다. 
- 노드 선택: nodeSelector(단순), nodeAffinity(고급), tolerations(Taint 허용)를 조합한다. 
- 특정 노드 제외는 nodeName AntiAffinity로 설정한다. 
- Monitoring Agent(node-exporter), CNI, kube-proxy는 DaemonSet으로 배포하며, 마스터 노드도 포함하려면 Toleration을 추가한다.

<br/>

### Q29. Admission Webhook(Mutating/Validating)의 실무 활용과 구현 방법은?
- Admission Webhook은 리소스 생성/수정 시 검증/변환을 수행한다. 
- Mutating Webhook은 리소스를 수정(sidecar 주입, label 추가)하고, Validating Webhook은 검증(naming 규칙, 보안 정책)한다. 

#### 실무 활용: 
- ① Istio/Linkerd의 sidecar 자동 주입 → 
- ② OPA Gatekeeper의 정책 검증 → 
- ③ Vault의 Secret 주입 → 
- ④ 커스텀 검증(팀별 네임스페이스 규칙). 구현: Webhook 서버(Go/Python) + TLS 인증서 + MutatingWebhookConfiguration/ValidatingWebhookConfiguration 리소스. failurePolicy: Ignore(실패 시 허용) vs Fail(실패 시 거부).

<br/>

### Q30. Kubernetes API 서버의 Rate Limiting과 Priority & Fairness는?
- API Priority & Fairness(APF, K8s 1.20+)는 클라이언트 요청을 분류하여 공정하게 처리한다.
- FlowSchema는 요청을 분류하고, PriorityLevelConfiguration은 동시 실행 수와 큐 길이를 정의한다. 
- system-leader-election(높음), workload-high(중간), workload-low(낮음) 등 우선순위를 부여한다. 
- Rate Limiting은 `--max-requests-inflight`(기본 400), `--max-mutating-requests-inflight`(기본 200)로 제어한다. 
- 대규모 클러스터에서 List 요청이 API 서버를 과부하시킬 수 있으므로, Informer의 resync period를 늘리고, Pagination을 사용한다.

> **💡 용어 설명**: 
> - 고급 운영 관련 용어들(etcd, Compaction, Defragmentation, PDB, QoS, StatefulSet, Headless Service, Admission Webhook, API Priority & Fairness 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 고급 운영](#고급-운영)** 섹션을 참고하세요.

<br/>

## 트러블슈팅 실전 (31~35번)

<br/>

### Q31. CPU Throttling 문제와 CFS Quota 최적화는?
- CPU Limits 설정 시 CFS(Completely Fair Scheduler) Quota로 제한되며, 실제 사용률이 낮아도 throttling이 발생할 수 있다. 
- `container_cpu_cfs_throttled_seconds_total` 메트릭으로 감지한다. 

#### 해결: 
- ① Limits를 제거하거나 충분히 높게 설정(Guaranteed QoS 필요 없으면) → 
- ② CPU Requests만 설정하여 스케줄링 보장 → 
- ③ `--cpu-cfs-quota=false` 로 Quota 비활성화(비권장). 
- Java 애플리케이션은 `-XX:ActiveProcessorCount` 로 CPU 개수 인식 조정한다. Requests는 실제 평균 사용량, Limits는 spike 허용 범위로 설정한다.

<br/>

### Q32. DNS 해석 지연과 ndots=5 문제 해결은?
- Pod의 /etc/resolv.conf에 ndots:5 설정으로 인해 최대 6번의 DNS 쿼리가 발생한다. 
- example.com 조회 시 example.com.ns.svc.cluster.local → example.com.svc.cluster.local → example.com.cluster.local → example.com 순서로 조회한다. 

#### 해결: 
- ① FQDN 사용(예: api.example.com.) → 
- ② dnsConfig로 ndots:2 설정 → 
- ③ CoreDNS autopath plugin 활성화 → 
- ④ NodeLocal DNSCache 사용(노드별 DNS 캐시, UDP → eBPF). 
- `coredns_dns_request_duration_seconds` 메트릭으로 응답 시간 모니터링한다.

<br/>

### Q33. ImagePullBackOff vs ErrImagePull 차이와 Private Registry 인증 문제는?
ErrImagePull은 첫 번째 이미지 pull 실패, ImagePullBackOff는 재시도 중 백오프 상태다. 

#### 원인: 
- ① 이미지 존재 안 함 → 
- ② Private Registry 인증 실패 → 
- ③ Rate Limit(Docker Hub) → 
- ④ 네트워크 문제. 

#### 해결: 
- ① imagePullSecrets로 Registry 인증(docker-registry Secret 생성) → 
- ② ServiceAccount에 imagePullSecrets 추가하여 자동 적용 → 
- ③ ImagePullPolicy를 IfNotPresent로 변경하여 로컬 이미지 우선 사용 → 
- ④ Registry Mirror 또는 Harbor 구축. 
- kubectl describe pod로 정확한 에러 확인한다.

<br/>

### Q34. Node NotReady 상태의 원인 분석과 복구 절차는?

#### Node NotReady 원인: 
- ① kubelet 중지/crash → 
- ② 네트워크 파티션 → 
- ③ 디스크/메모리 부족 → 
- ④ CNI 문제. 

#### 진단: 
- ① kubectl describe node로 Condition 확인(DiskPressure, MemoryPressure, PIDPressure) → 
- ② 노드 SSH 접속 후 systemctl status kubelet → 
- ③ journalctl -u kubelet로 로그 확인 → 
- ④ df -h, free -m로 리소스 확인. 

#### 복구: 
- ① systemctl restart kubelet → 
- ② 디스크 정리(docker system prune, /var/log/* 삭제) → 
- ③ CNI Pod 재시작 → 
- ④ 복구 안 되면 노드 교체. 
- Pod는 `--pod-eviction-timeout`(기본 5분) 후 다른 노드로 재스케줄된다.

<br/>

### Q35. Persistent Volume이 Terminating 상태에서 멈춘 경우 해결 방법은?
PV/PVC가 Terminating 상태로 멈추는 원인은 Finalizer 때문이다. Finalizer는 리소스 삭제 전 정리 작업을 보장한다. 

#### 해결: 
- ① `kubectl patch pv <pv-name> -p '{"metadata":{"finalizers":null}}'` → 
- ② `kubectl patch pvc <pvc-name> -p '{"metadata":{"finalizers":null}}'` 

사용 중인 Pod가 있으면 먼저 삭제한다. 

AWS EBS의 경우 Volume이 실제로 detach되지 않아 멈출 수 있으므로, AWS Console에서 수동 detach한다. 

Reclaim Policy가 Retain이면 PVC 삭제 후 PV가 Released 상태로 남으므로 수동 정리가 필요하다. 

`volumeBindingMode: WaitForFirstConsumer` 는 Pod 없이 PVC만 생성 시 Pending 상태로 유지된다.

> **💡 용어 설명**: 
> - 트러블슈팅 관련 용어들(CPU Throttling, CFS Quota, ndots, CoreDNS, ImagePullBackOff, Node NotReady, Finalizer 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 문제 해결](#문제-해결)** 섹션을 참고하세요.

<br/>

## 보안 & 컴플라이언스 (36~40번)

<br/>

### Q36. Pod Security Standards(PSS)와 PSA의 enforce/audit/warn 모드 차이는?
Pod Security Standards는 3가지 정책 레벨을 제공한다: 
- **Privileged**(제한 없음), **Baseline**(알려진 권한 상승 방지), **Restricted**(강력한 보안). 

Pod Security Admission(PSA)은 네임스페이스 레벨에서 적용되며 3가지 모드가 있다: 
- **enforce**(위반 시 Pod 생성 거부), **audit**(위반 로그 기록, 생성 허용), **warn**(사용자에게 경고, 생성 허용). 

실무에서는 개발 환경은 warn, 스테이징은 audit, 프로덕션은 enforce를 사용한다. 

Baseline으로 시작해 점진적으로 Restricted로 전환하며, `pod-security.kubernetes.io/enforce: restricted` 레이블을 네임스페이스에 설정한다.

<br/>

### Q37. Network Policy의 Egress 규칙과 DNS 허용 패턴은?
NetworkPolicy의 Egress는 Pod에서 나가는 트래픽을 제어한다. 

기본 deny-all 정책 후 필요한 트래픽만 허용하는 화이트리스트 방식을 권장한다. 

#### DNS 허용 필수 패턴:
```yaml
egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

#### 특정 외부 API만 허용:
- CIDR 기반 제한, Pod/Namespace Selector 조합 사용. 
- Calico GlobalNetworkPolicy는 클러스터 전체 정책을 지원하며, Cilium은 L7(HTTP) 레벨 필터링과 FQDN 기반 Egress를 제공한다.

<br/>

### Q38. IRSA(IAM Roles for Service Accounts)의 동작 원리와 구현 방법은?
IRSA는 Pod가 AWS 리소스에 접근할 때 IAM Role을 사용하도록 하는 메커니즘이다. 

#### 동작 원리: 
- ① EKS 클러스터에 OIDC Provider 생성 → 
- ② IAM Role에 Trust Relationship 설정(OIDC Provider + ServiceAccount 조건) → 
- ③ ServiceAccount에 `eks.amazonaws.com/role-arn` annotation 추가 → 
- ④ Pod 생성 시 Webhook이 AWS_ROLE_ARN, AWS_WEB_IDENTITY_TOKEN_FILE 환경변수 주입 → 
- ⑤ AWS SDK가 자동으로 STS AssumeRoleWithWebIdentity 호출. 

장점: Node IAM Role보다 세밀한 권한 제어, Pod별 권한 분리, 보안 강화. 

eksctl, Terraform으로 자동 구성 가능하며, S3, DynamoDB, RDS 접근에 필수적이다.

<br/>

### Q39. Container 보안 스캔과 Admission Controller 통합 전략은?
컨테이너 이미지 보안 스캔은 CI/CD 파이프라인과 런타임 양쪽에서 수행해야 한다. 

#### CI/CD 단계: 
- Trivy, Clair, Anchore로 빌드 시 취약점 스캔, 심각도 기준(Critical/High)으로 빌드 실패 처리. 

#### 런타임 단계: 
- Admission Webhook(Kyverno, OPA Gatekeeper)으로 배포 전 검증, 서명되지 않은 이미지 차단(Sigstore/Cosign). 

#### 정책 예시:
- 특정 레지스트리만 허용, latest 태그 금지, 루트 사용자 실행 금지, privileged 컨테이너 차단. 

Falco로 런타임 이상 행위 탐지, Aqua Security/Sysdig로 통합 보안 관리.

<br/>

### Q40. Secrets 암호화와 Sealed Secrets vs External Secrets Operator 비교는?
Kubernetes Secret은 기본적으로 etcd에 평문 저장되므로 암호화가 필수다. 

#### 옵션 비교:

**etcd 암호화 (EncryptionConfiguration)**:
- kube-apiserver 설정으로 etcd 저장 시 암호화, KMS(AWS/GCP) 통합 가능, 키 로테이션 복잡.

**Sealed Secrets (Bitnami)**:
- 공개키로 암호화된 SealedSecret을 Git 저장 가능, 컨트롤러가 복호화 후 Secret 생성, GitOps 친화적, 단일 클러스터 종속.

**External Secrets Operator**:
- AWS Secrets Manager, Vault, GCP Secret Manager와 동기화, 중앙 집중식 관리, 자동 로테이션, 멀티 클러스터 지원, 외부 의존성.

선택 기준: GitOps 환경은 Sealed Secrets, 멀티 클러스터/엔터프라이즈는 External Secrets Operator, 간단한 환경은 etcd 암호화.

> **💡 용어 설명**: 
> - 보안 관련 용어들(PSS, PSA, RBAC, NetworkPolicy, IRSA, Sealed Secrets, External Secrets Operator, etcd 암호화 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 보안 및 인증](#보안-및-인증)** 섹션을 참고하세요.

<br/>

## 모니터링 & 옵저버빌리티 (41~45번)

<br/>

### Q41. Prometheus의 Service Discovery와 relabel_configs 활용은?
Prometheus는 Kubernetes Service Discovery를 통해 동적으로 타겟을 발견한다. 

#### 주요 SD 메커니즘:
- **kubernetes_sd_configs**: Pod, Service, Endpoint, Node, Ingress 자동 발견.
- **relabel_configs**: 메트릭 수집 전 레이블 변환/필터링.

#### 실무 패턴:
```yaml
- source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
  action: keep
  regex: true
- source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
  action: replace
  target_label: __metrics_path__
  regex: (.+)
```

불필요한 메트릭 drop으로 카디널리티 감소, Pod annotation 기반 자동 스크래핑, 네임스페이스별 필터링으로 멀티 테넌시 지원.

<br/>

### Q42. Distributed Tracing에서 OpenTelemetry Collector의 역할과 구성은?
OpenTelemetry Collector는 traces, metrics, logs를 수집/처리/전송하는 벤더 중립 에이전트다. 

#### 주요 구성:
- **Receivers**: OTLP, Jaeger, Zipkin 프로토콜 수신
- **Processors**: Batch(배치 처리), Attributes(메타데이터 추가), Sampling(샘플링)
- **Exporters**: Jaeger, Tempo, DataDog, Elastic APM 전송

#### 배포 패턴:
- **Agent**: DaemonSet으로 각 노드에 배포, 애플리케이션 → Agent → Collector
- **Gateway**: Deployment로 중앙 집중, 여러 Agent → Gateway → Backend

Tail-based sampling으로 에러/느린 트레이스만 수집, Head-based sampling으로 전체 트래픽 감소. 

Context Propagation(W3C Trace Context)으로 서비스 간 추적 연결.

<br/>

### Q43. Kubernetes Events를 장기 보관하고 분석하는 방법은?
Kubernetes Events는 기본적으로 1시간만 보관되므로 장기 보관 전략이 필요하다. 

#### 옵션 비교:

**Event Exporter + Elasticsearch/Loki**:
- Event Exporter(Bitnami)가 Events를 감시하여 로그 시스템으로 전송, Elasticsearch로 인덱싱 후 Kibana로 시각화, 또는 Grafana Loki + LogQL로 쿼리.

**Kubernetes Event Exporter → S3**:
- Fluentd/Fluent Bit로 Events를 JSON 형태로 S3에 저장, Athena로 쿼리, 비용 효율적.

**Prometheus Metrics로 변환**:
- kube-state-metrics가 Event를 메트릭으로 노출, AlertManager로 중요 이벤트 알림.

실무에서는 경고용 Event(Warning, Error)만 별도 수집하고, Pod OOMKilled, ImagePullBackOff, NodeNotReady 등 패턴 분석에 활용.

<br/>

### Q44. Metrics Server vs Prometheus vs Custom Metrics API 차이는?
Kubernetes는 3가지 메트릭 시스템을 가진다.

#### Metrics Server:
- 경량 메트릭 수집, kubelet에서 CPU/메모리만 수집, kubectl top 명령어 지원, HPA의 Resource Metrics 소스, 15초 간격 수집, 히스토리 없음.

#### Prometheus:
- 풀스택 모니터링, 모든 메트릭 수집 가능, PromQL로 복잡한 쿼리, 장기 보관, HPA의 Custom Metrics 소스(Prometheus Adapter 필요), Alert 기능.

#### Custom Metrics API:
- HPA가 커스텀 메트릭 사용하도록 표준 인터페이스 제공, Prometheus Adapter, DataDog Cluster Agent가 구현, 애플리케이션 메트릭(RPS, Queue Length) 기반 스케일링.

선택: 기본 모니터링은 Metrics Server, 프로덕션은 Prometheus, 비즈니스 메트릭 기반 스케일링은 Custom Metrics API.

<br/>

### Q45. Grafana의 Dashboard as Code와 Jsonnet 활용 전략은?
Grafana Dashboard를 코드로 관리하여 버전 관리와 자동화를 구현한다.

#### 방법:

**JSON Export/Import**:
- 기존 대시보드를 JSON으로 export, Git 저장, ConfigMap으로 자동 프로비저닝, 간단하지만 중복 많음.

**Jsonnet + Grafonnet**:
- Jsonnet 템플릿 언어로 대시보드 정의, 변수/함수/라이브러리 재사용, Grafonnet 라이브러리로 타입 안전성, 100개 대시보드도 관리 용이.

**Terraform Grafana Provider**:
- Terraform으로 대시보드, DataSource, Alert 관리, 인프라와 통합 관리.

실무 패턴: 템플릿 대시보드(Node, Pod, Ingress)를 Jsonnet으로 작성, 환경별 변수(dev/staging/prod) 주입, CI/CD로 자동 배포, 팀별 폴더 분리.

> **💡 용어 설명**: 
> - 모니터링 관련 용어들(Liveness Probe, Readiness Probe, Startup Probe, Prometheus, Metrics Server, Custom Metrics API, OpenTelemetry, Distributed Tracing 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 모니터링 및 로깅](#모니터링-및-로깅)** 섹션을 참고하세요.

<br/>

## 고급 스케줄링 (46~50번)

<br/>

### Q46. Pod Priority와 Preemption의 실무 적용 전략은?
Pod Priority는 리소스 부족 시 어떤 Pod를 먼저 종료할지 결정한다.

#### PriorityClass 정의:
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "Critical system pods"
```

#### 우선순위 전략:
- **System-critical**(1억): kube-system 컴포넌트
- **Production-high**(100만): 핵심 서비스
- **Production-normal**(10만): 일반 서비스  
- **Best-effort**(0): 배치 작업

Preemption(선점)은 높은 우선순위 Pod를 위해 낮은 우선순위 Pod를 축출한다. 

주의사항: PDB와 함께 사용하여 과도한 Preemption 방지, preemptionPolicy: Never로 선점 비활성화 가능, 리소스 할당량과 조합하여 공정성 보장.

<br/>

### Q47. Topology Spread Constraints vs Pod Anti-Affinity 선택 기준은?
두 메커니즘 모두 Pod 분산을 제어하지만 접근 방식이 다르다.

#### Pod Anti-Affinity:
- 특정 Label Pod와 같은 노드/AZ에 배치되지 않도록 제한, 이진법적(배치 가능/불가능), 엄격한 분리.

#### Topology Spread Constraints:
- Pod를 토폴로지 도메인(노드/AZ/리전)에 균등 분산, maxSkew로 불균형 허용 범위 설정, 유연한 분산.

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: web
```

선택 기준: 절대적 분리(DB Primary/Replica)는 Anti-Affinity, 균등 분산(Stateless 앱)은 Topology Spread, 멀티 AZ 고가용성은 Topology Spread with maxSkew=1.

<br/>

### Q48. Node의 Taint Effect(NoSchedule/PreferNoSchedule/NoExecute) 차이와 활용은?
Taint는 노드에 설정하여 특정 Pod만 스케줄되도록 제한한다.

#### Effect 종류:

**NoSchedule**:
- Toleration 없는 Pod는 스케줄 안 됨, 기존 Pod는 영향 없음, 신규 워크로드 차단.

**PreferNoSchedule**:
- 가능하면 스케줄 안 하지만 리소스 부족 시 허용, 소프트 제약, 우선순위 낮은 워크로드.

**NoExecute**:
- 기존 Pod도 축출, Toleration 없으면 즉시 종료, tolerationSeconds로 유예 시간 설정, 노드 유지보수 시 사용.

#### 실무 활용:
```bash
# GPU 노드에 Taint 설정
kubectl taint nodes gpu-node nvidia.com/gpu=true:NoSchedule

# 유지보수 모드
kubectl taint nodes node-1 maintenance=true:NoExecute
```

Spot 인스턴스는 NoSchedule, 장애 노드는 NoExecute, 특수 하드웨어(GPU/ARM)는 Taint + Toleration 조합.

<br/>

### Q49. Scheduler Profile과 Multiple Schedulers 활용 시나리오는?
Kubernetes는 기본 스케줄러 외에 커스텀 스케줄러를 추가할 수 있다.

#### Scheduler Profile:
- 하나의 스케줄러가 여러 프로파일 제공, 플러그인 조합으로 다른 스케줄링 로직 구현.

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
- schedulerName: no-scoring-scheduler
  plugins:
    score:
      disabled:
      - name: '*'
```

#### Multiple Schedulers:
- 완전히 독립적인 스케줄러 배포, ML 워크로드용 GPU 최적화 스케줄러, 배치 작업용 빈패킹 스케줄러.

Pod에서 `schedulerName` 지정하여 선택. 

실무: 기본 스케줄러로 대부분 처리, 특수 요구사항(Volcano for Batch, Yunikorn for Multi-tenancy)만 별도 스케줄러 사용.

<br/>

### Q50. Large Scale 클러스터(1000+ 노드)에서의 성능 튜닝 포인트는?
대규모 클러스터는 API Server, etcd, Scheduler 병목이 발생한다.

#### API Server 튜닝:
- `--max-requests-inflight` 증가(400 → 800), `--max-mutating-requests-inflight` 증가(200 → 400), API Priority and Fairness 활용, 읽기 전용 쿼리는 캐시 사용.

#### etcd 튜닝:
- SSD 필수, `--quota-backend-bytes=8GB`, Compaction 자동화, 별도 물리 서버 배치, 5노드 클러스터로 확장.

#### Scheduler 튜닝:
- `--kube-api-qps`, `--kube-api-burst` 증가, Informer cache 최적화, IPVS 모드 사용(iptables 대신).

#### 기타:
- Node lease 메커니즘으로 heartbeat 최적화, CoreDNS 캐시 증가 및 replicas 증가, Webhook 타임아웃 단축, ResourceQuota로 폭탄 배포 방지.

Prometheus로 apiserver_request_duration_seconds, etcd_disk_backend_commit_duration_seconds 모니터링.

> **💡 용어 설명**: 
> - 고급 스케줄링 관련 용어들(PriorityClass, Preemption, Topology Spread Constraints, Taint, Toleration, Scheduler Profile 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 스케줄링 및 리소스 관리](#스케줄링-및-리소스-관리)** 섹션을 참고하세요.

<br/>

---

### 1. 왜 쿠버네티스를 사용해야 할까?

Kubernetes를 사용하면서도 **"왜 Kubernetes를 사용해야 할까?"** 에 대한 의문점에 대해서 크게 생각해본 적이 없었다.

그렇다면 Kubernetes를 사용해야만 하는 이유에 대해서 알아보자.

Kubernetes는 애플리케이션 컨테이너 배포, 확장 및 운영을 자동화하도록 설계된 오픈 소스 컨테이너 오케스트레이션 플랫폼이다. Google에서 개발했으며 현재 Cloud Native Computing Foundation에서 유지관리 하고 있다.

주요 이점은 아래와 같다.

- **Container Orchestration(컨테이너 오케스트레이션)**
  - Kubernetes는 컨테이너의 수명주기를 효율적으로 관리하여 머신 클러스터 전반에 걸쳐 배포, 확장, 종료를 처리한다. 이는 격리되고 자체 종속성이 번들로 포함된 컨테이너에서 애플리케이션을 실행하는 프로세스를 단순화한다.
- **Scalability(확장성)**
  - Kubernetes를 사용하면 간단한 명령이나 UI를 사용하거나 CPU/메모리 사용량에 따라 자동으로 애플리케이션을 자동으로 확장 및 축소할 수 있다.
- **Load Balancing(로드 밸런싱)**
  - Kubernetes는 배포가 안정적이도록 네트워크 트래픽을 분산할 수 있다. 즉, 애플리케이션의 단일 실패 지점에 대해 걱정할 필요가 없다.
- **High Availability(고가용성)**
  - Kubernetes는 자동 빈패킹, 자가 복구(응답하지 않는 컨테이너 자동으로 다시 시작), 복제, 수평 확장(필요에 따라 자동으로 애플리케이션 크기 조정)과 같은 기능을 제공하여 애플리케이션의 가용성을 보장한다.
- **Automated Rollouts and Rollbacks(자동 롤아웃 롤백)**
  - Kubernetes를 사용하여 배포된 컨테이너에 대해 원하는 상태를 설명할 수 있으며 제어된 속도로 실제 상태를 원하는 상태로 변경할 수 있다. 예를 들어 Kubernetes를 자동화하여 배포를 위한 새 컨테이너를 생성하고, 기존 컨테이너를 제거하고, 모든 리소스를 새 컨테이너로 변경시켜 줄 수 있다.
- **Service Discovery and Load Balancing(서비스 검색 및 로드 밸런싱)**
  - Kubernetes는 DNS 이름이나 자체 IP 주소를 사용하여 컨테이너를 노출할 수 있다. 컨테이너에 대한 트래픽이 높으면 Kubernetes는 배포가 안정적이도록 네트워크 트래픽의 부하를 분산하고 분산할 수 있다.
- **Storage Orchestration(스토리지 오케스트레이션)**
  - Kubernetes를 사용하면 로컬 스토리지, 퍼블릭 클라우드 공급자 등 원하는 스토리지 시스템을 자동으로 마운트할 수 있다.
- **Secret and Configuration Management(Secret 및 Configmap 관리)**
  - Kubernetes는 비밀번호, OAuth 토큰, SSH 키와 같은 민감한 정보를 관리할 수 있다. 컨테이너 이미지를 다시 빌드하거나 스택 구성에 Secret을 노출하지 않고도 비밀과 애플리케이션 구성을 배포하고 업데이트할 수 있다.
- **Self-healing(자가 치유)**
  - Kubernetes는 실패한 컨테이너를 다시 시작하고, 사용자 정의 상태 검사에 응답하지 않는 컨테이너를 교체하며, 서비스 준비가 될 때까지 클라이언트에 알리지 않는다.
- **Declarative Configuration(선언적 구성)**
  - 시스템의 원하는 상태를 YAML 또는 JSON 파일로 선언적으로 정의할 수 있으며, Kubernetes는 자동으로 이 상태를 유지한다.

#### 컨테이너 오케스트레이션(Container Orchestration)이란?

컨테이너 오케스트레이션은 컨테이너 수명주기를 자동으로 관리하는 것이다. 여기에는 컨테이너의 배포, 확장, 네트워킹, 수명주기 관리 등 다양한 활동이 포함된다.

즉, 컨테이너 오케스트레이션은 개별 구성 요소와 애플리케이션 계층의 작업을 구성하는 프로세스를 의미한다.

##### 컨테이너 오케스트레이션이 중요한 이유

- **Efficiency(효율성)**: 많은 수의 컨테이너를 효율적으로 관리하고 확장한다.
- **Load Balancing(로드 밸런싱)**: 컨테이너 간에 로드와 트래픽을 자동으로 분산한다.
- **High Availability(고가용성)**: 컨테이너 복제본 및 교체를 관리하여 가동 중지 시간을 방지한다.

##### 컨테이너 오케스트레이션의 주요 구성 요소

- **Container(컨테이너)**: 코드, 런타임, 시스템 도구, 라이브러리 및 설정을 포함하여 소프트웨어를 실행하는 데 필요한 모든 것이 포함된 경량의 독립형 실행 가능 패키지이다.
- **Pod(파드)**: 하나 이상의 컨테이너를 호스팅할 수 있는 Kubernetes에서 배포 가능한 가장 작은 단위이다.
- **Node(노드)**: Kubernetes의 작업자 머신으로, 클러스터에 따라 가상 머신일 수도 있고 물리적 머신일 수도 있다.
- **Cluster(클러스터)**: Kubernetes에서 관리하는 컨테이너화된 애플리케이션을 실행하는 노드 집합이다.

##### 기타 컨테이너 오케스트레이션 도구

Kubernetes 외에도 오케스트레이션 기능을 제공하는 Docker Swarm 및 Apache Mesos와 같은 다른 도구가 있다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

### 2. Kubernetes 구성요소란?

Kubernetes는 머신 클러스터 전체에서 컨테이너화된 애플리케이션을 관리하기 위한 시스템이다.

다양한 리소스와 구성 요소를 사용하여 애플리케이션 배포 및 관리의 다양한 측면을 처리한다.

Kubernetes 내에서 `kube-system` 네임스페이스에는 Kubernetes 클러스터에서 중요한 역할을 하는 여러 중요한 시스템 Pod가 포함되어 있다.

#### Control Plane 컴포넌트

##### kube-apiserver

- 전체 Kubernetes 클러스터의 중앙 제어를 담당한다.
- 내부 시스템 구성 요소는 물론 외부 사용자가 사용하는 Kubernetes API를 제공한다.
- Pod가 생성되면 `kube-apiserver`는 요청을 처리하고  Pod 정보를 etcd 데이터베이스에 저장한다.



##### etcd

- 모든 클러스터 데이터에 대한 Kubernetes의 백업 저장소로 사용되는 일관되고 가용성이 높은 키 값 저장소이다.
- Pod가 생성되면 해당 구성과 상태가 `etcd`에 저장되므로 클러스터 상태가 유지되고 장애 발생 시 복구될 수 있다.



##### kube-scheduler

- 할당된 노드가 없는 새로 생성된 Pod를 감시하고 리소스 요구 사항, 선호도 사양, 데이터 지역성, 워크로드 간 등 다양한 일정 기준에 따라 실행할 노드를 선택한다.
- Pod가 생성된 후 `kube-scheduler`는 이를 적합한 노드에 할당한다.



##### kube-controller-manager

- 클러스터에서 일상적인 작업을 처리하는 background threads 컨트롤러 프로세스를 실행한다.
- Pod 생성 시 `kube-controller-manager`의 관련 컨트롤러는 Pod의 실제 상태가 사용자가 지정한 원하는 상태와 일치하는지 확인한다.

#### Node 컴포넌트

##### kubelet

- 클러스터의 각 노드에서 실행되는 kubelet은 컨테이너가 Pod에서 실행되는지 확인하는 역할을 한다.
- Pod가 노드에 예약되면 해당 노드의 kubelet은 `kube-apiserver`의 요청을 받아 Pod에 지정된 컨테이너를 시작한다.



##### kube-proxy

- 각 노드에서 실행되며 네트워크 프록시로, 클러스터 내부 또는 외부의 네트워크 세션에서 Pod로의 네트워크 통신을 허용하는 네트워크 규칙을 유지한다.
- Pod가 생성되면 `kube-proxy`는 파드의 IP 주소로 IP 전달을 허용하도록 노드의 네트워크 규칙을 업데이트 한다.



##### DNS 서비스(ex: CoreDNS)

- Kubernetes 클러스터에 DNS 서비스를 제공하여 서비스 및 Pod 이름을 IP 주소로 변환한다.
- Pod가 생성되면 IP 주소와 DNS 이름을 얻는다. `CoreDNS`는 레코드를 업데이트하여 클러스터 내의 DNS 이름을 통해 Pod에 액세스할 수 있도록 한다.



##### Container Runtime

- 컨테이너 런타임은 컨테이너 실행을 담당하는 소프트웨어이다.
- Containerd, CRI와 같은 컨테이너 런타임을 지원한다.



##### Addon

- `Addon`은 쿠버네티스 리소스(데몬셋, 디폴로이먼트 등)을 이용하여 클러스터 기능을 구현한다.
- 클러스터 단위의 기능을 제공하기 때문에 애드온에 대한 네임스페이스 리소스는 kube-system 네임스페이스에 속한다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

### 3. Kubernetes Pod 생성 방식

1. **kubectl (Execute)**:

   - 사용자가 `kubectl apply -f k8s-deployment.yml`을 실행한다.
   - YAML을 JSON으로 변환하여 kube-apiserver로 전송한다.

2. **kube-apiserver (Processing)**:

   - API 서버가 배포 요청을 받는다.
   - 쿠버네티스 데이터베이스에 배포 세부 정보(객체 정의)를 유지한다.

3. **etcd (Data Storage)**:

   - etcd는 쿠버네티스에서 구성 및 상태 정보를 포함한 데이터를 지속적으로 저장하는데 사용되는 고가용성 키-값 저장소이다.
   - 배포 리소스가 etcd에 저장되면 컨트롤러 매니저에게 알림이 전송된다.

4. **kube-controller-manager (Resource Creation)**:

   - 컨트롤러 매니저는 배포 시 지정된 replica 수에 따라 pod 리소스를 생성한다.

5. **kube-scheduler (Scheduling)**:

   - 스케줄러는 큐 상태를 모니터링하고 인프라스트럭처의 health를 평가한다.
   - 최적의 노드를 선정하기 위해 노드 필터링 및 순위 매기기(ranking)를 수행한다.
   - 스케줄러는 `nodeName` 필드로 선택된 노드를 나타내며, etcd에서 pod의 상태를 `scheduled`으로 업데이트한다.

6. **kubelet (Node-Level Execution)**:

   - 각 워커 노드는 마스터 노드/컨트롤 플레인과 통신하는 `kubelet`을 실행한다.
   - `kubelet`은 pod에 지정된 컨테이너가 실행 중인지 확인한다.
   - 컨트롤 플레인의 지시에 따라 노드에서 작업을 실행한다.

7. **Container Runtime Interface (CRI) Daemon (Container Creation)**:

   - 배포가 여러 복제본을 지정하는 경우, 각 작업은 etcd에서 `scheduled`으로 표시된다.
   - `kubelet`은 pod 템플릿을 검색하고 컨테이너 런타임 인터페이스(CRI) 데몬에게 컨테이너 생성을 지시한다.
   - `kubelet`에 의해 호출되어 Pod 내의 컨테이너를 생성 한다.

8. **kubelet (Status Update)**:
   - CRI 데몬 작업이 완료되면 `kubelet`은 `readiness` 및 `liveness` 프로브 검사를 수행한다.
   - 이 검사를 통과하면 pod의 상태가 `running`으로 업데이트된다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

### 4. Kubernetes API Group & RBAC(Role Based Access Control)

#### API Group

쿠버네티스 API 그룹(API Group)은 쿠버네티스 API 리소스들을 관리하기 위해 그룹화한 것이다. API 그룹을 통해 관련된 리소스를 분류하고, 버전 관리를 효율적으로 수행할 수 있다.

쿠버네티스 API는 크게 Core Group과 Named Group으로 나뉜다.
![Kubernetes API Group](./img/Kubernetes_API_Group.png)

- Image Reference : https://cloud.redhat.com/blog/kubernetes-deep-dive-api-server-part-1

##### 1. Core Group

Core Group은 기본적인 쿠버네티스 리소스를 포함하는 그룹으로, API 그룹 이름이 공백 문자열("")로 지정된다.

이 그룹에는 파드(Pods), 서비스(Services), 레플리케이션컨트롤러(ReplicationControllers), 노드(Nodes), 네임스페이스(Namespaces) 등 쿠버네티스의 핵심 기능을 제공하는 리소스가 포함된다.



예를들어 Core Group의 `pods` 리소스에 대한 권한을 설정할 때 다음과 같이 작성한다.

```yaml
apiGroups: [""]
resources: ["pods"]
```

##### 2. Named Group

Named Group은 Core Group 외의 특정한 이름을 가진 API 그룹이다.

이 그룹에는 애플리케이션 관련 리소스, 보안 관련 리소스, 구성 관련 리소스, 그 외 다양한 확장 리소스 등이 포함될 수 있다. 대표적인 Named Group으로는 `extensions, apps, networking.k8s.io, rbac.authorization.k8s.io` 등이 있다.



예를 들어, apps API 그룹의 deployments 리소스에 대한 권한을 설정할 때 다음과 같이 작성한다.

```yaml
apiGroups: ["apps"]
resources: ["deployments"]
```

<br/>

#### RBAC(Role Based Access Control)

쿠버네티스의 RBAC (Role-Based Access Control)은 쿠버네티스 클러스터 내에서 리소스에 대한 접근 권한을 사용자나 그룹에게 부여하는 보안 메커니즘(Authorization)이다. RBAC을 통해 특정 사용자에게 필요한 최소한의 권한만 부여함으로써 클러스터의 리소스와 정보를 안전하게 보호할 수 있다.

쿠버네티스에서는 `Role, ClusterRole, RoleBinding, ClusterRoleBinding` 이렇게 네 가지 요소를 사용하여 RBAC을 구현한다.

##### 1. Role

Role은 쿠버네티스의 특정 네임스페이스(namespace) 내에서 리소스에 대한 접근 권한을 정의하는 객체이다.

Role은 어떤 종류의 리소스에 대한 권한을 설정할지, 그리고 그 권한이 어떤 동작(예: get, list, create, update 등)을 포함하는지 명시한다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: gitlab-runner-role
  # kubectl apply 할 때 적용할 namespace 지정
  #namespace:
rules:
  - apiGroups: ["extensions", "apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods", "services", "secrets", "pods/exec", "serviceaccounts"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
출처: https://somaz.tistory.com/199 [Somaz의 IT 공부 일지:티스토리]
```

extensions 및 apps API 그룹에 속하는 deployments 리소스에 대한 권한

- get: 리소스 조회
- list: 리소스 목록 조회
- watch: 리소스 변경 사항 감시
- create: 리소스 생성
- update: 리소스 수정
- patch: 리소스 일부 수정
- delete: 리소스 삭제

core API 그룹 (apiGroups 필드에 빈 문자열 ""이 사용)에 속하는 리소스에 대한

- pods, services, secrets, serviceaccounts: 위와 동일한 동작 권한
- pods/exec: 파드 내에서 실행 중인 컨테이너의 명령을 실행할 수 있는 권한

##### 2. RoleBinding

RoleBinding은 Role에 정의된 권한을 사용자, 그룹, 또는 다른 서비스 계정에 연결하는 객체이다.

즉, RoleBinding을 통해 특정 사용자가 Role에 명시된 권한을 가지게 된다. RoleBinding은 특정 네임스페이스에만 국한되어 작동한다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  # kubectl apply 할 때 적용할 namespace 지정
  #namespace:
  name: gitlab-runner-role-binding
subjects:
  - kind: ServiceAccount
    name: default
    # kubectl apply 할 때 적용할 namespace 지정
    #namespace:
roleRef:
  kind: Role
  name: gitlab-runner-role
  apiGroup: rbac.authorization.k8s.io
```

#### Reference

- [Kubernetes API Server, Group / RBAC란?](https://somaz.tistory.com/199)

---

### 5. Kubernetes Secret

Kubernetes 시크릿은 비밀번호, API 키, 토큰 또는 인증서와 같은 민감한 정보를 Kubernetes 클러스터 내에 안전하게 저장하는 데 사용된다. 민감한 데이터를 애플리케이션 코드 및 구성 파일과 분리하는 데 도움이 된다. 시크릿은 클러스터의 파드 및 컨테이너에서 사용할 파일 또는 환경 변수로 마운트할 수 있다.

Kubernetes Secrets으로 저장할 수 있는 리소스는 아래와 같다.

- **Opaque Secrets**: 임의의 사용자 정의 데이터를 저장하는 일반적인 목적의 시크릿
- **Service account token Secrets**: 서비스 계정 인증을 위한 토큰을 저장
- **Docker config Secrets**: 프라이빗 레지스트리 인증 정보를 저장
- **Basic authentication Secret**: 기본 인증 자격 증명을 저장
- **SSH authentication secrets**: SSH 인증 키를 저장
- **TLS secrets**: TLS 인증서와 키를 저장
- **Bootstrap token Secrets**: 부트스트랩 토큰을 저장
- **External Secrets**: 외부 시크릿 관리 시스템과 통합하기 위한 시크릿

시크릿 사용 시 주의사항:
- 시크릿은 base64로 인코딩되어 저장되지만, 이는 암호화가 아님
- ETCD에 저장될 때 암호화를 활성화하는 것을 권장
- RBAC를 통해 시크릿 접근 권한을 제한해야 함
- 필요한 경우에만 시크릿을 Pod에 마운트

#### Reference

- [Kubernetes Secret이란?](https://somaz.tistory.com/220)

---

### 6. Kubernetes Service Type & ExternalTrafficPoilcy

#### Kubernetes Service Type

Kubernetes에서 서비스는 논리적 Pod 세트와 이에 액세스하는 정책을 정의한다. 서비스 유형은 서비스가 네트워크에 노출되는 방식을 지정한다.

주요 서비스 유형은 다음과 같다.

- **ClusterIP**: 클러스터 내에서만 접속 가능한 서비스를 제공하는 기본 서비스 유형이다.
- **NodePort**: 정적 포트에서 각 노드의 IP에 대한 서비스를 노출한다. `<NodeIP>:<NodePort>`를 요청하여 클러스터 외부에서 NodePort 서비스에 연결할 수 있다.
- **LoadBalancer**: 현재 클라우드에 외부 로드 밸런서를 생성하고(지원되는 경우) 고정 외부 IP를 서비스에 할당한다.
- **ExternalName**: 해당 값과 함께 CNAME 레코드를 반환하여 `externalName` 필드(예: `foo.bar.example.com`)의 콘텐츠에 서비스를 매핑한다.

#### ExternalTrafficPolicy

`externalTrafficPolicy`는 수신 트래픽이 라우팅되는 방식을 제어하는 `​​LoadBalancer` 또는 `NodePort` 유형의 서비스 옵션이다. `Cluster` 또는 `Local`이라는 두 가지 값을 가질 수 있다.

- **Cluster**: 트래픽은 임의의 노드로 라우팅되며, 해당 노드에 서비스용 Pod가 없으면 트래픽은 있는 노드로 전달된다. 이로 인해 추가 홉이 발생하고 소스 IP 주소가 모호해질 수 있다.
- **Local**: 트래픽은 서비스용 Pod가 있는 노드로만 라우팅된다. 트래픽이 파드 없이 노드에 도달하면 전달되지 않고 삭제된다. 이렇게 하면 원래 소스 IP 주소가 유지되지만 파드 전체에 트래픽이 고르지 않게 분산될 수 있다.

---

### 7. Kubernetes Persistent Volumes (PV) and Persistent Volume Claims (PVC) and StorageClass and CSI(Constainer Storage Interface)

```mermaid
graph TD
    PV("Persistent Volume (PV)")
    PVC("Persistent Volume Claim (PVC)")
    Pod("Pod")
    Retain("Retain Policy")
    Delete("Delete Policy")
    Recycle("Recycle Policy")
    Provisioning("Provisioning")
    Binding("Binding")
    Using("Using")
    Releasing("Releasing")
    Reclaiming("Reclaiming")
    SC("Storage Class")
    Dynamic("Dynamic Provisioning")
    Static("Static Provisioning")
    CSI("CSI-Driver")
    Block("Block Storage")
    File("File Storage")
    Object("Object Storage")

    PV -- "Bound by" --> PVC
    PVC -- "Referenced by" --> Pod

    PV -- "Retain" --> Retain
    PV -- "Delete" --> Delete
    PV -- "Recycle" --> Recycle

    Provisioning -- "leads to" --> Binding
    Binding -- "leads to" --> Using
    Using -- "leads to" --> Releasing
    Releasing -- "leads to" --> Reclaiming

    SC -- "creates" --> PV
    SC -- "Defines provisioning" --> Dynamic
    SC -- "Defines provisioning" --> Static

    CSI -- "Manages" --> Block
    CSI -- "Manages" --> File
    CSI -- "Manages" --> Object

    PVC -- "Can specify" --> SC
    PV -- "Managed by" --> CSI
```

#### Persistent Volumes(PV)

- Persistent Volumes(PV)은 관리자에 의해 프로비저닝되거나 스토리지 클래스를 사용하여 동적으로 프로비저닝된 클러스터 내의 저장소이다.
- PV는 노드처럼 클러스터의 리소스로 존재하며 사용자에 의해 클레임될 수 있다.

- 주요 특징:
  - **파드와 독립적인 생명주기**: PV는 사용하는 개별 파드의 생명주기와 독립적이다.
  - **저장소 추상화**: 저장소 프로비저닝 및 사용에 대한 세부 사항을 추상화한다.
  - **다양한 접근 모드 지원**: `ReadWriteOnce, ReadOnlyMany, ReadWriteMany` 등의 모드를 지원한다.
    - `ReadWriteOnce`: 볼륨이 단일 노드에 의해 읽기-쓰기로 마운트될 수 있다.
    - `ReadOnlyMany`: 볼륨이 여러 노드에 의해 읽기 전용으로 마운트될 수 있다.
    - `ReadWriteMany`: 볼륨이 여러 노드에 의해 읽기-쓰기로 마운트될 수 있다.

#### Persistent Volume Claims(PVC)

- Persistent Volume Claims(PVC)은 사용자의 저장소 요청이다.
- 파드가 노드 리소스를 사용하는 것과 마찬가지로, PVC는 PV 리소스를 사용한다.

- 주요 특징:

  - **저장소 요청**: 사용자는 특정 크기와 접근 모드를 요청한다.
  - **바인딩**: PVC는 클러스터 내의 적합한 PV에 자동으로 바인딩된다.
  - **파드에서의 사용**: PVC는 파드 내에서 볼륨으로 사용되며 이름으로 참조한다.

- persistentVolumeReclaimPolicy

  - PV에 설정된 이 필드는 클레임에서 해제된 후 볼륨에 대해 수행할 작업을 지정한다.

- 정책은 다음과 같다:
  - **Retain**: 기본 정책으로 해제 후 볼륨을 유지하며 데이터를 보존한다.
  - **Delete**: 동적으로 프로비저닝된 PV의 경우 PVC가 삭제될 때 기본 저장소에서 볼륨을 삭제한다.
  - **Recycle**: 동적 프로비저닝을 위해 권장되지 않는다. 이 정책은 볼륨의 데이터를 스크러빙하고 새 클레임에 사용할 수 있도록 하는 데 사용되었다.

##### PV and PVC Lifecycle

- **Provisioning(프로비저닝)**: 영구 볼륨(PV)은 스토리지 클래스를 통해 동적으로 프로비저닝되거나 관리자에 의해 수동으로 사전 프로비저닝될 수 있다.
- **Binding(바인딩)**: 사용자는 특정 크기 및 접근 모드를 요청하는 영구 볼륨 클레임(PVC)을 생성한다. PVC는 사용 가능한 PV에 바인딩된다.
- **Using(사용)**: 바인딩되면 PVC는 파드에 의해 사용될 수 있습니다. 파드는 PVC를 참조하고 기본 PV를 볼륨으로 마운트 한다.
- **Releasing(릴리스)**: 사용자가 볼륨을 완료하면 PVC를 삭제할 수 있습니다. 회수 정책에 따라 기본 PV가 다시 사용 가능해지거나 삭제된다.
- **Reclaiming(회수)**: Reclaim 정책이 `Retain`로 설정된 경우 PVC 삭제 후 PV는 클러스터에 유지되며, `Delete`인 경우 PV 및 외부 인프라의 관련 스토리지 자산이 삭제된다.

#### StorageClass

StorageClass는 관리자가 제공하는 스토리지의 "클래스"를 설명하는 방법을 제공한다.

기본 스토리지 플랫폼의 세부정보를 추상화하고 PV를 동적으로 프로비저닝하는 표준화된 방법을 제공한다.

주요 측면:

- **프로비저닝(Provisioning)**: 동적 또는 정적일 수 있으며 스토리지 할당 방법을 정의한다.
- **매개변수(Parameters)**: 기본 스토리지 제공자에 따라 다양한 StorageClass가 서로 다른 매개변수를 가질 수 있다.
- **바인딩(Binding)**: PVC는 StorageClass를 지정할 수 있습니다. 동일한 클래스의 PV만 PVC에 바인딩될 수 있다.

##### Container Storage Interface(CSI)

컨테이너 스토리지 인터페이스(CSI)는 쿠버네티스와 같은 컨테이너 오케스트레이션 시스템(COS)에서 다양한 블록 및 파일 스토리지 시스템을 컨테이너화된 워크로드에 노출시키기 위한 표준이다. CSI의 목표는 스토리지 솔루션을 위한 일관되고 표준화된 API를 제공하여 클라우드 네이티브 생태계에서 스토리지 제품을 쉽게 통합하고 사용할 수 있게 하는 것이다.

##### CSI에서의 볼륨 유형

CSI는 다음과 같은 다양한 유형의 볼륨을 지원한다.

- **블록 스토리지**: 기본 블록 수준의 스토리지를 제공하며, 성능이 중요한 애플리케이션에 주로 사용된다.
- **파일 스토리지**: 공유 또는 전용 파일 액세스를 제공하며, 공유 스토리지 시스템에 주로 사용된다.
- **오브젝트 스토리지**: 평면 데이터 구조를 사용하여 각 객체를 별도의 데이터로 저장하며, 비정형 데이터에 주로 사용된다.

##### 파드에서 사용할 수 있는 볼륨 유형

CSI 볼륨 유형 외에도 쿠버네티스 파드에서 사용할 수 있는 여러 유형의 볼륨이 있다.

- **hostPath**: 호스트 노드의 파일 시스템에서 파일 또는 디렉토리를 파드 내부로 마운트한다. 특정 노드에 종속적인 데이터 또는 테스트에 적합하다.
- **emptyDir**: 파드의 수명과 공유되는 임시 디렉토리이다. 임시 저장소 및 동일 파드 내의 컨테이너 간 파일 공유에 유용하다.

---

### 8. Kubernetes Autoscaling

Kubernetes Auto Scaling은 Kubernetes 클러스터가 워크로드에 따라 용량을 자동으로 조정하는 기능을 말한다.

파드(Pod)에 효율적으로 실행할 수 있는 충분한 리소스가 있는지 확인하는 동시에 낭비를 방지하기 위해 리소스 사용을 최적화하는 데 도움이 된다.

#### Kubernetes Autoscaler

일반적으로 stateless 서버는 HPA를 사용하는 것이 적합하다.
VPA는 리소스를 변경하는 과정에서 pod의 재시작이 불가피하고, 하나의 node가 가질 수 있는 리소스(CPU, 메모리)에는 한계가 있기 때문이다.

- **HPA(Horizontal Pod Autoscaler)**: CPU 사용률 또는 메트릭을 기반으로 `Replication Controller, Deployment, Replication set, Statefulset`의 Pod 수를 자동으로 조정한다. 메트릭을 주기적으로 확인하고 관찰된 메트릭 값이 설정된 목표에서 벗어나는 경우 Replica 수를 조정한다. Scale out 하는 오토스케일러 이다.
- **VPA(Vertical Pod Autoscaler)**: Pod의 CPU 및 메모리 예약을 자동으로 조정하여 리소스 효율성을 보장한다. request 리소스 사용 기록을 기반으로 컨테이너의 값을 업데이트하여 각 파드가 효과적으로 실행하기에 충분한 리소스만 갖도록 한다. 변경 사항을 권장하거나 이러한 변경 사항을 자동으로 적용하도록 구성할 수 있다. Scale up 하는 오토스케일러 이다.
- **CA(Cluster Autoscaler)**: Kubernetes 클러스터 자체의 크기를 자동으로 조정한다. 리소스가 부족하여 실행에 실패한 클러스터에 파드가 있는 경우 더 많은 노드를 추가할 수 있다. 노드 사용률이 낮고 해당 파드가 다른 노드에서 예약될 수 있는 경우 이러한 노드를 제거할 수 있다.

#### Scale up vs Scale out

스케일업(수직 스케일링)과 스케일아웃(수평 스케일링)은 더 큰 부하나 수요를 처리하기 위해 시스템 용량을 증가시키기 위한 컴퓨팅 전략이다.

스케일업은 기존 서버에 CPU나 메모리와 같은 리소스를 더 많이 추가함으로써 기존 하드웨어나 소프트웨어의 용량을 증가시키는 것을 포함한다. 반면 스케일아웃은 시스템에 더 많은 노드나 인스턴스를 추가하여 여러 서버나 인스턴스에 걸쳐 부하를 효과적으로 분산시키는 것을 포함한다.

스케일업은 개별 구성 요소를 더 강력하게 만드는 데 초점을 맞추지만 스케일아웃은 더 큰 인프라에 워크로드를 분산시키는 것을 강조한다. 클라우드 컴퓨팅과 데이터 센터 관리에서 특히 중요한 개념이다.
![Scale UP and Scale Out](./img/Scale_up_out.png)

- Image Reference : https://tecoble.techcourse.co.kr/post/2021-10-12-scale-up-scale-out/

#### Reference

- [Kubernetes Autoscaling & Karpenter](https://somaz.tistory.com/235)

---

### 9. Kubernetes Probe

Kubernetes 프로브는 Kubernetes 클러스터 내의 Pod 상태를 관리하고 보장하는 데 중요한 구성 요소이다. 이를 통해 Kubernetes는 실행 중인 컨테이너에 대해 정기적인 검사를 수행하여 상태를 확인하고 애플리케이션의 상태에 따라 적절한 조치를 취할 수 있다.

Kubernetes가 사용하는 세 가지 주요 프로브 유형이 있다.

- **Liveness Probes**: Liveness Probe는 컨테이너가 제대로 실행되고 있는지 확인한다. Liveness Probes가 실패하면 Kubernetes는 파드의 다시 시작 정책에 따라 컨테이너를 종료하고 새 컨테이너를 시작한다. 애플리케이션이 실행 중이지만 진행할 수 없는 상황(e.g., a deadlock)을 포착하고 처리하는 데 사용된다.
- **Readiness Probes**: Readiness Probe는 컨테이너가 트래픽 수신을 시작할 준비가 되었는지 확인한다. Readiness Probes에 실패한 컨테이너는 Kubernetes Service로부터 트래픽을 수신하지 않는다. 이는 트래픽을 실제로 처리할 준비가 된 파드에만 트래픽이 전송되도록 하는 데 중요하며, 이는 시작 중이나 버전 업그레이드 후에 특히 유용하다.
- **Startup Probes**: Startup Probe는 컨테이너 애플리케이션이 시작된 시기를 확인하는 데 사용됩니다. 파드를 시작하는 데 오랜 시간이 걸리는 경우(예: 긴 초기화 프로세스로 인해) 시작 프로브를 사용하여 파드가 시작 단계에서 활성 프로브에 의해 종료되는 것을 방지할 수 있다. Startup Probe가 처음으로 성공하면 자체적으로 비활성화되고 Liveness Probe가 후속 검사를 대신한다.

#### Configuring Probes

Probe는 파드 사양에서 구성될 수 있다.

각 Probe 유형은 검사를 수행하는 여러 가지 방법을 지원한다.

- **HTTP GET**: Kubernetes는 컨테이너에 대해 HTTP GET 요청을 수행한다. 200~399 범위 내의 응답 코드는 성공을 나타낸다. 기타 응답 코드 또는 제한 시간 내에 연결에 실패하면 실패로 처리된다.
- **TCP Socket**: Kubernetes는 컨테이너에 대한 TCP 소켓을 열려고 시도한다. 성공은 연결 설정 기능으로 표시되고, 실패는 제한 시간 내에 소켓을 열 수 없는 것으로 표시된다.
- **exec**: Kubernetes는 컨테이너 내부에서 명령을 실행한다. 성공은 반환 코드 0으로 표시되고 다른 반환 코드는 실패를 나타낸다.

#### Prode 동작 순서

Kubernetes 프로브는 파드 사양(일반적으로 .spec.containers[] 필드 아래)에서 구성된다. Pod의 YAML 파일 내에서 각 프로브 유형을 구성하는 방법을 살펴보고 이러한 프로브가 작동하는 순서에 대해 알아본다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-application
spec:
  containers:
    - name: my-container
      image: my-image
      ports:
        - containerPort: 8080
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 15
        timeoutSeconds: 2
        periodSeconds: 5
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        timeoutSeconds: 1
        periodSeconds: 5
        failureThreshold: 1
      startupProbe:
        exec:
          command:
            - cat
            - /app/initialized
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 30
```

- **1. Startup Probe**: Pod가 시작되면 Startup Probe는 정의된 조건을 확인하기 시작한다. Startup Probe가 성공할 때까지 활성 및 준비 프로브는 비활성화된다. 구성된 제한 시간 및 실패 임계값 내에 Startup Probe가 성공하지 못하면 컨테이너가 종료되고 파드의 다시 시작 정책에 따라 다시 예약된다.
- **2. Readiness Probe**: Startup Probe가 성공하면 Readiness Probe가 시작된다. Readiness Probe는 컨테이너가 요청을 받을 준비가 되었는지 확인한다. 실패하면 Readiness 확인을 통과할 때까지 컨테이너가 서비스의 로드 밸런서에서 제거된다.
- **3. Liveness Probe**: Readiness Probe와 함께 Liveness Probe는 컨테이너가 예상대로 계속 실행되고 있는지 확인한다. Liveness Probe가 실패하면(초기 지연 이후 및 실패 임계값 내에서) 컨테이너가 다시 시작된다.

#### Reference

- [Kubernetes Probe (Liveness, Readiness, Startup)](https://somaz.tistory.com/110)

---

### 10. Kubernetes Affinity and Scheduling

쿠버네티스에서는 다음과 같은 여러 메커니즘을 통해 클러스터 내에서 파드가 배포되는 위치를 제어할 수 있다.

- 노드 셀렉터(NodeSelector)
- 어피니티(Affinity)
- 테인트 & 톨러레이션(Taints & Toleration)
- 커든(Cordon)
- 드레인(Drain)

#### 1. **노드 셀렉터(NodeSelector)**:

- 쿠버네티스에서 가장 간단한 스케줄링 제약 조건이다.
- 키-값 쌍을 사용하여 노드를 선택한다.
- 예제:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: nginx
  spec:
    containers:
      - name: nginx
        image: nginx
    nodeSelector:
      disktype: ssd
  ```

#### 2. **어피니티(Affinity)**:

- 노드 셀렉터보다 고급이며, 특정 파드 배치에 대한 규칙을 설정한다.
- 주요 유형: 노드 어피니티(Node Affinity) 및 파드 어피니티(Pod Affinity).
- 노드 어피니티:

  - `requiredDuringSchedulingIgnoredDuringExecution` 또는 `preferredDuringSchedulingIgnoredDuringExecution`으로 설정할 수 있다.
  - 예제:
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: nginx
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: disktype
                    operator: In
                    values:
                      - ssd
      containers:
        - name: nginx
          image: nginx
    ```
  - **requiredDuringSchedulingIgnoredDuringExecution**
    - 파드가 스케줄링될 때 반드시 충족해야 하는 요구사항을 정의한다. 규칙을 만족하는 노드에만 파드가 스케줄될 수 있다.
    - 특정 노드에 파드를 배치해야 할 때 사용한다. 예를 들어, 특정 라벨이 있는 노드에만 파드를 배치하고 싶은 경우 이 규칙을 사용할 수 있다.
    - 만약 이 규칙을 만족하는 노드가 없다면, 파드는 스케줄되지 않는다.
  - **preferredDuringSchedulingIgnoredDuringExecution**
    - 스케줄러에게 파드가 스케줄링될 때 선호되는(하지만 필수는 아닌) 요구사항을 알린다. 스케줄러는 이 규칙을 가능한 한 충족시키려고 시도하지만, 규칙을 만족하는 노드가 없어도 파드는 다른 노드에 스케줄될 수 있다.
    - 파드의 배치에 더 유연성을 제공하고자 할 때 사용한다. 예를 들어, 특정 노드에 파드를 선호적으로 배치하고 싶지만, 그러한 노드가 없거나 사용할 수 없는 경우 다른 노드에도 배치될 수 있도록 하고 싶을 때 사용할 수 있다.
    - 이 규칙을 만족하는 노드가 있으면 그 노드에 파드가 우선적으로 스케줄되지만, 만족하는 노드가 없어도 파드는 스케줄될 수 있다.
  - 요약하자면, `requiredDuringSchedulingIgnoredDuringExecution`은 파드의 스케줄링에 있어서 반드시 충족해야 하는 엄격한 요구사항을 정의하는 반면, `preferredDuringSchedulingIgnoredDuringExecution`은 선호되는 조건을 정의하지만, 이 조건이 충족되지 않더라도 파드가 스케줄될 수 있도록 유연성을 제공한다.

- 노드 안티-어피니티:

  - 특정 노드의 속성이나 라벨을 기반으로 하여 파드를 해당 노드로부터 멀리 배치하고자 할 때 사용한다.
  - 노드 안티-어피니티는 노드 어피니티와 유사하게 작동하지만, 반대의 목적을 가지고 있다.
  - 예제 : 이 예제에서 `requiredDuringSchedulingIgnoredDuringExecution`은 disktype이 hdd가 아닌 노드에 파드를 배치하도록 요구한다. 즉, SSD 또는 다른 유형의 디스크를 사용하는 노드에만 파드가 배치될 수 있다. 또한, `preferredDuringSchedulingIgnoredDuringExecution` 설정은 cpu가 high가 아닌 노드를 선호하지만, 이는 필수 조건이 아다. weight는 이 선호도의 중요성을 나타낸다.

  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: mypod
  spec:
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
            - matchExpressions:
                - key: disktype
                  operator: NotIn
                  values:
                    - hdd
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 1
            preference:
              matchExpressions:
                - key: cpu
                  operator: NotIn
                  values:
                    - high
    containers:
      - name: mycontainer
        image: myimage
  ```

- 파드 어피니티:
  - 다른 파드의 레이블을 기준으로 규칙을 설정하는 데 사용된다.
  - 역시 하드 어피니티와 소프트 어피니티 규칙을 정의할 수 있다.
  - 다른 파드와 가깝게 배치되기를 원할 때 사용한다.
  - 예제 : `requiredDuringSchedulingIgnoredDuringExecution` 예제에서, mypod는 `app=database` 레이블을 가진 다른 파드와 같은 호스트(kubernetes.io/hostname)에 배치되어야 한다.
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: mypod
  spec:
    affinity:
      podAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - database
            topologyKey: "kubernetes.io/hostname"
      containers:
        - name: mycontainer
          image: myimage
  ```
- 파드 안티-어피니티:
  - 파드를 특정 레이블을 가진 다른 파드로부터 멀리 배치하고자 할 때 사용한다.
  - 예제 : `requiredDuringSchedulingIgnoredDuringExecution` 예제에서, mypod는 `app=webserver` 레이블을 가진 다른 파드와는 다른 호스트(kubernetes.io/hostname)에 배치되어야 한다.
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: mypod
  spec:
    affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - webserver
            topologyKey: "kubernetes.io/hostname"
      containers:
        - name: mycontainer
          image: myimage
  ```

3. **테인트 & 톨러레이션(Taints & Toleration)**:

   - 테인트는 특정 노드에 적용되어 톨러레이션을 갖지 않는 파드를 거부한다.
   - 톨러레이션은 테인트가 적용된 노드에 스케줄링될 수 있도록 파드에 설정한다.
   - 테인트 적용 예제:
     ```
     kubectl taint nodes 노드이름 키=값:효과
     ```
   - 톨러레이션 설정 예제:
     ```yaml
     tolerations:
       - key: "key"
         operator: "Equal"
         value: "value"
         effect: "NoSchedule"
     ```

4. **커든(Cordon)**:

   - 특정 노드를 스케줄 불가능 상태로 표시하여 새로운 파드가 해당 노드에 스케줄되지 않도록 하는 데 사용된다.
   - 예제 명령어:
     ```
     kubectl cordon 노드이름
     ```

5. **드레인(Drain)**:
   - 노드에서 모든 파드를 추방하여 유지보수 또는 노드 폐기를 위해 사용된다.
   - PodDisruptionBudgets를 존중하며 `--ignore-daemonsets=true` 옵션이 사용되지 않는 한 DaemonSet으로 관리되는 파드는 제거하지 않는다.
   - 예제 명령어:
     ```
     kubectl drain 노드이름
     ```

#### Reference

- [Kubernetes Affinity and Scheduling](https://somaz.tistory.com/84)

---

### 11. Kubernetes Security

쿠버네티스는 컨테이너 기반의 애플리케이션 및 서비스를 관리하기 위한 오픈 소스 플랫폼이다.

#### 클러스터 보안

- **API 서버 보안**: API 서버는 쿠버네티스 클러스터의 핵심이며, 적절한 인증, 승인 및 인가를 통해 보호되어야 한다.
- **노드 보안**: 노드는 클러스터의 일부이며, 이들에 대한 접근은 엄격하게 통제되어야 한다.
- **네트워크 정책**: 파드 간의 통신을 제어하기 위한 네트워크 정책을 구현해야 한다.

#### 컨테이너 보안

- **이미지 보안**: 안전하지 않은 컨테이너 이미지는 취약점을 포함할 수 있으므로, 이미지 스캐닝 및 서명을 통해 보안을 유지해야 한다.
- **컨테이너 격리**: 각 컨테이너는 격리되어야 하며, 리소스 제한을 통해 다른 컨테이너 및 서비스에 영향을 미치지 않도록 해야 힌다.
- **보안 컨텍스트**: 컨테이너의 권한과 능력을 제어하기 위해 보안 컨텍스트를 사용할 수 있다.

#### 접근 제어

접근제어는 K8S(API 접근) 인증/인가로 구분된다.

##### 인증(Authentication)

- **X.509 Client Certs**: kubeconfig 에 CA crt(발급 기관 인증서) , Client crt(클라이언트 인증서) , Client key(클라이언트 개인키) 를 통해 인증
- **kubectl**: 여러 클러스터(kubeconfig)를 관리 가능 - contexts 에 클러스터와 유저 및 인증서/키 참고
- **Service Account**: 기본 서비스 어카운트(default) - 시크릿(CA crt 와 token)

##### 인가(Authorization)

- **인가 방식** : RBAC(Role, RoleBinding), ABAC, Webhook, Node Authorization
- **RBAC** : 역할 기반의 권한 관리, 사용자와 역할을 별개로 선언 후 두가지를 조합(binding)해서 사용자에게 권한을 부여하여 kubectl or API로 관리 가능
  - Namespace/Cluster - Role/ClusterRole, RoleBinding/ClusterRoleBinding, Service Account
  - Role(롤) - (RoleBinding 롤 바인딩) - Service Account(서비스 어카운트) : 롤 바인딩은 롤과 서비스 어카운트를 연결
  - Role(네임스페이스내 자원의 권한) vs ClusterRole(클러스터 수준의 자원의 권한)

#### 감사 및 로깅

- **감사 로그**: 보안 사고 조사를 위해 중요한 활동을 감사 로그에 기록해야 한다.
- **로깅**: 시스템 및 애플리케이션 로그는 보안 사고 대응 및 문제 해결에 필수적인 정보를 제공한다.

#### 예시1: Network Policy 적용

이 예에서는 Network Policy 적용하는 방법을 보여준다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 3306
```

- 해당 정책은 프런트엔드 파드(role: frontend)만 TCP 포트 3306에서 액세스할 수 있도록 데이터베이스 파드(role: db)로 들어오는 트래픽을 제한한다.

#### 예시 2: 역할 기반 액세스 제어(RBAC)

이 예에서는 특정 네임스페이스의 Pod에 읽기 전용 액세스 권한을 부여하는 역할을 생성하는 방법을 보여준다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: "example-user"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

#### 예시 3: 파드 보안 정책

이 예에서는 컨테이너가 루트로 실행되지 않도록 강제하는 파드 보안 정책을 보여준다.

```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: non-root-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  runAsUser:
    rule: MustRunAsNonRoot
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    rule: RunAsAny
  fsGroup:
    rule: RunAsAny
  volumes:
    - "*"
```

#### Reference

- [EKS Security](https://somaz.tistory.com/239)

---

### 12. Operator란? (With Kubernetes)

Kubernetes 생태계에서 Operator는 Kubernetes 애플리케이션을 패키징, 배포, 관리하는 방법이다. Kubernetes 애플리케이션은 Kubernetes에 배포되고 Kubernetes API 및 `kubectl` 도구를 사용하여 관리된다. Operator는 클러스터 상태를 감시한 다음 필요한 경우 변경을 수행하거나 요청하는 루프인 컨트롤러의 Kubernetes 원칙을 따른다. Operator는 Kubernetes를 확장하여 특정 애플리케이션의 전체 수명주기 관리를 자동화한다.

#### 개념 및 작동 방식

Operator는 본질적으로 도메인별 지식이 내장된 맞춤형 컨트롤러이다. 특정 애플리케이션을 배포, 업그레이드, 구성, 복구 및 확장하는 방법을 알고 있다. Operator 패턴은 소프트웨어에서 애플리케이션을 관리하고, 일반적인 작업을 자동화하고, Kubernetes 기반 애플리케이션 관리 방법을 제공하는 방법에 대한 운영 지식을 포착하는 것을 목표로 한다.

Operator는 사용자 정의 리소스 세트(Custom Resource)와 해당 리소스에 대한 사용자 정의 컨트롤러(Custom Controllers)로 구현된다. 사용자 정의 리소스는 애플리케이션의 구성 스키마 역할을 하며 컨트롤러는 애플리케이션의 상태가 사용자 정의 리소스에 설명된 원하는 상태와 일치하도록 작동한다.

- **사용자 정의 리소스(Custom Resource)**: 새로운 리소스 유형 생성을 허용하도록 Kubernetes API를 확장한다. 사용자 정의 리소스는 원하는 애플리케이션 상태를 정의한다.
- **사용자 정의 컨트롤러(Custom Controllers)**: 사용자 정의 리소스를 관찰하고 애플리케이션의 실제 상태가 사용자 정의 리소스에 정의된 원하는 상태와 다르다는 것을 감지하면 차이점을 조정하기 위한 조치를 취한다.

#### 수명주기(lifecycle) 관리

Operator는 애플리케이션을 관리하기 위해 Kubernetes의 `control loop` 개념을 사용한다. 애플리케이션의 상태를 지속적으로 모니터링하고 원하는 상태와의 불일치를 수정하기 위해 애플리케이션별 조치를 취한다.

- 애플리케이션 배포 및 잠재적인 지원 서비스 자동 배포
- 복잡한 상태 저장 애플리케이션을 포함하여 업그레이드 및 다운그레이드를 원활하게 처리
- 애플리케이션 구성 및 비밀 관리
- 로드 또는 기타 지표를 기반으로 자동 확장
- 오류 복구, 비정상 인스턴스 자동 교체 또는 재구성
- 백업 및 복원

#### 오퍼레이터 개발

오퍼레이터를 개발하기 위한 프레임워크 및 도구들이 있다.

- **오퍼레이터 SDK(Operator SDK)**: 오퍼레이터의 개발, 테스트, 패키징을 도와준다.
- **오퍼레이터 생명주기 관리자(Operator Lifecycle Manager) (OLM)**: 쿠버네티스 클러스터 상의 오퍼레이터들을 관리하며, 오퍼레이터의 설치, 업데이트 및 생명주기 관리를 담당한다.
- **오퍼레이터 미터링(Operator Metering)**: 오퍼레이터가 사용하는 자원에 대한 보고를 위한 것이다.

---

### 13. Kuberntes Service Account란?

먼저 간단하게 User Account와 Service Account에 대해 설명해보자면, 사용자 어카운트는 사람을 위한 것이다. 서비스 어카운트는 파드에서 실행되는 프로세스를 위한 것이다.

Kubernetes Service Account는 쿠버네티스 클러스터 내에서 실행되는 팟(Pod)이 API 서버와 상호 작용할 수 있도록 권한을 부여하는 데 사용되는 자격증명이다. 서비스 어카운트는 특정 네임스페이스(namespace)에 속하며, 자동으로 생성되거나 사용자가 직접 생성할 수 있다.  그리고 네임스페이스 생성시 디폴트 서비스 어카운트가 생성된다.

> **주의**
>
> - 쿠버네티스 1.24 버전 이전에는 서비스 계정이 최초 생성될 때 자동으로 서비스 계정 토큰이 생성되었습니다.
> - 쿠버네티스 1.24 버전 이후, 보안 강화를 위해 서비스 계정이 생성되어도 서비스 계정 토큰이 생성되지 않습니다.

#### Service Account 주요 요소

- **ServiceAccount admission 컨트롤러**: ServiceAccount admission 컨트롤러는 default Service account를 지정하지 않은 Pod에 할당하는 역할을 한다. `api-server`에 포함된다.
- **ServiceAccount Token 컨트롤러**: Token 컨트롤러는 클러스터의 각 ServiceAccount에 대한 토큰 생성 및 관리를 담당한다. `controller-manager`에 포함된다.
- **ServiceAccount 컨트롤러**: ServiceAccount 컨트롤러는 ServiceAccount 및 관련 Secret 생성 및 삭제를 관리한다. `controller-manager`에 포함된다.

#### Service Account Secret 주요 요소

- **Token**: 토큰은 서비스 계정을 대신하여 Kubernetes API 서버에 대한 요청을 인증하는 데 사용할 수 있는 JWT(JSON 웹 토큰)이다. 이 토큰은 Kubernetes API 서버의 개인 키로 서명되며 해당 공개 키(ca.crt에 있는)를 사용하여 확인할 수 있다. 토큰에는 해당 이름 및 속한 네임스페이스와 같은 서비스 계정에 대한 정보가 포함된다.
- **ca.crt**: ca.crt 파일에는 Kubernetes 클러스터에 대한 인증 기관(CA) 인증서가 포함되어 있다. 요청을 할 때 클라이언트와 API 서버 간의 신뢰를 설정하는 데 사용된다.클라이언트는 이 CA 인증서를 사용하여 API 서버의 인증서가 유효하고 동일한 CA에서 서명했는지 확인할 수 있다. 이렇게 하면 클라이언트가 악의적인 행위자가 아닌 인증된 API 서버와 통신하고 있는지 확인할 수 있다.
- **Namespace**: 네임스페이스는 Kubernetes의 다중 테넌트 아키텍처의 핵심 구성 요소이다. 네임스페이스는 클러스터 내의 리소스를 논리적으로 분리하는 데 사용되므로 여러 팀이나 프로젝트가 서로 간섭하지 않고 동일한 클러스터를 공유할 수 있다.

#### Reference

- [Kuberntes Service Account란?](https://somaz.tistory.com/221)

---

### 14. Kubernetes Custom Resource Definitions (CRDs)란?

Kubernetes 사용자 정의 리소스 정의(CRD)는 사용자 정의 리소스로 Kubernetes 기능을 확장할 수 있는 강력한 기능이다. CRD를 사용하면 파드, 배포 또는 서비스와 같은 표준 Kubernetes 리소스가 처리되는 방식과 유사한 방식으로 Kubernetes 클러스터 내에 고유한 특정 리소스를 생성할 수 있다. 이는 Kubernetes 플랫폼을 기반으로 맞춤형 애플리케이션이나 통합을 개발하는 데 매우 유용할 수 있다.

#### 커스텀 리소스(Custom Resource)란?

사용자 정의 리소스는 기본 Kubernetes 설치에서 반드시 사용할 수 있는 것은 아닌 Kubernetes API의 확장이다. 이는 기본적으로 제공되는 리소스 외에 새로운 리소스를 추가하여 요구 사항에 맞게 Kubernetes를 사용자 정의하는 방법이다.

#### CRD를 사용하는 이유는 무엇일까?

- **확장성(Extensibility)**: kubectl 및 기타 Kubernetes API 클라이언트와 함께 사용할 수 있는 자체 API로 Kubernetes를 확장할 수 있다.
- **유연성(Flexibility)**: 기본 Kubernetes 리소스처럼 작동하는 새 리소스를 정의할 수 있다.
- **통합(Integration)**: CRD는 사용자 지정 리소스를 기반으로 애플리케이션과 해당 구성 요소를 관리하는 사용자 지정 컨트롤러인 연산자를 구축하는 데 유용하다.

#### CRD는 어떻게 작동할까?

CRD를 구현하려면 다른 Kubernetes 리소스와 마찬가지로 YAML을 사용하여 정의한다. 이 정의는 새로운 종류의 리소스, 해당 이름 및 스키마를 지정합니다. 스키마는 CRD(사용자 지정 리소스라고도 함) 인스턴스 구성의 유효성을 검사하는 데 사용된다.

CRD 정의의 기본 구조는 다음과 같다.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  # Name of the CRD
  name: crdtype.mycompany.com
spec:
  # Group name to which the CRD belongs
  group: mycompany.com
  # List of versions
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                myField:
                  type: string
  # Scope of the CRD (Namespaced or Cluster)
  scope: Namespaced
  names:
    # Plural name used in the URL
    plural: crdtypes
    # Singular name used as an alias
    singular: crdtype
    # Kind is the serialized kind of the resource
    kind: CrdType
    # ShortNames allow shorter string to match your resource on kubectl
    shortNames:
      - ct
```

#### 라이프사이클 및 컨트롤러(Lifecycle and Controllers)

클러스터에서 CRD를 정의하고 적용한 후에는 Kubernetes의 다른 리소스와 마찬가지로 해당 인스턴스를 생성하고 관리할 수 있다.

다음은 사용자 정의 리소스의 기본 예이다.

```yaml
apiVersion: mycompany.com/v1
kind: CrdType
metadata:
  name: example-crdtype
spec:
  myField: "Hello, world!"
```

- 일반적으로 CRD는 CRD 자체와 사용자 정의 컨트롤러로 구성된 연산자의 일부이다. 컨트롤러는 사용자 지정 리소스와 관련된 이벤트를 감시하고 이에 따라 리소스를 생성, 업데이트, 삭제 또는 조정하여 반응한다.

#### 모범 사례 및 고려 사항

- **버전 관리(Versioning)**: 기존 리소스에 지장을 주지 않도록 CRD의 버전을 신중하게 관리하고 업그레이드 및 지원 중단을 신중하게 처리하는 것이 중요하다.
- **검증(Validation)**: CRD 정의의 OpenAPI 스키마 사양을 사용하여 사용자 지정 리소스를 검증하고 Kubernetes API에 저장되기 전에 기대치를 충족하는지 확인한다.
- **성능(Performance)**: 특히 대규모 클러스터에서 사용자 지정 컨트롤러가 성능에 미치는 영향을 주시한다.

---

### 15. Kubernetes Garbage Collection (GC)란?

Kubernetes GC(Garbage Collection)는 주로 파드, 컨테이너, 이미지 및 기타 Kubernetes 리소스와 같이 사용되지 않는 객체를 제거하는 데 중점을 두고 리소스 정리를 자동으로 관리하는 시스템이다. Kubernetes에는 3가지 주요 유형의 Garbage Collection이 있다.

- Garbage Collection of Pods and Controllers
- Container Image Garbage Collection
- Resource Finalizers

#### Kubernetes Garbage Collection Workflow

```mermaid
flowchart TB
    api["API Server"] -- "Receives Updates and Watches" --> ct["Controller"]
    ct -- "Manages Resources" --> rs["ReplicaSet, Deployments, etc."]
    rs -- "Owns" --> pods["Pods"]

    ct -- "Detects Deletions & Updates" --> gc["Garbage Collector"]
    gc -- "Removes Orphans" --> pods

    kubelet["Kubelet"] -- "Manages Pod Lifecycle" --> node["Node"]
    kubelet -- "Performs Image GC" --> img["Container Images"]
```

---

### 16. Kubernetes Graceful Shutdown

Kubernetes에서 Graceful Shutdown(안전한 종료)을 설정하는 옵션과 SIGTERM, SIGKILL 신호는 컨테이너가 종료될 한 자원 관리 및 데이터 손실을 방지하는 데 중요한 역할을 한다. 각각의 개념을 설명하면 다음과 같다.

- terminationGracePeriodSeconds
- Prestop
- SIGTERM
- SIGKILL

#### terminationGracePeriodSeconds

Pod가 종료될 때 Kubernetes가 해당 Pod에 SIGTERM 신호를 보내고, 실제로 Pod를 강제로 종료(SIGKILL)하기까지 기다리는 **유예 시간(Grace Period)** 을 설정하는 옵션이다. 즉, SIGTERM을 받은 컨테이너가 정상적으로 종료되도록 유예 시간을 주는 것이다.

- **기본값은 30초** 이며, 이 시간 동안 컨테이너가 종료되지 않으면 Kubernetes는 강제로 SIGKILL을 보내 컨테이너를 종료한다.
- 이 설정을 통해 서비스가 요청 중단 없이 안전하게 정리 작업(예: 연결 닫기, 상태 저장)을 할 수 있다.

```yaml
spec:
  terminationGracePeriodSeconds: 60 # Pod가 SIGKILL을 받기 전에 60초의 유예 시간을 줌
```

#### preStop Hook

preStop은 Pod가 종료될 때 실행할 명령어 또는 스크립트를 지정할 수 있는 Kubernetes의 Lifecycle Hook이다. Pod가 SIGTERM 신호를 받을 때 이 preStop 훅이 먼저 실행되고, 설정된 동작이 끝난 후 컨테이너가 종료되기 시작한다.

- 이 훅을 사용해 종료 전에 특정 작업을 실행할 수 있다. 예를 들어, 외부 서비스에 연결 종료를 알리거나 로그를 정리할 수 있다.
- preStop은 SIGTERM 신호가 전달되기 전에 실행되며, 실행이 완료된 후 컨테이너가 Graceful Shutdown을 진행한다.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10"] # 컨테이너 종료 전 10초 대기
```

- preStop 훅을 사용해 컨테이너 종료 전에 10초 대기하도록 하고, 이후에 SIGTERM이 발생한 후 terminationGracePeriodSeconds 동안 정리 작업을 할 수 있다.

#### SIGTERM (Terminate Signal)

- SIGTERM은 컨테이너 또는 프로세스에 정상적인 종료 요청을 보내는 신호이다.
- Graceful Shutdown을 지원하는 애플리케이션은 이 신호를 받아 처리해야 하며, 이를 통해 열려 있는 연결을 정리하거나 현재 작업을 완료하는 등의 작업을 할 수 있다.
- Kubernetes에서는 Pod가 종료될 때 기본적으로 SIGTERM을 먼저 보낸다. 이 신호를 받으면 애플리케이션은 종료를 위한 정리 작업을 진행할 수 있다.

#### SIGKILL (Kill Signal)

- SIGKILL은 강제 종료 신호로, 프로세스나 컨테이너를 즉시 종료시킨다.
- 이 신호는 강제적으로 프로세스를 중단시키므로 정리 작업을 할 수 없다. 이는 데이터 손실이나 연결 끊김을 유발할 수 있다.
- Kubernetes에서는 컨테이너가 terminationGracePeriodSeconds 동안 종료되지 않으면 SIGKILL을 보내 강제로 종료시킨다.

#### Graceful Shutdown 흐름 요약

1. Pod 종료 요청이 발생하면 Kubernetes는 먼저 해당 Pod에 SIGTERM 신호를 보낸다.
2. preStop 훅이 있는 경우, 훅이 실행되며 애플리케이션은 SIGTERM 신호가 처낸될 준비를 헌다.
3. 애플리케이션은 terminationGracePeriodSeconds 내에 SIGTERM 신호를 처리하고, 정리 작업을 수행한다.
4. terminationGracePeriodSeconds 내에 컨테이너가 종료되지 않으면 Kubernetes는 SIGKILL을 보내 컨테이너를 강제로 종료한다.

```mermaid
graph LR
    A[Pod termination request] --> B[SIGTERM sent to Pod]
    B --> C{preStop hook defined?}
    C -- Yes --> D[Execute preStop hook]
    D --> E[SIGTERM signal handled by application]
    C -- No --> E
    E --> F[Graceful shutdown within terminationGracePeriodSeconds]
    F -->|Success| G[Pod terminates cleanly]
    F -->|Timeout| H[SIGKILL sent to force termination]
```

---

### 17. Kubernetes imagePullPolicy

Kubernetes에서 `imagePullPolicy` 는 컨테이너 레지스트리에서 컨테이너 이미지를 가져오는 방법과 시기를 제어하는 ​​설정이다. 이는 Pod 사양의 각 컨테이너에 대해 구성되며 Kubernetes가 레지스트리에서 이미지를 가져와야 하는지 아니면 로컬로 캐시된 버전을 사용해야 하는지 결정한다. 세 가지 주요 `imagePullPolicy` 값이 있다.

- Always
- IfNotPresent
- Never

#### Always

- Kubernetes는 Pod가 생성될 때마다 이미지가 이미 노드에 있는 경우에도 항상 레지스트리에서 이미지를 가져온다.
- 이는 이미지 태그를 변경하지 않고 컨테이너 레지스트리에서 이미지를 자주 업데이트하는 경우에 유용하다(예: 지속적인 배포를 위해 'latest' 태그 또는 'fixed tag'를 사용하는 경우).

#### IfNotPresent

- Kubernetes는 이미지가 노드에 아직 없는 경우에만 레지스트리에서 이미지를 가져온다. 이미지가 로컬 캐시에 있으면 이미지를 다시 가져오지 않는다온
- 특정 이미지 태그(latest 제외)가 사용되는 경우 기본 정책이다. 동일한 이미지가 노드에서 이미 사용 가능한 경우 이미지를 가져오는 데 필요한 시간과 대역폭을 줄이는 데 도움이 된다.

#### Never

- Kubernetes는 레지스트리에서 이미지를 가져오지 않으며 이미지가 노드에 이미 존재할 것으로 예상한다.
- 이는 노드에 컨테이너 이미지를 수동으로 미리 로드하는 환경이나 외부 소스에서 이미지를 가져오는 것을 방지하려는 경우에 유용하다.

#### 기본 설정

- 최신 태그 사용: 최신 태그를 사용하는 경우 Kubernetes는 기본적으로 이미지 풀정책을 `Always` 으로 설정한다.
- 다른 태그 포함: 최신 태그가 아닌 태그를 지정하면 Kubernetes는 기본적으로 `IfNotPresent` 로 설정된다.

---

### 18. Kubernetes Deployment Strategy

Kubernetes에서 **배포 전략(deployment strategies)** 은 새로운 애플리케이션 버전 또는 컨테이너 이미지를 배포할 때, Pod(또는 Pod 집합)를 어떻게 업데이트할지 정의합니다. 주요 배포 전략은 두 가지이다.

- **RollingUpdate** (기본 전략)
- **Recreate**

#### RollingUpdate (기본값)

- **RollingUpdate**는 Kubernetes의 기본값이자 가장 널리 사용되는 전략이다. 배포 내의 Pod을 점진적으로 업데이트
- 롤링 업데이트 동안 Kubernetes는 새로운 버전의 Pod을 생성하고, 동시에 오래된 Pod을 소규모 배치로 종료한다. 이 과정에서 일부 Pod이 계속 실행되므로 다운타임이 최소화
- 이 전략은 **고가용성** 을 유지해야 하는 경우 이상적
- `maxUnavailable`: 업데이트 중 사용할 수 없는 Pod의 최대 수(또는 비율)를 지정한다. 예를 들어, `maxUnavailable: 25%`는 업데이트 중 최대 25%의 Pod이 다운될 수 있음을 의미
- `maxSurge`: 원하는 복제본 수를 초과하여 임시로 생성할 수 있는 추가 Pod의 최대 수(또는 비율)를 지정합한. 예를 들어, `maxSurge: 1`은 업데이트 중 임시로 하나의 추가 Pod을 생성할 수 있음을 의미
- 장점: 새로운 Pod을 점진적으로 업데이트하고 배포하여 서비스 다운타임이 없다.
- 사용 사례: 업데이트 중 연속적인 가용성이 필요한 프로덕션 환경에 이상적

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1 # 업데이트 중 최대 1개의 Pod가 다운될 수 있다.
      maxSurge: 1 # 업데이트 중 임시로 1개의 추가 Pod이 생성될 수 있다.
```

#### Recreate

- Recreate 전략에서는 Kubernetes가 기존 Pod을 모두 삭제한 후 새로운 Pod을 생성
- 이 전략은 새로운 버전이 배포될 때 오래된 애플리케이션이 실행되지 않도록 보장
- 장점: 단순하고 기존 인스턴스를 모두 종료한 후 새로운 버전을 깨끗하게 배포
- 단점: 새로운 Pod이 생성될 때까지 모든 Pod이 종료되므로 다운타임이 발생
- 사용 사례: 짧은 다운타임이 허용되거나 이전 버전을 완전히 중지해야 하는 애플리케이션에 적합

```yaml
spec:
  strategy:
    type: Recreate
```

---

### 19. Kubernetes Network Packet Flow (외부 → 클러스터)

Kubernetes 클러스터로 외부 트래픽이 전달되는 과정을 이해하면 네트워킹 문제를 효과적으로 디버깅할 수 있다. 패킷이 외부에서 Pod까지 전달되는 전체 흐름을 단계별로 살펴보자.

#### 패킷 흐름 단계

```mermaid
graph LR
    A[External Traffic] --> B[Ingress Controller / LoadBalancer]
    B --> C[Service ClusterIP]
    C --> D[kube-proxy iptables/IPVS]
    D --> E[CNI Network]
    E --> F[Pod Container Port]
    
    D -.DNAT.-> E
    E -.Overlay Network.-> F
```

#### 1. 외부 트래픽 진입점

외부 트래픽은 먼저 **Ingress Controller** 또는 **LoadBalancer**를 통해 클러스터로 진입한다.

- **Ingress Controller**: HTTP/HTTPS 트래픽을 처리하며, 도메인 기반 라우팅을 제공한다.
  - 예: NGINX Ingress, Traefik, HAProxy
- **LoadBalancer**: 클라우드 환경에서 제공하는 외부 로드 밸런서
  - 예: AWS ELB, GCP Load Balancer, Azure Load Balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
  selector:
    app: my-app
```

#### 2. Service 객체로 전달

트래픽은 **Service** 객체의 **ClusterIP**로 전달된다.

- **ClusterIP**는 실제 물리적 IP가 아닌 **가상 IP(Virtual IP)**이다.
- 이 가상 IP는 클러스터 내부에서만 유효하며, 실제 네트워크 인터페이스에 할당되지 않는다.
- Service는 Selector를 통해 매칭되는 Pod들을 찾고, 이들의 IP를 **Endpoints** 객체로 관리한다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

#### 3. kube-proxy에 의한 패킷 라우팅

**kube-proxy**가 각 노드에서 iptables 또는 IPVS 규칙을 관리하며, Service IP로 오는 패킷을 실제 Pod IP로 변환한다.

##### kube-proxy 동작 모드

- **iptables 모드** (기본값):
  - Service IP를 Pod IP로 **DNAT(Destination NAT)** 변환
  - 랜덤 방식으로 Pod 선택
  - 대규모 클러스터에서는 성능 저하 가능성

- **IPVS 모드**:
  - Linux 커널의 IPVS(IP Virtual Server) 활용
  - 더 효율적인 로드 밸런싱 알고리즘 제공
  - 대규모 클러스터에 적합

```bash
# kube-proxy 모드 확인
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode

# iptables 규칙 확인 (노드에서 실행)
sudo iptables -t nat -L -n | grep my-service
```

#### 4. CNI를 통한 Pod 네트워크 전달

**CNI(Container Network Interface)** 가 구성한 네트워크를 통해 해당 Pod의 Container 포트로 패킷이 전달된다.

##### CNI 역할

- Pod에 IP 주소 할당
- Pod 간 네트워크 연결 구성
- 네트워크 정책(NetworkPolicy) 적용

##### 주요 CNI 플러그인

- **Calico**: NetworkPolicy 지원, 확장성 우수
- **Flannel**: 간단한 오버레이 네트워크
- **Weave Net**: 암호화 지원
- **Cilium**: eBPF 기반, 고성능

```yaml
# NetworkPolicy 예제
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

#### 5. 노드 간 통신 (Overlay Network)

Pod가 다른 노드에 있는 경우, **Overlay 네트워크**를 통해 노드 간 통신이 이루어진다.

##### Overlay Network 기술

- **VXLAN**: 가장 일반적으로 사용되는 오버레이 프로토콜
- **IPIP**: IP-in-IP 터널링
- **WireGuard**: 암호화된 터널링

```bash
# VXLAN 인터페이스 확인
ip -d link show type vxlan

# CNI 설정 확인
cat /etc/cni/net.d/10-calico.conflist
```

#### 일반적인 네트워킹 문제와 디버깅

##### 1. Service Endpoints 문제

Service가 Selector와 매칭되는 Pod가 없으면 Endpoints가 생성되지 않아 **503 에러** 발생

```bash
# Endpoints 확인
kubectl get endpoints my-service

# Service와 Pod Selector 매칭 확인
kubectl get pods -l app=my-app
```

##### 2. NetworkPolicy로 인한 통신 차단

NetworkPolicy 설정으로 Pod 간 트래픽이 차단될 수 있다.

```bash
# NetworkPolicy 확인
kubectl get networkpolicies

# NetworkPolicy 상세 확인
kubectl describe networkpolicy allow-from-frontend
```

##### 3. CNI 문제

CNI 장애 시 노드 간 통신이 불가능하다.

```bash
# CNI Pod 상태 확인 (Calico 예시)
kubectl get pods -n kube-system | grep calico

# CNI 로그 확인
kubectl logs -n kube-system calico-node-xxxxx
```

##### 4. kube-proxy 장애

kube-proxy 장애 시 Service 라우팅이 불가능하다.

```bash
# kube-proxy Pod 상태 확인
kubectl get pods -n kube-system | grep kube-proxy

# kube-proxy 로그 확인
kubectl logs -n kube-system kube-proxy-xxxxx
```

#### 패킷 흐름 디버깅 도구

```bash
# 1. Pod 연결 테스트
kubectl exec -it my-pod -- curl http://my-service:80

# 2. DNS 확인
kubectl exec -it my-pod -- nslookup my-service

# 3. 네트워크 추적 (tcpdump)
kubectl exec -it my-pod -- tcpdump -i any -n port 8080

# 4. Service 상세 정보
kubectl describe service my-service

# 5. Pod 네트워크 인터페이스 확인
kubectl exec -it my-pod -- ip addr show
```

#### 전체 패킷 흐름 요약

1. **External Traffic** → Ingress/LoadBalancer로 진입
2. **Ingress/LoadBalancer** → Service ClusterIP로 라우팅
3. **Service (Virtual IP)** → kube-proxy가 인식
4. **kube-proxy** → iptables/IPVS 규칙으로 Pod IP로 DNAT 변환
5. **CNI Network** → Pod가 있는 노드로 패킷 전달 (필요시 Overlay Network)
6. **Pod Container Port** → 최종 목적지 도착

이 흐름을 이해하면 Kubernetes 네트워킹 문제를 체계적으로 디버깅할 수 있으며, 각 단계에서 발생할 수 있는 문제를 빠르게 파악할 수 있다.

#### Reference

- [Kubernetes Network Deep Dive](https://kubernetes.io/docs/concepts/services-networking/)
- [CNI Plugin Overview](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)

<br/>

---

### Q22. Pod 장애 상태(ImagePullBackOff, ErrImagePull, CrashLoopBackOff)의 원인과 해결 방법을 설명하세요.

**질문**: Kubernetes에서 Pod가 실행되지 않는 주요 장애 상태인 ImagePullBackOff, ErrImagePull, CrashLoopBackOff, CreateContainerConfigError의 원인과 동작 방식, 그리고 트러블슈팅 방법을 설명하세요.

**답변**:

#### Pod 라이프사이클과 장애 상태

Pod는 생성 후 다음과 같은 단계를 거친다:

```
Pending → ContainerCreating → Running → Succeeded/Failed
   ↓           ↓                  ↓
에러 상태들 발생 가능
```

주요 장애 상태는 kubelet이 컨테이너를 시작하는 과정에서 발생한다.

---

#### 1. ImagePullBackOff / ErrImagePull

**원인**: 컨테이너 이미지를 레지스트리에서 다운로드하지 못할 때 발생

**발생 시나리오**:
- 이미지가 존재하지 않음 (잘못된 이미지 이름/태그)
- Private Registry 인증 실패
- 네트워크 문제로 레지스트리 접근 불가
- 레지스트리 Rate Limit 초과 (DockerHub 무료 계정)

**동작 방식**:
```
1. kubelet이 CRI에 이미지 Pull 요청
2. CRI가 레지스트리에 이미지 요청
3. 실패 시 ErrImagePull 상태
4. kubelet이 재시도 (exponential backoff)
5. 계속 실패 시 ImagePullBackOff 상태로 전환
6. 재시도 간격: 10s → 20s → 40s → 80s → 160s (최대 5분)
```

**트러블슈팅**:

```bash
# 1. Pod 상태 확인
kubectl describe pod my-pod
# Events 섹션에서 에러 메시지 확인:
# "Failed to pull image "nginx:invalidtag": rpc error: code = NotFound"

# 2. 이미지 이름/태그 확인
kubectl get pod my-pod -o jsonpath='{.spec.containers[*].image}'

# 3. ImagePullSecrets 확인 (Private Registry)
kubectl get pod my-pod -o jsonpath='{.spec.imagePullSecrets}'

# 4. Secret 확인
kubectl get secret my-registry-secret -o yaml

# 5. 직접 이미지 Pull 테스트 (노드에서)
# 해당 노드에 SSH 접속 후
sudo crictl pull docker.io/library/nginx:latest
```

**해결 방법**:

```yaml
# 방법 1: 올바른 이미지 태그 지정
spec:
  containers:
  - name: app
    image: nginx:1.21  # 존재하는 태그 사용

---
# 방법 2: Private Registry 인증 (Secret 생성)
kubectl create secret docker-registry my-registry-secret \
  --docker-server=gcr.io \
  --docker-username=_json_key \
  --docker-password="$(cat key.json)" \
  --docker-email=user@example.com

# Pod에 Secret 연결
spec:
  imagePullSecrets:
  - name: my-registry-secret
  containers:
  - name: app
    image: gcr.io/my-project/my-app:v1.0

---
# 방법 3: imagePullPolicy 조정
spec:
  containers:
  - name: app
    image: nginx:latest
    imagePullPolicy: IfNotPresent  # 로컬에 있으면 Pull 안함
    # Always (기본값 for :latest)
    # Never (항상 로컬 이미지 사용)
```

---

#### 2. CrashLoopBackOff

**원인**: 컨테이너가 시작 후 즉시 종료되어 계속 재시작되는 상태

**발생 시나리오**:
- 애플리케이션 코드 에러 (Panic, Segmentation Fault)
- 설정 파일 오류
- 필요한 환경 변수 누락
- Liveness Probe 실패
- 권한 문제 (non-root 사용자로 실행 시)
- 리소스 부족 (OOMKilled)

**동작 방식**:
```
1. kubelet이 컨테이너 시작
2. 컨테이너 프로세스가 Exit Code와 함께 종료
3. kubelet이 재시작 시도 (restartPolicy: Always 기본값)
4. 실패 시 재시작 대기 시간 증가 (exponential backoff)
5. 대기 시간: 10s → 20s → 40s → 80s → 160s (최대 5분)
6. CrashLoopBackOff 상태 표시
```

**트러블슈팅**:

```bash
# 1. Pod 상태 및 재시작 횟수 확인
kubectl get pod my-pod
# NAME      READY   STATUS             RESTARTS   AGE
# my-pod    0/1     CrashLoopBackOff   5          3m

# 2. Pod 이벤트 확인
kubectl describe pod my-pod
# Events:
# Back-off restarting failed container

# 3. 로그 확인 (현재 컨테이너)
kubectl logs my-pod

# 4. 이전 컨테이너 로그 확인 (재시작 전)
kubectl logs my-pod --previous

# 5. 모든 컨테이너 로그 (Multi-container Pod)
kubectl logs my-pod --all-containers=true

# 6. Exit Code 확인
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
# Exit Code 의미:
# 0: 정상 종료
# 1: 일반 에러
# 137: SIGKILL (OOMKilled)
# 139: Segmentation Fault
# 143: SIGTERM

# 7. 리소스 사용량 확인
kubectl top pod my-pod

# 8. OOMKilled 확인
kubectl describe pod my-pod | grep -i oom
```

**해결 방법**:

```yaml
# 방법 1: 환경 변수 설정
spec:
  containers:
  - name: app
    image: myapp:v1.0
    env:
    - name: DATABASE_URL
      value: "postgresql://db:5432"
    - name: LOG_LEVEL
      value: "debug"

---
# 방법 2: 리소스 제한 조정 (OOMKilled 방지)
spec:
  containers:
  - name: app
    image: myapp:v1.0
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "512Mi"
        cpu: "500m"

---
# 방법 3: Liveness Probe 조정
spec:
  containers:
  - name: app
    image: myapp:v1.0
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 30  # 시작 시간 여유
      periodSeconds: 10
      failureThreshold: 3

---
# 방법 4: 디버깅 모드로 실행 (Command Override)
spec:
  containers:
  - name: app
    image: myapp:v1.0
    command: ["/bin/sh"]
    args: ["-c", "sleep 3600"]  # 1시간 대기 (디버깅용)
```

---

#### 3. CreateContainerConfigError

**원인**: 컨테이너 설정 생성 중 오류 발생

**발생 시나리오**:
- ConfigMap이나 Secret이 존재하지 않음
- Volume Mount 경로 오류
- 잘못된 환경 변수 참조

**동작 방식**:
```
1. kubelet이 Pod Spec을 읽음
2. ConfigMap/Secret 참조 확인
3. 리소스가 없으면 CreateContainerConfigError
4. kubelet이 주기적으로 재시도 (리소스 생성 대기)
```

**트러블슈팅**:

```bash
# 1. Pod 상태 확인
kubectl describe pod my-pod
# Events:
# Error: configmap "app-config" not found

# 2. ConfigMap 존재 확인
kubectl get configmap app-config

# 3. Secret 존재 확인
kubectl get secret app-secret

# 4. Volume 설정 확인
kubectl get pod my-pod -o yaml | grep -A 10 volumes
```

**해결 방법**:

```yaml
# 방법 1: ConfigMap 먼저 생성
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.conf: |
    server {
      listen 80;
    }

---
# 방법 2: optional 플래그 사용 (없어도 Pod 실행)
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: app-config
        optional: true  # ConfigMap 없어도 시작

---
# 방법 3: 올바른 Volume Mount
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf  # ConfigMap의 특정 키만 마운트
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
```

---

#### 4. Pending 상태

**원인**: Pod가 스케줄링되지 못하는 상태

**발생 시나리오**:
- 리소스 부족 (노드의 CPU/Memory 부족)
- PVC가 Bound되지 않음
- Node Selector/Affinity 조건 불만족
- Taints/Tolerations 불일치

**트러블슈팅**:

```bash
# 1. 스케줄링 실패 원인 확인
kubectl describe pod my-pod
# Events:
# 0/3 nodes are available: insufficient cpu.

# 2. 노드 리소스 확인
kubectl top nodes
kubectl describe nodes

# 3. PVC 상태 확인
kubectl get pvc
# STATUS가 Pending이면 PV 부족

# 4. Node Selector 확인
kubectl get pod my-pod -o jsonpath='{.spec.nodeSelector}'
```

**해결 방법**:

```yaml
# 방법 1: 리소스 요청 감소
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "100m"  # 1000m → 100m 감소
        memory: "128Mi"

---
# 방법 2: 노드 추가 (클러스터 확장)
# EKS Autoscaling 활성화 또는 수동 노드 추가

---
# 방법 3: PV 프로비저닝
# StorageClass의 provisioner 확인 후 PV 자동 생성 대기
kubectl get storageclass
```

---

#### 장애 상태 흐름도

```
Pod 생성 요청
    ↓
[Pending] ← 스케줄링 실패 (리소스 부족, Node Selector)
    ↓
[ContainerCreating]
    ↓
이미지 Pull → [ErrImagePull] → [ImagePullBackOff]
    ↓
Config 생성 → [CreateContainerConfigError]
    ↓
컨테이너 시작 → [CrashLoopBackOff] (Exit Code != 0)
    ↓
[Running]
    ↓
Liveness Probe 실패 → 재시작 → [CrashLoopBackOff]
```

---

#### 일반적인 디버깅 순서

```bash
# 1단계: Pod 상태 확인
kubectl get pod my-pod

# 2단계: 상세 이벤트 확인
kubectl describe pod my-pod

# 3단계: 로그 확인
kubectl logs my-pod --previous

# 4단계: Pod YAML 확인
kubectl get pod my-pod -o yaml

# 5단계: 노드 상태 확인 (Pending 시)
kubectl describe node <node-name>

# 6단계: 리소스 사용량 확인
kubectl top pod my-pod
kubectl top node

# 7단계: 임시 디버깅 Pod 실행
kubectl run debug --image=busybox -it --rm -- /bin/sh
```

#### 요약

| 상태 | 원인 | 주요 해결 방법 |
|------|------|----------------|
| **ImagePullBackOff** | 이미지 다운로드 실패 | 이미지 태그 확인, imagePullSecrets 추가 |
| **CrashLoopBackOff** | 컨테이너 즉시 종료 | 로그 확인, 환경 변수/리소스 조정 |
| **CreateContainerConfigError** | ConfigMap/Secret 없음 | 리소스 먼저 생성, optional 플래그 |
| **Pending** | 스케줄링 실패 | 노드 리소스 확인, Node Selector 조정 |

이러한 장애 상태들을 이해하면 Kubernetes에서 Pod가 실행되지 않는 문제를 빠르게 진단하고 해결할 수 있다.

<br/>

---