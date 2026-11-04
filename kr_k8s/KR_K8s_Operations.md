# Kubernetes 운영

### 16. Kubernetes Graceful Shutdown은 어떻게 동작하나?

> 한 줄 답: **Pod 종료 시 kubelet이 preStop 훅을 먼저 실행한 뒤 SIGTERM을 보내고, preStop을 포함한 `terminationGracePeriodSeconds`(기본 30초)가 지나도 끝나지 않으면 SIGKILL로 강제 종료한다. 이 사이 엔드포인트에서 제거돼 무중단 종료가 된다.**

SIGTERM·SIGKILL 신호와 Graceful Shutdown(안전한 종료) 설정은 컨테이너가 종료될 때 자원을 정리하고 데이터 손실을 막는 데 중요하다. 각각의 개념을 설명하면 다음과 같다.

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

- preStop 훅으로 컨테이너 종료 전에 10초 대기한 뒤 SIGTERM이 전달된다. 정리 작업은 preStop 시간을 포함한 terminationGracePeriodSeconds 안에 끝나야 한다.

#### SIGTERM (Terminate Signal)

- SIGTERM은 컨테이너 또는 프로세스에 정상적인 종료 요청을 보내는 신호이다.
- Graceful Shutdown을 지원하는 애플리케이션은 이 신호를 받아 처리해야 하며, 이를 통해 열려 있는 연결을 정리하거나 현재 작업을 완료하는 등의 작업을 할 수 있다.
- Kubernetes에서는 Pod가 종료될 때 기본적으로 SIGTERM을 먼저 보낸다. 이 신호를 받으면 애플리케이션은 종료를 위한 정리 작업을 진행할 수 있다.

#### SIGKILL (Kill Signal)

- SIGKILL은 강제 종료 신호로, 프로세스나 컨테이너를 즉시 종료시킨다.
- 이 신호는 강제적으로 프로세스를 중단시키므로 정리 작업을 할 수 없다. 이는 데이터 손실이나 연결 끊김을 유발할 수 있다.
- Kubernetes에서는 컨테이너가 terminationGracePeriodSeconds 동안 종료되지 않으면 SIGKILL을 보내 강제로 종료시킨다.

#### Graceful Shutdown 흐름 요약

1. Pod 종료 요청이 발생하면 kubelet은 preStop 훅이 있으면 먼저 실행하고, 훅이 끝나면 컨테이너에 SIGTERM 신호를 보낸다.
2. SIGTERM을 받은 애플리케이션은 종료 준비를 시작한다.
3. 애플리케이션은 terminationGracePeriodSeconds 안에 SIGTERM 신호를 처리하고 정리 작업을 마친다.
4. terminationGracePeriodSeconds 내에 컨테이너가 종료되지 않으면 Kubernetes는 SIGKILL을 보내 컨테이너를 강제로 종료한다.

```mermaid
graph LR
    A[Pod termination request] --> C{preStop hook defined?}
    C -- Yes --> D[Execute preStop hook]
    D --> B[SIGTERM sent to Pod]
    C -- No --> B
    B --> E[SIGTERM signal handled by application]
    E --> F[Graceful shutdown within terminationGracePeriodSeconds]
    F -->|Success| G[Pod terminates cleanly]
    F -->|Timeout| H[SIGKILL sent to force termination]
```

---

### 17. Kubernetes imagePullPolicy의 세 가지 값은?

> 한 줄 답: **`Always`는 매번 레지스트리에서 pull, `IfNotPresent`는 로컬 캐시 우선, `Never`는 로컬 이미지만 사용한다. 태그가 `:latest`거나 생략되면 기본값이 `Always`, 그 외 고정 태그면 `IfNotPresent`가 기본이다.**

Kubernetes에서 `imagePullPolicy`는 컨테이너 이미지를 레지스트리에서 언제, 어떻게 가져올지 정하는 설정이다. Pod 스펙의 컨테이너마다 지정하며, 레지스트리에서 새로 받을지 노드에 캐시된 이미지를 쓸지를 이 값으로 결정한다. 세 가지 주요 `imagePullPolicy` 값이 있다.

