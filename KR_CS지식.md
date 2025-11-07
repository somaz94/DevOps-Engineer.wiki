# CS 지식 & 소프트웨어 아키텍처 면접 가이드

## 주요 용어 통합 정리

### 웹 브라우저 & 렌더링

- **DOM (Document Object Model)**: HTML을 파싱하여 생성한 트리 구조
- **CSSOM (CSS Object Model)**: CSS를 파싱하여 생성한 트리 구조
- **Render Tree**: DOM + CSSOM을 결합한 렌더링용 트리
- **AST (Abstract Syntax Tree)**: JavaScript 코드를 파싱한 추상 구문 트리
- **Construction**: HTML/CSS/JS 파싱 및 Render Tree 생성 단계
- **Operation**: Layout, Painting, Composition을 수행하는 렌더링 단계
- **Critical Rendering Path (CRP)**: 브라우저가 HTML, CSS, JavaScript를 화면의 픽셀로 변환하는 일련의 단계

### 아키텍처 패턴

- **MSA (Microservices Architecture)**: 애플리케이션을 독립적인 작은 서비스로 분리하는 아키텍처
- **Loosely Coupled**: 서비스 간 의존성을 최소화한 느슨한 결합 구조
- **3-Tier Architecture**: Presentation, Application, Data 3개 계층으로 구성된 전통적 아키텍처
- **Clean Architecture**: 비즈니스 로직과 외부 인터페이스를 분리한 계층형 아키텍처
- **Entities**: Clean Architecture의 핵심 비즈니스 규칙 계층
- **Use Cases**: 애플리케이션의 비즈니스 로직 구현 계층
- **Interface Adapters**: 유즈케이스와 외부 시스템 간 변환 담당
- **Frameworks & Drivers**: 데이터베이스, 웹 프레임워크 등 외부 도구 계층

### 프로세스 & 스레드

- **Program (프로그램)**: 디스크에 저장된 정적 실행 파일
- **Process (프로세스)**: 실행 중인 프로그램 인스턴스 (독립적 메모리 공간)
- **Thread (스레드)**: 프로세스 내의 경량 실행 단위 (공유 메모리)
- **IPC (Inter-Process Communication)**: 프로세스 간 통신 메커니즘
- **Context Switching**: CPU가 실행 중인 프로세스/스레드를 전환하는 작업
- **Concurrency (동시성)**: 여러 작업을 동시에 처리하는 것처럼 보이는 실행 방식
- **Parallelism (병렬성)**: 여러 작업을 실제로 동시에 처리하는 실행 방식

### 자료구조

- **Stack (스택)**: LIFO (Last In First Out) 후입선출 자료구조
- **Queue (큐)**: FIFO (First In First Out) 선입선출 자료구조
- **Push/Pop**: 스택의 삽입/삭제 연산
- **Enqueue/Dequeue**: 큐의 삽입/삭제 연산
- **Call Stack**: 함수 호출 정보를 저장하는 스택 구조

### Kubernetes & 상태 관리

- **StatefulSet**: 상태를 가진 애플리케이션을 관리하는 K8s 오브젝트
- **Stateless Application**: 내부 상태를 유지하지 않는 애플리케이션
- **Persistent Volume (PV)**: 영구 저장소
- **Headless Service**: ClusterIP가 None인 서비스 (StatefulSet에서 사용)
- **Ordinal Index**: StatefulSet Pod의 순서 번호 (0, 1, 2, ...)

### DevOps & GitOps

- **GitOps**: Git을 단일 진실 공급원으로 사용하는 운영 방식
- **Declarative**: 시스템의 원하는 상태를 선언하는 방식
- **Imperative**: 시스템에 수행할 명령을 지시하는 방식
- **Reconciliation**: 선언된 상태와 실제 상태를 일치시키는 프로세스
- **ArgoCD**: Kubernetes용 GitOps CD 도구
- **Flux**: CNCF의 GitOps 도구

### 동기 & 비동기 처리

- **Synchronous Processing (동기 처리)**: 작업을 순차적으로 완료하는 방식
- **Asynchronous Processing (비동기 처리)**: 작업을 백그라운드에서 독립적으로 처리하는 방식
- **Blocking**: 작업 완료까지 다음 작업이 대기
- **Non-blocking**: 작업 완료를 기다리지 않고 즉시 반환
- **Callback**: 비동기 작업 완료 시 호출되는 함수
- **Promise/Future**: 비동기 작업의 미래 결과를 나타내는 객체
- **Event Loop**: JavaScript의 비동기 처리 메커니즘

### 클라우드 네이티브 패턴

- **VPC (Virtual Private Cloud)**: 클라우드 상의 격리된 가상 네트워크
- **Private Access**: 인터넷을 거치지 않는 내부 통신
- **PrivateLink**: AWS의 프라이빗 연결 서비스
- **VPC Peering**: VPC 간 직접 연결
- **Service Mesh**: 마이크로서비스 간 통신 관리 계층 (Istio, Linkerd)

---

## Q1: 웹 브라우저의 동작 원리를 렌더링 파이프라인 관점에서 설명하세요

**질문**: 사용자가 웹사이트(예: www.example.com)에 접속할 때 브라우저가 화면을 그리기까지의 전체 과정을 Construction과 Operation 단계로 나누어 설명하세요. 특히 DOM, CSSOM, Render Tree의 생성 과정과 Critical Rendering Path를 중심으로 설명하세요.

**답변**:

### 1. 네트워크 요청 단계 (Pre-Rendering)

```
사용자 액션:
브라우저 주소창에 www.example.com 입력

1. DNS Resolution (DNS 조회)
   ┌─────────────────────────────────────────┐
   │ www.example.com → 93.184.216.34        │
   │ - 브라우저 캐시 확인                    │
   │ - OS 캐시 확인                          │
   │ - Router 캐시 확인                      │
   │ - ISP DNS 서버 쿼리                     │
   │ - Root → TLD → Authoritative DNS       │
   └─────────────────────────────────────────┘

2. TCP Connection (3-Way Handshake)
   클라이언트                    서버
      │                            │
      │──── SYN (Seq=100) ────────>│
      │<─── SYN-ACK (Seq=200) ─────│
      │──── ACK (Seq=101) ────────>│
      │                            │
   연결 수립 완료 (RTT: ~50ms)

3. TLS Handshake (HTTPS인 경우)
   - ClientHello (지원 Cipher Suite)
   - ServerHello (선택된 Cipher Suite)
   - Certificate (서버 인증서)
   - Key Exchange (세션 키 생성)
   총 RTT: ~100ms (1-RTT TLS 1.3)

4. HTTP Request
   GET / HTTP/1.1
   Host: www.example.com
   User-Agent: Mozilla/5.0...
   Accept: text/html,application/xhtml+xml
   Accept-Encoding: gzip, deflate, br

5. HTTP Response
   HTTP/1.1 200 OK
   Content-Type: text/html; charset=UTF-8
   Content-Length: 12345
   Content-Encoding: gzip
   
   <!DOCTYPE html>
   <html>
   <head>...</head>
   <body>...</body>
   </html>
```

---

### 2. Construction 단계 (파싱 및 트리 생성)

#### Step 1: HTML 파싱 및 DOM Tree 생성

```html
<!-- 서버로부터 받은 HTML -->
<!DOCTYPE html>
<html>
<head>
  <title>Example</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1>Welcome</h1>
  <p>Hello World</p>
  <script src="app.js"></script>
</body>
</html>
```

**DOM Tree 생성 과정:**
```
HTML Bytes → Characters → Tokens → Nodes → DOM

1. Bytes 수신:
   3C 68 74 6D 6C 3E ... (바이트 스트림)

2. Character Encoding (UTF-8):
   <html><head>...

3. Tokenization (어휘 분석):
   StartTag: html
   StartTag: head
   StartTag: title
   Character: Example
   EndTag: title
   ...

4. DOM Node 생성:
   Document
   └── html
       ├── head
       │   ├── title ("Example")
       │   └── link (rel="stylesheet")
       └── body
           ├── h1 ("Welcome")
           ├── p ("Hello World")
           └── script (src="app.js")
```

**중요: 파서 블로킹 (Parser Blocking)**

```javascript
// CSS 발견 시
<link rel="stylesheet" href="styles.css">
→ CSS 다운로드 및 파싱까지 DOM 생성 일시 중지 (Render Blocking)

// JavaScript 발견 시
<script src="app.js"></script>
→ 스크립트 다운로드 및 실행까지 DOM 생성 완전 중지 (Parser Blocking)

// 해결 방법
<script src="app.js" async></script>     // 비동기 다운로드, 다운로드 완료 즉시 실행
<script src="app.js" defer></script>     // 비동기 다운로드, DOM 완성 후 실행
<link rel="stylesheet" href="styles.css" media="print">  // 미디어 쿼리로 조건부 로딩
```

#### Step 2: CSS 파싱 및 CSSOM Tree 생성

```css
/* styles.css */
body {
  font-size: 16px;
  color: #333;
}

h1 {
  font-size: 32px;
  color: blue;
  margin: 20px 0;
}

p {
  line-height: 1.5;
}
```

**CSSOM Tree 구조:**
```
CSSOM (CSS Object Model)
└── body
    ├── font-size: 16px
    ├── color: #333
    ├── h1
    │   ├── font-size: 32px (override)
    │   ├── color: blue (override)
    │   └── margin: 20px 0
    └── p
        └── line-height: 1.5

특징:
✓ Cascading 규칙 적용 (상속 및 우선순위)
✓ Computed Values 계산 (16px → actual pixels)
✓ Render Blocking Resource (CSSOM 완성까지 렌더링 차단)
```

#### Step 3: JavaScript 실행 및 AST 생성

```javascript
// app.js
const button = document.querySelector('button');
button.addEventListener('click', () => {
  console.log('Clicked!');
});
```

**JavaScript 처리 과정:**
```
1. Source Code → Tokenization
   const, button, =, document, .querySelector, (, 'button', ), ;

2. Parsing → AST (Abstract Syntax Tree)
   VariableDeclaration
   └── const button
       └── CallExpression
           └── document.querySelector('button')

3. Bytecode Generation (V8 엔진)
   - Ignition 인터프리터: AST → Bytecode
   - TurboFan 컴파일러: Hot Path 최적화

4. Execution
   - DOM API 호출 (document.querySelector)
   - 이벤트 리스너 등록
   - 가능한 DOM/CSSOM 수정
```

**JavaScript가 렌더링에 미치는 영향:**
```javascript
// DOM 조작 예시
document.body.innerHTML += '<div>New Content</div>';
// → DOM Tree 재구성 필요

element.style.color = 'red';
// → CSSOM 변경 → Render Tree 재구성

const width = element.offsetWidth;
// → Layout Thrashing (강제 레이아웃 계산)
```

#### Step 4: Render Tree 생성

```
DOM Tree + CSSOM Tree = Render Tree

DOM:                    CSSOM:              Render Tree:
Document                (styles)            RenderView
└── html                                    └── RenderBlock (html)
    ├── head                                    └── RenderBlock (body)
    │   └── title ──────────────────────────────────────(제외: display:none 아님)
    └── body            body {font-size:16px}       ├── RenderBlock (h1)
        ├── h1 ─────────h1 {color:blue}──────────>│   ├── font-size: 32px
        │                                           │   └── color: blue
        └── p ──────────p {line-height:1.5}─────>└── RenderBlock (p)
                                                        └── line-height: 1.5

Render Tree 특징:
✓ 시각적 요소만 포함 (<head>, display:none 제외)
✓ Computed Styles 적용
✓ Visual Geometry 정보 없음 (Layout 단계에서 계산)
```

---

### 3. Operation 단계 (렌더링 실행)

#### Step 5: Layout (Reflow)

```
Layout Process:
Render Tree의 각 노드에 대해 화면상의 정확한 위치와 크기를 계산

┌─────────────────────────────────────────┐
│ Viewport: 1920x1080                     │
│                                         │
│ <body> (1920x1080, x:0, y:0)           │
│   ├── <h1> (400x50, x:20, y:20)        │
│   │   └── "Welcome"                    │
│   │       (width: 400px, height: 50px) │
│   │                                     │
│   └── <p> (600x30, x:20, y:90)         │
│       └── "Hello World"                 │
│           (width: 600px, height: 30px)  │
└─────────────────────────────────────────┘

Layout 계산 항목:
- Position (absolute, relative, fixed, sticky)
- Dimensions (width, height, padding, margin, border)
- Overflow (visible, hidden, scroll)
- Font Metrics (line-height, font-size → 실제 픽셀 높이)
```

