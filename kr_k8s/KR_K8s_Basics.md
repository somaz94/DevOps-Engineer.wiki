# Kubernetes 기본 개념

### 1. 왜 Kubernetes를 사용해야 할까?

> 한 줄 답: **컨테이너의 배포·확장·복구를 자동화하는 오케스트레이션 플랫폼으로, 자가 치유·오토스케일링·로드밸런싱·선언적 구성·무중단 롤아웃/롤백을 제공해 대규모 컨테이너 운영 부담을 줄인다.**

Kubernetes를 사용하면서도 **"왜 Kubernetes를 사용해야 할까?"** 라는 질문은 깊이 생각해 본 적이 없었다.

그렇다면 Kubernetes를 사용해야만 하는 이유에 대해서 알아보자.

Kubernetes는 애플리케이션 컨테이너 배포, 확장 및 운영을 자동화하도록 설계된 오픈 소스 컨테이너 오케스트레이션 플랫폼이다. Google에서 개발했으며 현재 Cloud Native Computing Foundation에서 유지관리하고 있다.

주요 이점은 아래와 같다.

- **Container Orchestration(컨테이너 오케스트레이션)**
  - Kubernetes는 컨테이너의 수명주기를 효율적으로 관리하여 머신 클러스터 전반에 걸쳐 배포, 확장, 종료를 처리한다. 이는 격리되고 자체 종속성이 번들로 포함된 컨테이너에서 애플리케이션을 실행하는 프로세스를 단순화한다.
- **Scalability(확장성)**
  - Kubernetes를 사용하면 간단한 명령이나 UI로, 또는 CPU/메모리 사용량에 따라 애플리케이션을 자동으로 확장·축소할 수 있다.
- **Load Balancing(로드 밸런싱)**
  - Kubernetes는 배포가 안정적이도록 네트워크 트래픽을 분산할 수 있다. 즉, 애플리케이션의 단일 실패 지점에 대해 걱정할 필요가 없다.
- **High Availability(고가용성)**
  - Kubernetes는 자동 빈패킹, 자가 복구(응답하지 않는 컨테이너 자동으로 다시 시작), 복제, 수평 확장(필요에 따라 자동으로 애플리케이션 크기 조정)과 같은 기능을 제공하여 애플리케이션의 가용성을 높인다.
- **Automated Rollouts and Rollbacks(자동 롤아웃 롤백)**
  - Kubernetes로 배포된 컨테이너의 원하는 상태를 선언하면, 실제 상태를 제어된 속도로 원하는 상태에 맞출 수 있다. 예를 들어 새 컨테이너를 생성하고, 기존 컨테이너를 제거하고, 기존 컨테이너의 리소스를 새 컨테이너로 옮기는 과정을 자동화할 수 있다.
- **Service Discovery and Load Balancing(서비스 검색 및 로드 밸런싱)**
  - Kubernetes는 DNS 이름이나 자체 IP 주소를 사용하여 컨테이너를 노출할 수 있다. 컨테이너에 대한 트래픽이 높으면 Kubernetes는 네트워크 트래픽을 분산해 배포를 안정적으로 유지한다.
- **Storage Orchestration(스토리지 오케스트레이션)**
  - Kubernetes를 사용하면 로컬 스토리지, 퍼블릭 클라우드 공급자 등 원하는 스토리지 시스템을 자동으로 마운트할 수 있다.
- **Secret and Configuration Management(Secret 및 Configmap 관리)**
  - Kubernetes는 비밀번호, OAuth 토큰, SSH 키와 같은 민감한 정보를 관리할 수 있다. 컨테이너 이미지를 다시 빌드하거나 스택 구성에 Secret을 노출하지 않고도 비밀과 애플리케이션 구성을 배포하고 업데이트할 수 있다.
- **Self-healing(자가 치유)**
  - Kubernetes는 실패한 컨테이너를 다시 시작하고, 사용자 정의 상태 검사에 응답하지 않는 컨테이너를 교체하며, 서비스할 준비가 될 때까지 해당 컨테이너를 클라이언트에 노출하지 않는다.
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
- **Node(노드)**: Kubernetes의 워커 머신으로, 클러스터에 따라 가상 머신일 수도 있고 물리적 머신일 수도 있다.
- **Cluster(클러스터)**: Kubernetes에서 관리하는 컨테이너화된 애플리케이션을 실행하는 노드 집합이다.