- Always
- IfNotPresent
- Never

#### Always

- Kubernetes는 Pod가 생성될 때마다 이미지가 이미 노드에 있는 경우에도 항상 레지스트리에서 이미지를 가져온다.
- 이는 이미지 태그를 변경하지 않고 컨테이너 레지스트리에서 이미지를 자주 업데이트하는 경우에 유용하다(예: 지속적인 배포를 위해 'latest' 태그 또는 'fixed tag'를 사용하는 경우).

#### IfNotPresent

- Kubernetes는 이미지가 노드에 아직 없는 경우에만 레지스트리에서 이미지를 가져온다. 이미지가 로컬 캐시에 있으면 이미지를 다시 가져오지 않는다.
- 특정 이미지 태그(latest 제외)가 사용되는 경우 기본 정책이다. 동일한 이미지가 노드에서 이미 사용 가능한 경우 이미지를 가져오는 데 필요한 시간과 대역폭을 줄이는 데 도움이 된다.

#### Never

- Kubernetes는 레지스트리에서 이미지를 가져오지 않으며 이미지가 노드에 이미 존재할 것으로 예상한다.
- 이는 노드에 컨테이너 이미지를 수동으로 미리 로드하는 환경이나 외부 소스에서 이미지를 가져오는 것을 방지하려는 경우에 유용하다.

#### 기본 설정

- `latest` 태그 사용: 태그가 `latest`이거나 생략되면 Kubernetes는 `imagePullPolicy` 기본값을 `Always`로 설정한다.
- 다른 태그 지정: `latest`가 아닌 태그를 지정하면 Kubernetes는 기본적으로 `IfNotPresent`로 설정된다.

---

### 18. Kubernetes 배포 전략(RollingUpdate vs Recreate)은?

> 한 줄 답: **RollingUpdate(기본)는 `maxUnavailable`·`maxSurge`로 Pod를 점진 교체해 무중단 배포하고, Recreate는 기존 Pod를 모두 종료한 뒤 새로 띄워 순간 다운타임이 있지만 버전 혼재를 막는다.**

Kubernetes에서 **배포 전략(deployment strategies)** 은 새로운 애플리케이션 버전 또는 컨테이너 이미지를 배포할 때, Pod(또는 Pod 집합)를 어떻게 업데이트할지 정의한다. 주요 배포 전략은 두 가지이다.

- **RollingUpdate** (기본 전략)
- **Recreate**

#### RollingUpdate (기본값)

- **RollingUpdate**는 Kubernetes의 기본값이자 가장 널리 사용되는 전략이다. 배포 내의 Pod를 점진적으로 업데이트한다.
- 롤링 업데이트 동안 Kubernetes는 새로운 버전의 Pod를 생성하고, 동시에 오래된 Pod를 소규모 배치로 종료한다. 이 과정에서 일부 Pod가 계속 실행되므로 다운타임이 최소화된다.
- 이 전략은 **고가용성**을 유지해야 하는 경우에 적합하다.
- `maxUnavailable`: 업데이트 중 사용할 수 없는 Pod의 최대 수(또는 비율)를 지정한다. 예를 들어, `maxUnavailable: 25%`는 업데이트 중 최대 25%의 Pod가 다운될 수 있음을 의미한다.
- `maxSurge`: 원하는 복제본 수를 초과하여 임시로 생성할 수 있는 추가 Pod의 최대 수(또는 비율)를 지정한다. 예를 들어, `maxSurge: 1`은 업데이트 중 임시로 하나의 추가 Pod를 생성할 수 있음을 의미한다.
- 장점: 새로운 Pod를 점진적으로 업데이트하고 배포하여 서비스 다운타임이 없다.
- 사용 사례: 업데이트 중 연속적인 가용성이 필요한 프로덕션 환경에 적합하다.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1 # 업데이트 중 최대 1개의 Pod가 다운될 수 있다.
      maxSurge: 1 # 업데이트 중 임시로 1개의 추가 Pod이 생성될 수 있다.