**Layout Thrashing (레이아웃 스래싱) 문제:**
```javascript
// 나쁜 예: 강제 동기 레이아웃
for (let i = 0; i < elements.length; i++) {
  const width = elements[i].offsetWidth;  // Layout 강제 실행
  elements[i].style.width = width + 10 + 'px';  // DOM 수정
  // → Read-Write-Read-Write 반복 (매우 느림)
}

// 좋은 예: 배치 처리
const widths = elements.map(el => el.offsetWidth);  // 한 번에 Read
widths.forEach((width, i) => {
  elements[i].style.width = width + 10 + 'px';  // 한 번에 Write
});
```

#### Step 6: Painting

```
Paint Phase:
Layout 결과를 실제 픽셀로 변환 (래스터화)

Paint 레이어 생성:
1. Background Layer
   - background-color, background-image

2. Content Layer  
   - 텍스트, 이미지, 비디오

3. Effects Layer
   - box-shadow, border-radius, gradients

4. Composite Layers (별도 레이어)
   - position: fixed
   - transform, opacity 애니메이션
   - will-change 속성

Paint Records (그리기 명령):
DrawRect(x:0, y:0, width:1920, height:1080, color:#fff)
DrawText(x:20, y:20, text:"Welcome", font:32px, color:blue)
DrawText(x:20, y:90, text:"Hello World", font:16px, color:#333)
```

**하드웨어 가속 (GPU Compositing):**
```css
/* CPU에서 Paint */
.element {
  margin-left: 100px;  /* Layout + Paint 발생 */
}

/* GPU에서 Composite */
.element {
  transform: translateX(100px);  /* Composite만 발생 (빠름!) */
  will-change: transform;  /* 미리 레이어 생성 */
}

GPU 가속 속성:
✓ transform: translate, scale, rotate
✓ opacity
✓ filter
✓ will-change
```

#### Step 7: Composition

```
Compositing:
여러 Paint 레이어를 최종 화면으로 합성

레이어 구조:
┌────────────────────────────────────┐
│ Layer 1: Background (RenderLayer) │
├────────────────────────────────────┤
│ Layer 2: <h1> (GraphicsLayer)     │
│ - transform: translateY(0)         │
├────────────────────────────────────┤
│ Layer 3: <p> (RenderLayer)        │
└────────────────────────────────────┘
           ↓
    GPU Compositing
           ↓
┌────────────────────────────────────┐
│      Final Frame Buffer            │
│   (Screen Output: 1920x1080)       │
└────────────────────────────────────┘

Compositor Thread:
- 메인 스레드와 독립적으로 동작
- 스크롤, transform 애니메이션을 60fps로 처리
- Layer의 z-index, opacity 조합
```

---

### 4. Critical Rendering Path (CRP) 최적화

```
CRP = DOM + CSSOM → Render Tree → Layout → Paint → Composite

병목 지점:
┌──────────────────────────────────────────────────────┐
│ HTML (1 RTT)                                         │
│   ├── CSS (Render Blocking) → 1 RTT                 │
│   ├── JavaScript (Parser Blocking) → 1 RTT          │
│   └── Images (Non-Blocking) → Lazy Load             │
└──────────────────────────────────────────────────────┘

최적화 전략:

1. CSS 최적화
   <link rel="stylesheet" href="critical.css">  <!-- Inline 고려 -->
   <link rel="preload" href="non-critical.css" as="style" onload="this.rel='stylesheet'">

2. JavaScript 최적화
   <script src="app.js" defer></script>  <!-- DOM 완성 후 실행 -->
   <script src="analytics.js" async></script>  <!-- 비동기 실행 -->

3. Resource Hints
   <link rel="dns-prefetch" href="//cdn.example.com">
   <link rel="preconnect" href="https://fonts.googleapis.com">
   <link rel="prefetch" href="/next-page.html">

4. Code Splitting
   import(/* webpackChunkName: "heavy" */ './heavy-module.js')
     .then(module => module.init());
```

**성능 측정:**
```javascript
// Performance API
const perfData = performance.getEntriesByType('navigation')[0];

console.log('DNS Lookup:', perfData.domainLookupEnd - perfData.domainLookupStart);
console.log('TCP Handshake:', perfData.connectEnd - perfData.connectStart);
console.log('TLS Negotiation:', perfData.secureConnectionStart > 0 
  ? perfData.connectEnd - perfData.secureConnectionStart : 0);
console.log('TTFB:', perfData.responseStart - perfData.requestStart);
console.log('DOMContentLoaded:', perfData.domContentLoadedEventEnd - perfData.domContentLoadedEventStart);
console.log('Load:', perfData.loadEventEnd - perfData.loadEventStart);

// Core Web Vitals
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('LCP:', entry.renderTime || entry.loadTime);  // Largest Contentful Paint
  }
}).observe({entryTypes: ['largest-contentful-paint']});

// FID (First Input Delay)
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('FID:', entry.processingStart - entry.startTime);
  }
}).observe({entryTypes: ['first-input']});
```

---

### 5. 실전 디버깅

```bash
# Chrome DevTools Performance 프로파일링
1. DevTools → Performance 탭 → Record
2. 페이지 로드 또는 상호작용
3. Stop → Analyze

주요 메트릭:
- FP (First Paint): 첫 픽셀 렌더링 시간
- FCP (First Contentful Paint): 첫 콘텐츠 렌더링
- LCP (Largest Contentful Paint): 가장 큰 콘텐츠 렌더링
- TTI (Time to Interactive): 인터랙티브 가능 시간
- TBT (Total Blocking Time): 메인 스레드 블로킹 시간
- CLS (Cumulative Layout Shift): 레이아웃 이동 누적

# Lighthouse 사용
npx lighthouse https://example.com --view

# WebPageTest
https://www.webpagetest.org/
```

---

## Q2: 마이크로서비스 아키텍처(MSA)의 핵심 개념과 모놀리식 대비 장단점

**질문**: 마이크로서비스 아키텍처(MSA)가 무엇인지 설명하고, 모놀리식 아키텍처와 비교하여 장단점을 설명하세요. 특히 느슨한 결합(Loosely Coupled), 서비스 간 통신, 데이터 관리 전략을 중심으로 설명하세요.

**답변**:

### 1. 마이크로서비스 아키텍처 정의

**MSA (Microservices Architecture)**는 단일 애플리케이션을 **독립적으로 배포 가능한 작은 서비스들의 집합**으로 구성하는 아키텍처 스타일이다.

```
Monolithic vs Microservices:

Monolithic Architecture:
┌─────────────────────────────────────┐
│     Single Application              │
│  ┌───────────────────────────────┐ │
│  │   UI Layer                    │ │
│  ├───────────────────────────────┤ │
│  │   Business Logic Layer        │ │
│  │   - User Service              │ │
│  │   - Order Service             │ │
│  │   - Payment Service           │ │
│  ├───────────────────────────────┤ │
│  │   Data Access Layer           │ │
│  └───────────────────────────────┘ │
│            ↓                        │
│  ┌───────────────────────────────┐ │
│  │   Single Database             │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘

Microservices Architecture:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ User Service │  │Order Service │  │Pay Service   │
│   (Node.js)  │  │   (Java)     │  │  (Python)    │
│      ↓       │  │      ↓       │  │      ↓       │
│  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │
│  │User DB │  │  │  │Order DB│  │  │  │Pay DB  │  │
│  └────────┘  │  │  └────────┘  │  │  └────────┘  │
└──────────────┘  └──────────────┘  └──────────────┘
       ↑                 ↑                 ↑
       └─────── API Gateway / Service Mesh ─────┘
```

---

### 2. 핵심 개념

#### Loosely Coupled (느슨한 결합)

```
Tight Coupling (강한 결합):
UserService.java:
  public void createOrder(User user) {
    OrderService orderService = new OrderService();  ← 직접 의존
    orderService.create(user.getId());
  }
  
문제점:
✗ OrderService 변경 시 UserService도 재배포 필요
✗ OrderService 장애 시 UserService도 영향
✗ 독립적인 확장 불가능

Loose Coupling (느슨한 결합):
UserService:
  @Autowired
  private RestTemplate restTemplate;
  
  public void createOrder(User user) {
    restTemplate.postForObject(
      "http://order-service/api/orders",  ← HTTP/gRPC 통신
      orderData,
      Order.class
    );
  }

장점:
✓ 서비스 독립적 배포
✓ 장애 격리 (Circuit Breaker 적용 가능)
✓ 독립적 확장
```

#### 서비스 간 통신 패턴

**1. 동기 통신 (Synchronous)**

```
REST API:
┌──────────────┐  HTTP GET /users/123  ┌──────────────┐
│              │─────────────────────→│              │
│ User Service │                       │ Auth Service │
│              │←─────────────────────│              │
└──────────────┘  200 OK {user: ...}   └──────────────┘

장점: 간단, 직관적
단점: 타임아웃, Cascade Failure 위험

gRPC:
syntax = "proto3";

service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
}

message UserRequest {
  int32 user_id = 1;
}

장점: 빠름 (Protocol Buffers), Type-Safe
단점: 디버깅 어려움
```

**2. 비동기 통신 (Asynchronous)**

```
Message Queue (RabbitMQ, Kafka):
┌──────────────┐   Publish    ┌──────────┐   Subscribe  ┌──────────────┐
│Order Service │────────────→│  Kafka   │───────────→│Email Service │
└──────────────┘  OrderCreated └──────────┘             └──────────────┘
                     Event                  

장점:
✓ 서비스 간 완전한 디커플링
✓ 장애 격리 (큐가 버퍼 역할)
✓ Peak Traffic 대응

단점:
✗ 복잡도 증가 (메시지 순서, 중복 처리)
✗ Eventual Consistency (즉시 반영 X)
```

#### 데이터 관리 전략

**Database per Service 패턴:**

```
User Service:
┌───────────────────┐
│ PostgreSQL        │
│ - users table     │
│ - profiles table  │
└───────────────────┘

Order Service:
┌───────────────────┐
│ MongoDB           │
│ - orders          │
│ - items           │
└───────────────────┘

Payment Service:
┌───────────────────┐
│ MySQL             │
│ - transactions    │
│ - accounts        │
└───────────────────┘

장점:
✓ 서비스별 최적 DB 선택 (Polyglot Persistence)
✓ 스키마 변경 독립성
✓ 장애 격리

단점:
✗ JOIN 불가능 → API 조합 필요
✗ 분산 트랜잭션 문제
```

**분산 트랜잭션 해결: Saga Pattern**

```
Choreography-based Saga (이벤트 기반):

주문 생성 → 재고 감소 → 결제 처리

Order Service         Inventory Service      Payment Service
     │                      │                      │
     │──① OrderCreated───→│                      │
     │                      │                      │
     │                      │──② InventoryReserved─→│
     │                      │                      │
     │←─────────────────────┴──③ PaymentCompleted─│

실패 시 보상 트랜잭션:
Payment Service
     │
     │──④ PaymentFailed────→│
     │                       │──⑤ InventoryRestored─→│
     │←──────────────────────┴──⑥ OrderCancelled──────│

구현 예시 (Spring Boot + Kafka):
@Service
public class OrderService {
  @Autowired
  private KafkaTemplate<String, OrderEvent> kafka;

  @Transactional
  public void createOrder(Order order) {
    orderRepository.save(order);
    kafka.send("order-events", new OrderCreatedEvent(order));
  }

  @KafkaListener(topics = "payment-events")
  public void handlePaymentFailed(PaymentFailedEvent event) {
    Order order = orderRepository.findById(event.getOrderId());
    order.setStatus("CANCELLED");  // 보상 트랜잭션
    orderRepository.save(order);
  }
}
```

---

### 3. Monolithic vs MSA 비교

| 항목 | Monolithic | Microservices |
|------|-----------|---------------|
| **배포** | 전체 재배포 (10분+) | 독립 배포 (1분) |
| **확장** | 수직 확장 (Scale-Up) | 수평 확장 (Scale-Out) |
| **기술 스택** | 단일 (예: Java + MySQL) | 다양 (Java, Node.js, Python) |
| **팀 구조** | 기능별 팀 (Frontend, Backend) | 서비스별 팀 (User Team, Order Team) |
| **장애 영향** | 전체 시스템 다운 | 특정 서비스만 영향 |
| **개발 초기** | 빠름 (간단) | 느림 (인프라 구축 필요) |
| **운영 복잡도** | 낮음 | 높음 (모니터링, 로깅, 추적) |
| **데이터 일관성** | 강한 일관성 (ACID) | 최종 일관성 (BASE) |