##### 기타 컨테이너 오케스트레이션 도구

Kubernetes 외에도 오케스트레이션 기능을 제공하는 Docker Swarm 및 Apache Mesos와 같은 다른 도구가 있다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

### 2. Kubernetes 구성요소란?

> 한 줄 답: **Control Plane(kube-apiserver·etcd·kube-scheduler·kube-controller-manager)이 클러스터의 두뇌 역할을 하고, 각 노드의 kubelet·kube-proxy·컨테이너 런타임이 실제 Pod를 실행·연결한다.**

Kubernetes는 머신 클러스터 전체에서 컨테이너화된 애플리케이션을 관리하기 위한 시스템이다.

다양한 리소스와 구성 요소를 사용하여 애플리케이션 배포 및 관리의 다양한 측면을 처리한다.

Kubernetes 내에서 `kube-system` 네임스페이스에는 Kubernetes 클러스터에서 클러스터 운영에 필요한 시스템 Pod가 여럿 들어 있다.

#### Control Plane 컴포넌트

##### kube-apiserver

- 전체 Kubernetes 클러스터의 중앙 제어를 담당한다.
- 내부 시스템 구성 요소는 물론 외부 사용자가 사용하는 Kubernetes API를 제공한다.
- Pod가 생성되면 `kube-apiserver`는 요청을 처리하고  Pod 정보를 etcd 데이터베이스에 저장한다.



##### etcd

- 모든 클러스터 데이터를 담는 Kubernetes의 기반 저장소(backing store)로, 일관성과 가용성이 높은 키-값 저장소이다.
- Pod가 생성되면 해당 구성과 상태가 `etcd`에 저장되므로 클러스터 상태가 유지되고 장애 발생 시 복구될 수 있다.



##### kube-scheduler

- 할당된 노드가 없는 새 Pod를 감시하고, 리소스 요구 사항, 어피니티 명세, 데이터 지역성, 워크로드 간 간섭 등 여러 스케줄링 기준에 따라 실행할 노드를 선택한다.
- Pod가 생성된 후 `kube-scheduler`는 이를 적합한 노드에 할당한다.



##### kube-controller-manager

- 클러스터에서 일상적인 작업을 처리하는 background threads 컨트롤러 프로세스를 실행한다.
- Pod 생성 시 `kube-controller-manager`의 관련 컨트롤러는 Pod의 실제 상태가 사용자가 지정한 원하는 상태와 일치하는지 확인한다.

#### Node 컴포넌트

##### kubelet

- 클러스터의 각 노드에서 실행되는 kubelet은 컨테이너가 Pod에서 실행되는지 확인하는 역할을 한다.
- Pod가 노드에 스케줄링되면 해당 노드의 kubelet은 `kube-apiserver`의 요청을 받아 Pod에 지정된 컨테이너를 시작한다.



##### kube-proxy

- 각 노드에서 실행되는 네트워크 프록시로, 클러스터 내부나 외부의 네트워크 세션이 Pod와 통신할 수 있도록 노드의 네트워크 규칙을 유지한다.
- Pod가 생성되면 `kube-proxy`는 Pod의 IP 주소로 IP 전달을 허용하도록 노드의 네트워크 규칙을 업데이트한다.



##### DNS 서비스(ex: CoreDNS)

- Kubernetes 클러스터에 DNS 서비스를 제공하여 서비스 및 Pod 이름을 IP 주소로 변환한다.
- Pod가 생성되면 IP 주소와 DNS 이름을 얻는다. `CoreDNS`는 레코드를 업데이트하여 클러스터 내의 DNS 이름으로 Pod에 액세스할 수 있다.



##### Container Runtime

- 컨테이너 런타임은 컨테이너 실행을 담당하는 소프트웨어이다.
- containerd, CRI-O 등 CRI를 구현한 컨테이너 런타임을 지원한다.



##### Addon

- `Addon`은 Kubernetes 리소스(데몬셋, 디플로이먼트 등)를 이용하여 클러스터 기능을 구현한다.
- 클러스터 단위의 기능을 제공하기 때문에 애드온에 대한 네임스페이스 리소스는 kube-system 네임스페이스에 속한다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