```

#### Recreate

- Recreate 전략에서는 Kubernetes가 기존 Pod를 모두 삭제한 후 새로운 Pod를 생성
- 이 전략은 새로운 버전이 배포될 때 오래된 애플리케이션이 실행되지 않도록 보장
- 장점: 단순하고 기존 인스턴스를 모두 종료한 후 새로운 버전을 깨끗하게 배포
- 단점: 새로운 Pod가 생성될 때까지 모든 Pod가 종료되므로 다운타임이 발생
- 사용 사례: 짧은 다운타임이 허용되거나 이전 버전을 완전히 중지해야 하는 애플리케이션에 적합

```yaml
spec:
  strategy:
    type: Recreate
```

---

<br/>

## 인프라 운영 Q&A (Q22-Q25, Q29-Q30)

### Q22. etcd의 Compaction과 Defragmentation을 자동화하는 방법은?
etcd는 revision 기반 MVCC로 모든 변경 이력을 저장하여 디스크가 증가한다. Compaction은 오래된 revision을 삭제하고, Defragmentation은 실제 디스크 공간을 회수한다. 

#### CronJob으로 주기적 실행: 
  - ① etcdctl endpoint status로 DB 크기 확인 → 
  - ② etcdctl compact로 3시간 이전 revision 삭제 → 
  - ③ etcdctl defrag로 모든 멤버 defrag → 
  - ④ etcd_quota_backend_bytes를 8GB로 증설. `--auto-compaction-retention=1h` 옵션으로 자동 compaction 활성화. 

Prometheus로 `etcd_mvcc_db_total_size_in_bytes` 모니터링한다.


### Q22-1. Kubernetes Control Plane HA 구성과 etcd 쿼럼 전략은?
- etcd는 Raft 합의 알고리즘으로 쿼럼(과반수)이 필요하다. 3노드(장애 허용 1), 5노드(장애 허용 2)가 일반적이며, 짝수는 장애 허용 수는 그대로인데 쿼럼만 커져 비권장이다. 
- kube-apiserver는 여러 개 실행하고 LoadBalancer로 분산한다. 
- kube-scheduler와 kube-controller-manager는 리더 선출(leader election)로 Active-Standby 구성한다. 
- 멀티 AZ 배치 시 etcd는 홀수 AZ에 배치하고, 네트워크 지연이 낮은 AZ를 선택한다.
- etcd 백업은 etcdctl snapshot save로 주기적 실행하고 S3에 저장한다.


### Q23. Pod Disruption Budget(PDB)의 실무 설정 전략은?
- PDB는 자발적 중단(voluntary disruption) 시 최소 가용 Pod 수를 보장한다. 
- minAvailable vs maxUnavailable: `minAvailable=2`는 항상 2개 이상 유지, `maxUnavailable=1`은 최대 1개만 중단 허용. 
- 중요 서비스는 `minAvailable=replicas-1`로 설정하여 최소한의 중단만 허용한다. Drain 중 PDB 위반 시 Pod가 eviction되지 않아 Drain이 block된다. 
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
- Admission Webhook은 리소스 생성·수정 요청을 검증하거나 변환한다. 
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

<br/>

## 실전 사례 Q&A (Q51-Q53)

### Q51. (실전) ALB + Karpenter 환경에서 `rollout restart` 후 노드가 회수되지 않는 문제를 어떻게 해결했나?

> 한 줄 답: **단일 버그가 아니라 NodePool 정책·배포 전략·리소스 request 3가지 설정의 상호작용이 원인이었고, ALB 등록/해제의 양 끝을 막아 무중단을 지키면서 잉여 노드를 회수했다.**

**① 증상**
- `kubectl rollout restart` 한 번에 노드가 +1 됐다가, 롤링이 끝나도 회수되지 않고 영구 잔존.

**② 원인 (설정 상호작용)**
- NodePool `consolidationPolicy: WhenEmpty` → 파드가 하나라도 남은 노드는 절대 회수 안 함.
- `maxSurge: 1` + memory request 과대(2Gi, 실측 idle ~101Mi → 약 20배) → surge 파드가 새 노드를 깨우고, 롤링 후 파드가 기존·새 노드에 걸쳐(straddle) → 두 노드 모두 안 비어 잔존.

**③ "세션 끊긴다"는 오해부터 검증**
- 앱은 stateless HTTP(Fastify) + Redis 세션 → 파드가 죽어도 세션 STATE는 생존.
- 진짜 원인은 세션 끊김이 아니라 **죽어가는 파드로 ALB가 계속 트래픽을 보내 발생하는 502**.

**④ 해결 — ALB 등록/해제의 양 끝을 모두 막는다** (면접 핵심: "장치마다 막는 구간이 다르다")

| 장치 | 막는 구간 | 역할 |
|------|----------|------|
| preStop `sleep 35` + `grace 60` | 종료(파드 나감) | ALB deregister 완료까지 파드를 살려 둠 → in-flight 보존 |
| `deregistration_delay=30` (ingress) | 종료 | draining 기본 300s → 30s 단축 (`target-type: ip` 필수) |
| Readiness Gate (네임스페이스 라벨) | 기동(파드 들어옴) | 새 파드를 ALB 타겟 healthy 전까지 NotReady 유지 → 조기 전환 차단 |
| RollingUpdate 전략 | 교체 리듬 | 소규모 `maxSurge:1`(노드 +1) / 대규모 `maxSurge:0 + maxUnavailable:20~25%`(노드 0 증가). maxSurge는 퍼센트보다 절대값 권장 |
| PDB `minAvailable:1` (replica≥2) | 가용성 | consolidation/evict 중에도 Ready 파드 0 방지 |

**⑤ 반드시 지켜야 할 시간 조건**
- `preStop(35) > ALB dereg(30)` → dereg 끝나기 전에 파드가 죽으면 다시 502.
- `grace(60) > preStop(35)` → preStop이 잘리지 않게.
- `grace − preStop(25) ≥ 앱 종료시간` → SIGTERM 후 정리 여유.

**⑥ 근본 예방**
- NodePool을 `WhenEmptyOrUnderutilized + consolidateAfter: 5m`로 전환(잉여 노드 능동 회수, 5m은 churn 방지 여유).
- memory request 2Gi → 512Mi 적정화 → bin-packing 개선으로 straddle 자체를 줄임.

**⑦ 검증 (꼬리질문 대비)**
- 헬스 루프(`curl` 0.2s)로 롤링/재시작 중 **502 0건** 확인.
- readiness gate가 새 파드를 healthy 전까지 NotReady로 잡는지 확인.
- `consolidateAfter` 경과 후 노드 수 원복 추적.
- 도메인별 응답을 curl로 분류 → 404·SPA catch-all 200 대부분은 *의도된 동작*, 진짜 장애만 분리.

> 주의: preStop은 best-effort — 정상 voluntary disruption(롤링/드레인/consolidation)에서만 보장되고 하드 크래시·SIGKILL 경로엔 미실행. distroless 이미지는 `/bin/sh` 부재 주의.

---

### Q52. (실전) Graceful Shutdown의 `preStop` / `grace` / ALB `dereg` 세 시간 값을 어떻게 측정해서 정하고, 정한 값이 맞는지 어떻게 검증했나?

> 한 줄 답: **세 숫자는 감이 아니라 측정으로 정한다 — ⓐ ALB deregistration_delay가 preStop의 하한, ⓑ·ⓒ 앱의 SIGTERM 반응·drain(p99)이 grace의 하한이다. 정한 뒤에는 구간을 독립적으로 검증하고 최종 합격선은 "롤링 중 502 = 0"이다.** (Q51이 *왜* 막는지라면, Q52는 *몇 초로* 막는지를 측정·검증한다.)

**① 종료 순서와 역산 공식**

```
t=0    파드 Terminating → Service Endpoint에서 제외 + preStop sleep 시작
       (파드는 살아서 기존 요청을 계속 처리)