---

### 4. MSA 구현 시 필수 패턴

#### API Gateway

```
클라이언트
    ↓
┌──────────────────────────────────────┐
│  API Gateway (Spring Cloud Gateway)  │
│  - 라우팅                             │
│  - 인증/인가 (JWT)                    │
│  - Rate Limiting                      │
│  - 로깅                               │
└──────────────────────────────────────┘
    ↓         ↓         ↓
┌───────┐ ┌────────┐ ┌──────┐
│ User  │ │ Order  │ │ Pay  │
│Service│ │Service │ │Service│
└───────┘ └────────┘ └──────┘

Spring Cloud Gateway 설정:
spring:
  cloud:
    gateway:
      routes:
      - id: user-service
        uri: lb://user-service
        predicates:
        - Path=/api/users/**
        filters:
        - RewritePath=/api/users/(?<segment>.*), /$\{segment}
        - AddRequestHeader=X-Request-Source, Gateway
```

#### Service Discovery

```
Eureka Server (Netflix OSS):
┌─────────────────────────────────┐
│   Eureka Server                 │
│   http://eureka:8761           │
└─────────────────────────────────┘
         ↑                ↑
    Register         Heartbeat
         │                │
┌────────┴────────────────┴────────┐
│ User Service (3 instances)       │
│ - 192.168.1.10:8080             │
│ - 192.168.1.11:8080             │
│ - 192.168.1.12:8080             │
└──────────────────────────────────┘

클라이언트 측 로드밸런싱:
@LoadBalanced
@Bean
public RestTemplate restTemplate() {
  return new RestTemplate();
}

// URL에 서비스 이름 사용
restTemplate.getForObject(
  "http://user-service/api/users/123",  ← 서비스 이름
  User.class
);
// → Ribbon/LoadBalancer가 3개 인스턴스 중 하나 선택
```

#### Circuit Breaker (장애 전파 방지)

```
정상 상태:
User Service → Order Service (응답시간: 50ms)

Order Service 장애:
User Service → Order Service (타임아웃: 5초)
→ 모든 요청이 5초씩 대기 → User Service 스레드 고갈 → 전체 장애

Circuit Breaker 적용 (Resilience4j):
@CircuitBreaker(name = "orderService", fallbackMethod = "getDefaultOrders")
public List<Order> getOrders(Long userId) {
  return restTemplate.getForObject(
    "http://order-service/api/orders?userId=" + userId,
    List.class
  );
}

public List<Order> getDefaultOrders(Long userId, Exception e) {
  log.error("Order service unavailable", e);
  return Collections.emptyList();  // Fallback 응답
}

Circuit 상태 전환:
CLOSED (정상) → 실패율 50% 초과 → OPEN (차단)
                                        ↓
                              30초 후 HALF_OPEN (테스트)
                                        ↓
                             성공 → CLOSED / 실패 → OPEN
```

---

### 5. MSA 도입 시 고려사항

**언제 MSA를 도입해야 하는가?**

```
✓ 적합한 경우:
- 트래픽이 급증하는 특정 기능 (예: 결제, 검색)
- 팀 규모 10명 이상
- 다양한 기술 스택 필요
- 독립적 배포 주기 필요 (일 1회 이상 배포)

✗ 부적합한 경우:
- 스타트업 초기 (빠른 프로토타입 필요)
- 팀 규모 5명 이하
- 트래픽이 적고 안정적
- DevOps 인프라 없음
```

**MSA 전환 전략 (Strangler Fig Pattern):**

```
1단계: Monolith에서 일부 기능 분리
┌──────────────────────────┐
│      Monolith            │
│  ┌──────────────────┐    │     ┌──────────────┐
│  │ User Management  │    │────→│ User Service │
│  └──────────────────┘    │     └──────────────┘
│  │ Order Management │    │
│  │ Payment          │    │
│  └──────────────────┘    │
└──────────────────────────┘

2단계: 점진적 확장
┌──────────────────────────┐
│      Monolith            │     ┌──────────────┐
│  ┌──────────────────┐    │────→│ User Service │
│  │ Order Management │    │     └──────────────┘
│  └──────────────────┘    │     ┌──────────────┐
│  │ Payment          │    │────→│Order Service │
│  └──────────────────┘    │     └──────────────┘
└──────────────────────────┘

3단계: 완전 분해
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ User Service │  │Order Service │  │Pay Service   │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

## Q3: DNS의 동작 원리와 레코드 타입별 활용 사례

**질문**: DNS(Domain Name Service)가 도메인 이름을 IP 주소로 변환하는 전체 과정을 Recursive Query와 Iterative Query 방식으로 구분하여 설명하세요. 또한 A, AAAA, CNAME, MX, TXT 등 주요 DNS 레코드 타입의 실무 활용 사례를 설명하세요.

**답변**:

### 1. DNS 계층 구조

```
DNS Hierarchy:

                    Root DNS (.)
                   /      |      \
                  /       |       \
              .com      .org      .net (TLD - Top Level Domain)
             /   \        |         \
        google amazon  wikipedia   example
        /  |  \
      www mail api (Subdomain)
```

**DNS 서버 종류:**

```
1. Root DNS Server (13개 클러스터)
   - a.root-servers.net ~ m.root-servers.net
   - TLD DNS 서버 주소 제공

2. TLD DNS Server (Top Level Domain)
   - .com, .net, .org, .kr 등 관리
   - Authoritative DNS 서버 주소 제공

3. Authoritative DNS Server
   - 도메인의 실제 IP 주소 보유
   - 예: ns1.google.com, ns2.google.com

4. Recursive DNS Server (Local DNS)
   - ISP 또는 기업 내부 DNS
   - 클라이언트 대신 전체 조회 수행
   - 캐시 보유
```

---

### 2. DNS 조회 과정

#### Recursive Query (재귀 질의)

```
클라이언트의 관점: "www.example.com의 IP 주소는?"

클라이언트                 Recursive DNS           Root DNS      TLD DNS    Authoritative DNS
    │                           │                    │             │              │
    │──① www.example.com?──────→│                    │             │              │
    │                           │──② .com NS?───────→│             │              │
    │                           │←─③ a.gtld-servers.net─│          │              │
    │                           │                    │             │              │
    │                           │──④ example.com NS?────────────→│              │
    │                           │←─⑤ ns1.example.com────────────────│              │
    │                           │                    │             │              │
    │                           │──⑥ www.example.com A?──────────────────────────→│
    │                           │←─⑦ 93.184.216.34──────────────────────────────────│
    │←─⑧ 93.184.216.34─────────│                    │             │              │
    │                           │                    │             │              │

Total RTT: 3 RTT (캐시 없을 시)
- ① → ⑧: 클라이언트는 한 번의 요청으로 최종 IP 획득
- Recursive DNS가 전체 조회 과정 대신 수행
```

#### Iterative Query (반복 질의)

```
클라이언트가 직접 각 DNS 서버에 순차적으로 질의:

클라이언트           Root DNS      TLD DNS    Authoritative DNS
    │                  │             │              │
    │──① .com NS?─────→│             │              │
    │←─② a.gtld-servers.net──│        │              │
    │                  │             │              │
    │──③ example.com NS?──────────→│              │
    │←─④ ns1.example.com──────────────│              │
    │                  │             │              │
    │──⑤ www.example.com A?──────────────────────→│
    │←─⑥ 93.184.216.34──────────────────────────────│
    │                  │             │              │

Total RTT: 3 RTT (동일)
- 클라이언트가 각 단계를 직접 처리
- 실무에서는 거의 사용하지 않음 (Recursive DNS가 대신 수행)
```

---

### 3. DNS 캐싱 메커니즘

```
캐시 계층:

1. 브라우저 캐시
   chrome://net-internals/#dns
   TTL: 60초 (Chrome 기본값)

2. OS 캐시
   Windows: ipconfig /displaydns
   Mac/Linux: sudo dscacheutil -cachedump -entries Host

3. Router 캐시
   일부 라우터는 DNS 캐시 기능 제공

4. Recursive DNS 캐시 (ISP)
   TTL에 따라 캐싱 (보통 몇 시간~하루)

캐시 히트 시:
클라이언트 → Recursive DNS (캐시) → 즉시 응답
RTT: 1 RTT (매우 빠름!)

TTL 예시:
example.com.    3600    IN    A    93.184.216.34
                ↑ TTL (초 단위)
                3600초 = 1시간 후 캐시 만료
```

---

### 4. DNS 레코드 타입 및 활용

#### A 레코드 (IPv4 주소)

```
; A Record: 도메인 → IPv4 주소
www.example.com.    300    IN    A    93.184.216.34

활용 사례:
- 웹 서버 연결
- Load Balancer IP 매핑

다중 A 레코드 (Round-Robin DNS):
www.example.com.    300    IN    A    93.184.216.34
www.example.com.    300    IN    A    93.184.216.35
www.example.com.    300    IN    A    93.184.216.36

→ DNS가 응답 시 순서를 바꿔가며 반환 (간이 로드밸런싱)
```

#### AAAA 레코드 (IPv6 주소)

```
; AAAA Record: 도메인 → IPv6 주소
www.example.com.    300    IN    AAAA    2606:2800:220:1:248:1893:25c8:1946

IPv4 + IPv6 듀얼 스택:
www.example.com.    300    IN    A       93.184.216.34
www.example.com.    300    IN    AAAA    2606:2800:220:1:248:1893:25c8:1946

→ 클라이언트가 IPv6 지원 시 AAAA 우선 사용
```

#### CNAME 레코드 (별칭)

```
; CNAME: Canonical Name (정규 이름)
www.example.com.      300    IN    CNAME    example.com.
blog.example.com.     300    IN    CNAME    example.com.
shop.example.com.     300    IN    CNAME    example.com.
example.com.          300    IN    A        93.184.216.34

활용 사례:
1. CDN 연결
   static.mysite.com.  300  IN  CNAME  d111111abcdef8.cloudfront.net.

2. 서브도메인 통합 관리
   *.example.com → 단일 A 레코드로 통합

주의사항:
✗ CNAME과 다른 레코드 공존 불가
  example.com. IN CNAME other.com.  ← 불가능 (Root Domain)
  example.com. IN MX 10 mail.example.com.  ← 충돌

✓ 서브도메인만 CNAME 사용 가능
  www.example.com. IN CNAME example.com.  ← 가능
```

#### MX 레코드 (메일 서버)

```
; MX Record: Mail Exchange
example.com.    300    IN    MX    10 mail1.example.com.
example.com.    300    IN    MX    20 mail2.example.com.
example.com.    300    IN    MX    30 mail3.example.com.
mail1.example.com. 300 IN    A     93.184.216.40
mail2.example.com. 300 IN    A     93.184.216.41

Priority (우선순위):
- 숫자가 낮을수록 우선순위 높음
- mail1 다운 시 mail2로 Fallback

실무 설정 (Google Workspace):
example.com.    3600   IN    MX    1  aspmx.l.google.com.
example.com.    3600   IN    MX    5  alt1.aspmx.l.google.com.
example.com.    3600   IN    MX    5  alt2.aspmx.l.google.com.
```

#### TXT 레코드 (텍스트 정보)

```
; TXT Record: 임의 텍스트 저장

1. SPF (Sender Policy Framework) - 이메일 스푸핑 방지
example.com.  300  IN  TXT  "v=spf1 include:_spf.google.com ~all"
                              ↑ Google Workspace 메일 서버만 허용

2. DKIM (DomainKeys Identified Mail) - 이메일 서명
google._domainkey.example.com.  300  IN  TXT  "v=DKIM1; k=rsa; p=MIGfMA0GCS..."

3. DMARC (Domain-based Message Authentication)
_dmarc.example.com.  300  IN  TXT  "v=DMARC1; p=quarantine; rua=mailto:admin@example.com"

4. 도메인 소유권 확인
example.com.  300  IN  TXT  "google-site-verification=abc123def456"
```

#### NS 레코드 (네임서버)

```
; NS Record: Authoritative Name Server
example.com.    172800    IN    NS    ns1.example.com.
example.com.    172800    IN    NS    ns2.example.com.
ns1.example.com. 172800   IN    A     93.184.216.50
ns2.example.com. 172800   IN    A     93.184.216.51

