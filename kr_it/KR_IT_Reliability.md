# IT 용어: 신뢰성 패턴

### 27. Circuit Breaker & Rate Limiting이란?

> 한 줄 답: **Circuit Breaker는 장애 서비스 호출을 차단해 연쇄 장애를 막고, Rate Limiting은 요청량을 제한해 과부하·남용을 방지한다 — 둘 다 시스템 복원력을 지키는 방어 패턴이다.**

**Circuit Breaker(서킷 브레이커)** 와 **Rate Limiting(요청 제한)** 은 장애가 전파되거나 과부하가 시스템을 무너뜨리는 것을 막는 대표적인 신뢰성 패턴이다. 서킷 브레이커는 "고장 난 의존성으로의 호출을 차단" 하는 데 초점을 두고, 레이트 리미팅은 "과도한 요청량 자체를 제어" 하는 데 초점을 둔다. 두 패턴 모두 분산 시스템에서 한 컴포넌트의 문제가 연쇄 장애(Cascading Failure)로 번지는 것을 막는다.

#### Circuit Breaker 세 가지 상태

서킷 브레이커는 전기 차단기에서 이름을 따왔다. 의존 서비스 호출을 감싸서, 연속 실패가 일정 임계치를 넘으면 회로를 "열어" 더 이상 호출을 보내지 않고 즉시 실패시킨다. 이렇게 하면 죽어가는 서비스에 부하를 더 주지 않고, 호출자도 타임아웃을 기다리지 않아 빠르게 fail-fast 할 수 있다.

| 상태 | 의미 | 동작 |
|---|---|---|
| **Closed (닫힘)** | 정상 상태 | 모든 호출을 통과시킨다. 실패율/실패 횟수를 카운트한다 |
| **Open (열림)** | 차단 상태 | 호출을 즉시 거부(fail-fast)한다. 실제 의존성으로 요청을 보내지 않는다 |
| **Half-Open (반열림)** | 탐색 상태 | 일정 시간 경과 후 소수의 시험 요청만 통과시켜 의존성 회복 여부를 확인한다 |

##### 상태 전이

- **Closed → Open**: 실패 임계치(Failure Threshold) 초과 시. 예: "최근 20개 요청 중 50% 이상 실패" 또는 "연속 5회 실패"
- **Open → Half-Open**: 차단 후 일정 대기 시간(예: 30초)이 지나면 자동으로 회복 탐색을 시도한다
- **Half-Open → Closed**: 시험 요청이 성공하면 정상 복귀, 카운터 초기화
- **Half-Open → Open**: 시험 요청이 실패하면 다시 차단하고 대기 시간을 재설정한다

#### Failure Threshold (실패 임계치)

언제 회로를 열지 결정하는 기준이다. 단순 횟수보다 **비율 기반(failure rate)** 이 일반적이며, 충분한 표본이 모인 뒤 판단하도록 최소 호출 수(minimum number of calls)를 함께 설정한다. 너무 민감하면 일시적 흔들림에도 차단되고, 너무 둔하면 차단이 늦어 연쇄 장애를 막지 못한다.

#### Bulkhead Pattern (격벽 패턴)

선박의 격벽에서 유래했다. 하나의 의존성에 할당된 리소스(스레드 풀, 커넥션, 동시 호출 수)를 격리하여, 한 의존성의 장애가 전체 리소스를 고갈시키지 못하게 한다. 예를 들어 서비스 A 호출용 스레드 풀과 서비스 B 호출용 스레드 풀을 분리하면, A가 느려져도 B 호출은 영향을 받지 않는다. 서킷 브레이커와 함께 쓰면 "차단 + 격리" 의 이중 방어가 된다.

#### 라이브러리