t=P    preStop 끝 → 컨테이너 PID 1로 SIGTERM 전달
t=G    grace 만료 → SIGKILL 강제 종료
```

```
preStop sleep   ≥ ALB deregistration_delay (+ 여유)   ← 새 요청 유입을 0으로
grace           > preStop + 앱 자체 drain(p99) + 여유   ← in-flight 마저 처리
```

전제: ingress에 `target-type: ip` + `deregistration_delay`가 선행돼야 성립한다.

**② 설정값을 정하기 위한 측정 (배포 전)**

- **ⓐ ALB deregistration_delay (결정값)** — "종료 중 타겟으로 새 요청이 끊기는 데 걸리는 시간." 기본 300s지만 HTTP·keepalive 없으면 단축 가능 → 여기선 **30s 결정**(= preStop 하한). 어노테이션 `alb.ingress.kubernetes.io/target-group-attributes: deregistration_delay.timeout_seconds=30`.
- **ⓑ 앱이 SIGTERM에 graceful한가** — 단독 컨테이너에 느린 응답을 in-flight로 만들고 SIGTERM을 쏴서 200으로 끝나는지/끊기는지 확인.
  ```bash
  curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' localhost:8080/<느린API> &
  sleep 1; kill -15 1; wait        # 200=graceful / 000·Empty reply=끊김
  ```
  > 주의: 컨테이너 기본 `sh`(dash/busybox)는 `kill -SIGTERM` 표기를 못 받는다. 반드시 `kill -15` / `kill -TERM`.
- **ⓒ 앱 drain이 몇 초인가 (graceful일 때만, p99 기준)** — grace를 넉넉히 둔 뒤 "SIGTERM 수신 ~ 마지막 요청 완료" 차이를 부하 중에 실측. preStop은 worst-case가 아니라 **p99**로 역산하는 게 정석.
  ```bash
  hey -z 90s -c 20 https://game.example.com/health &
  kubectl -n game rollout restart deployment/game
  kubectl -n game logs -l app.kubernetes.io/name=game --prefix | grep -i 'SIGTERM\|shutdown\|closed'
  ```

도출:

```
preStop sleep = ALB dereg + 여유          = 30 + 5  = 35
grace         > preStop + 앱 drain + 여유  = 35 + drain + buffer
```

**③ 런타임별 SIGTERM 행동** (preStop만 넣고 끝내면 502가 남는 경우가 있다)

| 런타임 | SIGTERM 받으면 | 기본 drain | 해야 할 일 |
|---|---|---|---|
| ASP.NET Core (.NET 5+) | 자동 graceful drain | ~30s | 거의 그대로 OK (3.x 이하는 5s) |
| Spring Boot | 기본 즉시 종료 | graceful 켜면 ~30s | `server.shutdown=graceful` 필요 |
| Node.js / Go | 즉시 종료 | 없음 | preStop이 유일한 방어선 (앱 핸들러 권장) |
| Python (gunicorn/uvicorn) | graceful | ~30s | 대체로 OK |
| nginx / PHP-FPM | fast 종료 → in-flight 끊김 | — | `STOPSIGNAL SIGQUIT` 전환 필수 |

특히 nginx는 SIGTERM을 fast shutdown으로 해석해 처리 중 요청을 끊는다 → `STOPSIGNAL SIGQUIT` 또는 preStop `nginx -s quit`. (공식 nginx 이미지는 2020-11부터 기본 STOPSIGNAL이 SIGQUIT.)

**④ 정한 값이 맞는지 검증 (배포 후)** — 각 구간을 **독립적으로** 본다. 총 삭제시간 하나로는 preStop·grace를 구분 못 한다.

| 검증 대상 | 방법 | 합격 기준 |
|---|---|---|
| preStop 35s | `delete --wait=false` 후 종료 중 파드에서 `ps -ef \| grep '[s]leep 35'` | 0~35s 존재, 이후 소멸 |
| grace 60s | `time kubectl -n game delete pod $POD` | 총 ≈ 60s (SIGKILL 천장) |
| 앱 SIGTERM | `kubectl exec $POD -- sh -c 'kill -15 1; sleep 5; kill -0 1 && echo IGNORED \|\| echo EXITED'` + RESTARTS | IGNORED / EXITED 판정 |
| ALB dereg 30s | `aws elbv2 describe-target-health --target-group-arn <TG>` | podIP `draining` → ~30s 내 제거 |
| **종단 (zero-502)** | `hey -z 90s -c 20 https://game.example.com/health` 중 `kubectl rollout restart` | **5xx = 0** ← 최종 합격 |