Glue Record (접착 레코드):
- NS 레코드가 같은 도메인 내부를 가리킬 때 필요
- TLD DNS가 Glue Record를 함께 제공하여 순환 참조 방지
```

#### SOA 레코드 (Start of Authority)

```
; SOA: Zone 파일의 메타데이터
example.com.  86400  IN  SOA  ns1.example.com. admin.example.com. (
                                2024110601 ; Serial (YYYYMMDDnn)
                                7200       ; Refresh (2시간)
                                3600       ; Retry (1시간)
                                1209600    ; Expire (2주)
                                86400      ; Negative TTL (1일)
                            )

Serial: Zone 파일 변경 시 증가 (Slave DNS가 업데이트 감지)
Refresh: Slave가 Master에 업데이트 확인하는 간격
Retry: Refresh 실패 시 재시도 간격
Expire: Master 연결 실패 시 Zone 데이터 유효 기간
```

---

### 5. 고급 DNS 기능

#### GeoDNS (지역 기반 라우팅)

```
AWS Route 53 Geolocation Routing:

www.example.com (한국 사용자)    → A 13.124.10.20 (ap-northeast-2)
www.example.com (미국 사용자)    → A 54.230.10.30 (us-east-1)
www.example.com (유럽 사용자)    → A 52.214.10.40 (eu-west-1)

설정 예시:
- Korea → Seoul Region Server
- North America → Virginia Region Server
- Europe → Ireland Region Server
- Default → Global CDN
```

#### 가중치 기반 라우팅 (Weighted Routing)

```
Blue-Green 배포:

www.example.com  Weight 90  →  A 93.184.216.34 (Old Version)
www.example.com  Weight 10  →  A 93.184.216.35 (New Version)

→ 10% 트래픽만 신규 버전으로 전환 (Canary Deployment)
→ 문제 없으면 점진적으로 100%까지 증가
```

#### Failover Routing (장애 조치)

```
Route 53 Health Check:

Primary:   www.example.com  →  A 93.184.216.34 (Seoul)
Secondary: www.example.com  →  A 54.230.10.30 (Virginia)

Health Check:
- TCP 80/443 포트 체크
- HTTP GET /health 엔드포인트
- 3회 연속 실패 시 Failover
```

---

### 6. DNS 보안

#### DNSSEC (DNS Security Extensions)

```
문제: DNS 스푸핑 (중간자 공격)
공격자가 가짜 DNS 응답 전송 → 사용자를 피싱 사이트로 유도

DNSSEC 동작:
1. Zone Signing: DNS 레코드에 전자 서명 추가
2. Chain of Trust: Root → TLD → Authoritative DNS 전체 서명 체인
3. Validation: Resolver가 서명 검증

; DNSSEC 레코드
example.com.  300  IN  DNSKEY  256 3 8 AwEAAb5q...  (공개키)
example.com.  300  IN  RRSIG   A 8 2 300 ...       (서명)
example.com.  300  IN  DS      12345 8 2 abc123... (위임)

검증 방법:
dig +dnssec www.example.com
→ ad (Authenticated Data) 플래그 확인
```

---

### 7. DNS 트러블슈팅

```bash
# 1. DNS 조회
dig www.example.com

# 출력:
;; ANSWER SECTION:
www.example.com.  300  IN  A  93.184.216.34

# 2. 특정 DNS 서버 쿼리
dig @8.8.8.8 www.example.com

# 3. 전체 조회 경로 추적
dig +trace www.example.com

# 4. 역방향 조회 (IP → 도메인)
dig -x 93.184.216.34

# 5. nslookup (Windows/Mac)
nslookup www.example.com

# 6. DNS 캐시 초기화
# Windows
ipconfig /flushdns

# Mac
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder

# Linux
sudo systemd-resolve --flush-caches
```

---

## Q4: 프로세스(Process)와 스레드(Thread)의 차이 및 IPC

**질문**: 프로그램, 프로세스, 스레드의 개념을 설명하고, 프로세스와 스레드의 메모리 구조 차이를 설명하세요. 또한 프로세스 간 통신(IPC) 방법과 멀티스레딩의 동시성 문제 해결 방법을 설명하세요.

**답변**:

---

### 2. 마이크로서비스 아키텍처(MSA)란?

마이크로서비스 아키텍처(MSA)는 비즈니스 기능을 구현하는 느슨하게 결합된 서비스(loosely coupled service) 모음으로 애플리케이션을 구성하는 아키텍처 스타일이다.

각 마이크로서비스는 독립적이며 단일 비즈니스 기능을 구현한다.

```bash
느슨하게 결합된 서비스(loosely coupled service)란?