- **resilience4j**: 현재 사실상의 표준(Java). Circuit Breaker, Rate Limiter, Bulkhead, Retry, Time Limiter를 함수형 데코레이터로 제공한다
- **Hystrix (레거시)**: Netflix가 만든 원조 서킷 브레이커 라이브러리. 2018년 유지보수 모드로 전환되어 신규 채택은 권장되지 않는다(resilience4j로 대체)
- **Envoy / Istio**: 서비스 메시 레벨에서 outlier detection 기반 서킷 브레이킹을 코드 변경 없이 제공한다

#### Rate Limiting 알고리즘

요청을 일정 비율로 제한하여 백엔드를 보호하고 공정성을 확보한다. 대표 알고리즘은 다음과 같다.

| 알고리즘 | 동작 원리 | 버스트 허용 | 특징 |
|---|---|---|---|
| **Token Bucket** | 일정 속도로 토큰을 채우고, 요청 1건당 토큰 1개 소비. 토큰 없으면 거부 | 가능 (버킷에 쌓인 만큼) | 평균 속도 제한 + 일시적 버스트 허용. 가장 널리 쓰임 |
| **Leaky Bucket** | 요청을 큐(버킷)에 담아 일정 속도로만 처리(누출) | 불가 (출력 속도 고정) | 출력이 매끄럽게 평탄화됨. 트래픽 셰이핑에 유리 |
| **Fixed Window** | 고정 시간 창(예: 1분)마다 카운터 리셋, 창당 N건 허용 | 창 경계에서 폭증 | 구현이 가장 단순. 경계 부근에서 2배 버스트 문제 있음 |
| **Sliding Window** | 이동하는 시간 창 기준으로 카운트(로그 방식 또는 가중치 근사) | 부드럽게 제한 | Fixed Window의 경계 문제 해결. 구현/메모리 비용이 더 큼 |

##### Fixed Window의 경계 문제

Fixed Window는 창이 바뀌는 순간 카운터가 리셋되기 때문에, 한 창의 끝과 다음 창의 시작에 요청이 몰리면 짧은 시간에 제한량의 거의 2배가 통과할 수 있다. **Sliding Window** 는 최근 N초를 연속적으로 추적하여 이 문제를 줄인다.

#### Rate Limiting이 위치하는 곳

- **API Gateway**: Kong, NGINX, AWS API Gateway, Apigee 등에서 클라이언트/API 키 단위로 적용. 가장 일반적인 위치
- **Service Mesh**: Istio/Envoy의 local rate limit 및 global rate limit(외부 rate limit 서비스 연동)
- **애플리케이션 레벨**: resilience4j RateLimiter, Redis 기반 분산 카운터(여러 인스턴스 간 공유 제한)

---

### 28. 멱등성(Idempotency)이란?

> 한 줄 답: **같은 연산을 여러 번 수행해도 결과가 한 번 수행한 것과 같은 성질로, 재시도·중복 요청에도 안전한 API 설계의 핵심이다(예: PUT, 멱등 키).**

**멱등성(Idempotency)** 은 같은 연산을 한 번 수행하든 여러 번 수행하든 시스템의 최종 상태가 동일하게 유지되는 성질이다. 분산 시스템에서 네트워크는 본질적으로 신뢰할 수 없기 때문에 재시도(retry)가 불가피한데, 멱등성이 보장되어야 안전하게 재시도할 수 있다. "한 번 더 보내도 부작용이 없다" 는 것이 핵심이다.

#### 멱등 vs 비멱등 HTTP 메서드

| 메서드 | 멱등성 | 설명 |
|---|---|---|
| **GET** | 멱등 (O) | 조회만 하므로 몇 번을 호출해도 상태 변화 없음. Safe(안전)하기도 함 |
| **PUT** | 멱등 (O) | 리소스를 특정 상태로 "덮어쓰기". 같은 PUT을 N번 해도 결과는 동일 |
| **DELETE** | 멱등 (O) | 삭제 후 다시 삭제해도 "없는 상태" 로 동일. (응답 코드는 달라질 수 있음) |
| **POST** | 비멱등 (X) | 보통 "새 리소스 생성". 두 번 호출하면 두 개가 생성될 수 있음 |
| **PATCH** | 경우에 따라 | 절대값 설정이면 멱등, 증분(예: +1)이면 비멱등 |

