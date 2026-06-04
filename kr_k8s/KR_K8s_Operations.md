# Kubernetes 운영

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

## 인프라 운영 Q&A (Q22-Q30)

### Q22. etcd의 Compaction과 Defragmentation을 자동화하는 방법은?
etcd는 revision 기반 MVCC로 모든 변경 이력을 저장하여 디스크가 증가한다. Compaction은 오래된 revision을 삭제하고, Defragmentation은 실제 디스크 공간을 회수한다. 

#### CronJob으로 주기적 실행: 
  - ① etcdctl endpoint status로 DB 크기 확인 → 
  - ② etcdctl compact로 3시간 이전 revision 삭제 → 
  - ③ etcdctl defrag로 모든 멤버 defrag → 
  - ④ etcd_quota_backend_bytes를 8GB로 증설. `--auto-compaction-retention=1h` 옵션으로 자동 compaction 활성화. 

Prometheus로 `etcd_mvcc_db_total_size_in_bytes` 모니터링한다.


### Q22-1. Kubernetes Control Plane HA 구성과 etcd 쿼럼 전략은?
- etcd는 Raft 합의 알고리즘으로 쿼럼(과반수)이 필요하다. 3노드(장애 허용 1), 5노드(장애 허용 2)가 일반적이며, 짝수는 홀수보다 장애 허용이 낮아 비권장이다. 
- kube-apiserver는 여러 개 실행하고 LoadBalancer로 분산한다. 
- kube-scheduler와 kube-controller-manager는 리더 선출(leader election)로 Active-Standby 구성한다. 
- 멀티 AZ 배치 시 etcd는 홀수 AZ에 배치하고, 네트워크 지연이 낮은 AZ를 선택한다.
- etcd 백업은 etcdctl snapshot save로 주기적 실행하고 S3에 저장한다.


### Q23. Pod Disruption Budget(PDB)의 실무 설정 전략은?
- PDB는 자발적 중단(voluntary disruption) 시 최소 가용 Pod 수를 보장한다. 
- minAvailable vs maxUnavailable: `minAvailable=2` 는 항상 2개 이상 유지, `maxUnavailable=1` 은 최대 1개만 중단 허용. 
- 중요 서비스는 `minAvailable=replicas-1` 로 설정하여 최소한의 중단만 허용한다. Drain 중 PDB 위반 시 Pod가 eviction되지 않아 Drain이 block된다. 
- 이때 `--disable-eviction` 옵션으로 강제 삭제하거나, PDB를 임시로 수정한다. 클러스터 업그레이드 시 PDB를 고려하여 노드를 순차적으로 Drain한다.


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


### Q25. Cluster Autoscaler vs Karpenter의 차이와 선택 기준은?
Cluster Autoscaler는 Node Group 단위로 스케일하며, Pending Pod 감지 후 10초마다 확인하여 느리다. 
- 특정 인스턴스 타입만 사용하고, 다운스케일은 10분 후 발생한다. 

Karpenter는 Pod 요구사항(CPU, 메모리, GPU)을 보고 최적의 인스턴스를 즉시 프로비저닝한다. 
- Spot/On-Demand 혼합, 다양한 인스턴스 타입 자동 선택, Consolidation으로 리소스 최적화, 빠른 스케일(초 단위)을 제공한다. 
- 소규모는 CA, 대규모/복잡한 워크로드는 Karpenter를 권장한다.


### Q29. Admission Webhook(Mutating/Validating)의 실무 활용과 구현 방법은?
- Admission Webhook은 리소스 생성/수정 시 검증/변환을 수행한다. 
- Mutating Webhook은 리소스를 수정(sidecar 주입, label 추가)하고, Validating Webhook은 검증(naming 규칙, 보안 정책)한다. 

#### 실무 활용: 
- ① Istio/Linkerd의 sidecar 자동 주입 → 
- ② OPA Gatekeeper의 정책 검증 → 
- ③ Vault의 Secret 주입 → 
- ④ 커스텀 검증(팀별 네임스페이스 규칙). 구현: Webhook 서버(Go/Python) + TLS 인증서 + MutatingWebhookConfiguration/ValidatingWebhookConfiguration 리소스. failurePolicy: Ignore(실패 시 허용) vs Fail(실패 시 거부).


### Q30. Kubernetes API 서버의 Rate Limiting과 Priority & Fairness는?
- API Priority & Fairness(APF, K8s 1.20+)는 클라이언트 요청을 분류하여 공정하게 처리한다.
- FlowSchema는 요청을 분류하고, PriorityLevelConfiguration은 동시 실행 수와 큐 길이를 정의한다. 
- system-leader-election(높음), workload-high(중간), workload-low(낮음) 등 우선순위를 부여한다. 
- Rate Limiting은 `--max-requests-inflight`(기본 400), `--max-mutating-requests-inflight`(기본 200)로 제어한다. 
- 대규모 클러스터에서 List 요청이 API 서버를 과부하시킬 수 있으므로, Informer의 resync period를 늘리고, Pagination을 사용한다.

---

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