소프트웨어 아키텍처 및 시스템 설계와 같은 서비스 맥락에서 "느슨하게 결합된"은
다른 개별 구성 요소의 정의에 대한 지식이 거의 또는 전혀 없는 구성 요소 또는 서비스를 의미한다.
간단히 말해서 각 구성 요소나 서비스는 직접적인 상호 작용과 의존성을 최소화하면서 서로 독립적으로 작동한다는 의미이다.
```

#### 주요 개념 및 원리

- **모듈성(Modularity)**: 애플리케이션은 더 작고 독립적인 모듈(마이크로서비스)로 나뉜다. 각 마이크로서비스는 특정 기능에 중점을 두고 다른 마이크로서비스와 독립적으로 작동한다.
- **확장성(Scalability)**: 마이크로서비스는 독립적으로 확장될 수 있으므로 애플리케이션의 다양한 구성 요소에 대한 리소스 할당을 더 쉽게 관리할 수 있다.
- **분산형 제어(Decentralized Contro)**: 마이크로서비스는 각 서비스가 자체 데이터와 로직을 관리하는 분산형 데이터 관리 및 제어를 수용한다.
- **기술 스택의 유연성(Flexibility of technology stack)**: 다양한 마이크로서비스는 다양한 기술과 프레임워크를 사용할 수 있으므로 올바른 작업에 적합한 도구를 사용할 수 있다.
- **복원력(Resiliency)**: 하나의 마이크로서비스가 실패하더라도 다른 마이크로서비스는 계속 작동하므로 시스템 전체 오류의 위험이 줄어든다.
- **지속적인 제공 및 배포(Continuous delivery and deployment)**: 마이크로서비스는 민첩한 개발 방식을 지원하므로 전체 애플리케이션에 영향을 주지 않고 개별 서비스를 자주 업데이트하고 신속하게 배포할 수 있다.

---

### 3. DNS(Domain Name Serivce)란?

DNS란 인터넷에서 사용되는 호스트 이름(도메인 이름)을 실제 IP 주소로 변환하는 시스템이다.

#### 동작원리

1. 사용자가 브라우저로 웹 사이트에 접속(e.g., www.example.com)
2. 사용자의 컴퓨터는 도메인 이름을 가지고 로컬 DNS 캐시를 확인 로컬 DNS 캐시에 해당 도메인 이름에 대한 IP 주소가 캐시되어 있다면바로 IP주소를 반환
3. 로컬 DNS 캐시에 해당 도메인 이름에 대한 IP주소가 없다면 DNS 질의 시작
4. 사용자는 먼저 루트 DNS 서버의 IP 주소를 알아내기 위해, 사용자의 컴퓨터에 미리 설정되어 있는 최상위 DNS 서버의 IP 주소를 참조하여 루트 DNS 서버의 IP 주소를 획득
5. 사용자는 루트 DNS 서버에 질의를 보내어, 해당 도메인 이름을 관리하는 TLD(Top Level Domain) DNS 서버의 IP 주소를 얻습니다. (예: .com .org .net 등)
6. 사용자는 TLD DNS 서버에 질의를 보내어, 해당 도메인 이름을 관리하는 Authoritative DNS 서버의 IP 주소를 획득
7. 사용자는 Authoritative DNS 서버에 질의를 보내어, 해당 도메인 이름에 대한 IP 주소를 획득
8. 획득한 IP 주소를 캐시에 저장하고, 이를 브라우저에 반환하여 해당 도메인 이름에 대한 웹 페이지를 표시

#### Reference

- [DNS의 동작원리](https://somaz.tistory.com/172)

---

### 4. 프로그램(Program)과 스레드(Thread)란?

프로그램은 특정 작업을 수행하기 위해 작성된 일련의 지침이다. 일반적으로 디스크나 다른 저장 매체에 저장되는 정적 엔터티이다. 프로그램은 실행될 떄 프로세스가 된다.

프로그램을 실행하면 운영체제는 해당 프로그램을 디스크에서 시스템 메모리로 로드하고 실행을 한다. 프로그램의 실행 중인 인스턴스를 프로세스라고 한다. 각 프로세스에는 자체 메모리 공간와 시스템 리소스가 있다.

그리고 프로그램은 정적이지만 프로세스는 동적이다. 프로그램이 시작될 때 생성되고 실행이 끝나면 종료된다. 동일한 프로그램의 여러 인스턴스를 동시에 실행하여 여러 프로세스를 생성할 수 있다. 각 프로세스는 자체 메모리와 리소스를 가지며 독립적이다.

**요약하자면 프로그램은 코드이고 프로세스는 코드가 실행될 때 발생하는 것이다.**

#### Reference

- [프로세스(Process)와 스레드(Thread)란?](https://somaz.tistory.com/265)

---

### 5. 프로세스(Process)와 스레드(Thread)란?

프로세스와 스레드는 모두 서로 관련되어 있고 매우 유사하므로 둘 사이의 차이점을 이해하는 데 혼란을 야기한다.

프로세스와 스레드는 독립적인 실행 순서이지만 프로세스가 서로 다른 메모리 공간에서 실행되는 반면 동일한 프로세스의 스레드는 공유 메모리 공간에서 실행된다는 점에서 차이가 있다.

#### 프로세스(Process)

프로세스란 자체 메모리 공간이 있는 독립 엔터티로, 애플리케이션에 대한 격리 및 보안을 제공한다.

즉, 프로그램의 실행중인 인스턴스이다. **키워드는 Isolation(격리)이다.**

#### 스레드(Thread)

스레드란 프로세스 내의 더 가벼운 공유 메모리 단위로 작업의 효율적인 병렬 실행을 가능하게 한다.

프로세스의 하위 집합이며 경량 프로세스라고도 한다.

프로세스에는 둘 이상의 스레드가 있을 수 있으며 이러한 스레드는 스케줄러에 의해 독립적으로 관리된다.

**키워드는 Concurrency(동시성)이다.**

<br/>

| Aspect         | 프로세스(Process)                                                                         | 스레드(Thread)                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Definition     | 컴퓨터에서 실행되는 프로그램의 인스턴스이다.                                              | 스케줄러가 독립적으로 관리할 수 있는 프로그래밍된 명령의 소규모 시퀀스이다.                                   |
| Memory         | 자체적인 별도의 메모리 공간(힙, 스택 등)이 있다.                                          | 프로세스 내에서 메모리 공간을 공유한다(프로세스의 힙 및 전역 변수에 액세스할 수 있다).                        |
| Creation       | 프로세스 생성은 상위 프로세스의 메모리 복제를 포함하므로 리소스 집약적이고 속도가 느리다. | 스레드를 생성하는 것은 프로세스와 메모리를 공유하므로 리소스 집약도가 낮고 속도도 빠르다.                     |
| Communication  | IPC(프로세스 간 통신)는 별도의 메모리 공간으로 인해 복잡하고 속도가 느리다.               | 스레드 간 통신은 동일한 메모리 공간을 공유하므로 더 쉽고 빠르다.                                              |
| Control        | 운영 체제에 의해 제어된다. 각 프로세스는 독립적으로 작동한다.                             | 이를 소유한 프로세스에 의해 제어된다. 프로세스 내의 모든 스레드는 프로세스 변경으로 인해 영향을 받을 수 있다. |
| Overhead       | 별도의 메모리 및 리소스 관리로 인해 오버헤드가 높아진다.                                  | 스레드가 프로세스의 리소스를 공유하므로 오버헤드가 줄어든다.                                                  |
| Use Case       | 격리된 실행, 안정성 및 보안이 필요한 애플리케이션에 적합하다.                             | 동일한 애플리케이션 내에서 동시 실행이 필요한 작업에 적합하다.                                                |
| Failure Impact | 하나의 프로세스 충돌은 다른 프로세스에 직접적인 영향을 미치지 않는다.                     | 스레드 충돌은 동일한 프로세스 내의 다른 스레드에 영향을 미칠 수 있다.                                         |

#### Reference

- [프로세스(Process)와 스레드(Thread)란?](https://somaz.tistory.com/265)

---

### 6. 스택(Stack)과 큐(Queue)란?

#### 스택(Stack)

스택은 마지막으로 들어간 데이터가 먼저 나오는 후입선출(Last In, First Out; LIFO) 원칙을 따르는 선형 자료구조이다.

##### 주요 작업

- **Push**: 스택의 맨 위에 항목을 추가한다.
- **Pop**: 스택의 맨 위에서 항목을 제거하고 반환한다.
- **Peek** 또는 **Top**: 스택의 맨 위에 있는 요소를 제거하지 않고 반환한다.
- **IsEmpty**: 스택이 비어 있는지 확인한다.

스택은 표현식 평가, 백트래킹 알고리즘, 프로그래밍 언어의 함수 호출 관리 등 다양한 분야에 사용된다.

#### 큐(Queue)

큐는 처음으로 들어간 데이터가 먼저 나오는 선입선출(First In, First Out; FIFO) 원칙을 따르는 선형 자료구조이다. 큐에서는 첫 번째로 추가된 항목이 가장 먼저 제거된다.

##### 주요 작업

- **Enqueue**: 큐의 뒤쪽에 항목을 추가한다.
- **Dequeue**: 큐의 앞쪽에서 항목을 제거하고 반환한다.
- **Front**: 큐의 앞쪽에 있는 항목을 제거하지 않고 반환한다.
- **Rear**: 큐의 뒤쪽에 있는 항목을 반환한다.
- **IsEmpty**: 큐가 비어 있는지 확인한다.

큐는 스케줄링 시스템, 비동기 데이터 처리(IO 버퍼 등), 너비 우선 탐색 알고리즘 등 다양한 시나리오에서 사용된다.

#### 차이점

- **작업 순서**: 스택은 후입선출(LIFO)을 사용하여 마지막에 추가된 요소가 먼저 제거된다. 큐는 선입선출(FIFO)을 사용하여 첫 번째로 추가된 요소가 먼저 제거된다.
- **사용 용도**: 스택은 함수 호출과 같이 재귀적 알고리즘이 구현되는 시나리오에 주로 사용되며, 큐는 인쇄 큐나 작업 스케줄링과 같은 순차적 처리가 필요한 시나리오에 사용된다.

스택과 큐는 컴퓨터 과학에서 기본적인 자료구조로, 각각의 고유한 특성에 따라 다른 용도로 사용된다.

---

### 7. StatefulSet과 Stateless 애플리케이션

#### StatefulSet

StatefulSet은 쿠버네티스에서 상태를 가진(stateful) 애플리케이션을 관리하기 위한 API 오브젝트이다. 각 인스턴스가 고유한 식별자를 유지하며, 영구 스토리지 및 네트워크 아이덴티티를 제공한다.

- **특징**:
  - **Unique Network Identifier(고유한 네트워크 식별자)**: 각 인스턴스는 고유한 이름과 정적 IP를 유지한다.
  - **Persistent Storage(영구 스토리지)**: 각 인스턴스는 자체 Persistent Volume을 유지하여, 데이터의 지속성을 보장한다.
  - **Sequential Deployment and Scaling(순차적 배포 및 스케일링)**: StatefulSet은 순차적 및 예측 가능한 방식으로 인스턴스를 생성하고 스케일한다.
  - **Application State Management(애플리케이션 상태 관리)**: 복제본 간 일관된 상태를 유지하며, 이를 위해 주로 데이터베이스와 같은 상태를 유지하는 애플리케이션에 사용된다.

#### Stateless 애플리케이션

Stateless 애플리케이션은 내부 상태를 유지하지 않고 동작하는 애플리케이션을 말한다. 각 요청은 독립적이며, 이전 요청의 상태에 의존하지 않는다.

- **특징**:
  - **Stateless(무상태)**: 애플리케이션은 내부 상태를 저장하지 않고, 모든 요청을 독립적으로 처리한다.
  - **Horizontal Scalability(수평적 확장성)**: 무상태 애플리케이션은 요청을 처리하는데 필요한 모든 정보를 요청 자체와 함께 전달받기 때문에, 수평적으로 쉽게 확장할 수 있다.
  - **Load Balancing(부하 분산)**: 무상태 애플리케이션은 여러 인스턴스 간에 부하를 균일하게 분산할 수 있어, 고가용성 및 탄력적인 서비스 제공이 가능하다.
  - **Replication and Failure Response(복제와 장애 대응)**: 각 인스턴스가 독립적으로 작동하기 때문에, 장애 발생 시 다른 인스턴스로 요청을 빠르게 전환할 수 있다.

StatefulSet과 Stateless 애플리케이션은 각각 다른 사용 사례와 요구 사항을 충족시키며, 쿠버네티스 환경에서 중요한 역할을 한다.

---

### 8. GitOps란?

GitOps는 2017년에 위브웍스(Weaveworks Inc.)에서 처음 사용한 용어로 프로젝트에 DevOps의 실천 방법 중 하나이다. 클라우드 네이티브 애플리케이션을 대상으로 한 지속적 배포(Continuous Deployment)에 초점을 두고 있다. 단어로 알 수 있듯이 애플리케이션의 배포와 운영에 관련된 모든 요소들을 코드화하여 Git에서 관리(Operation) 한다는 것을 뜻한다.

#### GitOps 핵심 개념

- **Git as the Source of Truth**
  - 인프라 및 애플리케이션(예: Kubernetes 매니페스트, Terraform 코드 등)에 대한 모든 정의는 Git 저장소에 저장된다.
- **Declarative System State**
  - 시스템에 특정 상태에 도달하는 방법을 알려주는 대신(명령형) 상태가 무엇이어야 하는지 선언하고(선언적), 시스템은 이를 그렇게 만드는 책임을 진다.
- **Rollbacks and History**
  - 변경 사항을 Git 저장소에 푸시하면 자동화된 프로세스를 통해 선언된 상태가 실제 시스템에 적용된다. 3개의 서버가 필요하다고 선언했는데 2개만 있으면 자동화된 프로세스가 시작되어 다른 서버를 생성한다.
- **Merge Requests for Change Management**
  - 인프라 또는 애플리케이션에 대한 변경은 병합 요청을 통해 이루어집니다. 코드와 마찬가지로 인프라 변경 사항이 제안되고 검토되며 승인되면 병합된다. 즉, 어떤 변경이 이루어졌는지, 누가, 왜 변경되었는지에 대한 기록이 있다는 의미이다.
- **Continuous Monitoring and Reconciliation**
  - 라이브 시스템의 현재 상태를 지속적으로 모니터링하고 Git에 선언된 원하는 상태와 비교한다. 차이가 있는 경우 Git의 선언과 일치하도록 시스템이 자동으로 수정한다.

#### GitOps Workflow 예시

1. 개발자가 Git 리포지토리에서 애플리케이션 구성을 변경한다.
2. 해당 변경 사항에 대한 `pull request(pr)`을 제출한다.
3. 팀은 변경 사항을 검토하고 테스트를 실행한 후 이를 메인 브랜치에 병합한다.
4. CD(지속적 배포) 도구는 리포지토리의 변경 사항을 감지하고 해당 변경 사항을 환경에 자동으로 적용한다.
5. 환경의 운영자는 라이브 상태가 Git에 선언된 상태와 일치하는지 지속적으로 확인한다. 그렇지 않은 경우 필요한 변경 사항을 적용한다.

#### Reference

- [ArgoCD란?](https://somaz.tistory.com/226)

---

### 9. 클린 아키텍처(Clean Architecture)란?

**Clean Architecture**는 소프트웨어 설계의 한 방법으로, 소프트웨어 시스템을 유연하고, 유지보수가 용이하며, 테스트하기 쉬운 구조로 만들기 위한 가이드라인을 제공한다. 이 아키텍처는 로버트 C. 마틴(Robert C. Martin, "Uncle Bob"으로도 알려짐)에 의해 소개되었으며, 다양한 소프트웨어 설계 원칙들을 통합하여 애플리케이션의 비즈니스 로직과 인터페이스, 데이터베이스, 외부 에이전시 등의 세부 사항을 분리한다.

#### 주요원칙

- **독립성 (Independence)**: 시스템의 핵심 비즈니스 로직은 사용자 인터페이스, 데이터베이스, 외부 에이전시, 프레임워크 등과 같은 세부 사항으로부터 독립적이어야 한다. 이를 통해 시스템은 UI나 데이터베이스 교체와 같은 변경 사항에 유연하게 대응할 수 있다.
- **가독성과 재사용성 (Readability and Reusability)**: 코드는 명확하고, 이해하기 쉬워야 하며, 다른 맥락에서도 재사용될 수 있어야 한다.
- **테스트 용이성 (Ease of testing)**: 비즈니스 로직은 외부 요소와의 의존성 없이 독립적으로 테스트 가능해야 한다.

#### 레이어

Clean Architecture는 일반적으로 네 개의 주요 레이어로 구성된다.

- **Entities (엔티티)**: 애플리케이션의 핵심 비즈니스 규칙을 포함한다. 애플리케이션의 비즈니스 객체나 데이터 구조로, 가장 내부적인 레이어에 위치한다.
- **Use Cases (유즈 케이스)**: 애플리케이션의 비즈니스 로직이 구현된다. 엔티티를 사용하여 사용자의 요구 사항을 충족하는 과정을 정의한다.
- **Interface Adapters (인터페이스 어댑터)**: 유즈 케이스와 애플리케이션의 외부(예: 웹, 데이터베이스) 사이의 변환을 담당합니다. 컨트롤러, 프레젠터, 게이트웨이 등이 여기에 속한다.
- **Frameworks and Drivers (프레임워크와 드라이버)**: 데이터베이스, 웹 프레임워크, 디바이스 드라이버 등과 같은 외부 인터페이스와 도구들이다. 이 레이어는 가장 외부적인 레이어로, 애플리케이션의 세부 사항을 구현한다.

마지막으로 Clean Architecture는 비즈니스 로직과 애플리케이션의 다른 측면 사이의 엄격한 분리를 통해, 변경에 대한 유연성, 시스템의 테스트 용이성, 비즈니스 로직의 중앙 집중화를 추구한다. 이 아키텍처 접근 방식은 장기적인 유지 보수와 시스템의 확장성을 향상시키는 데 도움이 된다.

---

### 10. Cloud-Native Application Communication and Data Access Patterns

### AWS

컨테이너 오케스트레이션을 위한 Amazon Elastic Kubernetes Service(EKS), DNS를 위한 Route 53, 요청 라우팅을 위한 Elastic Load Balancing(ELB), 보안 내부 통신을 위한 AWS PrivateLink 또는 VPC 피어링과 같은 서비스를 사용하여 AWS에서 3-tier 아키텍처를 구현할 수 있다.

#### 1. Presentation Layer

- **AWS 서비스**: Amazon Route 53
- **프로세스**:
  - 사용자는 웹 브라우저나 앱을 통해 애플리케이션의 도메인 이름(예: www.example.com)으로 요청을 보낸다.
  - Amazon Route 53은 요청된 도메인 이름을 AWS Elastic Load Balancer(ELB)의 IP 주소 또는 Amazon EKS의 Ingress 리소스로 확인한다.

#### 2. Application Layer

- **AWS 서비스**: Amazon Elastic Kubernetes Service(EKS), Elastic Load Balancing(ELB)
- **프로세스**:
  - EKS 내의 ELB 또는 Ingress 컨트롤러는 외부 요청을 EKS 클러스터 내의 적절한 파드로 라우팅한다.
  - 애플리케이션 서버를 실행하는 이러한 파드는 도메인 요청을 처리하고 데이터베이스 또는 Redis와 같은 데이터 스토리지에 액세스하여 비즈니스 로직을 처리할 수 있다.

#### 3. Data Layer

- **AWS 서비스**: 데이터베이스용 Amazon RDS/Aurora, Redis용 Amazon ElastiCache, AWS PrivateLink 또는 VPC 피어링
- **프로세스**:
  - 데이터베이스 및 Redis 인스턴스는 각각 Amazon RDS/Aurora 및 Amazon ElastiCache와 같은 AWS 서비스 내에서 호스팅되며 프라이빗 네트워크 내에 배치된다.
  - 이러한 서비스는 AWS PrivateLink 또는 VPC 피어링을 사용하여 클라우드 내에서 안전하게 액세스할 수 있으므로 인터넷에서 직접 액세스할 수 없다.
  - EKS 클러스터 내의 애플리케이션 서버는 구성된 VPC 네트워킹을 통해 이러한 데이터베이스와 Redis 인스턴스에 안전하게 액세스하여 데이터 처리 및 관리를 지원한다.

#### Summary

- **외부 요청 처리**: 사용자 → DNS(Amazon Route 53) → AWS ELB → EKS Pod(애플리케이션 서버)
- **내부 데이터 액세스**: EKS Pod(애플리케이션 서버) → VPC 네트워킹 → AWS PrivateLink 또는 VPC 피어링을 통한 DB/Redis 액세스(Amazon RDS/Aurora, Amazon ElastiCache)

### GCP

Google Kubernetes Engine(GKE)에서 호스팅되는 애플리케이션에 대한 외부 도메인 호출 및 내부 데이터베이스(DB) 및 Redis 접근에 대한 3-tier 아키텍처 관점에서의 통신 과정은 다음과 같다.

#### 1. Presentation Layer

- 사용자가 웹 브라우저나 앱을 통해 애플리케이션의 도메인 이름으로 요청을 보낸다 (예: www.example.com).
- DNS 조회를 통해 요청된 도메인 이름이 GKE의 Ingress 리소스나 Load Balancer의 IP 주소로 해석됩니다. GCP의 Cloud DNS 같은 서비스가 이 역할을 수행할 수 있다.

#### 2. Application Layer

- Ingress 컨트롤러나 Load Balancer는 외부 요청을 GKE 클러스터 내의 적절한 파드로 라우팅한다. 파드들은 애플리케이션 서버를 실행하고 있으며, 도메인 요청에 대한 처리를 담당한다.
- 애플리케이션 서버는 비즈니스 로직 처리를 위해 필요에 따라 데이터베이스(DB)나 Redis와 같은 데이터 저장소에 접근한다.

#### 3. Data Layer

- 데이터베이스(DB)와 Redis 인스턴스는 GCP의 Private Access를 통해 프라이빗 네트워크상에 배치된다. 이는 인터넷으로부터 직접 접근할 수 없음을 의미하며, 클라우드 내부 또는 VPN을 통한 연결을 통해서만 접근이 가능하다.
- GKE 클러스터 내의 애플리케이션 서버는 VPC 내에서 구성된 Private Access를 통해 DB와 Redis에 안전하게 접근한다. 이를 통해 데이터를 조회하거나 변경하는 요청을 처리할 수 있다.

#### Summary

- **외부 요청 처리**: 사용자 → DNS → GCP Load Balancer/Ingress → GKE Pod(애플리케이션 서버)
- **내부 데이터 접근**: GKE Pod(애플리케이션 서버) → VPC 네트워킹 → Private Access를 통한 DB/Redis 접근

---

### 11. 동기(Synchronous Processing) 및 비동기 처리(Asynchronous Processing)란?

- 동기 처리에서는 작업이 한 번에 하나씩 순서대로 완료된다. 이는 다음 작업을 시작하기 전에 작업을 완료해야 함을 의미한다. 이러한 유형의 처리는 간단하고 이해하기 쉽다.
- 비동기 처리를 통해 작업을 기본 프로그램 흐름과 독립적으로 실행할 수 있으므로 백그라운드에서 작업을 처리할 수 있다. 이러한 유형의 처리는 웹 서버나 사용자 인터페이스를 갖춘 애플리케이션과 같이 작업에 상당한 시간이 걸릴 수 있는 환경에 필수적이다.

#### 동기 처리 특징

- **차단(Blocking)**: 각 작업은 다음 작업이 시작되기 전에 완료되어야 하며, 실행중인 작업이 완료될 때까지 후속 작업을 차단한다.
- **선형 실행(Linear Execution)**: 작업은 코드에 나타나는 정확한 순서대로 실행된다.
- **단순성(Simplicity)**: 작업 실행의 순차적 특성으로 인해 프로그래밍 및 디버깅이 더 쉽다.
- **사용 예(Usage Examples)**: 파일 읽기 또는 쓰기, 데이터베이스 트랜잭션 또는 후속 작업이 이전 작업의 결과에 의존하는 모든 작업에 사용한다.

#### 비동기 처리 특징

- **비차단(Non-blocking)**: 작업은 독립적으로 시작하고 완료할 수 있으며, 프로그램은 작업을 시작하고 완료될 때까지 기다리지 않고 계속 진행할 수 있다.
- **동시 실행(Concurrent Execution)**: 여러 작업을 병렬로 처리할 수 있어 애플리케이션의 효율성과 응답성이 향상된다.
- **복잡성(Complexity)**: 경쟁 조건 및 교착 상태와 같은 잠재적인 문제로 인해 프로그래밍 및 디버그가 더 어렵다.
- **사용 예(Usage Examples)**: API 요청, 파일 업로드 또는 사용자 인터페이스를 정지하거나 다른 계산을 지연시키고 싶지 않은 장기 실행 I/O 작업에 사용한다.

#### Summary

동기 처리와 비동기 처리 사이의 선택은 애플리케이션 요구 사항에 따라 달라진다.

- **동기**: 작업을 특정 순서로 완료해야 하거나 다음 작업에 각 작업의 출력이 필요할 때 사용
- **비동기**: 특히 작업이 독립적이거나 병렬로 수행될 수 있는 경우 애플리케이션의 처리량과 응답성을 향상시키는 데 사용

---

### 12. 3tier 아키텍처란?

전통적인 3tier 아키텍처는 애플리케이션을 프레젠테이션, 애플리케이션, 데이터라는 세 가지 논리적 및 물리적 컴퓨팅 계층으로 구성하는 널리 사용되는 소프트웨어 애플리케이션 아키텍처이다. 그러나 현대 웹 개발에서는 특히 클라우드 기술과 서비스의 출현으로 인해 웹과 애플리케이션 서버(WAS)의 구분이 모호해졌다.

#### 전통적인 3tier 아키텍처

- **프레젠테이션 계층(Client Tier)**: 애플리케이션의 사용자 인터페이스이다. 이는 사용자에게 애플리케이션을 제시하고, 모든 데이터에 대해 애플리케이션 계층과 통신하며, 결과를 사용자에게 다시 제공한다.
- **애플리케이션 계층(Business Logic/Logic Tier)**: 이 계층은 애플리케이션을 조정하고, 명령을 처리하고, 논리적인 결정과 평가를 내리고, 계산을 수행한다. 또한 두 개의 주변 레이어 간에 데이터를 이동하고 처리한다.
- **데이터 계층(Data Tier)**: 여기에는 데이터베이스 및 데이터 저장 시스템이 포함된다. 데이터 계층은 데이터의 물리적 저장 및 검색을 관리한다.

#### 웹 개발의 최신 접근 방식

현대 웹 개발에서는 특히 클라우드 기술과 서비스의 출현으로 인해 웹과 애플리케이션 서버(WAS)의 구분이 모호해졌다.

- **웹 서버(Web)**: 전통적으로 HTTP 요청을 처리하고, 정적 콘텐츠를 제공하고, 동적 콘텐츠 요청을 애플리케이션 서버에 전달했습다.
- **애플리케이션 서버(WAS)**: 사용자 인터페이스와 데이터베이스 간의 비즈니스 로직 및 상호 작용을 처리한다. 애플리케이션을 실행하고 데이터베이스에서 반환된 데이터를 처리했다.
  > 요즘에는 많은 웹 프레임워크의 정적 컨텐츠와 동적 컨텐츠 모두 처리할 수 있는 내장 서버(예: Spring Boot의 Tomcat)가 함께 제공되므로 많은 시나리오에서 별도의 웹 서버와 애플리케이션 서버가 필요하지 않다.

#### 전통적인 3tier 아키텍처와 현대의 웹 개발방식과의 비교

| Aspect                      | Traditional 3-Tier Architecture간              | Modern Web Development 중                                                    |
| --------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------- |
| Separation                  | Clear separation of concer공s                  | Blurred lines, often combined layers                                         |
| Web Server (WS)             | 정적 컨텐츠만 제공                             | 정적 및 동적 컨텐츠 제공                                                     |
| Application Server (WAS)    | 비즈니스 로직을 독점적으로 처리                | 애플리케이션에 내장형으로 모든 비즈니스 로직을 처리                          |
| Scalability                 | 더 많은 중간 계층을 추가하여 확장성 향상       | 마이크로서비스, 컨테이너 노드 같은 서비스 컴포넌트로 확장 가능               |
| Deployment Complexity       | 복도의 유지 관리 및 업데이트 필요성 발달       | 도입 서비스 및 클라우드 제공형식을 이해 간소화 동시에 라이프사이클 이해 필요 |
| Development and Maintenance | 상호운용성을 위해 다양 부품연동                | 내부적으로 종속성을 관리하는 프레임워크 및 서비스 다수화 도입                |
| Example Technologies        | Apache 웹 서버, Oracle WebLogic, IBM WebSphere | Node.js, Spring Boot, Django(Tomcat 포트 Gunicorn과 같은 내장 서버 사용)     |

---

## Q5: 스택(Stack)과 큐(Queue)의 구현 및 활용 사례

**질문**: 스택과 큐의 동작 원리를 LIFO/FIFO 관점에서 설명하고, 각각의 시간 복잡도와 실무 활용 사례를 설명하세요. 특히 함수 호출 스택, BFS/DFS 알고리즘, 메시지 큐 시스템에서의 활용을 중심으로 설명하세요.

**답변**:

### 1. 스택 (Stack) - LIFO (Last In, First Out)

```
Stack 구조:
┌─────────┐
│   TOP   │  ← Push/Pop 위치
├─────────┤
│    5    │  ← 마지막 삽입 (가장 먼저 제거됨)
├─────────┤
│    3    │
├─────────┤
│    7    │
├─────────┤
│    2    │  ← 첫 번째 삽입 (가장 나중에 제거됨)
└─────────┘
 BOTTOM