#### Idempotency Key 패턴

POST는 본질적으로 비멱등이지만, **Idempotency Key(멱등 키)** 를 사용하면 안전한 재시도가 가능하다. 클라이언트가 요청마다 고유한 키(예: UUID)를 헤더에 담아 보내고, 서버는 그 키로 처리 결과를 저장한다. 같은 키로 재요청이 오면 연산을 다시 실행하지 않고 저장된 결과를 그대로 반환한다.

```text
POST /payments
Idempotency-Key: 3f1a9c2e-...-b7

1차 요청 → 결제 실행, 결과를 키와 함께 저장
(네트워크 타임아웃으로 클라이언트가 재시도)
2차 요청(같은 키) → 재실행하지 않고 저장된 결과 반환
```

Stripe, PayPal 등 결제 API가 이 패턴을 표준으로 채택하고 있다. 키의 보관 기간(TTL)과 동시성(같은 키 동시 요청 처리)을 함께 설계해야 한다.

#### At-Least-Once 전달과 Exactly-Once의 환상

메시지 큐(Kafka, SQS 등)의 전달 보장은 보통 다음 셋 중 하나다.

- **At-Most-Once (최대 한 번)**: 중복은 없지만 유실 가능
- **At-Least-Once (최소 한 번)**: 유실은 없지만 중복 가능 — 가장 흔한 실용적 선택
- **Exactly-Once (정확히 한 번)**: 이상적이지만 종단 간(end-to-end)으로 완전히 보장하기는 매우 어렵다

현실적으로는 **"At-Least-Once 전달 + 소비자 측 멱등 처리"** 의 조합으로 사실상 Exactly-Once 효과를 낸다. 순수한 분산 Exactly-Once는 "환상" 에 가깝고, 멱등성이 그 환상을 실용적으로 구현하는 수단이다.

#### Deduplication (중복 제거)

같은 메시지/요청이 두 번 도착했을 때 한 번만 처리되도록 거르는 기법이다.

- **메시지 ID 기반**: 처리한 메시지 ID를 저장소(Redis 등)에 기록하고, 이미 본 ID면 건너뛴다
- **콘텐츠 해시 기반**: 페이로드 해시로 동일성 판단
- **큐 내장 기능**: SQS FIFO의 dedup ID, Kafka의 idempotent producer 등

---

### 29. Graceful Shutdown & Retry/Backoff란?

> 한 줄 답: **Graceful Shutdown은 종료 신호 시 진행 중 요청을 마치고 정리한 뒤 종료하는 것이고, Retry/Backoff는 실패 시 점증 대기(지수 백오프+지터)로 재시도해 일시 장애를 흡수한다.**

**Graceful Shutdown(우아한 종료)** 과 **Retry/Backoff(재시도/백오프)** 는 "정상적인 종료" 와 "실패의 복구" 양쪽에서 요청 유실을 막는 패턴이다. 종료 시에는 처리 중인 요청을 마저 끝내고, 실패 시에는 시스템을 압도하지 않으면서 재시도한다.

#### Graceful Shutdown

##### SIGTERM vs SIGKILL

- **SIGTERM (15)**: "정리하고 종료하라" 는 정중한 신호. 프로세스가 이를 받아 진행 중인 작업을 마무리하고 자원을 정리할 시간을 가진다
- **SIGKILL (9)**: "즉시 강제 종료". 프로세스가 가로채거나 무시할 수 없다. 정리 없이 곧바로 죽는다

올바른 종료 흐름은 **먼저 SIGTERM을 보내 유예 시간을 주고, 그 시간 내 종료하지 않으면 SIGKILL** 로 강제 종료하는 것이다.

##### Connection Draining (연결 비우기)

종료 신호를 받으면 (1) 새 요청 수신을 멈추고, (2) 이미 받은 in-flight 요청은 끝까지 처리하며, (3) 로드밸런서/서비스 디스커버리에서 자신을 제외시킨다. 이렇게 하면 처리 중이던 요청이 끊기지 않는다.