`time kubectl delete`의 총시간은 **grace 천장(SIGKILL)** 만 보여준다. preStop(35)을 떼어내려면 종료 중 파드 안의 `sleep 35` 생존 구간을 직접 봐야 한다.

```bash
POD=$(kubectl -n game get pod -l app.kubernetes.io/name=game -o name | head -1 | cut -d/ -f2)
kubectl -n game delete pod $POD --wait=false
kubectl -n game exec $POD -- ps -ef | grep '[s]leep 35'   # 0~35s 보임 / 이후 사라짐
```

**⑤ 실측 결과 (예시, 2026-06-24)** — 배포값 `grace 60` / `preStop sleep 35` / ALB `dereg 30`.

| 측정 | 명령 | 결과 | 의미 |
|---|---|---|---|
| grace 천장 | `time kubectl delete pod` | **62s** | grace 60 + 오버헤드 = SIGKILL 천장 |
| 앱 SIGTERM | `kill -15 1` + RESTARTS | **IGNORED, RESTARTS=0** | 앱이 SIGTERM 무시 (핸들러 없음) |

```
t=0    Terminating + preStop sleep 35 시작
t=35   preStop 끝 → SIGTERM 전달  ← 앱이 무시
t=60   grace 만료 → SIGKILL
─────  총 ≈ 62초  (preStop 실패가 아니라, SIGTERM 무시로 grace 천장까지 버틴 것)
```

