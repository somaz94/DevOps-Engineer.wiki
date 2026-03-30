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

### 1. 프로그램 vs 프로세스 vs 스레드

```
┌─────────────────────────────────────────────────────────┐
│                    Program (프로그램)                    │
│  - Disk에 저장된 정적 코드 (Executable File)            │
│  - 실행되지 않은 상태                                    │
│  예: /usr/bin/python3, app.exe                          │
└─────────────────────────────────────────────────────────┘
                        ↓ 실행 (Run)
┌─────────────────────────────────────────────────────────┐
│                   Process (프로세스)                     │
│  - 실행 중인 프로그램 인스턴스                           │
│  - 독립적인 메모리 공간 (격리)                           │
│  - PID (Process ID) 부여                                │
│  - 리소스 소유: Memory, File Descriptors, CPU           │
└─────────────────────────────────────────────────────────┘
                        ↓ 내부에 포함
┌─────────────────────────────────────────────────────────┐
│                    Thread (스레드)                       │
│  - 프로세스 내의 경량 실행 단위                          │
│  - 같은 프로세스의 메모리 공유 (Heap, Data, Code)        │
│  - 독립적인 Stack 보유                                   │
│  - TID (Thread ID) 부여                                 │
└─────────────────────────────────────────────────────────┘
```

**프로그램 → 프로세스 변환 과정:**

```bash
# 1. 프로그램 컴파일
gcc hello.c -o hello

# 2. 실행 (프로그램 → 프로세스)
./hello &

# 3. 프로세스 확인
ps aux | grep hello
#  USER  PID  %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
#  user  1234  0.0  0.1  12345  6789 pts/0    S    10:00   0:00 ./hello

# 4. 프로세스 종료
kill 1234
```

---

### 2. 프로세스 vs 스레드 메모리 구조

**프로세스 메모리 구조 (독립적):**

```
Process A                    Process B
┌───────────────────┐       ┌───────────────────┐
│      Stack        │       │      Stack        │
│  (지역 변수)      │       │                   │
├───────────────────┤       ├───────────────────┤
│       ↓           │       │       ↓           │
│      Heap         │       │      Heap         │
│  (동적 할당)      │       │                   │
├───────────────────┤       ├───────────────────┤
│      Data         │       │      Data         │
│  (전역 변수)      │       │                   │
├───────────────────┤       ├───────────────────┤
│      Code         │       │      Code         │
│  (프로그램 코드)  │       │                   │
└───────────────────┘       └───────────────────┘
   독립 메모리 공간            독립 메모리 공간
```

**스레드 메모리 구조 (공유):**

```
Single Process (Multi-threaded)
┌─────────────────────────────────────────────┐
│  Thread 1 Stack  │  Thread 2 Stack  │  ...  │ ← 각 스레드 독립
├─────────────────────────────────────────────┤
│                 Shared Heap                  │ ← 공유
├─────────────────────────────────────────────┤
│            Shared Data Segment               │ ← 공유
├─────────────────────────────────────────────┤
│            Shared Code Segment               │ ← 공유
└─────────────────────────────────────────────┘
```

**프로세스 vs 스레드 비교표:**

| 항목 | Process | Thread |
|------|---------|--------|
| **메모리** | 독립적 (모두 분리) | 공유 (Stack만 독립) |
| **생성 비용** | 높음 (fork()) | 낮음 (pthread_create()) |
| **통신** | IPC 필요 | 공유 메모리로 직접 통신 |
| **독립성** | 완전 독립 | 의존적 (Crash 시 전체 종료) |
| **컨텍스트 스위칭** | 느림 | 빠름 |

---

### 3. IPC (Inter-Process Communication)

**주요 IPC 방법:**

| 방법 | 특징 | 속도 | 사용 사례 |
|------|------|------|----------|
| **Pipe** | 단방향, 부모-자식 | 빠름 | 간단한 데이터 전달 |
| **Message Queue** | 메시지 단위 | 중간 | 비동기 메시지 |
| **Shared Memory** | 메모리 직접 공유 | 매우 빠름 | 대용량 데이터 |
| **Socket** | 네트워크 통신 가능 | 느림 | 분산 시스템 |