##### Kubernetes에서의 Graceful Shutdown

Kubernetes는 Pod 종료 시 다음 순서를 따른다. 핵심은 `terminationGracePeriodSeconds`(기본 30초) 안에서 readiness probe를 NotReady로 뒤집고, preStop 훅으로 트래픽이 빠질 시간을 버는 것이다.

```yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: app
      lifecycle:
        preStop:
          exec:
            # 엔드포인트가 빠질 시간을 벌고 in-flight 요청 처리 마무리
            command: ["sh", "-c", "sleep 10"]
      readinessProbe:
        httpGet:
          path: /healthz/ready
          port: 8080
```

종료 시퀀스:

1. Pod가 Terminating 상태가 되고, Endpoints에서 제거가 시작됨 (readiness가 NotReady로 전환)
2. **동시에** `preStop` 훅 실행 → 로드밸런서가 더 이상 새 트래픽을 보내지 않도록 대기
3. 컨테이너에 **SIGTERM** 전달 → 앱이 in-flight 요청을 마저 처리하고 종료
4. `terminationGracePeriodSeconds` 초과 시 **SIGKILL** 강제 종료

#### Retry / Backoff

##### Naive Retry의 위험 — Thundering Herd

실패 시 즉시·일정 간격으로 재시도하면, 일시 장애에서 회복하는 순간 모든 클라이언트가 동시에 몰려들어 백엔드를 다시 무너뜨린다. 이 동시 쇄도를 **Thundering Herd(한꺼번에 몰려드는 떼)** 또는 **Retry Storm** 이라 한다.

##### Exponential Backoff (지수 백오프)

재시도 간격을 지수적으로 늘려(예: 1s → 2s → 4s → 8s) 부하를 분산한다. 하지만 백오프만으로는 모든 클라이언트가 "같은 시점에" 재시도하는 동기화 문제가 남는다.

##### Jitter (지터)

백오프에 무작위성을 더해 재시도 시점을 흩뜨린다. 동기화된 재시도 떼를 분산시키는 결정적 기법이다.

- **Full Jitter**: `sleep = random(0, base * 2^attempt)` — 0부터 상한까지 완전 무작위. AWS 권장
- **Equal Jitter**: `sleep = base * 2^attempt / 2 + random(0, base * 2^attempt / 2)` — 절반은 고정, 절반은 무작위

```text
# Exponential Backoff with Full Jitter (의사 코드)
base = 0.1초, cap = 30초
for attempt in 0..maxRetries:
    try: return call()
    except retryable:
        backoff = min(cap, base * 2 ** attempt)
        sleep(random(0, backoff))   # Full Jitter
raise GiveUp
```

##### Retry Budget (재시도 예산)

무한정 재시도하면 그 자체가 부하가 된다. 전체 트래픽 대비 재시도가 차지할 수 있는 비율(예: "요청의 10%까지만 재시도 허용")을 예산으로 제한해, 장애 시 재시도가 폭증하는 것을 막는다.

##### Timeout / Deadline (타임아웃 / 데드라인)

- **Timeout**: 한 호출이 응답을 기다리는 최대 시간. 무한 대기를 막는다
- **Deadline**: 요청 체인 전체에 대한 절대 마감 시각. 상위 서비스가 데드라인을 하위로 전파(propagation)하면, 이미 늦은 요청을 하위에서 헛되이 처리하지 않는다

##### 멱등성 전제 (→ #28 참고)