**⑥ 결론**
- `preStop 35 > ALB dereg 30` → ✅ 502 방지(트래픽 빠질 때까지 파드 생존)는 이 부등식으로 작동, 새 요청은 0.
- `grace 60 > preStop 35` → ✅ 유효하나 현재는 과대. 앱이 SIGTERM을 무시해 t=35~60의 25s는 SIGKILL을 기다리는 죽은 시간(502엔 무해, 삭제만 60s).
- 이 60s가 의미를 가지려면 **앱에 SIGTERM 핸들러(예: Fastify `enableShutdownHooks` + graceful close)** 추가 → ⓒ의 drain이 생겨 `35 + drain + 여유 < 60`으로 grace가 정당해진다. 안 넣을 거면 grace를 40s로 줄여 teardown만 빠르게(정확성엔 무영향).

> 한 줄 요약: 측정(ⓑ·ⓒ)으로 앱 drain을 알아내야 grace 숫자가 정해지고, 검증(④·⑤)으로 그 숫자대로 도는지 + 502가 0인지 확인한다. 위 예시는 "앱 drain=0(SIGTERM 무시)"라 preStop=35만으로 502는 막히고, grace=60은 미래 핸들러용 여유로 남아 있는 상태다.

---

### Q53. (실전) blue-green Argo Rollout이 앱은 정상인데 배포마다 ELB 503을 냈다 — 원인과 해결은?