**Pipe 예제:**

```python
import os

# Pipe 생성
r, w = os.pipe()

pid = os.fork()

if pid == 0:  # 자식 프로세스
    os.close(w)
    data = os.read(r, 100)
    print(f"Child received: {data.decode()}")
    os.close(r)
else:  # 부모 프로세스
    os.close(r)
    os.write(w, b"Hello from parent!")
    os.close(w)
```

---

### 4. 멀티스레딩 동시성 문제

**Race Condition (경쟁 상태):**

```python
import threading

counter = 0

def increment():
    global counter
    for _ in range(100000):
        counter += 1  # Not atomic!

threads = [threading.Thread(target=increment) for _ in range(10)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Counter: {counter}")  # 예상: 1000000, 실제: 랜덤
```

**해결책: Mutex (Lock):**

```python
import threading

counter = 0
lock = threading.Lock()

def increment_safe():
    global counter
    for _ in range(100000):
        with lock:  # Critical Section
            counter += 1

threads = [threading.Thread(target=increment_safe) for _ in range(10)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Counter: {counter}")  # 1000000 (항상 일관)
```

**Deadlock (교착 상태) 예제:**

```python
import threading
import time

lock1 = threading.Lock()
lock2 = threading.Lock()

def thread1():
    with lock1:
        time.sleep(0.1)
        with lock2:  # Thread 2가 lock2를 가지고 있어서 대기
            print("Thread 1")

def thread2():
    with lock2:
        time.sleep(0.1)
        with lock1:  # Thread 1이 lock1을 가지고 있어서 대기
            print("Thread 2")

# Deadlock 발생!
```

**Deadlock 해결 (Lock Ordering):**

```python
def thread1():
    with lock1:  # 항상 lock1 먼저
        with lock2:
            print("Thread 1")

def thread2():
    with lock1:  # 항상 lock1 먼저 (순서 통일)
        with lock2:
            print("Thread 2")
```

프로세스와 스레드는 각각 장단점이 있으며, 작업의 특성에 따라 적절히 선택해야 한다. 독립성과 안정성이 중요하면 프로세스, 속도와 메모리 효율이 중요하면 스레드를 사용한다.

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

### 1. GitOps 핵심 원칙

**GitOps**는 Git을 **단일 진실 공급원(Single Source of Truth)**으로 사용하여 인프라와 애플리케이션을 선언적으로 관리하는 운영 방식이다.

```
GitOps 4가지 핵심 원칙:

1. Declarative (선언적)
   - 시스템의 원하는 상태를 선언
   - "어떻게(How)"가 아닌 "무엇을(What)" 정의
   
2. Versioned and Immutable (버전 관리 및 불변성)
   - Git을 통한 모든 변경 이력 추적
   - 롤백 가능
   
3. Pulled Automatically (자동 Pull)
   - Git 저장소를 지속적으로 모니터링
   - 변경 감지 시 자동 배포
   
4. Continuously Reconciled (지속적 조정)
   - 실제 상태와 선언된 상태 비교
   - 차이 발견 시 자동 수정
```

**Declarative vs Imperative:**

```bash
# Imperative (명령형) - 전통적 방식
kubectl create deployment nginx --image=nginx:1.21
kubectl scale deployment nginx --replicas=3
kubectl set image deployment/nginx nginx=nginx:1.22
→ 명령 순서, 타이밍 중요
→ 실행 이력 추적 어려움

# Declarative (선언형) - GitOps 방식
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:1.22
EOF
→ 원하는 최종 상태만 정의
→ Git에 모든 이력 저장
```

---

### 2. GitOps 워크플로우