**재시도는 멱등 연산에만 안전하게 적용할 수 있다.** 비멱등 연산(예: 결제 POST)을 무턱대고 재시도하면 중복 처리가 발생한다. 따라서 재시도 정책은 반드시 [#28 멱등성](#28-멱등성idempotency이란) 의 Idempotency Key/Deduplication과 함께 설계해야 한다.

---

### 30. Chaos Engineering이란?

> 한 줄 답: **운영 환경에 의도적으로 장애를 주입해 시스템의 복원력을 실험·검증하는 방법으로, 실제 장애가 나기 전에 약점을 발견한다(예: Netflix Chaos Monkey).**

**Chaos Engineering(카오스 엔지니어링)** 은 운영 환경에서 의도적으로 장애를 주입하여 시스템이 예상치 못한 상황을 견딜 수 있는 신뢰를 쌓는 실험적 분야이다. "장애는 어차피 일어난다 — 그렇다면 우리가 통제된 방식으로 먼저 일으켜서 약점을 찾자" 는 발상이다. 분산 시스템은 너무 복잡해 사고로 동작을 예측할 수 없으므로, 실험으로 검증한다.

#### 원칙 (Principles of Chaos)

- **정상 상태 가설(Steady-State Hypothesis)**: 시스템의 정상 동작을 측정 가능한 출력(처리량, 에러율, 지연 등)으로 정의하고, "실험 중에도 이 정상 상태가 유지될 것" 을 가설로 세운다
- **실제 세계의 이벤트를 모사(Vary Real-World Events)**: 서버 다운, 네트워크 지연/분단, 디스크 고갈, 의존성 응답 지연 등 실제로 일어날 법한 사건을 주입한다
- **운영 환경에서 실험(Run in Production)**: 진짜 신뢰는 프로덕션 트래픽에서만 검증된다 — 단, 신중하게
- **블래스트 반경 최소화(Minimize Blast Radius)**: 영향 범위를 작게 시작(예: 1% 트래픽)하고, 즉시 중단(abort) 가능한 안전장치를 둔다

#### Netflix Chaos Monkey / Simian Army

카오스 엔지니어링은 **Netflix** 가 AWS로 이전하면서 시작했다. **Chaos Monkey** 는 운영 환경의 인스턴스를 무작위로 종료시켜, "한 인스턴스가 죽어도 서비스는 멀쩡해야 한다" 를 강제했다. 이후 더 다양한 장애를 주입하는 도구 모음 **Simian Army(시미안 아미)** 로 확장되었다(Latency Monkey, Chaos Gorilla — AZ 단위 장애, Chaos Kong — 리전 단위 장애 등).

#### Game Days (게임 데이)

계획된 시간에 팀이 모여 의도적으로 장애 시나리오를 주입하고 대응을 연습하는 훈련이다. 단순히 도구를 돌리는 것을 넘어, 인적 대응(알림, 에스컬레이션, Runbook 실행)까지 함께 검증한다. 약점 발견과 동시에 On-call 대응 역량을 키운다.

#### 도구

- **Chaos Mesh**: Kubernetes 네이티브 카오스 플랫폼(CNCF). Pod/네트워크/IO/시간 장애를 CRD로 선언
- **LitmusChaos**: Kubernetes용 오픈소스 카오스 프레임워크(CNCF). 실험을 워크플로로 구성
- **Gremlin**: 상용 SaaS형 카오스 엔지니어링 플랫폼. 안전장치와 GUI가 강점
- **AWS FIS (Fault Injection Service)**: AWS 관리형 장애 주입 서비스. EC2/ECS/RDS 등에 통제된 장애 주입

#### MTBF 개선 효과

카오스 엔지니어링은 약점을 **사고가 아니라 실험으로** 먼저 드러내므로, 같은 약점에서 비롯될 실제 장애를 사전에 제거한다. 그 결과 장애 발생 빈도가 줄어 [MTBF(평균 무고장 시간)](KR_IT_SRE)가 늘어난다. 또한 Game Day로 대응 절차를 미리 연마하면 MTTR(평균 복구 시간)도 함께 단축되어, 전체 가용성이 향상된다.

---

## 참고 자료

- [Microsoft Cloud Design Patterns](https://learn.microsoft.com/azure/architecture/patterns/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [AWS: Exponential Backoff and Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [← KR_IT용어.md로 돌아가기](KR_IT용어)