### 3. Kubernetes는 Pod를 어떻게 생성하나? (전체 흐름)

> 한 줄 답: **kubectl apply → kube-apiserver가 받아 etcd에 저장 → controller-manager가 replica 수만큼 Pod 생성 → scheduler가 노드 선정 → kubelet이 CRI로 컨테이너 실행 → 컨테이너가 시작되면 Running, readiness 통과 시 Ready로 갱신되는 순서로 진행된다.**

1. **kubectl (Execute)**:

   - 사용자가 `kubectl apply -f k8s-deployment.yml`을 실행한다.
   - YAML을 JSON으로 변환하여 kube-apiserver로 전송한다.

2. **kube-apiserver (Processing)**:

   - API 서버가 배포 요청을 받는다.
   - Kubernetes 데이터베이스에 배포 세부 정보(객체 정의)를 유지한다.

3. **etcd (Data Storage)**:

   - etcd는 Kubernetes에서 구성 및 상태 정보를 포함한 데이터를 지속적으로 저장하는데 사용되는 고가용성 키-값 저장소이다.
   - 배포 리소스가 etcd에 저장되면 컨트롤러 매니저에게 알림이 전송된다.

4. **kube-controller-manager (Resource Creation)**:

   - 컨트롤러 매니저는 배포 시 지정된 replica 수에 따라 pod 리소스를 생성한다.

5. **kube-scheduler (Scheduling)**:

   - 스케줄러는 큐 상태를 모니터링하고 인프라스트럭처의 health를 평가한다.
   - 최적의 노드를 선정하기 위해 노드 필터링 및 순위 매기기(ranking)를 수행한다.
   - 스케줄러는 `nodeName` 필드로 선택된 노드를 나타내며, etcd에서 pod의 상태를 `scheduled`로 업데이트한다.

6. **kubelet (Node-Level Execution)**:

   - 각 워커 노드는 컨트롤 플레인과 통신하는 `kubelet`을 실행한다.
   - `kubelet`은 pod에 지정된 컨테이너가 실행 중인지 확인한다.
   - 컨트롤 플레인의 지시에 따라 노드에서 작업을 실행한다.

7. **Container Runtime Interface (CRI) Daemon (Container Creation)**:

   - 배포가 여러 복제본을 지정하는 경우, 각 작업은 etcd에서 `scheduled`로 표시된다.
   - `kubelet`은 pod 템플릿을 검색하고 컨테이너 런타임 인터페이스(CRI) 데몬에게 컨테이너 생성을 지시한다.
   - CRI 데몬이 `kubelet`의 호출을 받아 Pod 내 컨테이너를 생성한다.

8. **kubelet (Status Update)**:
   - CRI 데몬 작업이 완료되면 `kubelet`은 컨테이너가 시작되면 Pod phase를 `Running`으로 갱신하고, `readiness`·`liveness` 프로브 검사를 시작한다.
   - readiness 검사를 통과하면 Pod의 `Ready` 조건이 `True`가 된다.

#### Reference