> 한 줄 답: **503은 앱이 아니라 ALB가 직접 낸 것이었다(ELB 5xx > 0 인데 Target 5xx = 0). blue-green의 all-at-once active 타깃그룹 스왑이 순간적으로 요청을 받을 타깃이 없는 구간을 만들었기 때문이다. stepless canary(`maxSurge:1` / `maxUnavailable:0`, trafficRouting 없음)로 바꾸면 업데이트 중 ready가 desired 밑으로 안 내려가고, Pod Readiness Gate와 함께 쓰면 active TG에 healthy 타깃이 남는다 → 503 레이스 소멸.** (Q51·Q52가 개별 파드 교체를 안전하게 만든다면, Q53은 *교체의 연속(sequence)*이 타깃그룹을 비우지 않게 만든다.)

**① 장애를 국소화하는 신호 (ALB vs 앱)**

| 신호 | 배포 중 값 | 의미 |
|---|---|---|
| `HTTPCode_ELB_5XX_Count` | 1분에 22 | **ALB**가 5xx를 생성 |
| `HTTPCode_Target_5XX_Count` | 0 | **백엔드 파드는** 5xx를 낸 적 없음 |
| `RequestCount` | ~200/min, 평탄 | 과부하 아님 — 정상 트래픽 |

ELB 503 > 0 인데 Target 5xx = 0이면, 그 순간 ALB가 **요청을 넘길 타깃이 없었다**는 뜻 — 앱이 낸 5xx가 아니다. 대상이 모두 unhealthy이면 ALB는 fail open으로 전부에 보내므로 이 경우가 아니고, ELB 502·504는 타깃 쪽 원인일 수 있다. 게다가 **비결정적**이었다(한 배포는 22×503, 다음은 0×) → 정적 오설정이 아니라 **레이스**의 지문.

**② blue-green이 0-healthy로 레이스하는 이유**

blue-green은 옛 ReplicaSet(blue)을 active TG에 두고, 새 것(green)을 *preview* TG에서 띄운다. 승격 시 active Service selector를 blue → green으로 **한 번에** 뒤집는다. 그런데 green은 이제 *active* TG에서 등록 + health check를 처음부터 다시 통과해야 한다. blue의 등록 해제가 시작될 때까지 green이 첫 health check를 **통과하지 못하면**, active TG에는 요청을 받을 타깃이 없어(draining + initial) → ALB가 직접 503.

```
[blue ×2 active] → 승격(selector flip) → ⚠️ blue 빠짐, green 아직 여기 등록 안 됨
                                          → 0 healthy → 503
                                        → [green ×2 active] → 503 멈춤
```

`prePromotionAnalysis`는 **도움 안 된다** — 승격 *여부*를 게이팅할 뿐, 스왑의 원자성은 못 막는다.

**③ 판단 — 이 서비스가 혼재 트래픽을 견디나?**

canary는 all-at-once 스왑을 파드 단위 교체로 바꾸므로, 옛·새 파드가 몇 초간 **동시에** 실트래픽을 받는다. 요청이 둘 중 어디로 가도 결과가 같아야만 안전하다.

| 속성 | 이 서비스 | 혼재 안전? |
|---|---|---|
| 프로토콜 | stateless HTTP (Fastify) | 예 — 롱커넥션 없음 |
| WebSocket / gRPC 스트림 | 없음 | 예 — 커넥션 affinity 없음 |
| 인증 | JWT (stateless) | 예 — 어느 파드나 토큰 검증 |
| 세션 / 상태 | Redis + DB로 외부화 | 예 — 파드에 고정될 상태 없음 |

전제 조건(blue-green도 이미 요구하던 것): 모든 배포는 버전 간 **하위호환**이어야 한다(필드 삭제·비호환 페이로드·파괴적 마이그레이션 금지). 진짜 breaking 변경은 대신 의도적 유지보수 창 cutover로 배포한다.