주요 연산:
- push(item): 스택 상단에 추가 - O(1)
- pop(): 스택 상단에서 제거 및 반환 - O(1)
- peek()/top(): 상단 요소 확인 (제거 X) - O(1)
- isEmpty(): 스택 비어있는지 확인 - O(1)
- size(): 스택 크기 반환 - O(1)
```

**배열 기반 스택 구현 (Array-based Stack):**

```python
class Stack:
    def __init__(self, capacity=100):
        self.items = []
        self.capacity = capacity
    
    def push(self, item):
        if len(self.items) >= self.capacity:
            raise OverflowError("Stack Overflow")
        self.items.append(item)  # O(1) amortized
    
    def pop(self):
        if self.is_empty():
            raise IndexError("Stack Underflow")
        return self.items.pop()  # O(1)
    
    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.items[-1]  # O(1)
    
    def is_empty(self):
        return len(self.items) == 0
    
    def size(self):
        return len(self.items)

# 사용 예시
stack = Stack()
stack.push(10)
stack.push(20)
stack.push(30)
print(stack.pop())   # 30 (LIFO)
print(stack.peek())  # 20
print(stack.size())  # 2
```

**연결 리스트 기반 스택 (Linked List-based Stack):**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedStack:
    def __init__(self):
        self.top = None
        self._size = 0
    
    def push(self, item):
        new_node = Node(item)
        new_node.next = self.top  # 기존 top을 새 노드의 next로
        self.top = new_node        # 새 노드를 top으로
        self._size += 1            # O(1)
    
    def pop(self):
        if self.is_empty():
            raise IndexError("Stack Underflow")
        item = self.top.data
        self.top = self.top.next   # top을 다음 노드로 이동
        self._size -= 1            # O(1)
        return item
    
    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.top.data       # O(1)
    
    def is_empty(self):
        return self.top is None
    
    def size(self):
        return self._size

장점: 동적 크기 (메모리 효율적)
단점: 포인터 오버헤드
```

---

### 2. 스택 활용 사례

#### Case 1: 함수 호출 스택 (Call Stack)

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

result = factorial(5)

# Call Stack 변화:
┌──────────────────────┐
│ factorial(1) → 1     │  ← 5단계: Base Case, 반환 시작
├──────────────────────┤
│ factorial(2) → 2*1   │  ← 4단계
├──────────────────────┤
│ factorial(3) → 3*2   │  ← 3단계
├──────────────────────┤
│ factorial(4) → 4*6   │  ← 2단계
├──────────────────────┤
│ factorial(5) → 5*24  │  ← 1단계: 첫 호출
├──────────────────────┤
│ main()               │  ← 0단계
└──────────────────────┘

Stack Overflow 발생 조건:
- 재귀 깊이 초과 (Python: ~1000)
- 무한 재귀 (Base Case 없음)

예방:
import sys
sys.setrecursionlimit(10000)  # 재귀 한도 증가

또는 Tail Recursion Optimization:
def factorial_tail(n, acc=1):
    if n <= 1:
        return acc
    return factorial_tail(n - 1, n * acc)  # 꼬리 재귀