```
전통적인 CI/CD:
┌──────────┐    ┌──────────┐    ┌──────────┐
│   Git    │───→│    CI    │───→│ kubectl  │
│  Commit  │    │  Build   │    │  apply   │
└──────────┘    └──────────┘    └──────────┘
                                      ↓
                               ┌──────────────┐
                               │  Kubernetes  │
                               └──────────────┘
문제점:
✗ kubectl 권한 필요 (보안 취약)
✗ 실제 상태와 Git 불일치 가능
✗ 수동 변경 추적 어려움

GitOps 방식:
┌──────────┐    ┌──────────┐    ┌──────────────┐
│   Git    │───→│    CI    │───→│ Container    │
│  Commit  │    │  Build   │    │  Registry    │
└──────────┘    └──────────┘    └──────────────┘
     ↓
     │ Git Repository (Manifests)
     ↓
┌──────────────┐  Pull & Compare  ┌──────────────┐
│   ArgoCD     │←─────────────────│ Kubernetes   │
│  (GitOps     │  Reconciliation  │   Cluster    │
│  Operator)   │─────────────────→│              │
└──────────────┘      Apply       └──────────────┘

장점:
✓ Git만 접근 권한 필요
✓ Git = 실제 상태 (항상 일치)
✓ 모든 변경 이력 자동 추적
```

---

### 3. ArgoCD 아키텍처

```
ArgoCD 구성요소:

┌─────────────────────────────────────────────────────┐
│                   ArgoCD Server                     │
│  ┌────────────────────────────────────────────────┐ │
│  │  API Server (REST/gRPC)                        │ │
│  │  - Web UI 제공                                  │ │
│  │  - CLI 인터페이스                               │ │
│  └────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────┐ │
│  │  Repository Server                             │ │
│  │  - Git 저장소 연결                              │ │
│  │  - Manifest 생성 (Helm, Kustomize)            │ │
│  └────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────┐ │
│  │  Application Controller                        │ │
│  │  - Reconciliation Loop 실행                    │ │
│  │  - 상태 모니터링 (3초마다 기본)                │ │
│  │  - Auto Sync 처리                              │ │
│  └────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
           ↓                           ↑
    ┌──────────┐              ┌─────────────────┐
    │   Git    │              │   Kubernetes    │
    │Repository│              │     Cluster     │
    └──────────┘              └─────────────────┘
```

---

### 4. Reconciliation Loop 동작 원리

```
Reconciliation Loop (조정 루프):

1. Observe (관찰)
   ┌────────────────────────────────────┐
   │ Git 저장소에서 Desired State 확인  │
   │ deployment.yaml: replicas: 3       │
   └────────────────────────────────────┘
             ↓
2. Diff (비교)
   ┌────────────────────────────────────┐
   │ Kubernetes에서 Actual State 확인   │
   │ 현재 Running Pods: 2               │
   │                                    │
   │ Desired State ≠ Actual State       │
   │ (3 ≠ 2) → Out of Sync              │
   └────────────────────────────────────┘
             ↓
3. Act (조치)
   ┌────────────────────────────────────┐
   │ kubectl apply 실행                 │
   │ Pod 1개 추가 생성                  │
   └────────────────────────────────────┘
             ↓
4. Verify (검증)
   ┌────────────────────────────────────┐
   │ 다시 상태 확인                     │
   │ Running Pods: 3                    │
   │ Desired State = Actual State       │
   │ → Synced                           │
   └────────────────────────────────────┘
             ↓
   다시 1번으로 (3초마다 반복)
```

**실제 ArgoCD Application 정의:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  # Git 저장소 정보
  source:
    repoURL: https://github.com/somaz94/my-app.git
    targetRevision: main
    path: k8s/overlays/production
    
    # Kustomize 사용
    kustomize:
      namePrefix: prod-
      commonLabels:
        env: production
  
  # 배포 대상 클러스터
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  
  # Sync 정책
  syncPolicy:
    automated:
      prune: true      # Git에서 삭제된 리소스 자동 제거
      selfHeal: true   # 수동 변경 자동 복구
      allowEmpty: false
    
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

---

### 5. 배포 시나리오

**시나리오: 애플리케이션 이미지 업데이트**