- [Kubernetes 구성요소와 Pod 생성 방식](https://somaz.tistory.com/263)

---

<br/>

## 핵심 개념 Q&A (Q1-Q10)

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
- etcd에 최종 상태가 저장된다.


### Q2. RBAC과 API Group의 관계를 설명하고, ServiceAccount의 동작 원리는?
- RBAC은 API Group(Core Group, Named Group)별로 세밀한 권한 제어를 제공한다. 
- Role은 특정 API Group의 리소스에 대한 verbs(get, list, create 등)를 정의하고, RoleBinding으로 ServiceAccount에 할당한다. 
- ServiceAccount는 Pod가 API 서버와 통신하기 위한 인증 자격증명으로, Token(JWT), ca.crt(CA 인증서), Namespace를 포함하며, K8s 1.24부터는 Secret 기반 장기 토큰이 자동 생성되지 않으며, Pod에는 TokenRequest API로 발급된 기한부 토큰이 projected volume으로 자동 마운트된다.


### Q3. Secret 관리 시 보안 강화 방법과 External Secrets Operator의 역할은?
- Secret은 base64 인코딩(암호화 아님)되므로 etcd 암호화 활성화, RBAC 권한 최소화, 필요시에만 Pod 마운트가 필수다. 
- External Secrets Operator는 AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager 등 외부 시크릿 저장소와 연동하여 K8s Secret을 동기화하며, 중앙 집중식 관리와 자동 로테이션을 지원한다.


### Q4. Service의 ExternalTrafficPolicy와 InternalTrafficPolicy의 차이와 사용 시나리오는?
- ExternalTrafficPolicy는 외부 트래픽 라우팅을 제어한다. Cluster(기본값)는 모든 노드로 분산하지만 소스 IP가 손실되고, Local은 Pod 있는 노드로만 라우팅하여 소스 IP를 유지하지만 불균형이 생길 수 있다. 
- InternalTrafficPolicy(K8s 1.22+)는 클러스터 내부 트래픽에 동일한 정책을 적용하며, Local 설정 시 같은 노드 내 Pod로만 트래픽을 보내 네트워크 홉을 줄인다.


### Q5. PV Reclaim Policy와 Storage Class의 Volume Binding Mode를 설명하세요.
- `Reclaim Policy`는 PVC 삭제 후 PV 처리 방식이다. 
- `Retain` (수동 정리, 데이터 보존), Delete(자동 삭제, 동적 프로비저닝 기본값), Recycle(Deprecated, 기본 삭제 후 재사용). 
- `Volume Binding Mode`는 Immediate(PVC 생성 즉시 바인딩)와 WaitForFirstConsumer(Pod 스케줄링 후 바인딩, 토폴로지 제약 고려)가 있다. 
- `WaitForFirstConsumer`는 멀티 AZ 환경에서 Pod와 같은 AZ에 볼륨을 생성하여 성능을 최적화한다.


### Q6. HPA의 메트릭 타입과 스케일링 알고리즘을 설명하세요.
- HPA는 Resource Metrics(CPU/Memory), Custom Metrics(Prometheus 등), External Metrics(외부 시스템)을 지원한다. 

#### 스케일링 알고리즘: 
- desiredReplicas = ceil[currentReplicas * (currentMetricValue / targetMetricValue)]. 
- stabilizationWindowSeconds로 플래핑 방지, behavior 설정으로 scale up/down 속도 제어, 여러 메트릭 사용 시 가장 큰 replica 수를 선택한다. 

- KEDA(Kubernetes Event-Driven Autoscaling)는 이벤트 기반 0→N 스케일링을 지원한다.


### Q7. Liveness, Readiness, Startup Probe의 최적 설정 전략은?
- Startup Probe는 느리게 시작하는 애플리케이션용으로, initialDelaySeconds를 늘리는 대신 failureThreshold × periodSeconds를 기동 시간보다 길게 잡으며, 성공 전까지 Liveness를 비활성화한다. 
- Liveness Probe는 애플리케이션 데드락 감지용으로 failureThreshold를 3 이상으로 설정하여 오탐을 방지한다. 
- Readiness Probe는 트래픽 수신 준비 확인용으로 즉시 실패 처리(failureThreshold=1)하여 불량 Pod로 트래픽이 가지 않도록 한다. 
- 모든 Probe는 timeoutSeconds를 애플리케이션 응답 시간보다 길게 설정한다.

#### Handler Types
- **HTTP GET**: 지정 경로로 HTTP 요청. 200~399 응답 시 성공.
- **TCP Socket**: 지정 포트로 TCP 연결 시도. 연결 성공 시 통과.
- **Exec**: 컨테이너 내 명령 실행. exit code 0이면 성공.
- **gRPC** (K8s 1.24+ GA): `grpc.health.v1.Health` 프로토콜로 헬스 체크. gRPC 네이티브 서비스에서 별도 HTTP 엔드포인트 없이 사용 가능.

#### Probe Failure Behavior

| Probe | Failure Action | Scope | Recovery |
|-------|---------------|-------|----------|
| Startup | Container restart (restartPolicy) | Container | kubelet kill → restart |
| Liveness | Container restart | Container | kubelet kill → restart |
| Readiness | Remove Pod IP from Endpoint | Service traffic | Auto-restored on success |

> **핵심 차이**: Liveness 실패 → 컨테이너 재시작, Readiness 실패 → 트래픽만 차단

#### Configuration Parameters
- **initialDelaySeconds**: 컨테이너 시작 후 첫 Probe까지 대기 시간. 너무 짧으면 false positive 발생.
- **timeoutSeconds**: Probe 응답 최대 대기 시간. 느린 I/O 작업 시 충분히 확보.
- **failureThreshold**: 연속 실패 횟수. 민감도 조절 핵심.
- **periodSeconds**: Probe 실행 주기. 너무 짧으면 시스템 부하 증가.

#### Framework-specific Recommended Values

| Framework | initialDelaySeconds | periodSeconds | timeoutSeconds | failureThreshold |
|-----------|-------------------|--------------|---------------|-----------------|
| Spring Boot | 30~60 | 10 | 5 | 3 |
| Node.js | 5~10 | 5~10 | 3 | 3 |
| Go | 3~5 | 10 | 3 | 3 |
| Python (Django, FastAPI) | 10~20 | 10 | 5 | 3 |

#### Best Practices
- `/healthz`(프로세스 생존)와 `/ready`(외부 의존성 포함) 엔드포인트를 분리할 것.
- Liveness Probe에 외부 의존성(DB, Redis)을 넣지 말 것 — 외부 장애 시 불필요한 재시작 발생.
- Startup Probe의 `failureThreshold × periodSeconds`가 앱 최대 기동 시간보다 커야 한다.
- Liveness 실패 시 kubelet이 SIGTERM → `terminationGracePeriodSeconds` 대기 → SIGKILL 순으로 처리.


### Q8. Node Affinity의 requiredDuringSchedulingIgnoredDuringExecution vs preferredDuringSchedulingIgnoredDuringExecution의 실무 활용은?
- required는 하드 제약으로 조건 불만족 시 Pod가 Pending 상태로 남는다. GPU 노드, 특정 인스턴스 타입, 규제 준수가 필요한 경우 사용한다. 
- preferred는 소프트 제약으로 조건 불만족 시에도 다른 노드에 스케줄되며, weight로 우선순위를 정한다. 
- 비용 최적화(Spot 인스턴스 선호), 성능 최적화(SSD 노드 선호), 지역 선호도에 사용한다. 
- Pod Anti-Affinity와 함께 사용하여 고가용성을 보장한다.


### Q9. Deployment의 RollingUpdate 전략에서 maxUnavailable과 maxSurge의 최적값은?
maxUnavailable은 업데이트 중 사용 불가한 Pod 비율이고, maxSurge는 초과 생성 가능한 Pod 비율이다. 기본값(25%, 25%)은 일반적 상황에 적합하다. 

빠른 배포: maxSurge=100%, maxUnavailable=0 (리소스 2배 필요, 무중단). 리소스 제약: maxSurge=0, maxUnavailable=1 (느리지만 추가 리소스 불필요). 
- Blue-Green 유사: maxSurge=100%, maxUnavailable=0 후 완료되면 이전 버전 종료. 
- Canary: replica 수를 조정해 점진 배포하고, progressDeadlineSeconds를 넘기면 Deployment가 Progressing=False로 표시될 뿐 자동 롤백되지 않으므로 롤백은 직접(또는 Argo Rollouts 등으로) 수행한다.


### Q10. Graceful Shutdown에서 preStop Hook과 terminationGracePeriodSeconds의 관계는?

#### Pod 종료 흐름: 
- ① preStop Hook 실행(블로킹) → 
- ② SIGTERM 전송 → 
- ③ terminationGracePeriodSeconds(기본 30초, preStop 시간 포함) 안에서 종료 대기 → 
- ④ 시간 초과 시 SIGKILL 강제 종료. preStop Hook은 로드밸런서 등록 해제, 진행 중 요청 완료 대기, 연결 정리 등에 사용한다. 

preStop 실행 시간도 terminationGracePeriodSeconds에 포함되므로, 전체 정리 시간을 고려하여 60초 이상으로 설정한다. sleep을 추가하여 Endpoint 업데이트 전파 시간을 확보한다.

---

<br/>

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