```

#### Case 2: 괄호 검증 (Bracket Matching)

```python
def is_valid_parentheses(s):
    """
    유효한 괄호 쌍 검증
    예: "({[]})" → True
        "({[}])" → False
    """
    stack = []
    pairs = {'(': ')', '{': '}', '[': ']'}
    
    for char in s:
        if char in pairs:  # 여는 괄호
            stack.append(char)
        elif char in pairs.values():  # 닫는 괄호
            if not stack:
                return False  # 여는 괄호 없음
            if pairs[stack.pop()] != char:
                return False  # 매칭 실패
    
    return len(stack) == 0  # 모든 괄호가 닫혔는가

# 테스트
print(is_valid_parentheses("()[]{}"))     # True
print(is_valid_parentheses("([)]"))       # False
print(is_valid_parentheses("{[()]}"))     # True

시간 복잡도: O(n)
공간 복잡도: O(n) (최악의 경우 모든 문자가 여는 괄호)
```

#### Case 3: DFS (Depth-First Search) 구현

```python
def dfs_iterative(graph, start):
    """
    스택을 사용한 반복적 DFS
    """
    visited = set()
    stack = [start]
    
    while stack:
        vertex = stack.pop()  # LIFO: 가장 최근 추가된 정점 탐색
        
        if vertex not in visited:
            visited.add(vertex)
            print(vertex, end=' ')
            
            # 인접 정점을 스택에 추가 (역순으로 추가하여 작은 번호부터 방문)
            for neighbor in reversed(graph[vertex]):
                if neighbor not in visited:
                    stack.append(neighbor)
    
    return visited

# 그래프 예시
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}

dfs_iterative(graph, 'A')
# 출력: A C F E B D

DFS vs BFS:
┌─────────────────────────────────────┐
│      Tree                           │
│        A                            │
│       / \                           │
│      B   C                          │
│     / \   \                         │
│    D   E   F                        │
└─────────────────────────────────────┘

DFS (Stack): A → B → D → E → C → F (깊이 우선)
BFS (Queue): A → B → C → D → E → F (너비 우선)
```

#### Case 4: 역순 문자열 (Reverse String)

```python
def reverse_string(s):
    """
    스택을 사용한 문자열 역순
    """
    stack = []
    
    # Push 모든 문자
    for char in s:
        stack.append(char)
    
    # Pop하여 역순 구성
    reversed_str = ''
    while stack:
        reversed_str += stack.pop()
    
    return reversed_str

print(reverse_string("Hello"))  # "olleH"

# Python 내장 기능 사용 (더 빠름):
print("Hello"[::-1])  # "olleH"
```

---

### 3. 큐 (Queue) - FIFO (First In, First Out)

```
Queue 구조:
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│    2    │ →  │    7    │ →  │    3    │ →  │    5    │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
  FRONT         (첫 삽입)                       REAR
  (Dequeue)                                     (Enqueue)