**④ 해결 — stepless canary**

```yaml
strategy:
  canary:
    maxSurge: 1        # 새 파드를 desired 위로 먼저 하나 추가
    maxUnavailable: 0  # ready가 desired 밑으로 절대 안 내려가게
```

`maxUnavailable: 0` + 단일 active TG + Pod Readiness Gate = 업데이트 중 새 타깃이 healthy가 되기 전에 **구 타깃이 빠지지 않음**. `maxSurge: 1`로 add-before-remove, 한 번에 한 파드씩. `steps`·`trafficRouting` 없음.

```
[old ×2] ready=2 → [old ×2][new ×1] ready=2 → [old ×1][new ×1] ready=2
        → [old ×1][new ×2] ready=2 → [new ×2] ready=2   (절대 2 미만 안 됨)
```

**공용 차트**일 때의 하위호환: `rollout.strategy`를 기본값 `blueGreen`인 스위치로 만들고(다른 서비스는 전부 그대로 렌더), blue-green **preview 스캐폴딩**(preview Service + preview Ingress/TG)을 `strategy == blueGreen`으로 게이팅해 canary에선 렌더 중단 — 그리고 prune 되게 한다.

**⑤ weight(가중치)를 왜 안 줬나**

| | stepless canary (채택) | weighted canary + trafficRouting |
|---|---|---|
| trafficRouting | 없음 | 필수 (ALB / NGINX / SMI) |
| steps / setWeight | 없음 | 5% → 25% → 50% → … |
| 트래픽 분할 | 제어 안 됨 — 우발적 old:new 비율, 항상 100%로 직행 | 제어된 % — 각 weight에서 멈춰 관찰·게이팅·롤백 |
| 목적 | gap-free 교체 (503 레이스 제거) | 점진·분석 게이팅 배포 |
| 타깃그룹 | 1 (active) | 2 (stable + canary) |

`setWeight`는 `trafficRouting`이 **있어야만** 동작한다 — 트래픽 라우터가 없으면 줄 weight 자체가 없다. weight는 progressive delivery(5% 흘리고 관찰 후 전진)용이라 "0-healthy 레이스 제거"와는 목적이 다르다. 넣었다면 없던 문제에 구성 요소만 늘리는 셈.

**⑥ 검증** — canary strategy를 타고 rolling restart를 강제하고 지표를 관찰:

| 신호 | 결과 |
|---|---|
| 파드 | 하나씩 교체, 옛 파드는 graceful 종료(preStop) |
| Ready / desired | 순간 1로 dip, **0은 안 됨** |
| `HTTPCode_ELB_5XX_Count` | 전 구간 **0** |
| `HTTPCode_Target_5XX_Count` | **0** |

뉘앙스: **restart**는 같은 ReplicaSet에서 파드를 재생성(delete-then-recreate)하므로 ready가 1까지 dip 가능 — 하지만 종료 중 파드가 draining 동안 계속 서빙(preStop > dereg, Q52)이라 503은 없다. **새 이미지 배포**는 *새* ReplicaSet 파드를 surge하며 `maxUnavailable:0`을 엄격 적용해 ready가 아예 desired 밑으로 안 내려간다.

**⑦ 결론**
- ELB 5xx 상승 + Target 5xx 평탄 = LB가 healthy 타깃을 못 찾은 것이지 앱 실패가 아니다.
- blue-green의 all-at-once 스왑은 0-healthy window를 연다 — 타이밍 의존적이고 `prePromotionAnalysis`로도 못 막는다.
- stepless canary(`maxSurge:1` / `maxUnavailable:0`)는 단일 active TG를 항상 ready ≥ desired로 유지 → gap-free, 503 없음, 최소 설정.
- weight canary는 점진·분석 게이팅 배포용 도구 — 롤아웃을 천천히 흘려보며 관찰해야 할 때 쓰는 것이지, 단지 gap-free만 필요할 땐 아니다.

---

<br/>

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