```bash
# 1. Git에 변경사항 커밋
$ cat k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: myapp:v1.0.0  # v1.0.0 → v2.0.0으로 변경

$ git add k8s/deployment.yaml
$ git commit -m "Update app to v2.0.0"
$ git push origin main

# 2. ArgoCD가 변경 감지 (자동)
ArgoCD Application Controller:
  - Git 저장소 폴링 (3분마다 또는 Webhook)
  - 새로운 커밋 감지
  - Manifest 파싱

# 3. Diff 확인 (Web UI 또는 CLI)
$ argocd app diff my-app
===== apps/Deployment production/my-app ======
  spec:
    template:
      spec:
        containers:
        - name: app
-         image: myapp:v1.0.0
+         image: myapp:v2.0.0

# 4. Sync 실행 (자동 또는 수동)
# Auto Sync 활성화 시 자동 적용
# 수동 Sync:
$ argocd app sync my-app

# 5. Health Status 확인
$ argocd app get my-app
Name:               my-app
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          production
URL:                https://argocd.example.com/applications/my-app
Repo:               https://github.com/somaz94/my-app.git
Target:             main
Path:               k8s/overlays/production
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (abc1234)
Health Status:      Healthy  ✓

# 6. 롤백 (필요시)
$ git revert HEAD
$ git push origin main
→ ArgoCD가 자동으로 이전 버전으로 배포
```

---

### 6. ArgoCD vs Flux 비교

| 특징 | ArgoCD | Flux |
|------|--------|------|
| **UI** | 강력한 Web UI 제공 | CLI 중심 (FluxCD UI 별도) |
| **Multi-Tenancy** | Project 기반 격리 | Kustomize/Helm으로 관리 |
| **Sync 방식** | Pull (기본 3분) | Push + Pull |
| **Helm 지원** | Native 지원 | Helm Controller 사용 |
| **Image 업데이트** | 수동 또는 Image Updater | 자동 (Image Automation) |
| **RBAC** | 내장 RBAC | K8s RBAC 사용 |
| **Notification** | Slack, Email, Webhook | Provider 기반 알림 |
| **CNCF** | Incubating | Graduated |

---

### 7. 실무 활용 패턴

**환경별 관리 (Kustomize):**

```
Git Repository 구조:
my-app/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── replica-patch.yaml  # replicas: 1
│   ├── staging/
│   │   ├── kustomization.yaml
│   │   └── replica-patch.yaml  # replicas: 2
│   └── production/
│       ├── kustomization.yaml
│       ├── replica-patch.yaml  # replicas: 5
│       └── hpa.yaml
```

**각 환경별 ArgoCD Application:**

```yaml
# dev-app
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-dev
spec:
  source:
    path: overlays/dev
  destination:
    namespace: dev

---
# production-app
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-prod
spec:
  source:
    path: overlays/production
  destination:
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

### 8. 장점 요약

```
GitOps + ArgoCD 장점:

1. 보안
   ✓ Kubernetes에 직접 접근 불필요
   ✓ Git 권한 관리로 통제
   ✓ Audit Trail 자동 생성

2. 신뢰성
   ✓ 선언적 상태로 일관성 보장
   ✓ 자동 복구 (Self-healing)
   ✓ 쉬운 롤백 (Git revert)

3. 가시성
   ✓ Web UI로 전체 상태 확인
   ✓ Diff 미리보기
   ✓ Health/Sync 상태 실시간 모니터링

4. 협업
   ✓ Git 기반 코드 리뷰
   ✓ Pull Request로 배포 승인
   ✓ 모든 변경 이력 추적
```

GitOps는 **Infrastructure as Code**와 **Continuous Deployment**를 결합한 강력한 운영 방식이며, ArgoCD는 이를 Kubernetes 환경에서 구현하는 대표적인 도구이다.

---

## 참고 자료

- [ArgoCD Official Documentation](https://argo-cd.readthedocs.io/)
- [GitOps Principles](https://opengitops.dev/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