주요 연산:
- enqueue(item): 큐 뒤쪽에 추가 - O(1)
- dequeue(): 큐 앞쪽에서 제거 및 반환 - O(1)
- front()/peek(): 앞쪽 요소 확인 (제거 X) - O(1)
- rear(): 뒤쪽 요소 확인 - O(1)
- isEmpty(): 큐 비어있는지 확인 - O(1)
```

**배열 기반 원형 큐 (Circular Queue):**

```python
class CircularQueue:
    def __init__(self, capacity):
        self.capacity = capacity
        self.queue = [None] * capacity
        self.front = 0
        self.rear = -1
        self._size = 0
    
    def enqueue(self, item):
        if self.is_full():
            raise OverflowError("Queue is full")
        self.rear = (self.rear + 1) % self.capacity  # 원형 인덱스
        self.queue[self.rear] = item
        self._size += 1
    
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        item = self.queue[self.front]
        self.queue[self.front] = None  # 메모리 해제
        self.front = (self.front + 1) % self.capacity  # 원형 인덱스
        self._size -= 1
        return item
    
    def peek(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.queue[self.front]
    
    def is_empty(self):
        return self._size == 0
    
    def is_full(self):
        return self._size == self.capacity
    
    def size(self):
        return self._size

# 사용 예시
queue = CircularQueue(5)
queue.enqueue(10)
queue.enqueue(20)
queue.enqueue(30)
print(queue.dequeue())  # 10 (FIFO)
print(queue.peek())     # 20
print(queue.size())     # 2

원형 큐의 장점:
✓ 메모리 효율적 (공간 재사용)
✓ Dequeue 후 배열 이동 불필요
```

**연결 리스트 기반 큐:**

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedQueue:
    def __init__(self):
        self.front = None
        self.rear = None
        self._size = 0
    
    def enqueue(self, item):
        new_node = Node(item)
        if self.rear is None:  # 빈 큐
            self.front = self.rear = new_node
        else:
            self.rear.next = new_node  # 기존 rear의 next를 새 노드로
            self.rear = new_node       # rear를 새 노드로 이동
        self._size += 1
    
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        item = self.front.data
        self.front = self.front.next  # front를 다음 노드로 이동
        if self.front is None:  # 큐가 비었으면
            self.rear = None
        self._size -= 1
        return item
    
    def peek(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.front.data
    
    def is_empty(self):
        return self.front is None
    
    def size(self):
        return self._size

장점: 크기 제한 없음, 동적 할당
단점: 포인터 오버헤드
```

---

### 4. 큐 활용 사례

#### Case 1: BFS (Breadth-First Search)

```python
from collections import deque

def bfs(graph, start):
    """
    큐를 사용한 BFS
    """
    visited = set()
    queue = deque([start])  # deque: O(1) enqueue/dequeue
    visited.add(start)
    
    while queue:
        vertex = queue.popleft()  # FIFO: 가장 먼저 추가된 정점 탐색
        print(vertex, end=' ')
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return visited

# 그래프 예시 (동일)
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}

bfs(graph, 'A')
# 출력: A B C D E F (레벨 순서)

최단 경로 찾기 (무가중치 그래프):
def bfs_shortest_path(graph, start, goal):
    queue = deque([(start, [start])])  # (노드, 경로)
    visited = {start}
    
    while queue:
        vertex, path = queue.popleft()
        
        if vertex == goal:
            return path
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    
    return None  # 경로 없음

print(bfs_shortest_path(graph, 'A', 'F'))
# ['A', 'C', 'F']
```

#### Case 2: 작업 스케줄링 (Task Scheduling)

```python
from collections import deque
import time

class TaskScheduler:
    def __init__(self):
        self.task_queue = deque()
    
    def add_task(self, task, priority=0):
        """
        우선순위 큐처럼 동작 (간단 버전)
        """
        self.task_queue.append((priority, task))
        # 우선순위 정렬 (높은 우선순위가 앞으로)
        self.task_queue = deque(sorted(self.task_queue, reverse=True))
    
    def execute_tasks(self):
        while self.task_queue:
            priority, task = self.task_queue.popleft()  # FIFO
            print(f"Executing task (priority {priority}): {task}")
            time.sleep(0.1)  # 작업 시뮬레이션

# 사용 예시
scheduler = TaskScheduler()
scheduler.add_task("Send email", priority=1)
scheduler.add_task("Backup database", priority=5)
scheduler.add_task("Generate report", priority=3)
scheduler.execute_tasks()

# 출력:
# Executing task (priority 5): Backup database
# Executing task (priority 3): Generate report
# Executing task (priority 1): Send email
```

#### Case 3: 메시지 큐 시스템 (Message Queue)

```python
import threading
import time
from collections import deque

class MessageQueue:
    """
    Producer-Consumer 패턴 구현
    """
    def __init__(self):
        self.queue = deque()
        self.lock = threading.Lock()
        self.condition = threading.Condition(self.lock)
    
    def produce(self, message):
        with self.condition:
            self.queue.append(message)
            print(f"Produced: {message} (Queue size: {len(self.queue)})")
            self.condition.notify()  # Consumer 깨우기
    
    def consume(self):
        with self.condition:
            while not self.queue:
                self.condition.wait()  # 큐에 메시지가 올 때까지 대기
            message = self.queue.popleft()
            print(f"Consumed: {message} (Queue size: {len(self.queue)})")
            return message

# Producer 스레드
def producer(mq, messages):
    for msg in messages:
        mq.produce(msg)
        time.sleep(0.5)  # 0.5초마다 생산

# Consumer 스레드
def consumer(mq, num_messages):
    for _ in range(num_messages):
        mq.consume()
        time.sleep(1)  # 1초마다 소비 (생산보다 느림)

# 실행
mq = MessageQueue()
producer_thread = threading.Thread(target=producer, args=(mq, ["Msg1", "Msg2", "Msg3", "Msg4"]))
consumer_thread = threading.Thread(target=consumer, args=(mq, 4))

producer_thread.start()
consumer_thread.start()

producer_thread.join()
consumer_thread.join()

# 출력:
# Produced: Msg1 (Queue size: 1)
# Consumed: Msg1 (Queue size: 0)
# Produced: Msg2 (Queue size: 1)
# Produced: Msg3 (Queue size: 2)
# Consumed: Msg2 (Queue size: 1)
# Produced: Msg4 (Queue size: 2)
# Consumed: Msg3 (Queue size: 1)
# Consumed: Msg4 (Queue size: 0)
```

#### Case 4: 프린터 스풀러 (Printer Spooler)

```python
from collections import deque
import time

class PrinterSpooler:
    def __init__(self):
        self.print_queue = deque()
    
    def add_job(self, document):
        self.print_queue.append(document)
        print(f"Added to queue: {document}")
    
    def process_jobs(self):
        while self.print_queue:
            doc = self.print_queue.popleft()  # FIFO: 먼저 온 문서 먼저 인쇄
            print(f"Printing: {doc}...")
            time.sleep(2)  # 인쇄 시뮬레이션
            print(f"Completed: {doc}\n")

# 사용 예시
spooler = PrinterSpooler()
spooler.add_job("Report.pdf")
spooler.add_job("Invoice.docx")
spooler.add_job("Photo.jpg")
spooler.process_jobs()
```

---

### 5. 스택 vs 큐 비교

| 항목 | Stack (스택) | Queue (큐) |
|------|--------------|-----------|
| **원리** | LIFO (Last In First Out) | FIFO (First In First Out) |
| **삽입** | push() - Top에 추가 | enqueue() - Rear에 추가 |
| **삭제** | pop() - Top에서 제거 | dequeue() - Front에서 제거 |
| **접근** | peek()/top() - Top 확인 | front()/peek() - Front 확인 |
| **시간복잡도** | 모든 연산 O(1) | 모든 연산 O(1) |
| **활용** | 함수 호출, 실행 취소, DFS, 괄호 검증 | BFS, 작업 스케줄링, 메시지 큐, 프린터 |
| **재귀 대체** | 가능 (명시적 스택 사용) | 불가능 |

---

### 6. 우선순위 큐 (Priority Queue)

```python
import heapq

class PriorityQueue:
    """
    Heap 기반 우선순위 큐
    """
    def __init__(self):
        self.heap = []
    
    def enqueue(self, priority, item):
        heapq.heappush(self.heap, (priority, item))  # O(log n)
    
    def dequeue(self):
        if not self.heap:
            raise IndexError("Queue is empty")
        return heapq.heappop(self.heap)[1]  # O(log n)
    
    def peek(self):
        if not self.heap:
            raise IndexError("Queue is empty")
        return self.heap[0][1]  # O(1)
    
    def is_empty(self):
        return len(self.heap) == 0

# 사용 예시
pq = PriorityQueue()
pq.enqueue(3, "Task C")
pq.enqueue(1, "Task A")  # 우선순위 가장 높음
pq.enqueue(2, "Task B")

print(pq.dequeue())  # "Task A" (우선순위 1)
print(pq.dequeue())  # "Task B" (우선순위 2)
print(pq.dequeue())  # "Task C" (우선순위 3)

실무 활용:
- Dijkstra's Algorithm (최단 경로)
- 작업 스케줄링 (우선순위 기반)
- Event-driven 시스템
```

---

## Q6: StatefulSet과 Stateless 애플리케이션의 차이 및 Kubernetes 배포 전략

**질문**: StatefulSet과 Stateless 애플리케이션의 차이를 설명하고, Kubernetes에서 각각의 배포 방법과 스케일링 전략을 설명하세요. 특히 Persistent Volume, Headless Service, Pod Identity의 역할을 중심으로 설명하세요.

**답변**:

### 1. Stateless vs Stateful 개념

```
Stateless Application:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Pod A      │  │   Pod B      │  │   Pod C      │
│ (Replica 1)  │  │ (Replica 2)  │  │ (Replica 3)  │
│              │  │              │  │              │
│ No Local     │  │ No Local     │  │ No Local     │
│ State        │  │ State        │  │ State        │
└──────────────┘  └──────────────┘  └──────────────┘
       ↓                 ↓                 ↓
    ┌──────────────────────────────────────────┐
    │     Shared Database (External State)     │
    └──────────────────────────────────────────┘

특징:
- 모든 Pod는 동일 (Interchangeable)
- Pod 이름이 랜덤 (nginx-deployment-abc123)
- 순서 없이 생성/삭제
- Load Balancer로 분산

Stateful Application:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  mysql-0     │  │  mysql-1     │  │  mysql-2     │
│  (Master)    │  │  (Slave 1)   │  │  (Slave 2)   │
│     ↓        │  │     ↓        │  │     ↓        │
│  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │
│  │PV-0    │  │  │  │PV-1    │  │  │  │PV-2    │  │
│  └────────┘  │  │  └────────┘  │  │  └────────┘  │
└──────────────┘  └──────────────┘  └──────────────┘
    Master             Slave           Slave
      ↓                 ↑               ↑
      └─────Replication─┴───────────────┘

특징:
- 각 Pod는 고유 ID (mysql-0, mysql-1, mysql-2)
- 순서대로 생성 (0 → 1 → 2)
- 순서대로 삭제 (2 → 1 → 0)
- 각자 Persistent Volume 보유
```

---

### 2. Kubernetes Deployment (Stateless)

```yaml
# deployment.yaml - Stateless Application
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
---
# service.yaml - ClusterIP Service
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Deployment 동작:**

```
배포 과정:
kubectl apply -f deployment.yaml

1. Pod 생성 (동시에 생성 가능):
   nginx-deployment-abc123
   nginx-deployment-def456
   nginx-deployment-ghi789

2. Service Endpoint:
   nginx-service → 10.244.1.10 (abc123)
                → 10.244.2.20 (def456)
                → 10.244.3.30 (ghi789)
   (Round-Robin Load Balancing)

3. Scaling:
   kubectl scale deployment nginx-deployment --replicas=5
   → 즉시 2개 Pod 추가 (순서 무관)

4. Rolling Update:
   kubectl set image deployment/nginx-deployment nginx=nginx:1.22
   
   단계:
   ① 새 Pod 1개 생성 (nginx:1.22)
   ② 준비 완료 후 기존 Pod 1개 삭제
   ③ 반복 (3/3 → 4/3 → 4/2 → 5/2 → 5/1 → 5/0)
   
   무중단 배포 보장:
   - maxSurge: 1 (최대 4개까지 동시 실행)
   - maxUnavailable: 0 (최소 3개 항상 유지)
```

---

### 3. Kubernetes StatefulSet (Stateful)

```yaml
# statefulset.yaml - MySQL Cluster
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-headless  # Headless Service 필수!
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
          name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:  # 각 Pod마다 PVC 자동 생성
  - metadata:
      name: mysql-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "gp3"
      resources:
        requests:
          storage: 10Gi
---
# headless-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
spec:
  clusterIP: None  # Headless Service (ClusterIP 없음)
  selector:
    app: mysql
  ports:
  - protocol: TCP
    port: 3306
    targetPort: 3306
---
# client-service.yaml (Read/Write 분리)
apiVersion: v1
kind: Service
metadata:
  name: mysql-read
spec:
  selector:
    app: mysql
  ports:
  - protocol: TCP
    port: 3306
    targetPort: 3306
```

**StatefulSet 동작:**

```
배포 과정:
kubectl apply -f statefulset.yaml

1. 순차적 Pod 생성:
   ① mysql-0 생성 → Running 확인
   ② mysql-1 생성 → Running 확인
   ③ mysql-2 생성 → Running 확인
   
   (mysql-0이 Ready 상태가 아니면 mysql-1 생성 안 함)

2. Persistent Volume 생성:
   mysql-data-mysql-0 → 10Gi (Pod mysql-0 전용)
   mysql-data-mysql-1 → 10Gi (Pod mysql-1 전용)
   mysql-data-mysql-2 → 10Gi (Pod mysql-2 전용)

3. Stable Network Identity:
   mysql-0.mysql-headless.default.svc.cluster.local
   mysql-1.mysql-headless.default.svc.cluster.local
   mysql-2.mysql-headless.default.svc.cluster.local
   
   (Pod 재시작해도 DNS 이름 유지)

4. Scaling:
   kubectl scale statefulset mysql --replicas=5
   
   ④ mysql-3 생성 → Running 확인
   ⑤ mysql-4 생성 → Running 확인
   
   (역순으로 삭제: mysql-4 → mysql-3 → ...)

5. Pod 삭제 시:
   - PVC는 삭제되지 않음 (데이터 보존)
   - 재생성 시 기존 PVC 재사용
```

---

### 4. Headless Service의 역할

```yaml
# Headless Service 비교
ClusterIP Service:
spec:
  clusterIP: 10.96.10.20  # VIP 할당
  selector:
    app: mysql

DNS 조회:
$ nslookup mysql-service
Server: 10.96.0.10
Address: 10.96.0.10#53

Name: mysql-service.default.svc.cluster.local
Address: 10.96.10.20  # ← Service IP (단일 VIP)

→ kube-proxy가 Pod로 로드밸런싱

---

Headless Service:
spec:
  clusterIP: None  # VIP 없음
  selector:
    app: mysql

DNS 조회:
$ nslookup mysql-headless
Server: 10.96.0.10
Address: 10.96.0.10#53

Name: mysql-headless.default.svc.cluster.local
Address: 10.244.1.10  # ← mysql-0 Pod IP
Address: 10.244.2.20  # ← mysql-1 Pod IP
Address: 10.244.3.30  # ← mysql-2 Pod IP

→ 직접 Pod IP 반환 (클라이언트가 선택)

각 Pod에 대한 개별 DNS:
mysql-0.mysql-headless.default.svc.cluster.local → 10.244.1.10
mysql-1.mysql-headless.default.svc.cluster.local → 10.244.2.20
mysql-2.mysql-headless.default.svc.cluster.local → 10.244.3.30
```

**Headless Service 활용:**

```python
# MySQL Master-Slave 연결 예시
import pymysql

# Write (Master만)
master_conn = pymysql.connect(
    host='mysql-0.mysql-headless.default.svc.cluster.local',  # ← Master Pod
    user='root',
    password='password',
    database='mydb'
)

# Read (모든 Slave에서 로드밸런싱)
import random
slave_pods = [
    'mysql-1.mysql-headless.default.svc.cluster.local',
    'mysql-2.mysql-headless.default.svc.cluster.local'
]
slave_host = random.choice(slave_pods)
slave_conn = pymysql.connect(
    host=slave_host,
    user='root',
    password='password',
    database='mydb'
)

# 또는 ClusterIP Service 사용 (모든 Pod 대상 로드밸런싱)
read_conn = pymysql.connect(
    host='mysql-read.default.svc.cluster.local',  # ← Read Service
    user='root',
    password='password',
    database='mydb'
)
```

---

### 5. Persistent Volume 관리

```yaml
# StorageClass 정의 (AWS EBS gp3)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer  # Pod 스케줄링 후 PV 생성
allowVolumeExpansion: true  # 볼륨 확장 허용

---

# PVC 자동 생성 확인
kubectl get pvc
NAME                   STATUS   VOLUME     CAPACITY   STORAGECLASS
mysql-data-mysql-0     Bound    pvc-abc    10Gi       gp3
mysql-data-mysql-1     Bound    pvc-def    10Gi       gp3
mysql-data-mysql-2     Bound    pvc-ghi    10Gi       gp3

# PV 확인
kubectl get pv
NAME      CAPACITY   ACCESS MODES   STATUS   CLAIM
pvc-abc   10Gi       RWO            Bound    default/mysql-data-mysql-0
pvc-def   10Gi       RWO            Bound    default/mysql-data-mysql-1
pvc-ghi   10Gi       RWO            Bound    default/mysql-data-mysql-2

# StatefulSet 삭제 시
kubectl delete statefulset mysql

결과:
- Pod 삭제됨 ✓
- PVC 유지됨 ✓ (데이터 보존)
- PV 유지됨 ✓

# PVC 수동 삭제 필요
kubectl delete pvc mysql-data-mysql-0
kubectl delete pvc mysql-data-mysql-1
kubectl delete pvc mysql-data-mysql-2
```

**볼륨 확장:**

```bash
# PVC 크기 증가 (10Gi → 20Gi)
kubectl patch pvc mysql-data-mysql-0 -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'

# Pod 재시작 (파일시스템 리사이즈)
kubectl delete pod mysql-0

# 확인
kubectl get pvc mysql-data-mysql-0
NAME                 STATUS   VOLUME    CAPACITY
mysql-data-mysql-0   Bound    pvc-abc   20Gi  # ← 확장됨!
```

---

### 6. StatefulSet 고급 패턴

#### OnDelete Update Strategy

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  updateStrategy:
    type: OnDelete  # 자동 업데이트 하지 않음
  template:
    spec:
      containers:
      - name: mysql
        image: mysql:8.0.30  # 새 버전

배포 과정:
kubectl apply -f statefulset.yaml

→ 기존 Pod는 그대로 유지 (자동 재시작 안 함)

수동 업데이트:
kubectl delete pod mysql-0  # mysql-0만 새 버전으로 재생성
kubectl delete pod mysql-1  # mysql-1 업데이트
kubectl delete pod mysql-2  # mysql-2 업데이트

장점: 세밀한 제어 (Master/Slave 순서 제어)
```

#### Parallel Pod Management

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  podManagementPolicy: Parallel  # 동시 생성/삭제
  replicas: 5

동작:
- Pod 5개를 동시에 생성 (web-0 ~ web-4)
- 순서 보장 필요 없는 경우 사용
- 배포 속도 향상

사용 사례:
- Elasticsearch Cluster (순서 무관)
- Cassandra Cluster
```

---

### 7. 실무 패턴

#### MySQL Master-Slave 구성

```yaml
# init-container로 Master/Slave 구분
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  template:
    spec:
      initContainers:
      - name: init-mysql
        image: mysql:8.0
        command:
        - bash
        - "-c"
        - |
          set -ex
          # Pod 이름에서 서수 추출 (mysql-0, mysql-1, ...)
          [[ $(hostname) =~ -([0-9]+)$ ]] || exit 1
          ordinal=${BASH_REMATCH[1]}
          
          # mysql-0은 Master, 나머지는 Slave
          if [[ $ordinal -eq 0 ]]; then
            cp /mnt/config-map/master.cnf /mnt/conf.d/
          else
            cp /mnt/config-map/slave.cnf /mnt/conf.d/
          fi
        volumeMounts:
        - name: conf
          mountPath: /mnt/conf.d
        - name: config-map
          mountPath: /mnt/config-map
      
      containers:
      - name: mysql
        image: mysql:8.0
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
        - name: conf
          mountPath: /etc/mysql/conf.d
      
      volumes:
      - name: conf
        emptyDir: {}
      - name: config-map
        configMap:
          name: mysql-config
  
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

---

### 8. Stateless vs Stateful 비교표

| 항목 | Stateless (Deployment) | Stateful (StatefulSet) |
|------|----------------------|----------------------|
| **Pod 이름** | 랜덤 (nginx-abc123) | 순서 번호 (mysql-0, mysql-1) |
| **생성 순서** | 동시 생성 가능 | 순차 생성 (0 → 1 → 2) |
| **삭제 순서** | 동시 삭제 가능 | 역순 삭제 (2 → 1 → 0) |
| **Network Identity** | 불안정 (Pod IP 변경) | 안정적 (DNS 유지) |
| **Storage** | 공유 또는 없음 | 각 Pod마다 PVC |
| **Scaling** | 즉시 (순서 무관) | 순차적 (한 번에 1개) |
| **Update Strategy** | RollingUpdate | RollingUpdate / OnDelete |
| **Service Type** | ClusterIP/LoadBalancer | Headless + ClusterIP |
| **사용 사례** | 웹 서버, API, Stateless App | DB, 메시징, 분산 스토리지 |

---

## Q7: GitOps 개념과 ArgoCD 활용

**질문**: GitOps의 핵심 원칙과 동작 방식을 설명하고, ArgoCD를 사용한 Kubernetes 배포 자동화 과정을 설명하세요. 특히 Declarative 방식과 Reconciliation Loop의 역할을 중심으로 설명하세요.

**답변**:
