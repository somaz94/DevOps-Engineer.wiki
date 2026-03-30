# 네트워크 심화 면접 질문 및 답변

<br/>

## 주요 용어 통합 정리

<br/>

### 프로토콜 & 통신

#### HTTP/HTTPS
- **HTTP (HyperText Transfer Protocol)**: 웹 브라우저와 서버 간 데이터를 암호화 없이 전송하는 프로토콜
- **HTTPS (HTTP Secure)**: SSL/TLS를 사용하여 암호화된 HTTP 통신
- **SSL (Secure Sockets Layer)**: 데이터 암호화 및 인증을 제공하는 보안 프로토콜 (현재는 TLS로 대체)
- **TLS (Transport Layer Security)**: SSL의 후속 버전으로 더 강력한 암호화 제공

#### HTTP 메서드
- **GET**: 서버로부터 리소스 조회 (Read)
- **POST**: 서버에 새로운 리소스 생성 (Create)
- **PUT**: 서버의 리소스 전체 업데이트 (Update)
- **PATCH**: 서버의 리소스 부분 업데이트 (Partial Update)
- **DELETE**: 서버의 리소스 삭제 (Delete)
- **HEAD**: GET과 동일하지만 응답 본문 없이 헤더만 반환
- **OPTIONS**: 리소스가 지원하는 메서드 확인
- **TRACE**: 요청 경로 진단 (루프백 테스트)
- **CONNECT**: 프록시를 통한 터널링 (주로 HTTPS)

#### HTTP 상태 코드
- **1xx (Informational)**: 요청 수신, 처리 계속 진행
- **2xx (Successful)**: 요청 성공 (200 OK, 201 Created, 204 No Content)
- **3xx (Redirection)**: 추가 동작 필요 (301 Moved Permanently, 302 Found, 304 Not Modified)
- **4xx (Client Error)**: 클라이언트 오류 (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found)
- **5xx (Server Error)**: 서버 오류 (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)

#### VPN 프로토콜
- **IPsec (Internet Protocol Security)**: OSI 3계층(네트워크 계층)에서 작동하는 VPN 프로토콜로 IP 패킷 전체를 암호화
- **SSL/TLS VPN**: OSI 5계층(세션 계층) ~ 6계층(표현 계층)에서 작동하며 애플리케이션 데이터를 암호화하는 웹 기반 VPN
- **Transport Mode**: IPsec에서 페이로드만 암호화 (IP 헤더는 평문)
- **Tunnel Mode**: IPsec에서 전체 IP 패킷 암호화 (새로운 IP 헤더로 캡슐화)

<br/>

### OSI 7계층 & TCP/IP 4계층

#### OSI 7계층
- **물리 계층 (Physical Layer)**: 전기적, 물리적 신호 전송 (Ethernet, Wi-Fi, Bluetooth)
- **데이터 링크 계층 (Data Link Layer)**: 신뢰성 있는 데이터 전송 (Ethernet, PPP, HDLC)
- **네트워크 계층 (Network Layer)**: 경로 선택 및 패킷 전송 (IP, ICMP, ARP, OSPF, BGP)
- **전송 계층 (Transport Layer)**: 데이터 전송 보장 및 오류 복구 (TCP, UDP, SCTP)
- **세션 계층 (Session Layer)**: 연결 관리 및 통신 방식 제어 (NetBIOS, RPC)
- **표현 계층 (Presentation Layer)**: 데이터 형식 변환, 암호화/복호화 (JPEG, MPEG, SSL)
- **응용 계층 (Application Layer)**: 응용 프로그램 서비스 제공 (HTTP, FTP, SMTP, DNS)

#### TCP/IP 4계층
- **네트워크 인터페이스 계층 (Network Interface Layer)**: 물리적 네트워크 관리 (OSI 1~2계층)
- **인터넷 계층 (Internet Layer)**: IP 주소 기반 데이터 전송 (IP, ICMP, ARP)
- **전송 계층 (Transport Layer)**: 데이터 전송 보장 (TCP, UDP)
- **응용 계층 (Application Layer)**: 응용 서비스 제공 (OSI 5~7계층 통합)

<br/>

### 라우팅 & 네트워크 아키텍처

#### AS (Autonomous System)
- **AS**: 하나의 관리 정책 아래 운영되는 라우터 집단
- **AS Number (ASN)**: 각 AS를 식별하는 고유 번호
- **ASBR (Autonomous System Boundary Router)**: AS 간 경계에 위치한 라우터

#### 라우팅 프로토콜
- **IGP (Interior Gateway Protocol)**: AS 내부 라우팅 프로토콜
  - **RIP (Routing Information Protocol)**: 홉 카운트 기반 Distance Vector
  - **OSPF (Open Shortest Path First)**: Link State 알고리즘 사용
  - **EIGRP (Enhanced Interior Gateway Routing Protocol)**: Cisco 독점 하이브리드 프로토콜
- **EGP (Exterior Gateway Protocol)**: AS 간 라우팅 프로토콜
  - **BGP (Border Gateway Protocol)**: 인터넷 백본의 표준 라우팅 프로토콜

#### BGP 관련
- **iBGP (Internal BGP)**: 같은 AS 내의 BGP 라우터 간 통신
- **eBGP (External BGP)**: 서로 다른 AS의 BGP 라우터 간 통신
- **BGP Peer (Neighbor)**: BGP 세션을 맺은 라우터
- **Prefix Advertisement**: BGP를 통한 네트워크 경로 정보 광고
- **AS-PATH**: BGP 경로 속성으로 AS 순서 표시

#### 네트워크 통신 방식
- **유니캐스트 (Unicast)**: 1:1 통신, 특정 목적지 하나에 데이터 전송
- **브로드캐스트 (Broadcast)**: 1:All 통신, 같은 네트워크의 모든 장비에 전송
- **멀티캐스트 (Multicast)**: 1:Group 통신, 특정 그룹에만 전송
- **애니캐스트 (Anycast)**: 1:Nearest 통신, 가장 가까운 노드와 통신

#### 네트워크 아키텍처
- **Hub & Spoke**: 중앙 허브와 여러 스포크로 구성된 네트워크 토폴로지
- **Full Mesh**: 모든 노드가 서로 직접 연결된 토폴로지
- **Partial Mesh**: 일부 노드만 직접 연결된 토폴로지

<br/>

### DNS (Domain Name System)

#### DNS 서버 계층
- **Root DNS 서버**: 최상위 DNS 서버로 TLD DNS 서버 IP 주소 관리
- **TLD DNS 서버 (Top-Level Domain)**: 최상위 도메인(.com, .org 등) 관리
- **Second-Level DNS 서버 (Authoritative DNS)**: 실제 도메인의 IP 주소 정보 제공
- **Recursive DNS 서버**: 클라이언트 대신 DNS 쿼리를 수행하는 서버

#### DNS 레코드 타입
- **A 레코드**: 도메인을 IPv4 주소로 매핑
- **AAAA 레코드**: 도메인을 IPv6 주소로 매핑
- **CNAME 레코드**: 도메인을 다른 도메인으로 매핑 (별칭)
- **MX 레코드**: 메일 서버 지정 및 우선순위 설정
- **NS 레코드**: 권한 DNS 서버 지정
- **TXT 레코드**: 텍스트 정보 저장 (SPF, DKIM 등)
- **SOA 레코드**: 도메인의 기본 설정 및 관리 정보
- **PTR 레코드**: IP 주소를 도메인으로 역매핑 (Reverse DNS)
- **SRV 레코드**: 특정 서비스의 위치 정보
- **SPF 레코드**: 이메일 발송 권한 검증

#### DNS 쿼리
- **Recursive Query**: DNS 서버가 최종 답을 찾을 때까지 쿼리
- **Iterative Query**: 각 단계마다 참조 정보만 반환
- **DNS Cache**: DNS 응답을 임시 저장하여 성능 향상
- **TTL (Time To Live)**: DNS 레코드의 캐시 유효 시간

<br/>

### 프록시 & 로드밸런싱

#### 프록시 서버
- **Forward Proxy**: 클라이언트 대신 외부 서버에 요청 (클라이언트 보호)
- **Reverse Proxy**: 서버 앞에서 클라이언트 요청을 받아 서버로 전달 (서버 보호)
- **Transparent Proxy**: 클라이언트가 인지하지 못하는 프록시
- **Anonymous Proxy**: 클라이언트 IP를 숨기는 프록시

#### Reverse Proxy 기능
- **Load Balancing**: 트래픽을 여러 서버로 분산
- **SSL Termination**: SSL 암호화/복호화 중앙 처리
- **Caching**: 정적 콘텐츠 캐싱으로 서버 부하 감소
- **Compression**: 응답 데이터 압축
- **Security**: 백엔드 서버 정보 은닉

#### 로드밸런싱 알고리즘
- **Round Robin**: 순차적으로 균등 분배
- **Least Connections**: 연결 수가 가장 적은 서버 선택
- **IP Hash**: 클라이언트 IP 기반 해싱으로 서버 선택
- **Weighted Round Robin**: 서버 가중치에 따라 분배

<br/>

### 마이크로서비스 & 아키텍처

#### Service Mesh
- **Service Mesh**: 마이크로서비스 간 통신을 관리하는 인프라 계층
- **Sidecar Pattern**: 각 서비스에 프록시 컨테이너 배치
- **Data Plane**: 실제 트래픽을 처리하는 프록시 (Envoy, Linkerd-proxy)
- **Control Plane**: 프록시를 관리하고 설정하는 계층
- **Service Discovery**: 서비스 인스턴스 자동 발견
- **Circuit Breaker**: 장애 전파 방지
- **Retry & Timeout**: 재시도 및 타임아웃 정책
- **mTLS (Mutual TLS)**: 서비스 간 양방향 TLS 인증
- **Distributed Tracing**: 요청 흐름 추적

#### API Gateway
- **API Gateway**: 모든 클라이언트 요청의 단일 진입점
- **Rate Limiting**: API 호출 속도 제한
- **Authentication & Authorization**: 인증 및 권한 검증
- **Request Routing**: 요청을 적절한 서비스로 라우팅
- **Protocol Translation**: 프로토콜 변환 (REST ↔ gRPC)
- **Response Aggregation**: 여러 서비스 응답 통합

<br/>

### 스위칭 & VLAN

#### STP (Spanning Tree Protocol)
- **STP**: 네트워크 루프 방지 프로토콜 (IEEE 802.1D)
- **RSTP (Rapid STP)**: 빠른 수렴을 제공하는 STP 개선 버전 (IEEE 802.1w)
- **Root Bridge**: STP 토폴로지의 루트 역할을 하는 스위치
- **Bridge Priority**: 루트 브리지 선출에 사용되는 우선순위
- **Port States**: Blocking, Listening, Learning, Forwarding, Disabled
- **Port Roles**: Root Port, Designated Port, Alternate Port, Backup Port
- **BPDU (Bridge Protocol Data Unit)**: STP 정보 교환 프레임
- **Edge Port**: 엔드 디바이스에 연결된 포트 (PortFast)
- **Convergence**: STP 토폴로지 재계산 및 안정화 시간

#### VLAN & 트렁킹
- **VLAN (Virtual LAN)**: 논리적으로 분리된 브로드캐스트 도메인
- **Trunk Port**: 여러 VLAN 트래픽을 전달하는 포트
- **Access Port**: 단일 VLAN에 속한 포트
- **Native VLAN**: 태그 없이 전송되는 VLAN (기본 VLAN 1)
- **802.1Q**: VLAN 태깅 표준 프로토콜

<br/>

### 보안 & 암호화

#### 암호화 프로토콜
- **AES (Advanced Encryption Standard)**: 대칭키 암호화 표준
- **RSA**: 공개키 암호화 알고리즘
- **DH (Diffie-Hellman)**: 키 교환 알고리즘
- **PKI (Public Key Infrastructure)**: 공개키 기반 구조
- **CA (Certificate Authority)**: 인증서 발급 기관

#### 네트워크 보안
- **Firewall**: 네트워크 트래픽 필터링
- **IDS (Intrusion Detection System)**: 침입 탐지 시스템
- **IPS (Intrusion Prevention System)**: 침입 방지 시스템
- **NAT (Network Address Translation)**: IP 주소 변환
- **PAT (Port Address Translation)**: 포트 기반 주소 변환

<br/>

### 패킷 분석 & 트러블슈팅

#### 패킷 구조
- **Frame**: 데이터 링크 계층의 PDU (Ethernet Frame)
- **Packet**: 네트워크 계층의 PDU (IP Packet)
- **Segment**: 전송 계층의 PDU (TCP Segment / UDP Datagram)
- **MTU (Maximum Transmission Unit)**: 한 번에 전송 가능한 최대 패킷 크기 (일반적으로 1500 bytes)
- **MSS (Maximum Segment Size)**: TCP에서 한 번에 전송 가능한 최대 데이터 크기 (MTU - IP Header - TCP Header)

#### Ethernet Frame 구조
- **Preamble**: 프레임 시작 신호 (7 bytes)
- **SFD (Start Frame Delimiter)**: 프레임 구분자 (1 byte)
- **Destination MAC**: 목적지 MAC 주소 (6 bytes)
- **Source MAC**: 출발지 MAC 주소 (6 bytes)
- **Type/Length**: 프로토콜 타입 또는 페이로드 길이 (2 bytes)
- **Payload**: 실제 데이터 (46-1500 bytes)
- **FCS (Frame Check Sequence)**: 오류 검출 (4 bytes, CRC-32)

#### IP Packet 구조
- **Version**: IP 버전 (4 bits, IPv4=4, IPv6=6)
- **Header Length**: IP 헤더 길이 (4 bits)
- **TOS/DSCP**: 서비스 품질 (8 bits)
- **Total Length**: 전체 패킷 길이 (16 bits)
- **Identification**: 패킷 식별자 (16 bits)
- **Flags**: DF (Don't Fragment), MF (More Fragments)
- **Fragment Offset**: 단편화된 패킷의 위치 (13 bits)
- **TTL (Time To Live)**: 패킷 수명 (8 bits, 홉마다 1 감소)
- **Protocol**: 상위 프로토콜 (8 bits, TCP=6, UDP=17, ICMP=1)
- **Header Checksum**: 헤더 오류 검출 (16 bits)
- **Source IP**: 출발지 IP 주소 (32 bits)
- **Destination IP**: 목적지 IP 주소 (32 bits)

#### TCP Segment 구조
- **Source Port**: 출발지 포트 (16 bits)
- **Destination Port**: 목적지 포트 (16 bits)
- **Sequence Number**: 순서 번호 (32 bits)
- **Acknowledgment Number**: 확인 응답 번호 (32 bits)
- **Header Length**: TCP 헤더 길이 (4 bits)
- **Flags**: SYN, ACK, FIN, RST, PSH, URG (6 bits)
- **Window Size**: 수신 윈도우 크기 (16 bits)
- **Checksum**: 오류 검출 (16 bits)
- **Urgent Pointer**: 긴급 데이터 포인터 (16 bits)
- **Options**: TCP 옵션 (가변 길이)

#### 패킷 분석 도구
- **tcpdump**: 리눅스 커맨드 라인 패킷 캡처 도구
- **Wireshark**: GUI 기반 패킷 분석 도구
- **tshark**: Wireshark의 CLI 버전
- **ngrep**: 네트워크 grep (패킷 내용 검색)
- **tcpflow**: TCP 스트림 재구성 도구

#### 패킷 필터링
- **BPF (Berkeley Packet Filter)**: 패킷 필터링 표현식
- **Capture Filter**: 캡처 시점에 필터링 (성능 우수)
- **Display Filter**: 캡처 후 필터링 (유연성 높음)
- **pcap (Packet Capture)**: 패킷 캡처 라이브러리

#### 네트워크 문제 진단
- **Packet Loss**: 패킷 손실률
- **Latency**: 지연 시간 (RTT, Round Trip Time)
- **Jitter**: 지연 시간 변동성
- **Out of Order**: 패킷 순서 뒤바뀜
- **Duplicate Packets**: 중복 패킷
- **Retransmission**: 재전송

#### PMTUD (Path MTU Discovery)
- **PMTUD**: 경로상의 최소 MTU 자동 발견
- **DF Flag**: Don't Fragment 플래그 (단편화 금지)
- **ICMP Fragmentation Needed**: MTU 초과 시 ICMP 응답
- **Black Hole**: ICMP 차단으로 PMTUD 실패

#### TCP 성능 관련
- **TCP Window Scaling**: 윈도우 크기 확장 (64KB 이상)
- **TCP Selective Acknowledgment (SACK)**: 선택적 재전송
- **TCP Fast Retransmit**: 3 Duplicate ACK 시 즉시 재전송
- **TCP Congestion Control**: 혼잡 제어 (Slow Start, Congestion Avoidance, Fast Recovery)
- **Nagle's Algorithm**: 작은 패킷 모아서 전송 (지연 최소화)

<br/>

---

## HTTP & HTTPS (1~5번)

<br/>

### Q1. HTTP와 HTTPS의 동작 원리 차이를 상세히 설명하세요.

**HTTP 동작 과정:**
- ① 클라이언트가 HTTP 요청 메시지 전송 (GET, POST 등 메서드 + URI)
- ② 서버가 요청 처리 후 HTTP 응답 메시지 반환 (상태 코드 + 응답 본문)
- ③ 클라이언트가 응답 해석 및 추가 요청 가능 (HTML, CSS, JavaScript 등)
- ④ **평문 전송으로 중간자 공격에 취약**

**HTTPS 동작 과정 (TLS Handshake):**
- ① 클라이언트가 HTTPS 서버에 접속, ClientHello 메시지 전송 (지원 암호화 스위트 목록)
- ② 서버가 ServerHello + SSL/TLS 인증서 전송 (공개키 포함)
- ③ 클라이언트가 인증서 검증 (CA의 공개키로 서명 확인)
- ④ 클라이언트가 세션 키(대칭키) 생성 후 서버의 공개키로 암호화하여 전송
- ⑤ 서버가 비공개키로 세션 키 복호화
- ⑥ **이후 세션 키를 사용한 대칭키 암호화 통신**
- ⑦ Finished 메시지 교환 후 암호화된 데이터 전송

**주요 차이점:**
- HTTP: 포트 80, 평문 전송, 빠름, 보안 취약
- HTTPS: 포트 443, 암호화 전송, TLS Handshake 오버헤드, 기밀성/무결성/인증 보장

<br/>

### Q2. HTTP 메서드의 멱등성(Idempotent)과 안전성(Safe)을 설명하세요.

**안전한 메서드 (Safe Methods):**
- 서버 상태를 변경하지 않는 읽기 전용 메서드
- **GET, HEAD, OPTIONS, TRACE**
- 여러 번 호출해도 서버 리소스에 영향 없음

**멱등한 메서드 (Idempotent Methods):**
- 동일한 요청을 여러 번 수행해도 결과가 동일
- **GET, HEAD, PUT, DELETE, OPTIONS, TRACE**
- **POST, PATCH는 비멱등적**: 매번 새로운 리소스 생성 또는 다른 결과

**실무 예시:**
```
GET /users/123       → 안전 + 멱등 (여러 번 조회해도 동일)
POST /users          → 비안전 + 비멱등 (매번 새 사용자 생성)
PUT /users/123       → 비안전 + 멱등 (같은 내용으로 덮어쓰기)
DELETE /users/123    → 비안전 + 멱등 (이미 삭제된 리소스 재삭제 시 404지만 상태 동일)
PATCH /users/123     → 비안전 + 비멱등 (증가 연산 등 누적 가능)
```

**네트워크 재시도 전략:**
- 멱등한 메서드는 자동 재시도 안전
- 비멱등한 메서드는 Idempotency Key 사용 (결제 API 등)

<br/>

### Q3. HTTP/1.1, HTTP/2, HTTP/3의 주요 차이점과 성능 개선 방법은?

**HTTP/1.1 (1997):**
- **Connection per Request**: 요청마다 새로운 TCP 연결 (Keep-Alive로 완화)
- **Head-of-Line Blocking**: 이전 요청 완료 전까지 대기
- **텍스트 기반 프로토콜**: 파싱 오버헤드
- **개선 방법**: Pipelining (제한적 지원), Domain Sharding (다중 도메인)

**HTTP/2 (2015):**
- **Multiplexing**: 하나의 TCP 연결에서 여러 스트림 동시 전송
- **Header Compression (HPACK)**: 헤더 중복 제거 및 압축
- **Server Push**: 클라이언트 요청 전 리소스 선제 전송
- **Binary Framing**: 바이너리 프레임으로 효율적 파싱
- **한계**: TCP 레벨 Head-of-Line Blocking 여전히 존재 (패킷 손실 시 전체 스트림 대기)

**HTTP/3 (2022):**
- **QUIC over UDP**: TCP 대신 QUIC 프로토콜 사용
- **Stream-level 독립성**: 하나의 스트림 패킷 손실이 다른 스트림에 영향 없음
- **0-RTT Connection**: 이전 연결 정보 재사용으로 Handshake 생략
- **Connection Migration**: IP 변경 시에도 연결 유지 (모바일 환경)
- **내장 TLS 1.3**: 암호화 필수

**성능 비교:**
```
HTTP/1.1: 6개 병렬 연결 → 리소스 로딩 직렬화
HTTP/2:   단일 연결 Multiplexing → 2~3배 빠름
HTTP/3:   QUIC 기반 → 패킷 손실 환경에서 10~30% 추가 개선
```

<br/>

### Q4. HTTPS의 TLS Handshake 과정과 성능 최적화 방법은?

**Full TLS 1.2 Handshake (2-RTT):**
```
Client                                Server
  |                                     |
  |-------- ClientHello --------------->| (지원 암호화 스위트, 랜덤 값)
  |                                     |
  |<------- ServerHello ----------------| (선택 암호화 스위트, 인증서, 랜덤 값)
  |<------- Certificate ----------------| (서버 공개키)
  |<------- ServerHelloDone ------------|
  |                                     |
  |-------- ClientKeyExchange --------->| (Pre-Master Secret 암호화 전송)
  |-------- ChangeCipherSpec ---------->|
  |-------- Finished ------------------>|
  |                                     |
  |<------- ChangeCipherSpec -----------|
  |<------- Finished -------------------|
  |                                     |
  |======== Application Data ==========| (암호화된 HTTP 데이터)
```

**TLS 1.3 Handshake (1-RTT):**
```
Client                                Server
  |-------- ClientHello + KeyShare ---->| (암호화 키 교환 동시 전송)
  |                                     |
  |<------- ServerHello + KeyShare -----| (암호화 키 + 인증서)
  |<------- {EncryptedExtensions} ------|
  |<------- {Certificate} --------------|
  |<------- {Finished} -----------------|
  |                                     |
  |-------- {Finished} ---------------->|
  |======== Application Data ==========|
```

**성능 최적화 방법:**

**1. TLS Session Resumption:**
```
Session ID: 서버가 세션 정보 저장 (메모리 부담)
Session Ticket: 클라이언트가 암호화된 티켓 저장 (stateless)
```

**2. TLS 1.3 0-RTT (Zero Round Trip Time):**
- 이전 연결의 PSK(Pre-Shared Key) 재사용
- Handshake 없이 바로 데이터 전송
- **보안 트레이드오프**: Replay Attack 위험 (멱등한 요청만 사용)

**3. OCSP Stapling:**
- 서버가 인증서 상태를 미리 확인하여 응답에 포함
- 클라이언트의 CA 조회 시간 절약

**4. HTTP/3 (QUIC):**
- 0-RTT Connection 기본 지원
- TLS 1.3 내장

**실무 설정 (Nginx):**
```nginx
ssl_protocols TLSv1.3 TLSv1.2;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets on;
ssl_stapling on;
ssl_stapling_verify on;
```

<br/>

### Q5. HTTP 상태 코드별 실무 활용과 캐싱 전략은?

**2xx 성공 응답:**
- **200 OK**: GET 성공, 응답 본문 포함
- **201 Created**: POST로 리소스 생성 성공, Location 헤더에 새 URI
- **204 No Content**: 요청 성공하지만 응답 본문 없음 (DELETE, PUT 성공 시)
- **206 Partial Content**: Range 요청에 대한 부분 응답 (동영상 스트리밍)

**3xx 리다이렉션:**
- **301 Moved Permanently**: 영구 이동, 검색 엔진이 새 URL 인덱싱
- **302 Found**: 임시 이동, 원본 URL 유지
- **304 Not Modified**: 캐시된 리소스 유효, 본문 전송 안 함 (If-Modified-Since, ETag 활용)
- **307 Temporary Redirect**: 302와 유사하지만 메서드 변경 금지 (POST → POST)
- **308 Permanent Redirect**: 301과 유사하지만 메서드 변경 금지

**4xx 클라이언트 오류:**
- **400 Bad Request**: 잘못된 요청 문법
- **401 Unauthorized**: 인증 필요 (WWW-Authenticate 헤더)
- **403 Forbidden**: 인증되었지만 권한 없음
- **404 Not Found**: 리소스 존재하지 않음
- **405 Method Not Allowed**: 허용되지 않은 메서드
- **429 Too Many Requests**: Rate Limit 초과 (Retry-After 헤더)

**5xx 서버 오류:**
- **500 Internal Server Error**: 서버 내부 오류
- **502 Bad Gateway**: 게이트웨이/프록시 오류
- **503 Service Unavailable**: 서버 과부하 또는 유지보수 (Retry-After 헤더)
- **504 Gateway Timeout**: 게이트웨이/프록시 타임아웃

**캐싱 전략 (Cache-Control):**
```
Cache-Control: public, max-age=31536000, immutable
→ 정적 리소스 (CSS, JS), 1년 캐시, 브라우저 재검증 불필요

Cache-Control: private, max-age=3600
→ 사용자별 데이터, 1시간 캐시, CDN 캐시 불가

Cache-Control: no-cache
→ 캐시 가능하지만 사용 전 재검증 필요 (ETag, Last-Modified)

Cache-Control: no-store
→ 캐시 금지 (민감한 정보)
```

**조건부 요청:**
```
Request:
  If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"
  If-Modified-Since: Wed, 21 Oct 2023 07:28:00 GMT

Response (캐시 유효):
  304 Not Modified
  ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
  (본문 없음, 대역폭 절약)
```

> **💡 용어 설명**: 
> - HTTP/HTTPS 관련 질문들(Q1-Q5)에서 사용된 용어들(TLS Handshake, 멱등성, HTTP/2 Multiplexing, Cache-Control, ETag 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 프로토콜 & 통신](#프로토콜--통신)** 섹션을 참고하세요.

<br/>

## OSI 7계층 & 라우팅 (6~12번)

<br/>

### Q6. OSI 7계층과 TCP/IP 4계층의 캡슐화 과정을 설명하세요.

**데이터 송신 시 캡슐화 (Encapsulation):**
```
Application Layer (L7):  "Hello" 
                         ↓
Presentation Layer (L6): [Encoding] "Hello"
                         ↓
Session Layer (L5):      [Session ID] + Data
                         ↓
Transport Layer (L4):    [TCP Header (Port)] + Segment
                         ↓
Network Layer (L3):      [IP Header (Src/Dst IP)] + Packet
                         ↓
Data Link Layer (L2):    [Ethernet Header + MAC] + Frame + [FCS]
                         ↓
Physical Layer (L1):     Bits (전기 신호)
```

**각 계층별 PDU (Protocol Data Unit):**
- **L7-L5 (Application/Presentation/Session)**: Data
- **L4 (Transport)**: Segment (TCP) / Datagram (UDP)
- **L3 (Network)**: Packet
- **L2 (Data Link)**: Frame
- **L1 (Physical)**: Bits

**TCP/IP 4계층 매핑:**
```
OSI 7계층                  TCP/IP 4계층
─────────────────────────────────────────
Application (7)    ┐
Presentation (6)   ├──→  Application Layer
Session (5)        ┘
                   
Transport (4)      ───→  Transport Layer (TCP/UDP)
                   
Network (3)        ───→  Internet Layer (IP, ICMP, ARP)
                   
Data Link (2)      ┐
Physical (1)       ┘──→  Network Interface Layer
```

**실제 HTTP 요청 예시:**
```
1. Application: HTTP GET /index.html
2. Transport: TCP Header (Src Port: 54321, Dst Port: 80, SEQ, ACK)
3. Network: IP Header (Src: 192.168.1.10, Dst: 93.184.216.34)
4. Data Link: Ethernet Header (Src MAC: aa:bb:cc:dd:ee:ff, Dst MAC: Gateway MAC)
5. Physical: 전기 신호로 전송
```

**디캡슐화 (Decapsulation):**
- 수신 측은 역순으로 각 계층의 헤더를 제거하며 데이터 추출

<br/>

### Q7. TCP 3-Way Handshake와 4-Way Handshake의 동작 원리와 상태 변화는?

**TCP 3-Way Handshake (연결 수립):**
```
Client (CLOSED)                         Server (LISTEN)
    |                                       |
    |--------- SYN (SEQ=100) -------------->| (SYN_SENT)
    |                                       | (SYN_RECEIVED)
    |<-- SYN-ACK (SEQ=200, ACK=101) --------|
    | (ESTABLISHED)                         |
    |--------- ACK (ACK=201) -------------->| (ESTABLISHED)
    |                                       |
    |========= Data Transfer ===============|
```

**상태 변화:**
- Client: `CLOSED → SYN_SENT → ESTABLISHED`
- Server: `LISTEN → SYN_RECEIVED → ESTABLISHED`

**TCP 4-Way Handshake (연결 종료):**
```
Client                                  Server
    |                                       |
    |--------- FIN (SEQ=300) -------------->| (FIN_WAIT_1)
    |                                       | (CLOSE_WAIT)
    |<-------- ACK (ACK=301) ---------------|
    | (FIN_WAIT_2)                          |
    |                                       |
    |<-------- FIN (SEQ=400) ---------------| (LAST_ACK)
    | (TIME_WAIT)                           |
    |--------- ACK (ACK=401) -------------->| (CLOSED)
    |                                       |
    | (2*MSL 대기 후 CLOSED)                |
```

**TIME_WAIT 상태 (2MSL):**
- **목적**: 지연된 패킷 처리, 마지막 ACK 재전송 대비
- **MSL (Maximum Segment Lifetime)**: 보통 30초~2분
- **문제**: 많은 연결 생성/종료 시 소켓 고갈
- **해결**: `SO_REUSEADDR`, Connection Pooling

**Half-Close:**
```
Client: shutdown(SHUT_WR) → 송신 종료, 수신 가능
Server: 데이터 계속 전송 가능
→ 양방향 독립적 종료 가능
```

**비정상 종료 (RST):**
```
RST 플래그: 즉시 연결 종료 (4-Way 없음)
사용 경우:
- 존재하지 않는 포트 접속
- 타임아웃
- 애플리케이션 강제 종료
```

<br/>

### Q8. BGP의 경로 선택 알고리즘과 AS-PATH 속성을 설명하세요.

**BGP Path Selection Process (13단계):**
```
1. Weight (Cisco 전용, 높을수록 우선)
2. Local Preference (AS 내부, 높을수록 우선)
3. Locally Originated (자체 생성 경로 우선)
4. AS-PATH Length (짧을수록 우선)
5. Origin Type (IGP > EGP > Incomplete)
6. MED (Multi-Exit Discriminator, 낮을수록 우선)
7. eBGP > iBGP
8. IGP Metric (낮을수록 우선)
9. Oldest Route (가장 오래된 경로)
10. Router ID (낮을수록 우선)
11. Cluster List Length (짧을수록 우선)
12. Neighbor IP (낮을수록 우선)
```

**AS-PATH 속성:**
```
AS-PATH: 65001 65002 65003
→ 패킷이 거쳐온 AS 번호 순서

목적:
1. 루프 방지 (자신의 AS 번호가 있으면 거부)
2. 경로 길이 계산
3. 라우팅 정책 적용 (특정 AS 경유 방지)
```

**AS-PATH Prepending (트래픽 제어):**
```
Normal:     AS-PATH: 65001
Prepended:  AS-PATH: 65001 65001 65001 (인위적으로 길게)
→ 다른 경로 선호하도록 유도
```

**BGP Communities:**
```
- NO_EXPORT (65535:65281): 다른 AS로 광고 금지
- NO_ADVERTISE (65535:65282): 다른 BGP 피어에 광고 금지
- Custom: 예) 100:10 (백업 경로)
```

**실무 예시 (AWS Direct Connect):**
```
AS-PATH Prepending으로 Primary/Secondary 링크 제어
Primary:   AS-PATH 64512
Secondary: AS-PATH 64512 64512 64512
→ Primary 장애 시 자동 Secondary 전환
```

**BGP Hijacking 방지:**
- **RPKI (Resource Public Key Infrastructure)**: AS와 IP 매핑 검증
- **Route Origin Validation (ROV)**: 유효한 AS만 prefix 광고 가능

<br/>

### Q9. OSPF의 Area 개념과 LSA 타입별 역할은?

**OSPF Area 계층 구조:**
```
                    Area 0 (Backbone)
                   [ABR]─────[ABR]
                    /           \
                   /             \
              Area 1           Area 2
           (Regular)         (Stub/NSSA)
```

**Area 타입:**
- **Backbone Area (Area 0)**: 모든 Area가 연결되는 중심
- **Regular Area**: 모든 LSA 타입 허용
- **Stub Area**: Type 4, 5 LSA 차단 (기본 경로로 대체)
- **Totally Stub Area**: Type 3, 4, 5 LSA 차단
- **NSSA (Not-So-Stubby Area)**: Type 5 대신 Type 7 사용 (재분배 허용)

**LSA (Link State Advertisement) 타입:**

**Type 1 (Router LSA):**
- 각 라우터가 자신의 링크 상태 광고
- 같은 Area 내에만 전파

**Type 2 (Network LSA):**
- DR (Designated Router)이 멀티액세스 네트워크 정보 광고
- Ethernet, Frame Relay 등

**Type 3 (Summary LSA):**
- ABR이 다른 Area의 네트워크 정보를 요약하여 광고
- Inter-Area 라우팅

**Type 4 (ASBR Summary LSA):**
- ABR이 ASBR (AS Boundary Router) 위치 광고
- Type 5 LSA 도달 경로

**Type 5 (External LSA):**
- ASBR이 외부 AS의 라우트 광고 (재분배)
- 전체 OSPF 도메인에 전파

**Type 7 (NSSA External LSA):**
- NSSA에서 사용하는 External LSA
- ABR이 Type 5로 변환하여 Backbone으로 전파

**OSPF 동작 흐름:**
```
1. Hello 패킷 교환 → Neighbor 발견
2. DR/BDR 선출 (멀티액세스 네트워크)
3. DBD (Database Description) 교환 → LSDB 동기화
4. LSR/LSU 교환 → 누락된 LSA 요청/전송
5. SPF (Dijkstra) 알고리즘 실행 → 최단 경로 계산
6. 라우팅 테이블 업데이트
```

**Area 설계 모범 사례:**
- Area당 라우터 50개 이하 권장
- ABR은 최대 3개 Area에만 연결
- Stub Area로 LSA 수 감소

<br/>

### Q10. NAT/PAT의 동작 원리와 NAT Traversal 기법은?

**NAT (Network Address Translation) 타입:**

**Static NAT (1:1):**
```
Private IP      Public IP
192.168.1.10 ←→ 203.0.113.5 (고정 매핑)
→ 서버 운영 시 사용 (웹서버, 메일서버)
```

**Dynamic NAT (N:M):**
```
Private Pool: 192.168.1.10~192.168.1.20
Public Pool:  203.0.113.5~203.0.113.10
→ 요청 시 동적 할당
```

**PAT (Port Address Translation, NAPT):**
```
Private                    Public
192.168.1.10:54321  ←→  203.0.113.5:10001
192.168.1.11:54322  ←→  203.0.113.5:10002
192.168.1.12:54323  ←→  203.0.113.5:10003
→ 하나의 Public IP로 수천 개의 내부 호스트 지원
```

**NAT Translation Table:**
```
| Inside Local   | Inside Global  | Outside Global | Outside Local  |
|----------------|----------------|----------------|----------------|
| 192.168.1.10:54321 | 203.0.113.5:10001 | 8.8.8.8:53 | 8.8.8.8:53 |
```

**NAT Traversal 문제:**
- P2P 애플리케이션 (VoIP, 게임, 화상회의) 연결 실패
- 내부 → 외부는 가능하지만 외부 → 내부 연결 불가

**NAT Traversal 기법:**

**1. STUN (Session Traversal Utilities for NAT):**
```
Client → STUN Server
STUN Server: "당신의 Public IP는 203.0.113.5:10001입니다"
→ Symmetric NAT에서는 실패
```

**2. TURN (Traversal Using Relays around NAT):**
```
Client A ← → TURN Server ← → Client B
→ 모든 트래픽이 중계 서버 경유 (대역폭 소모)
```

**3. ICE (Interactive Connectivity Establishment):**
```
1. STUN으로 Public IP 획득 시도
2. 실패 시 TURN으로 Fallback
3. 여러 Candidate 중 최적 경로 선택
→ WebRTC에서 사용
```

**4. UPnP (Universal Plug and Play):**
```
애플리케이션이 라우터에 포트 포워딩 자동 설정 요청
→ 보안 위험 (악성코드 악용 가능)
```

**5. Port Forwarding (Static):**
```
Router: 외부 80 → 192.168.1.10:80
       외부 443 → 192.168.1.10:443
→ 서버 운영 시 수동 설정
```

**NAT 한계:**
- End-to-End 원칙 위배
- IPsec ESP 모드 문제 (NAT-T로 해결)
- FTP Active 모드 실패 (ALG로 해결)

<br/>

### Q11. ARP Spoofing 공격 원리와 방어 방법은?

**ARP (Address Resolution Protocol) 동작:**
```
1. Host A: "192.168.1.1의 MAC 주소가 뭐지?" (Broadcast)
2. Gateway: "192.168.1.1은 00:11:22:33:44:55입니다" (Unicast)
3. Host A: ARP Cache에 저장
```

**ARP Cache Table:**
```
$ arp -a
192.168.1.1      00:11:22:33:44:55   dynamic
192.168.1.10     aa:bb:cc:dd:ee:ff   dynamic
```

**ARP Spoofing 공격 (중간자 공격):**
```
Normal:
Client ← → Gateway ← → Internet

Attack:
Client ← → Attacker ← → Gateway ← → Internet
           (트래픽 가로채기)

공격자가 위조된 ARP Reply 전송:
"192.168.1.1(Gateway)의 MAC은 [Attacker MAC]입니다"
→ Client의 ARP Cache 오염
→ 모든 트래픽이 공격자를 경유
```

**방어 방법:**

**1. Static ARP Entry:**
```bash
# Linux
arp -s 192.168.1.1 00:11:22:33:44:55

# Windows
arp -s 192.168.1.1 00-11-22-33-44-55
```
- 장점: ARP Spoofing 완전 차단
- 단점: 수동 관리 필요, MAC 변경 시 업데이트

**2. DAI (Dynamic ARP Inspection):**
```
Switch에서 ARP 패킷 검증:
- DHCP Snooping Database와 비교
- 유효한 ARP만 전달
- 신뢰할 수 있는 포트는 검증 생략
```

**3. ARP 모니터링 도구:**
```bash
# arpwatch (Linux)
arpwatch -i eth0
→ ARP 변경 감지 시 알림

# XArp (Windows)
→ GUI 기반 ARP 모니터링
```

**4. 네트워크 세그멘테이션:**
```
VLAN으로 브로드캐스트 도메인 분리
→ ARP Spoofing 영향 범위 축소
```

**5. Port Security (MAC 주소 제한):**
```cisco
switchport port-security maximum 2
switchport port-security violation restrict
switchport port-security mac-address sticky
```

**6. IPsec/VPN:**
- 암호화로 ARP Spoofing 무력화
- 공격자가 트래픽을 가로채도 복호화 불가

<br/>

### Q12. Hub & Spoke 네트워크와 Transit Gateway 아키텍처 비교는?

**기존 Hub & Spoke (VPN):**
```
        ┌─────────┐
        │  Hub DC │ (Central VPN Gateway)
        └────┬────┘
      ┌──────┼──────┐
      │      │      │
   ┌──▼──┐┌──▼──┐┌──▼──┐
   │Spoke││Spoke││Spoke│
   │  1  ││  2  ││  3  │
   └─────┘└─────┘└─────┘
```

**장점:**
- 중앙 집중식 보안 정책
- 관리 단순화

**단점:**
- Hub 장애 시 전체 통신 불가 (SPOF)
- Hub 병목 현상
- Spoke 간 통신은 Hub 경유 (2배 홉)

**AWS Transit Gateway 아키텍처:**
```
         ┌─────────────────┐
         │ Transit Gateway │ (Managed Service)
         └────────┬────────┘
      ┌───────────┼───────────┐
      │           │           │
   ┌──▼──┐     ┌──▼──┐     ┌──▼──┐
   │ VPC │     │ VPC │     │ VPC │
   │  A  │     │  B  │     │  C  │
   └─────┘     └─────┘     └─────┘
      │           │           │
   ┌──▼──┐     ┌──▼──┐     ┌──▼──┐
   │ DX  │     │ VPN │     │ VPC │
   └─────┘     └─────┘     │  D  │
                           └─────┘
```

**Transit Gateway 장점:**

**1. 고가용성:**
- Multi-AZ 자동 배포
- 리전 내 99.95% SLA

**2. 확장성:**
- VPC당 최대 5,000개 연결
- 50 Gbps 처리량

**3. 라우팅 테이블 분리:**
```
Route Table 1 (Production):
  VPC-Prod-A ↔ VPC-Prod-B

Route Table 2 (Development):
  VPC-Dev-A ↔ VPC-Dev-B

→ Isolation between environments
```

**4. Transit Gateway Peering:**
```
Region A TGW ← → Region B TGW
→ Cross-Region VPC 통신
```

**5. Centralized Egress:**
```
All VPCs → Transit Gateway → Egress VPC (NAT Gateway, Firewall)
→ 중앙 집중식 인터넷 출구
```

**비용 비교:**
```
Hub & Spoke (VPN):
- VPN 연결당 $0.05/hour * N개
- 데이터 전송 비용

Transit Gateway:
- Attachment당 $0.05/hour * N개
- 데이터 처리 $0.02/GB
→ 10개 이상 VPC 연결 시 Transit Gateway가 경제적
```

**마이그레이션 전략:**
```
1. Transit Gateway 생성
2. VPC Attachment 추가 (기존 VPN 유지)
3. 라우팅 테이블 점진적 전환
4. 검증 후 기존 VPN 제거
```

> **💡 용어 설명**: 
> - OSI 7계층 및 라우팅 관련 질문들(Q6-Q12)에서 사용된 용어들(TCP Handshake, BGP AS-PATH, OSPF LSA, NAT/PAT, ARP Spoofing, Transit Gateway 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > OSI 7계층 & TCP/IP 4계층](#osi-7계층--tcpip-4계층)** 및 **[라우팅 & 네트워크 아키텍처](#라우팅--네트워크-아키텍처)** 섹션을 참고하세요.

<br/>

## DNS & 보안 (13~18번)

<br/>

### Q13. DNS 해석 과정과 Recursive vs Iterative Query 차이는?

**전체 DNS 해석 과정:**
```
1. Client: "www.example.com의 IP 주소는?"
   ↓
2. Local DNS Cache 확인 (/etc/hosts, 브라우저 캐시)
   ↓ (캐시 미스)
3. Recursive DNS 서버 (ISP DNS, 8.8.8.8)
   ↓
4. Root DNS 서버 → ".com TLD DNS 서버 위치는 192.5.6.30"
   ↓
5. TLD DNS 서버 → "example.com의 권한 DNS는 ns1.example.com"
   ↓
6. Authoritative DNS → "www.example.com은 93.184.216.34"
   ↓
7. 응답 캐싱 (TTL 동안 유효)
   ↓
8. Client: TCP 연결 (93.184.216.34:80)
```

**Recursive Query (재귀 질의):**
```
Client → Recursive DNS: "www.example.com 주소 알려줘"
Recursive DNS: "알았어, 내가 다 찾아서 최종 답을 줄게"

Recursive DNS → Root
Recursive DNS → TLD
Recursive DNS → Authoritative
Recursive DNS → Client: "93.184.216.34야!"
```
- 클라이언트는 한 번만 요청
- Recursive DNS가 모든 작업 수행
- ISP DNS, Public DNS (8.8.8.8, 1.1.1.1)가 이 방식 사용

**Iterative Query (반복 질의):**
```
Client → Root DNS: "www.example.com 주소는?"
Root DNS → Client: "모르겠고, .com TLD는 192.5.6.30에 물어봐"

Client → TLD DNS: "www.example.com 주소는?"
TLD DNS → Client: "모르겠고, ns1.example.com(203.0.113.1)에 물어봐"

Client → Authoritative DNS: "www.example.com 주소는?"
Authoritative DNS → Client: "93.184.216.34야!"
```
- 클라이언트가 여러 번 요청
- 각 DNS 서버는 참조 정보만 제공
- Recursive DNS 서버가 Root/TLD 조회 시 사용

**실무에서:**
```
End User → Recursive DNS: Recursive Query
Recursive DNS → Root/TLD/Authoritative: Iterative Query
```

<br/>

### Q14. DNS 캐시 포이즈닝 공격과 DNSSEC 동작 원리는?

**DNS Cache Poisoning (Kaminsky Attack):**
```
정상 흐름:
Client → Recursive DNS: "bank.com은?"
Recursive DNS → Authoritative DNS
Authoritative DNS → Recursive DNS: "1.2.3.4"

공격 흐름:
Attacker: Recursive DNS에 대량 쿼리 발송 (xyz123.bank.com)
Attacker: 위조된 응답 전송 (bank.com → Attacker IP)
Recursive DNS: 위조 응답 먼저 도착 → 캐시 오염
→ 모든 사용자가 공격자 사이트로 유도 (피싱)
```

**공격 조건:**
- DNS Query ID 맞춰야 함 (16-bit, 65536 가지)
- Source Port 맞춰야 함 (랜덤화로 방어)
- TTL 만료 전 공격 성공 필요

**방어 방법:**

**1. Source Port Randomization:**
```
기존: 고정 포트 53
개선: 랜덤 포트 (10000~65535)
→ 예측 난이도 증가 (16-bit * 16-bit = 2^32)
```

**2. DNSSEC (DNS Security Extensions):**

**DNSSEC 동작 원리:**
```
Zone Signing:
example.com Zone
  ├─ RRSIG (Resource Record Signature)
  ├─ DNSKEY (Public Key)
  └─ DS (Delegation Signer) → 상위 TLD에 등록

검증 과정:
1. Client: "www.example.com A 레코드 + RRSIG 요청"
2. Authoritative DNS: A 레코드 + RRSIG 반환
3. Client: DNSKEY로 RRSIG 검증
4. DNSKEY가 신뢰할 수 있는지 DS 레코드로 확인
5. 신뢰 체인: Root → TLD → example.com
```

**DNSSEC 레코드 타입:**
- **RRSIG**: 디지털 서명 (Zone의 Private Key로 서명)
- **DNSKEY**: 공개키
- **DS (Delegation Signer)**: 하위 Zone의 DNSKEY 해시 (상위 Zone에 저장)
- **NSEC/NSEC3**: 존재하지 않는 도메인 증명 (NXDOMAIN 검증)

**DNSSEC 한계:**
- 암호화 X, 무결성만 보장 (DoH/DoT로 암호화)
- 배포 복잡도 높음
- Zone Walking 가능 (NSEC3로 완화)

**3. DNS over HTTPS (DoH) / DNS over TLS (DoT):**
```
DoH: HTTPS (443) 포트로 DNS 쿼리 암호화
DoT: TLS (853) 포트로 DNS 쿼리 암호화
→ ISP의 DNS 스니핑 방지
```

<br/>

### Q15. DNS 로드밸런싱 기법과 GeoDNS 동작 원리는?

**DNS Round Robin:**
```
DNS Query: www.example.com

Response:
www.example.com  300  IN  A  1.2.3.4
www.example.com  300  IN  A  1.2.3.5
www.example.com  300  IN  A  1.2.3.6

→ 클라이언트는 첫 번째 IP 선택 (순서는 로테이션)
```

**장점:**
- 구현 간단
- 추가 비용 없음

**단점:**
- Health Check 없음 (장애 서버도 반환)
- 클라이언트 캐싱으로 불균등 분산
- TTL 동안 트래픽 변경 불가

**Weighted Round Robin (AWS Route 53):**
```
www.example.com  A  1.2.3.4  Weight=70
www.example.com  A  1.2.3.5  Weight=30

→ 70:30 비율로 트래픽 분산
→ Blue-Green 배포, Canary 배포 가능
```

**GeoDNS (Geo-Location Routing):**
```
Query from Korea:
www.example.com → Seoul Region (ap-northeast-2)

Query from USA:
www.example.com → Virginia Region (us-east-1)

Query from Europe:
www.example.com → Ireland Region (eu-west-1)
```

**동작 원리:**
```
1. DNS 서버가 클라이언트 IP의 GeoIP Database 조회
2. 국가/대륙 정보 추출
3. 가장 가까운 리전의 IP 반환
4. 레이턴시 감소 + 규제 준수 (GDPR)
```

**Latency-Based Routing (AWS Route 53):**
```
실제 네트워크 레이턴시 측정
→ 가장 낮은 레이턴시 엔드포인트 반환

us-east-1: 150ms
ap-northeast-2: 50ms
→ Seoul IP 반환 (GeoDNS보다 정확)
```

**Failover Routing:**
```
Primary: Health Check OK → Primary IP 반환
Primary: Health Check Failed → Secondary IP 반환

Health Check:
- HTTP/HTTPS Endpoint 상태 확인 (200 OK)
- TCP 연결 확인
- String Matching (응답 본문 검증)
- CloudWatch Alarm 연동
```

**Multi-Value Answer:**
```
Health Check가 통과한 IP만 최대 8개 반환
www.example.com  A  1.2.3.4 (Healthy)
www.example.com  A  1.2.3.5 (Healthy)
www.example.com  A  1.2.3.6 (Unhealthy) → 제외

→ 클라이언트가 재시도 시 다른 IP 선택
```

**실무 설정 예시 (Route 53):**
```
1. GeoDNS: 대륙별 리전 분리
2. Latency-Based: 리전 내 최적 AZ 선택
3. Weighted: Blue-Green 배포 (90:10 → 50:50 → 0:100)
4. Failover: DR(Disaster Recovery) 사이트 자동 전환
```

<br/>

### Q16. Reverse Proxy의 성능 최적화와 캐싱 전략은?

**Nginx Reverse Proxy 최적화:**

**1. Connection Pooling (Upstream Keepalive):**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    
    keepalive 32;  # 최대 32개 연결 유지
    keepalive_requests 100;  # 연결당 100개 요청 처리
    keepalive_timeout 60s;  # 60초 유휴 시 종료
}

server {
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;  # HTTP/1.1 필수
        proxy_set_header Connection "";  # Connection 헤더 제거
    }
}
```
→ TCP Handshake 오버헤드 제거 (3-Way Handshake 생략)

**2. HTTP/2 to HTTP/1.1 Conversion:**
```nginx
server {
    listen 443 ssl http2;  # 클라이언트는 HTTP/2
    
    location / {
        proxy_pass http://backend;  # 백엔드는 HTTP/1.1
        proxy_http_version 1.1;
    }
}
```
→ 클라이언트 Multiplexing 이점 + 백엔드 호환성

**3. Gzip Compression:**
```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;  # 1KB 이상만 압축
gzip_comp_level 6;  # 압축 레벨 (1~9, 높을수록 CPU 사용)
gzip_types text/plain text/css application/json application/javascript;
gzip_proxied any;  # 프록시 응답도 압축
```
→ 대역폭 70~80% 절감 (텍스트 기반 콘텐츠)

**4. Caching 전략:**

**Static Content Caching:**
```nginx
proxy_cache_path /var/cache/nginx 
    levels=1:2 
    keys_zone=static_cache:10m 
    max_size=1g 
    inactive=60m;

server {
    location ~* \.(jpg|jpeg|png|gif|css|js)$ {
        proxy_cache static_cache;
        proxy_cache_valid 200 1h;
        proxy_cache_valid 404 1m;
        proxy_cache_key $scheme$proxy_host$request_uri;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

**Cache Bypass:**
```nginx
location / {
    proxy_cache static_cache;
    proxy_cache_bypass $http_pragma $http_authorization;
    proxy_no_cache $cookie_nocache;
    
    # 관리자는 캐시 우회
    if ($http_user_agent ~* "AdminBot") {
        set $bypass 1;
    }
    proxy_cache_bypass $bypass;
}
```

**Microcaching (Dynamic Content):**
```nginx
location / {
    proxy_cache dynamic_cache;
    proxy_cache_valid 200 1s;  # 1초만 캐싱
    proxy_cache_lock on;  # 동시 요청 시 하나만 upstream 전달
    proxy_cache_lock_timeout 5s;
    proxy_cache_use_stale updating;  # 갱신 중에는 stale 캐시 제공
}
```
→ Thundering Herd 방지 (동시 요청 폭주)

**5. Load Balancing 고급 기법:**

**Least Connections:**
```nginx
upstream backend {
    least_conn;  # 연결 수 가장 적은 서버 선택
    server backend1.example.com;
    server backend2.example.com;
}
```

**IP Hash (Session Affinity):**
```nginx
upstream backend {
    ip_hash;  # 클라이언트 IP 기반 해싱
    server backend1.example.com;
    server backend2.example.com;
}
```

**Health Check (Nginx Plus):**
```nginx
upstream backend {
    server backend1.example.com;
    server backend2.example.com;
    
    health_check interval=5s fails=3 passes=2;
    # 5초마다 체크, 3번 실패 시 제외, 2번 성공 시 복구
}
```

**6. Rate Limiting:**
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

location /api/ {
    limit_req zone=api_limit burst=20 nodelay;
    # 초당 10 요청, burst 20까지 허용
    
    error_page 429 /rate_limit.html;
}
```

**7. SSL Termination:**
```nginx
server {
    listen 443 ssl http2;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_stapling on;
    ssl_stapling_verify on;
    
    location / {
        proxy_pass http://backend;  # 백엔드는 HTTP
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
→ SSL 오프로딩으로 백엔드 CPU 부하 감소

<br/>

### Q17. Service Mesh의 Traffic Management와 Circuit Breaker 패턴은?

**Istio Traffic Management:**

**1. Virtual Service (라우팅 규칙):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2  # jason 사용자는 v2로
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90  # 90% → v1
    - destination:
        host: reviews
        subset: v2
      weight: 10  # 10% → v2 (Canary)
```

**2. Destination Rule (서브셋 정의):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 2
    loadBalancer:
      consistentHash:
        httpCookie:
          name: user
          ttl: 0s  # Session Affinity
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

**3. Circuit Breaker 패턴:**

**동작 원리:**
```
Closed (정상) → Open (장애 감지) → Half-Open (복구 시도) → Closed

Closed:
  요청 정상 처리
  오류율 모니터링

Open:
  즉시 실패 응답 (Fail Fast)
  업스트림 호출 차단
  타임아웃까지 대기

Half-Open:
  일부 요청만 허용
  성공 시 Closed로 전환
  실패 시 다시 Open
```

**Istio Circuit Breaker 설정:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews-cb
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 1
        http2MaxRequests: 100
        maxRequestsPerConnection: 1
    outlierDetection:  # Circuit Breaker
      consecutiveErrors: 5  # 5번 연속 실패 시
      interval: 30s  # 30초 간격으로 체크
      baseEjectionTime: 30s  # 30초 동안 제외
      maxEjectionPercent: 50  # 최대 50% Pod만 제외
      minHealthPercent: 25  # 최소 25% Pod는 유지
```

**4. Retry & Timeout:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - route:
    - destination:
        host: ratings
    timeout: 5s  # 전체 타임아웃
    retries:
      attempts: 3  # 최대 3번 재시도
      perTryTimeout: 2s  # 시도당 2초
      retryOn: 5xx,reset,connect-failure,refused-stream
```

**5. Fault Injection (카오스 엔지니어링):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - fault:
      delay:
        percentage:
          value: 0.1  # 10% 요청에
        fixedDelay: 5s  # 5초 지연 주입
      abort:
        percentage:
          value: 0.1  # 10% 요청에
        httpStatus: 500  # 500 오류 주입
    route:
    - destination:
        host: ratings
```

**6. mTLS (상호 TLS 인증):**
```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT  # 모든 통신 mTLS 강제
```

**성능 모니터링:**
```
Istio Metrics (Prometheus):
- istio_requests_total: 요청 수
- istio_request_duration_milliseconds: 레이턴시
- istio_request_bytes: 요청 크기
- istio_response_bytes: 응답 크기

Kiali Dashboard:
- 서비스 토폴로지 시각화
- 트래픽 흐름 추적
- Circuit Breaker 상태 모니터링
```

<br/>

### Q18. IPsec VPN vs SSL/TLS VPN의 실무 선택 기준은?

**IPsec VPN (Site-to-Site):**

**OSI 계층:**
```
IPsec은 OSI 3계층(네트워크 계층)에서 작동
→ IP 패킷 레벨에서 암호화
→ 상위 계층(TCP/UDP 등) 모든 프로토콜 투명하게 지원
```

**아키텍처:**
```
On-Premise DC ← IPsec Tunnel → AWS VPC
       ┌───────────┐            ┌───────────┐
       │  Router   │──────────  VGW/TGW   │
       │  (ASA)    │   IPsec    │  (AWS)    │
       └───────────┘            └───────────┘
         |                          |
    Private Subnet            Private Subnet
```

**설정 (AWS Site-to-Site VPN):**
```
1. Customer Gateway (CGW): On-Premise 공인 IP
2. Virtual Private Gateway (VGW) 또는 Transit Gateway
3. VPN Connection 생성:
   - IKEv2 (Internet Key Exchange)
   - AES-256-GCM 암호화
   - SHA-256 해싱
   - DH Group 14 이상
4. BGP 라우팅 (동적) 또는 Static 라우팅
5. Tunnel 이중화 (HA)
```

**IPsec 동작 방식:**
```
Transport Mode (전송 모드):
[IP Header | IPsec Header | Encrypted Payload]
→ IP 헤더는 평문, 페이로드만 암호화
→ Host-to-Host 통신에 사용

Tunnel Mode (터널 모드):
[New IP Header | IPsec Header | Encrypted [Original IP Header | Payload]]
→ 원본 IP 패킷 전체를 암호화 후 새로운 IP 헤더로 캡슐화
→ Site-to-Site VPN에 사용 (가장 일반적)
```

**장점:**
- **네트워크 레벨 투명성**: 모든 프로토콜 지원 (TCP, UDP, ICMP, GRE 등)
- **고성능**: 하드웨어 가속 지원 (ASA, Fortinet 등)
- **Site-to-Site 연결 최적**: 두 네트워크를 하나처럼 연결
- **라우팅 통합**: BGP로 동적 라우팅 가능

**단점:**
- **설정 복잡도 높음**: Phase 1/2 협상, 암호화 스위트 매칭 필요
- **NAT Traversal 문제**: NAT 환경에서 ESP 패킷 처리 어려움 (NAT-T로 해결)
- **클라이언트 소프트웨어 필요**: 원격 사용자용 IPsec 클라이언트 설치 필수
- **방화벽 친화적이지 않음**: UDP 500, 4500 포트 및 ESP(Protocol 50) 허용 필요

**SSL/TLS VPN (Remote Access):**

**OSI 계층:**
```
SSL/TLS는 OSI 5~6계층(세션 계층 ~ 표현 계층)에서 작동
→ 애플리케이션 데이터를 암호화
→ TCP 기반 (443 포트 사용)
→ HTTP, RDP, SSH 등 특정 애플리케이션 터널링
```

**아키텍처:**
```
Remote User (Laptop) ← SSL VPN → Corporate Network
       ┌─────────┐                 ┌───────────┐
       │ Browser │────HTTPS────────│ SSL VPN   │
       │(443 Port)│                │ Gateway   │
       └─────────┘                 └───────────┘
                                        |
                                   Internal Apps
```

**SSL VPN 동작 방식:**
```
1. 클라이언트가 HTTPS(443)로 SSL VPN Gateway 접속
2. TLS Handshake (인증서 검증, 세션 키 교환)
3. 두 가지 모드:

Portal Mode (Web-Based):
- 웹 브라우저만으로 접속
- HTML5/JavaScript로 애플리케이션 렌더링
- RDP, SSH 웹 클라이언트 제공
- 제한적 기능 (파일 전송, 특정 앱만)

Tunnel Mode (Full VPN):
- 경량 클라이언트 설치 (OpenVPN, Pulse Secure)
- 가상 네트워크 어댑터 생성 (tun0)
- 모든 트래픽 터널링 또는 Split Tunnel
- IPsec과 유사한 경험
```

**설정 (OpenVPN):**
```
1. CA 인증서 생성
2. 서버 인증서 발급
3. 클라이언트 인증서 발급
4. OpenVPN 서버 설정:
   proto tcp        # TCP 사용 (방화벽 친화적)
   port 443         # HTTPS 포트 (443)
   dev tun          # 터널 인터페이스
   cipher AES-256-CBC
   auth SHA256
   comp-lzo         # 압축
5. 클라이언트 프로파일 배포 (.ovpn)
```

**장점:**
- **웹 기반 접근**: 브라우저만으로 가능 (Portal Mode)
- **NAT/Firewall 친화적**: HTTPS(443) 포트로 거의 모든 방화벽 통과
- **세밀한 접근 제어**: URL 기반, 애플리케이션별 권한 부여
- **설정 간단**: 사용자 경험 우수, 클릭 몇 번으로 연결
- **Zero Trust 통합**: Identity-Aware Proxy와 연동 용이

**단점:**
- **애플리케이션 레벨 제한**: Portal Mode는 일부 프로토콜만 지원 (UDP 제한)
- **성능 오버헤드**: TLS Handshake + TCP 캡슐화 (TCP over TCP 문제)
- **Tunnel Mode 한계**: IPsec보다 처리량 낮음 (소프트웨어 암호화)

**계층별 차이 요약:**
```
OSI 계층 관점:

IPsec (Layer 3 - Network):
┌─────────────────────────────────┐
│ Application (7)                 │
│ Presentation (6)                │
│ Session (5)                     │
│ Transport (4) - TCP/UDP         │ ← 모두 암호화됨
│ Network (3) - IP [IPsec 작동]  │ ← IP 패킷 암호화
│ Data Link (2)                   │
│ Physical (1)                    │
└─────────────────────────────────┘

SSL/TLS (Layer 5-6 - Session/Presentation):
┌─────────────────────────────────┐
│ Application (7) - HTTPS         │ ← 애플리케이션 데이터 암호화
│ Presentation (6) [TLS 작동]    │ ← SSL/TLS 암호화
│ Session (5) [TLS 작동]         │ ← 세션 관리
│ Transport (4) - TCP             │ ← TCP는 평문 (헤더만)
│ Network (3) - IP                │ ← IP는 평문
│ Data Link (2)                   │
│ Physical (1)                    │
└─────────────────────────────────┘
```

**실무 선택 기준:**

| 요구사항                   | IPsec VPN        | SSL/TLS VPN        |
|----------------------------|------------------|--------------------|
| Site-to-Site 연결          | ✅ 최적          | ❌ 비권장          |
| 원격 사용자 (BYOD)         | ❌ 복잡          | ✅ 최적            |
| 모든 프로토콜 지원         | ✅ 지원          | ⚠️ 제한적          |
| NAT/Firewall 통과          | ⚠️ NAT-T 필요    | ✅ 쉬움 (443)      |
| 성능 (Throughput)          | ✅ 높음          | ⚠️ 중간            |
| 설정 복잡도                | ⚠️ 높음          | ✅ 낮음            |
| 접근 제어 세밀도           | ⚠️ IP 기반       | ✅ 앱 레벨         |
| 비용                       | ⚠️ 하드웨어 필요 | ✅ 소프트웨어      |

**하이브리드 접근:**
```
IPsec VPN: 본사 ↔ AWS (Site-to-Site)
SSL VPN:   재택근무자 → AWS (Remote Access)

AWS Client VPN (Managed SSL VPN):
- OpenVPN 기반
- Active Directory 통합
- 자동 스케일링
- CloudWatch 모니터링
```

**AWS Direct Connect + VPN:**
```
Primary:   Direct Connect (전용선, 암호화 X)
Secondary: IPsec VPN over Internet (백업, 암호화 O)

→ 고성능 + 고가용성 + 보안
```

> **💡 용어 설명**: 
> - DNS 및 보안 관련 질문들(Q13-Q18)에서 사용된 용어들(DNS Recursive/Iterative Query, DNSSEC, GeoDNS, Reverse Proxy Caching, Circuit Breaker, IPsec/SSL VPN 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > DNS](#dns-domain-name-system)**, **[프록시 & 로드밸런싱](#프록시--로드밸런싱)**, **[보안 & 암호화](#보안--암호화)** 섹션을 참고하세요.

<br/>

## 패킷 분석 & 트러블슈팅 (19~25번)

<br/>

### Q19. Ethernet Frame, IP Packet, TCP Segment의 헤더 구조를 설명하고 실제 패킷 분석 방법은?

**계층별 캡슐화 구조:**
```
┌─────────────────────────────────────────────────────────┐
│ Ethernet Frame (Layer 2)                                │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ IP Packet (Layer 3)                                 │ │
│ │ ┌─────────────────────────────────────────────────┐ │ │
│ │ │ TCP Segment (Layer 4)                           │ │ │
│ │ │ ┌─────────────────────────────────────────────┐ │ │ │
│ │ │ │ Application Data (Layer 7)                  │ │ │ │
│ │ │ └─────────────────────────────────────────────┘ │ │ │
│ │ └─────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

**Ethernet Frame 구조 (총 최소 64 bytes ~ 최대 1518 bytes):**
```
┌──────────┬─────┬──────────┬──────────┬──────┬─────────┬─────┐
│ Preamble │ SFD │ Dst MAC  │ Src MAC  │ Type │ Payload │ FCS │
│ 7 bytes  │1 byte│ 6 bytes │ 6 bytes  │2 bytes│46-1500 │4 bytes│
└──────────┴─────┴──────────┴──────────┴──────┴─────────┴─────┘

Preamble: 10101010... (동기화 신호)
SFD:      10101011 (Start Frame Delimiter)
Dst MAC:  목적지 MAC 주소 (예: aa:bb:cc:dd:ee:ff)
Src MAC:  출발지 MAC 주소
Type:     0x0800 (IPv4), 0x0806 (ARP), 0x86DD (IPv6)
Payload:  상위 계층 데이터 (최소 46 bytes - 패딩 포함)
FCS:      CRC-32 오류 검출 (Frame Check Sequence)
```

**IP Packet 구조 (IPv4, 최소 20 bytes):**
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
┌───────┬───────┬───────────────┬───────────────────────────────┐
│Version│  IHL  │   TOS/DSCP    │         Total Length          │
│ (4)   │ (4)   │   (8 bits)    │         (16 bits)             │
├───────────────────────────────┼───┬───────────────────────────┤
│        Identification         │Flg│    Fragment Offset        │
│         (16 bits)             │(3)│       (13 bits)           │
├───────────────┬───────────────┼───────────────────────────────┤
│      TTL      │   Protocol    │      Header Checksum          │
│   (8 bits)    │   (8 bits)    │         (16 bits)             │
├───────────────┴───────────────┴───────────────────────────────┤
│                    Source IP Address                          │
│                      (32 bits)                                │
├───────────────────────────────────────────────────────────────┤
│                 Destination IP Address                        │
│                      (32 bits)                                │
├───────────────────────────────────────────────────────────────┤
│                Options (if IHL > 5)                           │
└───────────────────────────────────────────────────────────────┘

Version:    4 (IPv4)
IHL:        Header Length (5 = 20 bytes, 최대 15 = 60 bytes)
TOS/DSCP:   Quality of Service (우선순위)
Total Len:  헤더 + 데이터 전체 길이
ID:         단편화 시 패킷 식별
Flags:      bit 0: Reserved (0)
            bit 1: DF (Don't Fragment)
            bit 2: MF (More Fragments)
TTL:        패킷 수명 (홉마다 1 감소, 0이 되면 폐기)
Protocol:   6 (TCP), 17 (UDP), 1 (ICMP)
Checksum:   IP 헤더 오류 검출
```

**TCP Segment 구조 (최소 20 bytes):**
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
┌───────────────────────────────┬───────────────────────────────┐
│         Source Port           │      Destination Port         │
│         (16 bits)             │         (16 bits)             │
├───────────────────────────────┴───────────────────────────────┤
│                      Sequence Number                          │
│                        (32 bits)                              │
├───────────────────────────────────────────────────────────────┤
│                  Acknowledgment Number                        │
│                        (32 bits)                              │
├───────┬───────┬─┬─┬─┬─┬─┬─┬─┬─┬───────────────────────────────┤
│ Offset│ Res.  │C│E│U│A│P│R│S│F│        Window Size            │
│ (4)   │ (3)   │W│C│R│C│S│S│Y│I│         (16 bits)             │
│       │       │R│E│G│K│H│T│N│N│                               │
├───────┴───────┴─┴─┴─┴─┴─┴─┴─┴─┴───────────────────────────────┤
│           Checksum            │      Urgent Pointer           │
│         (16 bits)             │         (16 bits)             │
├───────────────────────────────┴───────────────────────────────┤
│                    Options (if Offset > 5)                    │
│                       (variable)                              │
└───────────────────────────────────────────────────────────────┘

Seq Number:   데이터의 첫 바이트 위치
Ack Number:   다음에 받을 데이터의 위치
Flags:
  - CWR (Congestion Window Reduced): 혼잡 윈도우 감소
  - ECE (ECN-Echo): 혼잡 알림
  - URG (Urgent): 긴급 데이터
  - ACK (Acknowledgment): 확인 응답
  - PSH (Push): 즉시 전달
  - RST (Reset): 연결 강제 종료
  - SYN (Synchronize): 연결 시작
  - FIN (Finish): 연결 종료
Window Size: 수신 버퍼 크기 (Flow Control)
```

**실제 패킷 분석 (tcpdump):**
```bash
# HTTP GET 요청 캡처
sudo tcpdump -i eth0 -nn -X 'tcp port 80 and host example.com'

출력:
14:30:15.123456 IP 192.168.1.10.54321 > 93.184.216.34.80: Flags [S], seq 1234567890
        0x0000:  4500 003c 1c46 4000 4006 b1e6 c0a8 010a  E..<.F@.@.......
        0x0010:  5db8 d822 d431 0050 499d 162a 0000 0000  ]..".1.PI..*....
        0x0020:  a002 7210 e32d 0000 0204 05b4 0402 080a  ..r..-..........
        
분석:
0x4500: Version=4, IHL=5, TOS=00
0x003c: Total Length = 60 bytes
0x1c46: Identification
0x4000: Flags=DF (Don't Fragment)
0x40:   TTL = 64
0x06:   Protocol = TCP (6)
0xc0a8010a: Source IP = 192.168.1.10
0x5db8d822: Dest IP = 93.184.216.34
0xd431: Source Port = 54321
0x0050: Dest Port = 80
0xa002: Flags = SYN, Window Size = 7210
```

**Wireshark 디스플레이 필터:**
```
TCP 3-Way Handshake:
tcp.flags.syn==1 && tcp.flags.ack==0    # SYN
tcp.flags.syn==1 && tcp.flags.ack==1    # SYN-ACK
tcp.flags.syn==0 && tcp.flags.ack==1 && tcp.seq==1  # ACK

HTTP 요청:
http.request.method == "GET"
http.response.code == 200

재전송 패킷:
tcp.analysis.retransmission

느린 응답:
tcp.time_delta > 0.1

패킷 손실:
tcp.analysis.lost_segment
```

<br/>

### Q20. MTU/MSS 불일치로 인한 패킷 단편화 문제와 PMTUD 동작 원리는?

**MTU vs MSS:**
```
MTU (Maximum Transmission Unit):
┌─────────────────────────────────────────────┐
│ Ethernet Header (14) │ IP Packet (1500) │ FCS (4) │
└─────────────────────────────────────────────┘
                        ↑
                   MTU = 1500 bytes

MSS (Maximum Segment Size):
┌──────────────────────────────────────────────────────┐
│ IP Header (20) │ TCP Header (20) │ TCP Data (1460) │
└──────────────────────────────────────────────────────┘
                                    ↑
                               MSS = 1460 bytes

공식: MSS = MTU - IP Header(20) - TCP Header(20)
```

**일반적인 MTU 값:**
```
Ethernet:           1500 bytes
802.1Q VLAN:        1504 bytes (VLAN tag 4 bytes)
PPPoE:              1492 bytes (PPPoE header 8 bytes)
VPN (IPsec):        1400 bytes (암호화 오버헤드 약 100 bytes)
GRE Tunnel:         1476 bytes (GRE header 24 bytes)
VXLAN:              1450 bytes (VXLAN header 50 bytes)
Jumbo Frame:        9000 bytes (데이터센터)
```

**패킷 단편화 문제:**
```
시나리오: Client MTU=1500, 중간 경로 MTU=1400

Client → Router1 (MTU 1500) → Router2 (MTU 1400) → Server

1. Client: 1500 bytes 패킷 전송
2. Router2: MTU 초과, 단편화 필요
   
DF Flag = 0 (단편화 허용):
   Original: [IP Header | 1480 bytes data]
   Fragment1: [IP Header | 1380 bytes | MF=1]
   Fragment2: [IP Header | 100 bytes | MF=0]
   
DF Flag = 1 (단편화 금지):
   Router2: ICMP "Fragmentation Needed" 전송
   패킷 폐기
```

**PMTUD (Path MTU Discovery) 동작:**
```
1. Client: DF 플래그 설정하여 1500 bytes 패킷 전송
   
2. MTU 1400 라우터 도달:
   → ICMP Type 3 Code 4 (Fragmentation Needed and DF set) 응답
   → Next-Hop MTU: 1400
   
3. Client: MTU를 1400으로 조정
   → 1400 bytes 패킷 재전송
   
4. 경로상 모든 구간 통과 성공
   → Path MTU = 1400 확정
   
5. TCP Connection에 MSS 조정:
   MSS = 1400 - 20(IP) - 20(TCP) = 1360 bytes
```

**PMTUD 실습:**
```bash
# Ping으로 MTU 테스트
ping -M do -s 1472 8.8.8.8
# -M do: DF 플래그 설정
# -s 1472: 1472 bytes 데이터 (1500 - 20 IP - 8 ICMP)

성공: 1472 bytes 전송 가능 → MTU 1500
실패: ICMP "Frag needed" → MTU < 1500

# Binary Search로 Path MTU 찾기
ping -M do -s 1400 8.8.8.8  # 성공
ping -M do -s 1450 8.8.8.8  # 성공
ping -M do -s 1470 8.8.8.8  # 실패
ping -M do -s 1460 8.8.8.8  # 성공
→ Path MTU = 1488 (1460 + 20 IP + 8 ICMP)
```

**PMTUD Black Hole 문제:**
```
문제: 방화벽이 ICMP "Fragmentation Needed" 차단
      
Client ─── Router (MTU 1400, ICMP 차단) ─── Server
  │                                           │
  └──── 1500 bytes (DF=1) ────X (폐기)       │
  │                                           │
  └──── ICMP 응답 기다림 ────X (타임아웃)    │
  │                                           │
  └──── 재전송 ────X (반복)                  │

결과: 연결 불가 또는 극도로 느림
```

**해결 방법:**

**1. TCP MSS Clamping (권장):**
```bash
# iptables로 MSS 강제 조정
iptables -A FORWARD -p tcp --tcp-flags SYN,RST SYN \
         -j TCPMSS --set-mss 1360

# Cisco 라우터
interface GigabitEthernet0/0
 ip tcp adjust-mss 1360

원리:
SYN 패킷의 MSS 옵션을 강제로 낮춤
→ 양쪽 모두 작은 세그먼트 사용
→ 단편화 발생 안 함
```

**2. MTU 수동 조정:**
```bash
# Linux
ip link set dev eth0 mtu 1400

# Windows
netsh interface ipv4 set subinterface "Ethernet" mtu=1400

# 영구 설정 (Linux /etc/network/interfaces)
auto eth0
iface eth0 inet dhcp
    mtu 1400
```

**3. PLPMTUD (Packetization Layer PMTUD):**
```
TCP의 자체 PMTUD (RFC 4821):
- ICMP에 의존하지 않음
- Probe 패킷으로 MTU 탐색
- 더 안정적이지만 느림
```

**VPN 환경 MSS 계산:**
```
IPsec VPN:
Physical MTU:     1500
IPsec Overhead:   ~100 (ESP header, IV, Padding, Auth)
Effective MTU:    1400
TCP MSS:          1400 - 20(IP) - 20(TCP) = 1360

VXLAN:
Physical MTU:     1500
VXLAN Overhead:   50 (Outer Ethernet 14 + Outer IP 20 + Outer UDP 8 + VXLAN 8)
Effective MTU:    1450
TCP MSS:          1450 - 20 - 20 = 1410
```

**모니터링:**
```bash
# 단편화된 패킷 확인
tcpdump -i eth0 'ip[6:2] & 0x3fff != 0'

# Path MTU 확인 (Linux)
ip route get 8.8.8.8 | grep mtu

# TCP MSS 확인 (Wireshark)
tcp.options.mss
```

<br/>

### Q21. tcpdump와 Wireshark를 활용한 네트워크 트러블슈팅 실전 시나리오는?

**시나리오 1: 느린 웹사이트 응답**

**증상:** 웹페이지 로딩이 5초 이상 소요

**tcpdump 캡처:**
```bash
# 80 포트 HTTP 트래픽 캡처, 타임스탬프 마이크로초 단위
sudo tcpdump -i eth0 -nn -tttt -s 65535 'tcp port 80' -w slow-web.pcap

# 실시간 분석 (타임스탬프 포함)
sudo tcpdump -i eth0 -nn -tttt 'host example.com and tcp port 80'

출력:
2024-01-15 14:30:00.123456 IP 192.168.1.10.54321 > 93.184.216.34.80: Flags [S]
2024-01-15 14:30:00.323456 IP 93.184.216.34.80 > 192.168.1.10.54321: Flags [S.]
                           ↑ 200ms 지연 (SYN-ACK)
2024-01-15 14:30:00.323789 IP 192.168.1.10.54321 > 93.184.216.34.80: Flags [.]
2024-01-15 14:30:00.324567 IP 192.168.1.10.54321 > 93.184.216.34.80: ... HTTP GET
2024-01-15 14:30:05.123456 IP 93.184.216.34.80 > 192.168.1.10.54321: ... HTTP 200
                           ↑ 4.8초 지연 (서버 응답)
```

**Wireshark 분석:**
```
1. Statistics → Conversations → TCP
   → Duration 4.8초, Bytes 확인

2. Statistics → I/O Graph
   → 시간대별 트래픽 시각화
   → 응답 대기 구간 확인

3. Display Filter:
   tcp.time_delta > 1.0
   → 1초 이상 지연 패킷만 필터링

4. Expert Info (Analyze → Expert Information)
   → "TCP Window Full" 경고 확인
   → 서버 윈도우 크기 부족 (수신 버퍼 작음)
```

**원인:** 서버 TCP Window Size 부족 (16KB)
**해결:** 서버 수신 버퍼 증가
```bash
sysctl -w net.ipv4.tcp_rmem='4096 87380 6291456'
```

<br/>

**시나리오 2: 간헐적인 패킷 손실**

**증상:** VoIP 통화 품질 저하, 끊김 현상

**tcpdump 캡처:**
```bash
# RTP 트래픽 캡처 (일반적으로 UDP 10000-20000 포트)
sudo tcpdump -i eth0 -nn -s 65535 'udp portrange 10000-20000' -w voip.pcap

# Packet Loss 계산
sudo tcpdump -i eth0 -nn 'udp port 10000' | \
  awk '{print $NF}' | \
  awk -F. '{if (prev && $1-prev!=1) print "Lost:", prev+1, "to", $1-1; prev=$1}'
```

**Wireshark 분석:**
```
1. Telephony → RTP → RTP Streams
   → Packet Loss: 3.5% (정상 < 1%)
   → Jitter: 50ms (정상 < 30ms)

2. Display Filter:
   rtp
   → RTP Sequence Number 확인
   → 증가 패턴에서 누락 탐지

3. I/O Graph:
   Y Axis: SUM(rtp.timestamp)
   → 균일하지 않은 패턴 = Jitter

4. Expert Info:
   → "Out-of-Order" 경고 다수
```

**원인 추가 분석:**
```bash
# 네트워크 인터페이스 에러 확인
ethtool -S eth0 | grep -E 'err|drop|fifo'
rx_dropped: 12345  ← 수신 버퍼 오버플로우
tx_errors: 678     ← 송신 에러

# 인터페이스 통계
ip -s link show eth0
RX errors 12345

# 시스템 로그
dmesg | grep -i 'network\|eth0'
[  123.456] eth0: RX buffer overflow
```

**해결:**
```bash
# Ring Buffer 크기 증가
ethtool -G eth0 rx 4096 tx 4096

# QoS 설정 (VoIP 우선순위)
tc qdisc add dev eth0 root handle 1: prio bands 3
tc filter add dev eth0 protocol ip parent 1:0 prio 1 u32 \
   match ip dport 10000 0xffff flowid 1:1
```

<br/>

**시나리오 3: TCP 재전송 폭증**

**증상:** 애플리케이션 응답 지연, CPU 사용률 정상

**tcpdump 패턴 분석:**
```bash
# 재전송 패킷 캡처
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0 or \
  (tcp[13] & 0x07 != 0)' -w retrans.pcap

# SYN Flood 감지
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] == tcp-syn' | \
  awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -nr | head
  
출력:
  5432 192.168.1.100  ← 비정상적으로 많은 SYN
   234 192.168.1.101
   123 192.168.1.102
```

**Wireshark Expert Analysis:**
```
1. Statistics → TCP StreamGraph → Time-Sequence (Stevens)
   → 수평 라인 다수 = 재전송 대기

2. Display Filter:
   tcp.analysis.retransmission
   tcp.analysis.fast_retransmission
   tcp.analysis.duplicate_ack

3. 재전송 비율:
   Statistics → Protocol Hierarchy
   → TCP Retransmission: 15% (정상 < 3%)

4. Follow TCP Stream:
   → 3-Way Handshake 후 RST
   → SYN Flood 공격 의심
```

**공격 확인:**
```bash
# 반쯤 열린 연결 수 확인
netstat -an | grep SYN_RECV | wc -l
12345  ← 비정상 (정상 < 100)

# SYN Cookie 활성화 (임시 방어)
sysctl -w net.ipv4.tcp_syncookies=1

# 연결 타임아웃 단축
sysctl -w net.ipv4.tcp_synack_retries=1

# iptables Rate Limiting
iptables -A INPUT -p tcp --syn -m limit --limit 10/s --limit-burst 20 -j ACCEPT
iptables -A INPUT -p tcp --syn -j DROP
```

<br/>

**시나리오 4: DNS 쿼리 실패**

**tcpdump DNS 분석:**
```bash
# DNS 쿼리/응답 캡처
sudo tcpdump -i eth0 -nn -s 65535 'udp port 53' -w dns-issue.pcap

# 실시간 모니터링
sudo tcpdump -i eth0 -nn 'port 53'

출력:
14:30:00.123 IP 192.168.1.10.54321 > 8.8.8.8.53: 12345+ A? example.com
14:30:05.123 IP 192.168.1.10.54321 > 8.8.8.8.53: 12345+ A? example.com
                                                 ↑ 5초 후 재시도
(응답 없음)
```

**Wireshark 분석:**
```
1. Display Filter:
   dns.flags.response == 0 && !dns.flags.response == 1
   → 응답 없는 쿼리만 필터링

2. Statistics → DNS
   → Query Rate: 100/s
   → Response Rate: 0/s
   → 100% 손실

3. Follow UDP Stream:
   → DNS 서버 방화벽 차단 확인
   → ICMP "Port Unreachable" 수신
```

**문제 진단:**
```bash
# DNS 서버 연결 테스트
dig @8.8.8.8 example.com +trace

# 방화벽 확인
sudo iptables -L -n -v | grep -i dns
0     0 DROP       udp  --  *      *       0.0.0.0/0    8.8.8.8     udp dpt:53

# 대체 DNS 테스트
dig @1.1.1.1 example.com  # Cloudflare DNS 정상
```

**해결:**
```bash
# 방화벽 규칙 수정
iptables -D OUTPUT -p udp --dport 53 -d 8.8.8.8 -j DROP
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT

# /etc/resolv.conf 업데이트
nameserver 1.1.1.1
nameserver 8.8.8.8
```

<br/>

**유용한 tcpdump 필터:**
```bash
# HTTP 요청만
tcpdump -i eth0 -A 'tcp port 80 and (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420)'
                                    # GET 문자열 (0x47455420)

# SYN 패킷만
tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'

# RST 패킷만
tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0'

# 특정 MAC 주소
tcpdump -i eth0 ether host aa:bb:cc:dd:ee:ff

# VLAN 태그
tcpdump -i eth0 'vlan and host 192.168.1.10'

# 큰 패킷 (1400 bytes 이상)
tcpdump -i eth0 'ip[2:2] > 1400'

# ICMP Redirect
tcpdump -i eth0 'icmp[icmptype] == 5'
```

**Wireshark 고급 필터:**
```
# TCP Window가 0인 패킷 (흐름 제어)
tcp.window_size == 0

# TCP Zero Window Probe
tcp.analysis.zero_window_probe

# Delayed ACK
tcp.analysis.ack_rtt > 0.2

# TCP Out-of-Order
tcp.analysis.out_of_order

# HTTP 특정 User-Agent
http.user_agent contains "bot"

# SSL/TLS Handshake 실패
ssl.alert_message.desc == 40  # Handshake Failure
```

<br/>

### Q22. TCP Congestion Control 알고리즘과 Window Scaling의 동작 원리는?

**TCP Flow Control vs Congestion Control:**
```
Flow Control (흐름 제어):
- 목적: 수신자 버퍼 오버플로우 방지
- 메커니즘: TCP Window Size (Receiver Advertised Window)
- 범위: Point-to-Point (송신자 ↔ 수신자)

Congestion Control (혼잡 제어):
- 목적: 네트워크 혼잡 방지
- 메커니즘: Congestion Window (cwnd)
- 범위: End-to-End (전체 경로)
```

**TCP Congestion Control 상태 머신:**
```
┌─────────────────────────────────────────────────────────┐
│                    Slow Start                           │
│  cwnd: 1 MSS → 2 → 4 → 8 → 16 ... (Exponential)        │
│  매 ACK마다 cwnd += 1 MSS                               │
└────────────────┬────────────────────────────────────────┘
                 │ cwnd >= ssthresh (Slow Start Threshold)
                 ↓
┌─────────────────────────────────────────────────────────┐
│              Congestion Avoidance                       │
│  cwnd 증가: Linear (매 RTT마다 1 MSS)                  │
│  매 ACK마다 cwnd += MSS * MSS / cwnd                    │
└────────────────┬────────────────────────────────────────┘
                 │ Packet Loss 감지
                 ↓
         ┌───────┴────────┐
         │                │
    3 Dup ACK        Timeout
         │                │
         ↓                ↓
┌─────────────┐  ┌──────────────────┐
│ Fast        │  │ Slow Start       │
│ Recovery    │  │ (처음부터 재시작)│
│ ssthresh=   │  │ ssthresh=        │
│  cwnd/2     │  │  cwnd/2          │
│ cwnd=       │  │ cwnd= 1 MSS      │
│  ssthresh+3 │  │                  │
└─────────────┘  └──────────────────┘
```

**구체적인 예시:**
```
초기 상태:
cwnd = 1 MSS (1460 bytes)
ssthresh = 64 KB
RTT = 100ms

Round 1 (Slow Start):
- 1 MSS 전송 → ACK 수신 → cwnd = 2 MSS

Round 2:
- 2 MSS 전송 → 2 ACK 수신 → cwnd = 4 MSS

Round 3:
- 4 MSS 전송 → 4 ACK 수신 → cwnd = 8 MSS

...

Round 7:
- cwnd = 64 MSS = 93,440 bytes
- cwnd >= ssthresh → Congestion Avoidance 전환

Round 8 (Congestion Avoidance):
- 64 MSS 전송 → 64 ACK 수신
- cwnd += 64 * 1460 / 93440 = 1 MSS
- cwnd = 65 MSS

Round 9:
- cwnd = 66 MSS (Linear 증가)

Round 15:
- Packet Loss (3 Duplicate ACK)
- Fast Retransmit 실행
- ssthresh = cwnd / 2 = 36 MSS
- cwnd = ssthresh + 3 = 39 MSS
- Fast Recovery 진입
```

**주요 Congestion Control 알고리즘:**

**1. Reno (Classic):**
```
- Fast Retransmit: 3 Duplicate ACK → 즉시 재전송
- Fast Recovery: cwnd를 절반으로 줄이고 Congestion Avoidance
- Timeout: cwnd = 1, Slow Start 재시작
```

**2. Cubic (Linux 기본값):**
```
- Window 증가가 Cubic 함수 따름
- Loss 발생 지점(Wmax)을 기억
- Wmax 근처에서 신중하게 증가
- 고속 네트워크(Long Fat Network)에 최적화

K = cubic_root((Wmax - cwnd) / C)
cwnd = C * (t - K)³ + Wmax

장점: RTT가 길어도 빠른 대역폭 활용
```

**3. BBR (Bottleneck Bandwidth and RTT):**
```
- Google 개발 (2016)
- Loss 기반이 아닌 Bandwidth와 RTT 측정 기반
- 4가지 상태: Startup, Drain, ProbeBW, ProbeRTT

장점:
- 버퍼 블로트(Bufferbloat) 해결
- Packet Loss 환경에서도 안정적
- YouTube, Google Cloud 등에서 사용

sysctl -w net.ipv4.tcp_congestion_control=bbr
```

**TCP Window Scaling (RFC 1323):**

**문제:**
```
TCP Window Size 필드: 16 bits → 최대 65,535 bytes
고속 네트워크 (1 Gbps, RTT 100ms):
- BDP (Bandwidth-Delay Product) = 1Gbps * 100ms = 12.5 MB
- 기본 Window Size로는 처리량 제한
  Throughput = Window Size / RTT = 65KB / 0.1s = 650 KB/s
  → 1 Gbps 회선에서 5 Mbps만 활용
```

**해결: Window Scale Option**
```
TCP SYN 패킷에 포함:
┌────────────────────────────────┐
│ Option Kind: 3 (Window Scale)  │
│ Option Length: 3               │
│ Shift Count: 7                 │  ← 2^7 = 128 배 확장
└────────────────────────────────┘

실제 Window Size = (TCP Header Window) << (Shift Count)
예: Header Window = 65,535
    Shift Count = 7
    Actual Window = 65,535 * 128 = 8,388,480 bytes (8 MB)
```

**Window Scaling 확인:**
```bash
# tcpdump로 SYN 패킷 확인
sudo tcpdump -i eth0 -nn -vv 'tcp[tcpflags] & tcp-syn != 0'

출력:
IP 192.168.1.10.54321 > 93.184.216.34.80: Flags [S], seq 123, win 65535,
  options [mss 1460,nop,wscale 7,nop,nop,TS val 123 ecr 0,sackOK,eol]
                        ↑ wscale 7 = 128배 확장

# Wireshark 분석
tcp.options.wscale.shift
tcp.window_size_scalefactor
```

**실무 설정 (Linux):**
```bash
# TCP 수신 버퍼 크기
sysctl -w net.ipv4.tcp_rmem='4096 87380 6291456'
            # min   default   max (6 MB)

# TCP 송신 버퍼 크기
sysctl -w net.ipv4.tcp_wmem='4096 16384 4194304'
            # min   default   max (4 MB)

# Window Scaling 활성화 (기본값 1)
sysctl -w net.ipv4.tcp_window_scaling=1

# SACK (Selective Acknowledgment) 활성화
sysctl -w net.ipv4.tcp_sack=1

# Timestamps 활성화 (RTT 측정)
sysctl -w net.ipv4.tcp_timestamps=1

# 처리량 계산
# BDP = Bandwidth * RTT
# 1 Gbps * 100ms = 125 MB/s * 0.1s = 12.5 MB
# Window Size >= BDP
```

**성능 측정:**
```bash
# iperf3로 처리량 테스트
iperf3 -c server.example.com -t 60 -P 4

출력 (최적화 전):
[  5]   0.00-60.00  sec  5.12 GBytes  734 Mbits/sec  receiver
                                      ↑ Window Size 부족

# Window Scaling 후:
[  5]   0.00-60.00  sec  65.3 GBytes  9.35 Gbits/sec  receiver
                                      ↑ 거의 전체 대역폭 활용

# cwnd 모니터링
ss -i | grep -i cwnd
cubic wscale:7,7 rto:204 rtt:3.5/2 cwnd:10 send 33.1Mbps
      ↑ Window Scale  ↑ Congestion Window
```

**Wireshark로 성능 문제 진단:**
```
1. TCP Window Full:
   → 수신자 윈도우 크기 부족
   → 송신자가 대기해야 함
   tcp.analysis.window_full

2. TCP Zero Window:
   → 수신자 버퍼 가득 참
   → 송신 중단
   tcp.window_size == 0

3. TCP Window Update:
   → 수신자가 윈도우 확장 알림
   tcp.analysis.window_update

해결:
- 수신 버퍼 크기 증가
- Window Scaling 활성화
- 애플리케이션 처리 속도 개선
```

<br/>

### Q23. 패킷 캡처 시 BPF 필터 작성과 성능 최적화 방법은?

**BPF (Berkeley Packet Filter) 문법:**

**기본 구조:**
```
[protocol] [direction] [type] [value]

protocol: ip, ip6, arp, tcp, udp, icmp
direction: src, dst, src and dst, src or dst
type: host, net, port, portrange
```

**실전 예제:**

**1. 특정 호스트 간 통신:**
```bash
# 양방향
tcpdump host 192.168.1.10

# 출발지만
tcpdump src host 192.168.1.10

# 목적지만
tcpdump dst host 192.168.1.10

# 두 호스트 간 통신
tcpdump host 192.168.1.10 and host 192.168.1.20
```

**2. 네트워크 범위:**
```bash
# 서브넷
tcpdump net 192.168.1.0/24
tcpdump net 192.168.1.0 mask 255.255.255.0

# 여러 서브넷
tcpdump 'net 192.168.1.0/24 or net 10.0.0.0/8'
```

**3. 포트 필터링:**
```bash
# 단일 포트
tcpdump port 80
tcpdump dst port 443

# 포트 범위
tcpdump portrange 10000-20000

# 여러 포트
tcpdump 'port 80 or port 443 or port 8080'

# 특정 포트 제외
tcpdump 'not port 22'
```

**4. TCP 플래그 필터:**
```bash
# SYN 패킷만
tcpdump 'tcp[tcpflags] & tcp-syn != 0'
tcpdump 'tcp[13] & 2 != 0'  # 동일 (13번째 바이트, bit 1)

# SYN-ACK
tcpdump 'tcp[tcpflags] & (tcp-syn|tcp-ack) == (tcp-syn|tcp-ack)'
tcpdump 'tcp[13] == 18'  # SYN(2) + ACK(16) = 18

# FIN 패킷
tcpdump 'tcp[tcpflags] & tcp-fin != 0'

# RST 패킷
tcpdump 'tcp[tcpflags] & tcp-rst != 0'

# PSH-ACK (데이터 전송)
tcpdump 'tcp[tcpflags] & (tcp-push|tcp-ack) == (tcp-push|tcp-ack)'

# ACK만 (SYN, FIN, RST 제외)
tcpdump 'tcp[tcpflags] == tcp-ack'
```

**5. IP 헤더 필터:**
```bash
# TTL 특정 값
tcpdump 'ip[8] == 64'  # TTL = 64

# TTL < 10 (의심스러운 패킷)
tcpdump 'ip[8] < 10'

# IP 옵션이 있는 패킷
tcpdump 'ip[0] & 0x0f > 5'  # IHL > 5 (옵션 존재)

# DF (Don't Fragment) 플래그
tcpdump 'ip[6] & 0x40 != 0'

# MF (More Fragments) 플래그
tcpdump 'ip[6] & 0x20 != 0'

# 단편화된 패킷
tcpdump 'ip[6:2] & 0x1fff != 0'

# ToS/DSCP 값
tcpdump 'ip[1] & 0xfc == 0xb8'  # EF (Expedited Forwarding)
```

**6. 페이로드 검색:**
```bash
# HTTP GET 요청
tcpdump -A 'tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420'
                                            # "GET " ASCII

# HTTP POST
tcpdump -A 'tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x504f5354'
                                            # "POST"

# HTTP 응답 200
tcpdump -A 'tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x48545450'
                                            # "HTTP"

# SSH 프로토콜 식별
tcpdump -A 'tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x5353482d'
                                            # "SSH-"
```

**7. 복합 필터:**
```bash
# 외부 → 내부 웹 트래픽 (포트 80, 443)
tcpdump 'dst net 192.168.0.0/16 and (port 80 or port 443)'

# SSH를 제외한 모든 트래픽
tcpdump 'not port 22'

# 특정 호스트로의 DNS 쿼리
tcpdump 'src host 192.168.1.10 and dst port 53'

# ICMP Echo Request/Reply
tcpdump 'icmp[icmptype] == 8 or icmp[icmptype] == 0'

# ARP 요청만
tcpdump 'arp[6:2] == 1'  # ARP opcode = 1 (request)
```

**성능 최적화:**

**1. Capture Filter vs Display Filter:**
```bash
# 좋음: Capture Filter (BPF, 커널 레벨)
tcpdump -i eth0 'host 192.168.1.10'
→ 불필요한 패킷은 캡처 안 함
→ CPU/메모리 절약

# 나쁨: 모든 패킷 캡처 후 필터링
tcpdump -i eth0 -w all.pcap
wireshark all.pcap  # Display Filter 사용
→ 디스크 I/O 과다
→ 대용량 파일 생성
```

**2. 스냅샷 길이 최적화:**
```bash
# 헤더만 필요한 경우 (기본값 262144)
tcpdump -i eth0 -s 96 'tcp'
# Ethernet(14) + IP(20) + TCP(20) + 옵션(42) = 96 bytes

# 전체 패킷 (페이로드 분석 필요)
tcpdump -i eth0 -s 65535 'port 80'

# 최소 크기 (헤더만)
tcpdump -i eth0 -s 0 'tcp'  # 0 = 전체
```

**3. 버퍼 크기 조정:**
```bash
# 기본 버퍼: 2 MB
tcpdump -i eth0 -B 16384 'port 80'
# 16 MB 버퍼 (고속 네트워크)

# 드롭 패킷 확인
tcpdump -i eth0 -vv 'port 80'
^C
1000 packets captured
950 packets received by filter
50 packets dropped by kernel  ← 버퍼 부족
```

**4. Ring Buffer 사용 (파일 로테이션):**
```bash
# 10MB 파일 5개 순환 (총 50MB)
tcpdump -i eth0 -C 10 -W 5 -w capture.pcap 'port 80'
# capture.pcap0, capture.pcap1, ..., capture.pcap4

# 시간 기반 로테이션 (5분마다)
tcpdump -i eth0 -G 300 -w 'capture-%Y%m%d-%H%M%S.pcap'
```

**5. 멀티코어 활용:**
```bash
# CPU Affinity 설정
taskset -c 0 tcpdump -i eth0 -w cpu0.pcap 'port 80'
taskset -c 1 tcpdump -i eth1 -w cpu1.pcap 'port 443'

# PF_RING (고성능 패킷 캡처)
tcpdump -i eth0@1 -w capture.pcap  # PF_RING 채널 1
```

**6. 실시간 분석 vs 파일 저장:**
```bash
# 실시간 분석 (화면 출력)
tcpdump -i eth0 -l 'port 80' | grep "GET"
# -l: Line Buffered (즉시 출력)

# 파일 저장 후 분석 (권장)
tcpdump -i eth0 -w capture.pcap 'port 80'
wireshark capture.pcap
```

**7. 샘플링:**
```bash
# 1/10 패킷만 캡처 (통계 목적)
tcpdump -i eth0 -w capture.pcap \
  'tcp and (tcp[13] & 0x17 = 0x02) and (rand() % 10 = 0)'
```

**고급 BPF 예제:**

**웹 트래픽 분석:**
```bash
# HTTP 헤더만 (첫 1024 bytes)
tcpdump -i eth0 -s 1024 -A 'tcp port 80 and (
  (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420) or
  (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x48545450)
)'

# HTTPS ClientHello (TLS Handshake)
tcpdump -i eth0 '(tcp[((tcp[12:1] & 0xf0) >> 2)] = 0x16) and
  (tcp[((tcp[12:1] & 0xf0) >> 2) + 1] = 0x03) and
  (tcp[((tcp[12:1] & 0xf0) >> 2) + 5] = 0x01)'
```

**보안 분석:**
```bash
# Port Scan 감지 (SYN만 많은 경우)
tcpdump -i eth0 'tcp[tcpflags] == tcp-syn and src host 192.168.1.0/24'

# SYN Flood
tcpdump -i eth0 -nn -q 'tcp[tcpflags] == tcp-syn' | \
  awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | \
  awk '$1 > 100 {print "Possible SYN flood from", $2, "with", $1, "SYNs"}'

# DNS Amplification
tcpdump -i eth0 'udp port 53 and ip[2:2] > 512'
```

**성능 테스트:**
```bash
# 고속 네트워크 (10 Gbps)
# 일반 tcpdump: ~1 Gbps 처리 가능
# PF_RING: ~10 Gbps
# DPDK: ~40 Gbps

# tcpdump 성능 측정
time tcpdump -i eth0 -c 100000 -w /dev/null 'tcp'

real    0m2.345s
user    0m0.123s
sys     0m1.234s
→ ~42,000 pps (packets per second)
```

> **💡 용어 설명**: 
> - 패킷 분석 관련 질문들(Q19-Q23)에서 사용된 용어들(Ethernet Frame, IP Packet, TCP Segment, MTU/MSS, PMTUD, TCP Window Scaling, BPF 등)에 대한
> - 상세한 설명은 문서 상단의 **[주요 용어 통합 정리 > 패킷 분석 & 트러블슈팅](#패킷-분석--트러블슈팅)** 섹션을 참고하세요.

<br/>

---

## 참고 자료 (References)

<br/>

### 1. HTTP vs HTTPS

#### HTTP

HTTP는 웹 브라우저와 서버 간에 데이터를 전송하는 방식을 정의한다.

이 데이터는 HTML, 이미지, 비디오, 오디오 및 기타 형식의 컨텐츠를 포함할 수 있다.

HTTP는 일반적으로 암호화되지 않은 텍스트로 전송된다. 따라서 보안에 취약하다.

HTTP의 동작 원리는 다음과 같다.

- 클라이언트가 서버에 HTTP 요청 메시지를 보낸다.
  - 이 요청 메시지는 HTTP 메서드(GET, POST, PUT, DELETE 등)와 요청 URI(Uniform Resource Identifier)로 구성된다.
  - GET 메서드는 서버로부터 데이터를 요청하고, POST 메서드는 클라이언트에서 서버로 데이터를 전송하는 등의 역할을 한다.
- 서버는 클라이언트의 요청을 받고, 요청한 데이터를 찾아서 HTTP 응답 메시지를 보낸다.
  - 이 응답 메시지는 상태 코드(200, 404, 500 등)와 응답 본문으로 구성된다.
  - 상태 코드는 클라이언트의 요청에 대한 성공 여부를 나타내며, 응답 본문은 요청한 데이터를 포함한다.
- 클라이언트는 서버로부터 받은 응답 메시지를 해석하고, 필요에 따라 추가적인 요청을 보낼 수 있다.
  - 예를 들어, 클라이언트가 웹 페이지를 요청한 경우, 서버는 `HTML, CSS, JavaScript` 등의 파일을 포함한 응답을 보내게 된다.
  - 이후 클라이언트는 이 파일들을 받아서 웹 페이지를 렌더링한다.

#### HTTPS

HTTPS는 HTTP의 보안 버전이다.

HTTPS는 SSL(Secure Sockets Layer) 또는 TLS(Transport Layer Security)를 사용하여 데이터를 암호화하고 인증서를 사용하여 통신하는 서버의 신원을 확인한다.

HTTPS를 사용하면 민감한 정보를 전송할 때 데이터가 암호화되므로 중간에서 누군가가 정보를 가로채서 읽을 수 없다.

간단히 말해, HTTP는 암호화되지 않은 인터넷 연결을 사용하여 데이터를 전송하는 반면, HTTPS는 암호화된 연결을 사용하여 데이터를 전송하는 것이다.

HTTPS를 사용하면 데이터의 기밀성과 무결성을 유지할 수 있으며, 중간자 공격 및 다른 보안 위협으로부터 보호된다.

HTTPS의 동작 원리는 다음과 같다.

- 클라이언트가 HTTPS로 보호된 서버에 접속한다. 이때 클라이언트는 SSL/TLS를 지원하는 브라우저를 사용해야 한다.
- 클라이언트는 서버의 공개키를 요청한다. 이를 위해 서버는 SSL/TLS 인증서를 전송한다. 인증서는 클라이언트와 서버 간의 통신을 보호하기 위한 공개키, 인증 기관의 정보 등을 포함한다.
- 클라이언트는 서버의 인증서를 검증한다. 이를 위해 클라이언트는 인증 기관의 공개키를 이용하여 서버의 공개키가 올바른지 확인한다.
- 클라이언트는 서버의 공개키를 사용하여 세션 키를 생성한다. 이 세션 키는 클라이언트와 서버 간의 통신을 암호화하기 위한 대칭키이다.
- 클라이언트는 서버의 공개키를 사용하여 세션 키를 암호화하여 서버에 전송한다.
- 서버는 자신의 비공개키를 사용하여 세션 키를 복호화한다.
- 클라이언트와 서버는 이제 세션 키를 사용하여 암호화된 HTTPS 통신을 수행한다.

#### Reference

- [HTTP / HTTPS 란?](https://somaz.tistory.com/175)

---

### 2. OSI 7계층 & TCP/IP 4계층이란?

OSI 7계층과 TCP/IP 4계층은 둘 다 네트워크 프로토콜 스택의 구성 요소이다. 하지만 각각은 서로 다른 방식으로 계층을 구성하고 있다.

OSI 7계층과 TCP/IP 4계층을 비교해보면, OSI 모델의 상위 3개 계층인 세션 계층, 표현 계층, 응용 계층은 응용 프로그램에 관련된 기능을 담당하고, 이에 대한 표준 프로토콜들이 정의되어 있다.

반면에 TCP/IP 모델은 응용 프로그램 계층이 TCP와 UDP 프로토콜을 포함하고 있어서, 응용 프로그램 계층과 트랜스포트 계층을 연결해주는 역할을 한다.

세션 계층과 표현 계층은 데이터의 형식 변환, 데이터의 구조화, 압축 및 암호화와 같은 기능을 담당하는 반면, TCP/IP 모델은 이러한 기능을 담당하는 계층이 없다. 이러한 기능들은 응용 계층에서 직접 처리될 수 있다.

#### OSI 7계층

OSI 7계층은 Open Systems Interconnection 모델을 의미한다. 이 모델은 국제 표준화 기구(ISO)에서 개발한 네트워크 프로토콜 스택의 참조 모델이다.

7계층은 다음과 같이 구성된다:

- **물리 계층 (Physical Layer)**: 전기적, 물리적 신호를 전송하는 계층이다.
  - 프로토콜 : `Ethernet, Fast Ethernet, Gigabit Ethernet, Wi-Fi, Bluetooth, USB`
- **데이터 링크 계층 (Data Link Layer)**: 네트워크에서의 신뢰성 있는 데이터 전송을 담당한다.
  - 프로토콜 : `Ethernet, Token Ring, FDDI, HDLC, PPP, SLIP`
- **네트워크 계층 (Network Layer)**: 데이터를 목적지로 전달하는 경로를 선택하고, 패킷의 전송을 관리한다.
  - 프로토콜 : `IP, ICMP, ARP, RARP, OSPF, BGP, IS-IS`
- **전송 계층 (Transport Layer)**: 데이터의 전송을 보장하고, 오류 검출과 복구를 담당한다.
  - 프로토콜 : `TCP, UDP, SCTP`
- **세션 계층 (Session Layer)**: 양 끝단의 사용자 간의 연결을 관리하고, 통신 방식을 제어한다.
  - 프로토콜 : `NetBIOS, RPC, SQL`
- **표현 계층 (Presentation Layer)**: 데이터의 형식을 변환하거나, 암호화, 복호화 등의 처리를 수행한다.
  - 프로토콜 : `JPEG, MPEG, SMB`
- **응용 계층 (Application Layer)**: 응용 프로그램에게 서비스를 제공하는 계층이다.
  - 프로토콜 : `HTTP, FTP, SMTP, POP3, IMAP, Telnet, SSH`

#### TCP/IP 4계층

TCP/IP 4계층은 Transmission Control Protocol/Internet Protocol 모델을 의미한다. 이 모델은 인터넷 프로토콜 스택의 참조 모델이다.

4계층은 다음과 같이 구성된다.

- **네트워크 인터페이스 계층 (Network Interface Layer)**: 물리적인 네트워크를 관리한다. 물리 계층과 데이터 링크 계층의 역할을 수행한다. 이 계층에서는 네트워크 인터페이스, 랜 카드 등의 장비가 사용된다.
- **인터넷 계층 (Internet Layer)**: IP 주소를 사용하여 데이터를 전송한다. 네트워크 계층의 역할을 수행한다. 이 계층에서는 IP 프로토콜이 사용된다.
- **전송 계층 (Transport Layer)**: TCP나 UDP 프로토콜을 사용하여 데이터의 전송을 보장하고, 오류 검출과 복구를 담당한다. OSI 모델의 전송 계층에 해당하는 역할을 수행한다.
- **응용 계층 (Application Layer)**: 응용 프로그램에게 서비스를 제공하는 계층이다. OSI 모델의 응용 계층, 표현 계층, 세션 계층의 역할을 수행한다. 이 계층에서는 HTTP, FTP, SMTP 등의 프로토콜이 사용된다.

#### Reference

- [OSI 7계층 & TCP/IP 4계층이란?](https://somaz.tistory.com/176)

---

### 3. AS(Autonomous System)란?

AS란 **Autonomous System(자율 시스템)** 의 약자로 하나의 네트워크 관리자에 의해서 관리되는 라우터의 집단, 하나의 관리 규정 아래서 운영되는 라우터의 집단, 또는 하나의 관리 전략으로 구성된 라우터의 집단이다.

#### 내부용 라우팅 프로토콜(Interior Routing Protocols)

- AS 안에서 라우터들끼리 라우팅 정보를 주고받기 위해 라우터가 사용하는 프로토콜
- 종류: `RIP, IGRP, EIGRP, OSPF`

#### 외부용 라우팅 프로토콜 (Exterior Routing Protocols)

- AS와 AS간 외부에서 서로 라우팅 정보를 주고 받기 위해 라우터가 사용하는 프로토콜
- 종류: `EGP, BGP (요즘은 EGP 보다 BGP를 사용하는 추세)`

#### AS의 필요성

라우터가 가지는 정보를 효율적으로 관리하고 인터넷 서비스를 좀더 간편하게 할수 있다.

AS안에 있는 라우터들은 자신의 AS에 속해있는 라우터에 대한 내부 네트워크 정보만 알고 있다가 외부, 즉 AS 밖으로 나갈때는 그 AS의 문지기 라우터 ASBR (Autonomous System Boundary Router)에게 정보를 물어본후 외부 인터넷으로 나가게 되는 것이다.

문지기 라우터 ASBR은 자신의 AS와 인접해 있는 다른 AS에 대한 정보를 가지고 있으면서 자기 AS에서 밖으로 나가는 라우터나
외부 AS에서 자기 AS쪽으로 들어오는 라우터에게 정보를 제공하는 역할을 한다.

이러한 시스템 때문에 라우터들은 인터넷에 접속하더라도 전 세계의 모든 네트워크에 대한 정보를 다 가지고 있을 필요없이
단지 자신이 속한 AS에 대한 정보만 가지면 되는 것이다.

이때 라우터가 AS 내부에서 사용하는 라우팅 프로토콜을 내부용 라우팅 프로토콜(Interior Routing Protocols) 또는 IGP 라고 하고,
AS 간에, 즉 AS 외부에서 서로 라우팅 정보를 주고 받기 위해 사용 하는 라우팅 프로토콜을 외부용 라우팅 프로토콜 (Exterior Routing Protocols) 또는 EGP 라고 한다.

#### Reference

- [AS, BGP(Border Gateway Protocol)란?](https://somaz.tistory.com/144)

---

### 4. BGP(Border Gateway Protocol)란?

BGP는 Border Gateway Protocol이다. AS의 가장자리에 위치한 BG(Border Gateway)들 간의 프로토콜을 BGP라고 한다.

따라서 모든 BGP 프로토콜이 서로 다른 AS들을 연결해주는 것이아니다.

그래서 물론 다른 AS들에 속한 BG간의 연결에도 관여하지만, 같은 AS 내의 BG 간의 연결에도 관여한다. 이러한 역할의 차이에 따라 BGP는 크게 두가지로 구분된다.



#### iBGP

서로 같은 AS 상의 Border Gateway들 끼리의 연결을 담당하는 BGP



#### eBGP

서로 다른 AS 상의 Border Gateway들 끼리의 연결을 담당은 BGP, inter-AS 라우팅이다.

<br/>

또한 BGP 라우터는 AS 피어링 계약에 설정된 의사 결정 알고리즘과 정책을 사용해서 프리픽스 선언을 통해 수집하는 데이터를 분석하고 그 시점에 각 패킷 스트림을 보낼 최적의 피어를 선택한다.

대부분의 경우 네트워크 홉의 수가 가장 적은 경로가 선택되지만, 혼잡과 지연으로 인해 더 긴 경로의 속도가 더 빠를 수도 있다.

트래픽이 AS를 통과해 이동하여 다른 AS에 연결된 다른 BGP 라우터에 도달하면 데이터가 목적지 사이트가 위치한 AS에 도달할 때까지 이 프로세스가 반복된다. 
TCP 포트 179번을 사용하고 유니캐스트 방식으로 교환한다.

IGP와 다르게 직접 연결되어 있지 않은 장비와 BGP Peer(Neighbor) 관계를 형성하는 것이 가능하다.

#### 네트워크 통신방식

**유니캐스트(1:1)**

- 출발지와 목적지가 정확해야하는 일대일 통신
- 송신 노드 하나가  수신노드 하나에 데이터를 전송하는 일대일 방식

**브로드캐스트(1:All)**

- 내가 속한 네트워크 내의 모든 장비들과 통신을 하는 방식
- 개별 PC의 성능에도 영향을 미치고, 네트워크 전체적인 트래픽에도 영향을 미침

**멀티캐스트(1:Group)**

- 특정 일부에게 정보를 동시에 보내야 하는 경우 사용 (ex 10명중 8명)
- 선택적으로 데이터를 전송하여 불필요한 트래픽이나 성능저하를 막음

**애니캐스트(1:1)**

- 가장 가까운 노드와 통신하는 방식
- 유니캐스트와 차이점은 송신 노드가 네트워크에 연결된 수신 가능한 노드 중 한 노드에만 데이터를 전송

#### Reference

- [AS, BGP(Border Gateway Protocol)란?](https://somaz.tistory.com/144)

---

### 5. HTTP 메서드(Method)란?

HTTP 메서드는 **클라이언트가 웹 서버에게 어떤 종류의 동작을 원하는지를 나타내는 방법**이다.
각 메서드는 특정한 종류의 작업을 수행하도록 설계되었다.

#### GET

- 주로 서버에서 정보를 조회할 때 사용한다. (Get)
- GET 요청은 데이터를 변경하거나 생성하는 데 사용되지 않으며, 오직 데이터를 읽는 데만 사용된다.



#### POST

- 주로 서버에 리소스를 추가할 때 사용한다. (Create)
- 클라이언트가 서버의 리소스를 생성하려고 할 때 사용한다.
- POST 요청은 서버에게 데이터를 보내고, 그 데이터를 사용해서 새로운 리소스를 생성하거나 기존 리소스를 업데이트하라는 요청을 한다.



#### HEAD

- GET 요청과 거의 유사하지만, 실제 본문의 내용 없이 HTTP 헤더 정보만을 반환한다. (No Body)
- response에 Body가 없다.
- 리소스를 가져오지 않고도 그에 대한 정보를 얻을 수 있어 효율적이다.

#### PUT

- 특정 URL에 대응하는 리소스의 전체 내용을 갱신하는 데 사용한다. (Update)
- 만약 해당 URL에 리소스가 이미 존재한다면 PUT 요청은 그 리소스를 새로운 것으로 대체하고, 만약 리소스가 존재하지 않는다면 새로운 리소스를 생성한다.



#### DELETE

- 특정 리소스를 제거하는 데 사용된다.
- DELETE 요청은 성공했을 때 보통 응답 본문에 데이터를 포함하지 않는다.



#### PATCH

- 소스의 부분적인 변경을 적용하는 데 사용된다.
- PATCH 요청은 일부만 변경하기 때문에 PUT 요청보다 더 효율적일 수 있다.



#### OPTIONS

- 리소스가 지원하는 메서드의 종류를 확인하는 데 사용된다.
- OPTIONS 요청은 "Allow"라는 헤더와 함께 해당 리소스에서 사용 가능한 HTTP 메서드 목록을 반환한다.



#### TRACE

- 주로 진단 목적으로 사용된다.
- TRACE 요청은 클라이언트에서 서버로 전송되며, 이 과정에서 어떤 변경이나 추가가 이루어지는지를 확인하는데 사용될 수 있다. TRACE 요청이 서버에 도달하면, 서버는 요청을 그대로 응답 본문으로 반환한다.
- 이를 통해 클라이언트는 요청이 어떻게 처리되었는지 확인할 수 있다.



#### CONNECT

- 주로 네트워크 터널을 만드는 데 사용된다. 가장 흔한 예는 HTTPS 통신을 위한 SSL 터널이다.
- 클라이언트가 CONNECT 메서드를 사용하면, 웹 서버는 목적지 서버와의 네트워크 연결을 설정하고, 클라이언트와 목적지 서버 사이에서 데이터를 릴레이하게 된다.

#### Reference

- [HTTP 메서드(Method)란? / HTTP Status Code](https://somaz.tistory.com/236)

---

### 6. HTTP Status Code란?

HTTP 상태 코드(HTTP Status Code)는 **HTTP 응답에서 서버가 클라이언트에게 요청 처리의 결과를 전달하는 방법**이다.

이 코드는 세 자리 숫자로 구성되며, 각각이 의미하는 바는 다음과 같다.

- **1xx (Informational)**: 요청이 수신되었고 프로세스가 계속되는 중임을 나타낸다.
- **2xx (Successful)**: 요청이 성공적으로 수신, 이해, 그리고 수용되었음을 나타낸다. 가장 일반적인 코드는 `200 OK`로, 요청이 성공적으로 처리되었음을 나타낸다.
- **3xx (Redirection)**: 클라이언트는 요청을 완료하기 위해 추가 동작을 취해야 함을 나타낸다. 예를 들어, `301 Moved Permanently`는 요청한 리소스의 URI가 변경되었음을 나타내며, 새로운 URI를 클라이언트에게 제공한다.
- **4xx (Client Error)**: 클라이언트의 요청이 잘못되었거나 완료할 수 없음을 나타낸다. 가장 흔히 볼 수 있는 코드는 `404 Not Found`로, 요청한 리소스를 서버에서 찾을 수 없을 때 반환된다.
- **5xx (Server Error)**: 서버가 유효한 요청을 처리하는 데 실패했음을 나타낸다. `500 Internal Server Error`는 서버에 문제가 있음을 나타내는 가장 일반적인 코드이다.

#### Reference

- [HTTP 메서드(Method)란? / HTTP Status Code](https://somaz.tistory.com/236)

---

### 7. DNS란?

DNS(Domain Name System)는 인터넷에서 사용되는 호스트 이름(도메인 이름)을 실제 IP 주소로 변환하는 시스템 이다.

#### Root DNS 서버

Root DNS 서버는 인터넷에서 가장 중요한 DNS 서버 중 하나이다. 이 서버는 전 세계적으로 분산되어 있으며, 인터넷 상의 모든 도메인 이름에 대한 최상위 DNS 서버로 인터넷 전체 DNS 시스템의 기초를 담당한다.

그리고 루트 도메인 이름을 관리한다. 루트 도메인 이름은 인터넷에서 사용되는 도메인 이름 중 최상위 도메인 이름이다. 루트 도메인 이름은 .(점)으로 표시되며, 예를 들어 보자면 `www.aaa.com`이라는 도메인 이름의 의 루트 도메인 이름은 `.com`이다.

Root DNS 서버는 TLD DNS 서버의 IP 주소를 알고 있다. 따라서 사용자가 `www.aaa.com`이라는 도메인 이름으로 쿼리를 수행할 때, 먼저 Root DNS 서버에 해당 도메인 이름의 TLD DNS 서버가 어디에 있는지 물어본다. 그리고 Root DNS 서버는 TLD DNS 서버의 IP 주소를 반환하고, 이후 사용자의 DNS 쿼리는 해당 TLD DNS 서버로 전달된다.

즉, Root DNS 서버는 인터넷 상의 모든 DNS 서버에 대한 출발점이며, 인터넷 전체 DNS 시스템의 핵심 역할을 담당한다. Root DNS 서버는 전 세계적으로 분산되어 있으며, ICANN(Internet Corporation for Assigned Names and Numbers)에서 관리된다.





#### TLD DNS 서버(Top-Level Domain)

TLD DNS 서버는 인터넷에서 사용되는 최상위 도메인 이름(Top-Level Domain)을 관리하는 DNS 서버이다. `.com, .org, .edu` 등과 같이 최상위 도메인 이름에 대한 DNS 서버로, 각 도메인 이름의 DNS 쿼리를 처리한다.

TLD DNS 서버는 각 TLD 도메인 이름에 대한 IP 주소와 기타 DNS 레코드 정보를 관리한다. 예를 들어, .com 도메인 이름에 대한 TLD DNS 서버는 .com 도메인 이름에 대한 모든 DNS 쿼리를 처리합니다. 이러한 DNS 쿼리는 해당 도메인 이름에 대한 IP 주소를 찾는 것이 주된 목적이다.



TLD DNS 서버는 또한 ICANN(Internet Corporation for Assigned Names and Numbers)에 등록되어 있으며, 해당 TLD 도메인 이름을 사용하는 도메인 이름 등록 업체(Domain Name Registrar)와 협력하여 해당 도메인 이름에 대한 정보를 업데이트한다.

TLD DNS 서버는 Root DNS 서버로부터 요청된 DNS 쿼리를 받는다. Root DNS 서버는 TLD DNS 서버의 IP 주소를 알고 있으며, 이를 통해 사용자가 요청한 도메인 이름의 TLD DNS 서버를 찾아서 DNS 쿼리를 전달한다. TLD DNS 서버는 이후 해당 도메인 이름의 Second-Level DNS 서버를 찾아서 DNS 쿼리를 전달한다.

따라서, TLD DNS 서버는 인터넷 상의 모든 도메인 이름에 대한 DNS 쿼리 처리에서 중요한 역할을 담당합니다. TLD DNS 서버는 전 세계적으로 분산되어 있으며, 도메인 이름 등록 업체와 ICANN에 의해 관리된다.





#### Second-Level DNS 서버(Authoritative DNS 서버)

Second-Level DNS는 DNS의 핵심 요소 중 하나로, 특정 도메인 이름에 대한 IP 주소 정보를 제공하는 DNS 서버이다.

일반적으로 도메인/호스팅 업체의 네임서버를 말한다.



또한 해당 도메인 이름에 대한 정보를 가지고 있는 최종적인 답변자 역할을 한다. 예를 들어 `aaa.com` 도메인 이름에 대한 IP 주소를 알고 있는 DNS 서버가 있다면, 해당 DNS 서버는 Second-Level DNS 서버가 된다.

#### DNS 레코드

DNS record는 Domain Name System(DNS)에서 도메인 이름과 해당 도메인과 연결된 IP 주소를 매핑하는 데 사용되는 데이터 항목이다. DNS 레코드는 도메인 이름과 관련된 정보를 담고 있으며, DNS 쿼리를 수행하는 서버에 의해 사용된다.

DNS 레코드의 유형은 다양하다. 다음은 일반적인 DNS 레코드 유형의 몇 가지 예이다.

- **A 레코드**: 도메인 이름을 IP 주소로 매핑한다. 이 레코드는 도메인 이름을 IP 주소로 해석하는 데 사용된다..
- **CNAME 레코드**: 도메인 이름을 다른 도메인 이름으로 매핑한다.. 이 레코드는 도메인 이름을 다른 도메인 이름으로 변경하는 데 사용된다..
- **MX 레코드**: 도메인 이름과 연결된 메일 서버의 우선 순위를 지정한다. 이 레코드는 이메일을 전송할 때 도메인 이름과 연결된 메일 서버를 찾는 데 사용된다.
- **NS 레코드**: 도메인 이름에 대한 권한 DNS 서버를 식별한다. 이 레코드는 DNS 쿼리가 수행될 때 도메인 이름에 대한 권한 DNS 서버를 찾는 데 사용된다.
- **TXT 레코드**: 도메인 이름과 연결된 텍스트 정보를 포함된다. 이 레코드는 보안, 인증 등 다양한 목적으로 사용된다.
- **SPF(Sender Policy Framework) 레코드**: 이메일 스팸을 방지하기 위해 도메인 이름의 이메일 발송 권한을 확인하는 데 사용된다. SPF 레코드는 도메인 이름을 검색하여 이메일 발송 권한을 확인하고, 이를 통해 도메인 이름의 이메일 스팸을 방지한다.
- **SRV(Service) 레코드**: DNS 서버가 제공하는 특정 서비스의 위치를 식별하는 데 사용된다. 이 레코드는 웹 서비스, VoIP, FTP 등과 같은 특정 서비스의 위치를 찾는 데 사용된다.
- **AAAA 레코드**: IPv6 주소를 도메인 이름에 매핑하는 데 사용된다. IPv6는 IPv4의 주소 고갈 문제를 해결하기 위해 개발된 새로운 IP 주소 체계이다.
- **SOA(Start of Authority) 레코드**: 도메인 이름에 대한 기본 설정을 제공한다. 이 레코드는 도메인 이름의 소유자, DNS 서버, 캐시 된 정보의 유효 기간 등의 정보를 제공한다.
- **PTR(Pointer) 레코드**: 이 레코드는 IP 주소를 도메인 이름으로 매핑하는 데 사용된다. A 레코드가 도메인 이름을 IP 주소로 매핑하는 반면, PTR 레코드는 IP 주소를 도메인 이름으로 매핑한다. PTR 레코드는 역 DNS (reverse DNS)라고도 하며, 주로 이메일 서버에서 사용된다.. 이메일 서버에서는 전송된 이메일의 IP 주소를 역 DNS 쿼리로 검색하여 해당 IP 주소가 신뢰할 수 있는 소스에서 전송되었는지 확인할 수 있다.

#### Reference

- [DNS의 동작원리](https://somaz.tistory.com/172)

---

### 8. Service Mesh vs API Gateway

#### Service Mesh

Service Mesh는 분산 애플리케이션에서 서비스 간의 통신을 관리하기 위한 인프라스트럭처이다.
마이크로서비스 아키텍처에서는 여러 개의 작은 서비스로 구성된 애플리케이션을 구축하게 되는데, 이러한 작은 서비스들은 서로 통신하면서 애플리케이션을 구성한. 이때, 서비스 간의 통신은 네트워크 상에서 발생하기 때문에 이를 관리하기 위한 인프라스트럭처가 필요하다.

Service Mesh는 이러한 서비스 간의 통신을 추상화하여 관리한다. 즉, 서비스 간의 통신을 위한 네트워크 인프라를 쉽게 관리할 수 있도록 도와준다. Service Mesh는 분산 추적, 보안, 로깅, 부하 분산 등의 기능을 제공하며, 이러한 기능들은 서비스 간의 통신을 안전하고 효율적으로 처리할 수 있도록 도와준다.

Service Mesh를 구현하는 방법에는 여러가지가 있지만, 일반적으로는 사이드카 패턴(Sidecar Pattern)을 사용한다. 사이드카 패턴은 각 서비스 인스턴스에 사이드카 컨테이너를 배치하여, 이를 통해 서비스 간의 통신을 관리한다. 이때, 사이드카 컨테이너는 Service Mesh 솔루션에서 제공하는 프록시나 에이전트로 구성된다.

Istio 또는 Linkerd와 같은 서비스 메시는 Kubernetes 환경에서 자주 사용된다.

##### Service Mesh의 주요 기능

- **분산 추적**: 서비스 간의 통신을 추적하고 분석하여, 문제 발생 시 신속한 대응이 가능하다.
- **보안**: 트래픽 암호화, 인증, 인가, 접근 제어 등의 기능을 제공하여, 보안성을 향상시킨다.
- **로깅**: 서비스 간의 통신 내역을 기록하여, 문제 해결에 도움을 준다.
- **부하 분산**: 트래픽을 여러 서비스 인스턴스로 분산시켜, 안정적인 서비스 제공을 가능하게 한다.

주요 Service Mesh 솔루션으로는 Istio, Linkerd, Consul 등이 있다. 이러한 솔루션을 사용하면, Service Mesh를 쉽게 구현하고 운영할 수 있다.

#### API Gateway

API Gateway는 마이크로서비스 아키텍처에서 여러 개의 서비스를 하나의 API로 노출시키는 역할을 하는 서비스이다. 클라이언트는 API Gateway에 HTTP 요청을 보내면, API Gateway는 내부의 여러 서비스를 호출하고, 그 결과를 적절히 변환하여 클라이언트에게 전달한다.

##### API Gateway는 주요 기능

- **인증과 인가**: 클라이언트의 요청을 검증하고, 사용자 인증과 권한 검사를 수행한다. 이를 통해 보안적인 측면에서 안전한 API를 제공할 수 있다.
- **로드 밸런싱**: 여러 개의 서비스를 처리할 때, 요청을 분산하여 각각의 서비스에 고르게 전달한다. 이를 통해 각 서비스의 부하를 분산시킬 수 있고, 가용성을 향상시킬 수 있다.
- **캐싱**: 반복적인 요청에 대해 빠른 응답을 제공하기 위해, API Gateway는 캐시를 활용하여 서비스의 부하를 줄인다.
- **로깅과 모니터링**: API Gateway는 클라이언트의 요청 및 서비스의 응답 등을 기록하고 모니터링할 수 있다. 이를 통해 문제 발생 시 즉각적으로 대응할 수 있다.
- **API 관리**: API Gateway는 API를 관리하고 버전을 관리할 수 있다. 새로운 버전의 API를 배포하거나, 이전 버전의 API를 제거할 수 있다.

API Gateway는 마이크로서비스 아키텍처에서 필수적인 서비스로, 다양한 기능과 유연성을 제공하여 애플리케이션을 효율적으로 관리하고 운영할 수 있다.

#### Service Mesh와 Api Gateway의 차이점

**API Gateway**와 **Service Mesh**는 모두 분산 애플리케이션에서 서비스 간의 통신을 관리하기 위한 도구이다. 하지만 둘은 목적과 구현 방법에서 차이가 있다.

**API Gateway**는 클라이언트와 백엔드 서비스 간의 통신을 중개하는 서버이다. 클라이언트는 **API Gateway**를 통해 백엔드 서비스에 요청을 보내며, **API Gateway**는 해당 요청을 수신하여 필요한 인증, 인가, 로깅 등의 처리를 수행한 뒤에 백엔드 서비스에 전달한다. **API Gateway**는 단일 진입점(Single Entry Point)을 제공하여 클라이언트와 백엔드 서비스 간의 통신을 간소화하고, 보안과 모니터링을 향상시킬 수 있다.

반면에, **Service Mesh**는 분산 애플리케이션 내부의 서비스 간의 통신을 관리한다. 각 서비스 인스턴스에 사이드카 컨테이너를 배치하여, 이를 통해 서비스 간의 통신을 중개한다. **Service Mesh**는 분산 추적, 보안, 로깅, 부하 분산 등의 기능을 제공하여 서비스 간의 통신을 안전하고 효율적으로 처리할 수 있도록 도와준다.

따라서, **API Gateway**는 클라이언트와 백엔드 서비스 간의 통신을 중개하는 서버로서, 외부에서 액세스하는 서비스를 관리하고 보호하는데 사용되며, **Service Mesh**는 분산 애플리케이션 내부의 서비스 간의 통신을 관리하여, 분산 애플리케이션을 보호하고 안정적으로 운영하는데 사용된다.

#### Reference

- [Service Mesh vs Api Gateway](https://somaz.tistory.com/177)

---

### 9. Reverse Proxy란?

**역방향 프록시(Reverse Proxy)** 는 웹 서버 앞에 앉아 클라이언트(예: 웹 브라우저) 요청을 웹 서버에 전달하는 서버의 한 유형이다. 역방향 프록시와 순방향 프록시의 주요 차이점은 서비스의 방향에 있다. 순방향 프록시는 사용자와 인터넷의 방대한 자원 사이의 게이트웨이 역할을 하는 반면, 역방향 프록시는 인터넷과 더 작은 서버 그룹 사이의 게이트웨이 역할을 한다.

#### 역방향 프록시의 기능

- **로드 밸런싱(Load Balancing)**: 클라이언트 요청을 여러 서버에 분산하여 로드 균형을 조정하여 리소스의 속도와 안정성을 향상시킨다.
- **글로벌 서버 로드 밸런싱(Global Server Load Balancing)**: 여기에는 클라이언트의 지리적 위치를 기반으로 가장 가까운 서버로 클라이언트 요청을 라우팅하여 사용자 응답 시간을 향상시키는 작업이 포함된다.
- **SSL 암호화(SSL Encryption)**: SSL 인증서 관리를 개별 서버에서 관리하는 대신 한 곳에서 중앙 집중화한다.
- **콘텐츠 캐싱(Caching Content)**: 웹 서버에서 캐시된 정적 및 동적 콘텐츠를 제공하여 서버 로드를 줄인다.
- **압축(Compression)**: 파일을 클라이언트에 보내기 전에 압축하여 응답 대역폭을 줄인다.
- **보안 및 익명성(Security and Anonymity)**: 백엔드 서버의 특성과 출처를 숨겨 보안을 제공한다.

#### 역방향 프록시 도구의 예: Nginx

Nginx는 웹 서버, 로드 밸런서, HTTP 캐시 및 메일 프록시로 사용되는 것 외에도 세계에서 가장 인기 있는 역방향 프록시 서버 중 하나이다. 고성능, 안정성, 풍부한 기능 세트, 간단한 구성 및 낮은 리소스 소비로 잘 알려져 있다.

```bash
http {
    upstream backend {
        server backend1.example.com weight=5;
        server backend2.example.com;
        server backend3.example.com;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

- `upstream backend` 는 서로 다른 가중치를 갖는 서버 백엔드 그룹을 정의한다(지정되지 않은 경우 각각의 가중치는 동일함). 이를 통해 Nginx는 트래픽을 다른 서버로 전달할 뿐만 아니라 가중치가 더 높은 서버에 더 많은 트래픽을 할당함으로써 로드를 분산할 수 있다.
- `proxy_pass` 지시어는 요청을 업스트림 서버 그룹에 전달한다.
- `proxy_set_header` 지시문은 백엔드 서버에 전달되는 요청 헤더를 수정합니다. 여기에는 실제 클라이언트 IP 주소 및 기타 세부 정보를 백엔드로 전달하는 것이 포함될 수 있다.

---

### 10. STP(Spanning Tree Protocol)와 RSTP(Rapid Spanning Tree Protocol)란?

STP(Spanning Tree Protocol) 및 RSTP(Rapid Spanning Tree Protocol)는 네트워크 환경에서 루프 상태를 방지하는 데 사용되는 두 가지 네트워크 프로토콜이다. 이는 스위치 간 다중 경로를 포함하는 이더넷 네트워크에서 특히 중요하다.

#### Spanning Tree Protocol(STP)

IEEE 802.1D로 표준화된 STP는 이더넷 네트워크를 위한 루프 없는 토폴로지를 유지하도록 설계되었다. 이것은 루프를 야기할 수 있는 중복 경로들 중 일부를 선택적으로 차단함으로써 작동한다. STP는 활성 링크가 실패할 경우, 브리지 루프나 그와 연관된 방송 방사의 위험 없이, 내결함성 및 자동 백업 경로 활성화를 제공하기 위해 네트워크 설계를 포함하도록 한다.

작동방식은 아래와 같다.

- **루트 브리지 선택(Root Bridge Selection)**: 모든 스위치는 선택 프로세스에 참여하여 네트워크의 논리적 중심인 루트 브리지를 선택한다. 브리지 ID가 가장 낮은 스위치가 루트가 된다.
- **경로 선택(Path Selection)**: 각 스위치는 경로 비용을 기준으로 자체에서 루트 브리지까지의 최단 경로를 결정한다.
- **중복 경로 차단(Blocking Redundant Paths)**: 루프를 방지하기 위해 STP는 루프를 형성할 수 있는 중복 경로를 차단하지만 이를 백업 링크로 유지한다.
- **포트 상태 및 역할(ort States and Roles)**: STP 토폴로지의 포트는 차단, 듣기, 학습, 전달 또는 비활성화와 같은 여러 상태 중 하나일 수 있다. 루트 브리지가 아닌 각 포트에는 루트 포트(루트 브리지에 도달하는 가장 좋은 포트), 지정된 포트(네트워크 세그먼트를 오가는 포트 전달 프레임) 또는 지정되지 않은 포트(차단된 포트) 중 하나의 역할이 있다.

#### Rapid Spanning Tree Protocol (RSTP)

IEEE 802.1w에 정의된 RSTP는 네트워크 변경 시 더 빠른 수렴을 제공하는 STP의 진화형이다. 표준 STP와 역호환되도록 설계되었다.

작동방식은 아래와 같다.

- **Faster Convergence**: RSTP는 빠른 상태 전환을 통해 더 빠른 수렴을 달성할 수 있다. 새로운 포트 역할과 상태를 도입하여 타이머가 만료될 때까지 기다리지 않고도 스위치가 포트를 전달 상태로 안전하게 이동할 수 있는지 적극적으로 확인할 수 있다.
- **포트 역할(Port Roles)**: RSTP는 루트 포트, 지정 포트, 대체 포트(루트 포트로 백업), 백업 포트(지정 포트로 백업)와 같은 역할을 정의한다.
- **포트 상태(Port States)**: RSTP는 STP의 5개 포트 상태(폐기, 학습 및 전달)에 비해 3개 포트 상태만 사용한다.
- **에지 포트(Edge Ports)**: 엔드 스테이션에 직접 연결된 포트는 네트워크 루프를 생성할 가능성이 없으므로 이러한 포트를 에지 포트로 구성하여 기존 청취/학습 상태를 우회하고 전달 상태로 직접 전환할 수 있다.
- **링크 유형(Link Type)**: RSTP는 링크 유형도 식별할 수 있으며 링크가 지점 간 링크인 경우 RSTP는 해당 링크의 수렴 속도를 높인다.

이점은 아래와 같다.
네트워크 변경이나 장애에 대응하여 훨씬 더 빠른 복구를 제공하여 많은 경우에 수십 초(STP 사용)에서 1초 미만으로 시간을 단축한다.
네트워크 문제 해결을 단순화하고 네트워크 안정성과 성능을 향상시킨다.

#### STP와 RSTP 정리

요약하면 STP는 네트워크 루프를 방지하는 데 효과적이지만 RSTP는 더 빠른 수렴을 제공하여 STP를 개선한다. 이는 가동 중지 시간을 최소화하는 것이 중요한 네트워크에서 매우 중요할 수 있다.

---

### 11. 허브 앤 스포크 네트워크 아키텍처(Hub & Spoke Network Artchitecture)란?

Hub & Spoke 네트워크 아키텍처는 중앙 집중식 관리와 효율적인 연결 사용이 필요한 다양한 분야에 적용되는 기본 설계이다. 중앙 지점을 강력하게 관리할 수 있고 네트워크 인프라를 효율적으로 확장하려는 조직에 적합하다.

#### 구조(Structure)

- **허브(Hub)**: 네트워크의 다른 모든 노드에 대한 공통 연결 지점 역할을 하는 중앙 노드이다. 허브는 모든 데이터가 통과하는 네트워크의 핵심으로, 데이터 흐름을 관리하는 구심점 역할을 한다.
- **스포크(Spoke)**: 허브에 연결된 노드이다. 각 스포크는 허브에만 연결되며 다른 스포크에는 연결되지 않는다. 이 설정은 노드 간의 연결 수를 줄여 전체 네트워크 설계를 단순화한다.

#### 특성 및 사용법(Characteristics and Usage)

- **중앙 집중식 관리(Centralized Management)**: Hub & Spoke 아키텍처를 사용하면 중앙 집중식 관리가 가능하므로 정책을 더 쉽게 구현하고 네트워크 활동을 모니터링할 수 있다.
- **리소스 사용의 효율성(Efficiency in Resource Use)**: 리소스를 허브에 중앙 집중화함으로써 네트워크는 대역폭을 효율적으로 관리하고 트래픽 우선 순위를 지정할 수 있으며 이는 특히 WAN(광역 네트워크)에 유용하다.
- **확장성(Scalability)**: 새 스포크를 추가하는 것은 기존 스포크 연결에 영향을 주지 않고 허브에서 새 노드로 라인을 확장하는 작업이므로 비교적 간단하다.

#### 장단점(Advantages & Disadvantages)

- 장점
  - **간단한 인프라(Simplified Infrastructure)**: 여러 노드 간의 직접 연결을 최소화하여 여러 노드를 연결하는 복잡성을 줄인다.
  - **비용 효율적(Cost-Effective)**: 각 노드가 다른 모든 노드와 직접 연결되는 완전 메시형 네트워크에 비해 케이블 연결이나 라우팅이 덜 필요하다.
  - **유지 관리 및 문제 해결(Easier Maintenance and Troubleshooting)**: 허브에서 관리 기능을 중앙 집중화하면 업데이트 배포 및 문제 해결이 더 쉬워진다.
- 단점
  - **단일 실패 지점(Single Point of Failure)**: 허브가 중요한 실패 지점이 된다. 허브가 다운되면 스포크 전체의 모든 연결이 끊어질 수 있다.
  - **잠재적인 병목 현상(Potential Bottlenecks)**: 제대로 장착되지 않은 경우, 특히 네트워크 트래픽이 매우 높은 경우 허브에 병목 현상이 발생하여 성능과 속도에 영향을 미칠 수 있다.
- **확장 허브 및 스포크(Extended Hub & Spoke)**: 때로는 로드를 분산하고 중복성을 제공하기 위해 보조 허브가 도입되어 단일 허브 시스템에 내재된 위험 중 일부를 완화할 수 있다.

---

### 12. IPsec vs SSL/TLS

**IPsec(인터넷 프로토콜 보안)** 및 **SSL(보안 소켓 레이어)** 은 모두 네트워크 트래픽을 보호하는 데 사용되는 프로토콜이다. 이는 인터넷을 통해 데이터 무결성, 기밀성 및 신뢰성을 제공하지만 네트워크 스택의 다양한 계층에서 작동한다.

#### IPsec

IPsec은 **통신 세션의 각 IP 패킷을 인증하고 암호화하여 인터넷 프로토콜(IP) 통신을 보호하기 위한 프로토콜 모음**이다. IPsec에는 세션 시작 시 에이전트 간 상호 인증을 설정하고 세션 중에 사용할 암호화 키를 협상하기 위한 프로토콜이 포함되어 있다.

- **네트워크 계층 보안(Network Layer Security)**: IPsec은 IP 계층에서 작동하므로 이를 통과하는 모든 트래픽을 보호할 수 있으므로 VPN에 적합하다.
- **암호화 및 인증(Encryption and Authentication)**: 두 가지 작동 모드를 제공합니다. 전송 모드(encrypts the payload only) 및 터널 모드(encrypts the entire IP packet).
- **다양한 애플리케이션(Versatile in Application)**: 인터넷과 같이 신뢰할 수 없는 네트워크에서 보안 네트워크(VPN)를 만드는 데 사용할 수 있다.

#### SSL/TLS

SSL(and its successor, TLS - Transport Layer Security)은 **네트워크로 연결된 컴퓨터 간의 연결을 보호하기 위한 프로토콜**이다. 원래는 HTTP 트래픽용으로 설계되었지만 인터넷을 통한 다양한 유형의 통신을 보호하는 데 사용된다.

- **세션 계층 보안(Session Layer Security)**: SSL은 세션 계층에서 작동하지만 SSL을 활용하도록 설계된 특정 애플리케이션을 보호한다.
- **암호화, 인증 및 무결성(Encryption, Authentication, and Integrity)**: SSL은 데이터가 인터넷을 통해 전송되기 전에 암호화 알고리즘을 사용하여 데이터를 암호화하고 인증을 위해 인증서를 사용한다.
- **보안 웹 브라우징에 널리 사용됨(Widely Used for Secure Web Browsing)**: 일반적으로 신용 카드 거래, 데이터 전송 및 웹 사이트 로그인을 보호하는 데 사용된다.

#### IPsec과 SSL의 차이점

- **운영 계층(Layer of Operation)**: **IPsec은 네트워크 계층**에서 작동하여 통과하는 모든 트래픽을 보호한다. **SSL은 세션 계층**에서 작동하여 사용자와 애플리케이션 간의 특정 세션을 보호한다.
- **인증서 관리(Management of Certificates)**: SSL은 일반적으로 신뢰할 수 있는 인증 기관의 계층 구조를 사용하여 엔드포인트의 ID를 인증한다. IPsec은 인증서를 사용할 수도 있지만 사전 공유 키나 다른 형태의 네트워크 수준 인증을 통해 관리되는 경우가 많다.
- **유연성 및 설정(Flexibility and Setup)**: SSL은 일반적으로 애플리케이션별로 설정하고 관리하기가 더 쉬운 것으로 간주된다. 네트워크 아키텍처에 통합되는 IPsec은 더 많은 설정이 필요하고 보안 애플리케이션이 덜 세분화되어 있지만 더 넓은 적용 범위를 제공한다.
- **사용 시나리오(Usage Scenarios)**: IPsec은 전체 네트워크 트래픽의 보안이 필요한 VPN에 선호된다. SSL은 특히 HTTP(HTTPS)를 통한 웹 사이트 보안과 같은 특정 애플리케이션에 선호된다.

| Feature          | IPsec                         | SSL/TLS                             |
| ---------------- | ----------------------------- | ----------------------------------- |
| Layer            | Network (IP layer)            | Session (Application)               |
| Security         | Encrypts entire packet        | Encrypts session data               |
| Usage            | VPNs, site-to-site            | Web browsers, specific applications |
| Authentication   | Certificates, pre-shared keys | Certificates, often from a CA       |
| Configuration    | Complex, network-level        | Simpler, application-specific       |
| Encryption Modes | Transport and Tunnel          | Secure channel per session          |

#### IPsec VPN vs SSL/TLS VPN

| 특성                   | IPsec VPN                                                                                                     | SSL/TLS VPN                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **정의**               | 모든 IP 패킷을 암호화하고 인증하여 인터넷 프로토콜 통신을 보호하는 프로토콜 제품군(TCP/UDP 지원)              | 연결을 암호화하고 보호하는 프로토콜, 데이터 부분만 암호화(TCP 지원 O UDP 지원X)                      |
| **암호화**             | 네트워크 레이어에서 작동하며 IP 레벨에서 모든 트래픽을 암호화하며 전체 네트워크 암호화에 이상적               | 세션 레이어에서 작동하며 애플리케이션능레벨에서 암호화하여 특정 애플리케이션 또는 서비스를 보안 유지 |
| **프로토콜**           | IP                                                                                                            | TCP                                                                                                  |
| **계층**               | OSI 모델의 네트워크 레이어에서 작동(3 Layer)                                                                  | OSI 모델의 세션 레이어에서 작동(6 Layer)                                                             |
| **사용 편의성**        | 설정 및 관리가 더 복잡함. 네트워크 레벨에서 작동하고 더 포괄적인 구성이 필요함                                | 표준 보안 웹 브라우징을 위해 브라우저를 통해 쉽게 사용 및 구현 가능                                  |
| **인증**               | 인증서, 사전 공유 키 또는 더 상세한 구성이 필요할 수 있는 다른 인증 방법을 사용할 수 있음                     | 신뢰할 수 있는 인증 기관에서 관리하는 인증서와 키를 주로 사용                                        |
| **배포**               | 전체 네트워크 액세스, 사이트 간 VPN 또는트보안 액세스가 필요한 전체 서브넷에 가장 적합                        | 인터넷을 통한 개별 애플리케이션 또는 서비스에 대한 원격 액세스에 이상적                              |
| **유연성**             | 클라이언트 설정에 대한 유연성이 떨어지지만 강력한 보안 기능을 제공                                            | 웹 기반 액세스에 더 유연하며 웹 SSL VPN을 사용하여 클라이언트 소프트웨어 설치 없이 사용 가능         |
| **일반적인 사용 사례** | 전체 데이터를 네트워크를 통해 전송할 때 보안 사이트 간 연결, 주로 기업 환경에서 사용                          | 웹 애플리케이션, SaaS 제품 및 기타 웹 기반 리소스에 대한 보안 연결에 사용                            |
| **보안**               | 복잡성의 대가로 강력한 보안을 제공하며 네트워크를 통해 전송되는 모든 데이터를 커버                            | 적당한 보안을 제공하며 특히 임시 액한스에 대해 인터넷 연결에서 쉽게 설정 및 관리 가능                |
| **특징**               | 2개의 서버 장비 필요, 소프트웨어 설치가 필요, 다양한 어플리케이션과 호환 사설망에 직접 연결된 것처럼 사용가능 | 1개의 서버 장비 필요, 웹 브라우저만으로 사용, SSL 포탈을 통해서 연결됨                               |

---

## Q24: 패킷 레벨 네트워크 통신 과정 비교 (Kubernetes vs 일반 인스턴스)

**질문**: 웹 애플리케이션으로 HTTP 요청이 전달되는 과정을 패킷 레벨에서 설명하세요. Kubernetes 환경과 일반 EC2 인스턴스 환경을 비교하여 각 단계에서의 헤더 변화와 네트워크 컴포넌트를 설명하세요.

**답변**:

<br/>

### 1. 일반 EC2 인스턴스 환경 (전통적인 아키텍처)

#### 아키텍처 구성
```
[클라이언트] 
    ↓
[인터넷 게이트웨이]
    ↓
[ALB (Application Load Balancer)]
    ↓
[EC2 인스턴스 (웹 서버)]
```

#### 패킷 전송 과정 (단계별 헤더 변화)

**Step 1: 클라이언트 → ALB**

```
클라이언트 측 패킷 구조:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header                                      │
│  - Src MAC: 클라이언트 MAC (aa:bb:cc:dd:ee:ff)      │
│  - Dst MAC: 게이트웨이 MAC (11:22:33:44:55:66)      │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: 클라이언트 IP (203.0.113.100)            │
│  - Dst IP: ALB Public IP (54.230.10.20)             │
│  - Protocol: TCP (6)                                 │
│  - TTL: 64                                           │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 50001 (ephemeral)                      │
│  - Dst Port: 443 (HTTPS)                            │
│  - Seq: 1000, Ack: 0                                │
│  - Flags: SYN                                        │
│  - Window: 65535                                     │
├─────────────────────────────────────────────────────┤
│ TLS Client Hello (Application Layer)                │
│  - SNI: example.com                                  │
│  - Cipher Suites                                     │
└─────────────────────────────────────────────────────┘

경로: 클라이언트 → ISP → AWS Edge Location → IGW → ALB
```

**Step 2: ALB → EC2 인스턴스**

```
ALB에서 EC2로 전송되는 패킷:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header (VPC 내부)                           │
│  - Src MAC: ALB ENI MAC (aa:aa:aa:aa:aa:aa)         │
│  - Dst MAC: EC2 ENI MAC (bb:bb:bb:bb:bb:bb)         │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: ALB Private IP (10.0.1.100)              │
│  - Dst IP: EC2 Private IP (10.0.2.50)               │
│  - Protocol: TCP (6)                                 │
│  - TTL: 63 (감소)                                    │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 45678 (ALB ephemeral)                  │
│  - Dst Port: 8080 (애플리케이션)                     │
│  - Seq: 2000, Ack: 1500                             │
│  - Flags: PSH, ACK                                   │
├─────────────────────────────────────────────────────┤
│ HTTP Request (평문 또는 ALB에서 TLS 종료)            │
│  GET /api/users HTTP/1.1                            │
│  Host: example.com                                   │
│  X-Forwarded-For: 203.0.113.100                     │
│  X-Forwarded-Proto: https                            │
└─────────────────────────────────────────────────────┘

주요 변경사항:
✓ TLS 종료: ALB에서 HTTPS → HTTP 변환 (선택사항)
✓ Source IP: 클라이언트 IP → ALB IP
✓ 헤더 추가: X-Forwarded-For로 원본 클라이언트 IP 전달
✓ 커넥션 풀: ALB와 EC2 간 Keep-Alive 연결 재사용
```

**Step 3: EC2 응답 → 클라이언트**

```
EC2 → ALB:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 10.0.2.50 (EC2)                          │
│  - Dst IP: 10.0.1.100 (ALB)                         │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 8080                                    │
│  - Dst Port: 45678                                   │
├─────────────────────────────────────────────────────┤
│ HTTP Response                                        │
│  HTTP/1.1 200 OK                                     │
│  Content-Type: application/json                      │
│  {"users": [...]}                                    │
└─────────────────────────────────────────────────────┘

ALB → 클라이언트:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 54.230.10.20 (ALB Public)                │
│  - Dst IP: 203.0.113.100 (클라이언트)               │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 443                                     │
│  - Dst Port: 50001                                   │
├─────────────────────────────────────────────────────┤
│ TLS Encrypted HTTP Response                         │
│  (ALB에서 다시 TLS 암호화)                           │
└─────────────────────────────────────────────────────┘
```

---

### 2. Kubernetes 환경 (컨테이너 오케스트레이션)

#### 아키텍처 구성
```
[클라이언트]
    ↓
[인터넷 게이트웨이]
    ↓
[NLB/ALB (Ingress)]
    ↓
[Kubernetes Service (ClusterIP)]
    ↓
[kube-proxy (iptables/IPVS)]
    ↓
[CNI (Calico/Cilium/AWS VPC CNI)]
    ↓
[Pod Network Namespace]
    ↓
[Container (애플리케이션)]
```

#### 패킷 전송 과정 (Kubernetes 특화)

**Step 1: 클라이언트 → NLB/ALB (Ingress)**

```
일반 인스턴스와 동일:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header                                      │
│ IP Header                                            │
│  - Src IP: 203.0.113.100                            │
│  - Dst IP: NLB Public IP (52.200.10.30)             │
│ TCP Header                                           │
│  - Dst Port: 443                                     │
│ TLS/HTTP Request                                     │
└─────────────────────────────────────────────────────┘
```

**Step 2: NLB → Kubernetes NodePort**

```
NLB가 워커 노드의 NodePort로 전송:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: NLB Private IP (10.0.1.50)               │
│  - Dst IP: Worker Node IP (10.0.3.100)              │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 30080 (NodePort)                       │
├─────────────────────────────────────────────────────┤
│ HTTP Request (Ingress Controller가 TLS 종료)        │
└─────────────────────────────────────────────────────┘

NodePort 매핑:
- Service Type: NodePort
- 모든 워커 노드의 30080 포트가 열림
- kube-proxy가 iptables 규칙 생성
```

**Step 3: kube-proxy iptables NAT 처리**

```bash
# kube-proxy가 생성한 iptables 규칙 예시
iptables -t nat -A KUBE-SERVICES -p tcp --dport 30080 \
  -j KUBE-SVC-ABCD1234

iptables -t nat -A KUBE-SVC-ABCD1234 -m statistic \
  --mode random --probability 0.33 -j KUBE-SEP-POD1

iptables -t nat -A KUBE-SEP-POD1 -p tcp \
  -j DNAT --to-destination 10.244.1.50:8080
```

**패킷 변환 과정:**
```
NodePort 진입 후 DNAT 적용:
┌─────────────────────────────────────────────────────┐
│ IP Header (DNAT 후)                                  │
│  - Src IP: 10.0.1.50 (NLB) [SNAT 가능]              │
│  - Dst IP: 10.244.1.50 (Pod IP) ← 변경됨!           │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 8080 ← 변경됨! (NodePort → Container)  │
├─────────────────────────────────────────────────────┤
│ HTTP Request                                         │
└─────────────────────────────────────────────────────┘

주요 변경:
✓ Destination IP: 노드 IP → Pod IP (10.244.x.x 대역)
✓ Destination Port: 30080 → 8080
✓ kube-proxy가 로드밸런싱 (Pod 3개 중 랜덤 선택)
```

**Step 4: CNI 네트워크 라우팅 (AWS VPC CNI 예시)**

```
AWS VPC CNI 동작:
┌─────────────────────────────────────────────────────┐
│ 워커 노드 라우팅 테이블                              │
│  10.244.1.0/24 → veth1234abcd (Pod veth pair)       │
│  10.244.2.0/24 → 다른 노드 (노드 간 라우팅)         │
└─────────────────────────────────────────────────────┘

# 노드에서 라우팅 확인
ip route show
# 10.244.1.50 dev veth1234abcd scope link

패킷이 veth pair를 통해 Pod Network Namespace로 전달:
┌──────────────────────────────────────┐
│ Host Network Namespace               │
│   eth0 (10.0.3.100)                  │
│   veth1234abcd ← 호스트 측 인터페이스│
└──────────┬───────────────────────────┘
           │ veth pair
┌──────────▼───────────────────────────┐
│ Pod Network Namespace                │
│   eth0@if5 (10.244.1.50) ← Pod 측    │
│   Container Process (PID 1)          │
└──────────────────────────────────────┘
```

**Step 5: Pod 내부 수신**

```
Pod 내 컨테이너가 수신하는 패킷:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header (veth)                               │
│  - Src MAC: veth host side                          │
│  - Dst MAC: veth pod side                           │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: 10.0.1.50 (또는 SNAT된 IP)               │
│  - Dst IP: 10.244.1.50 (Pod IP)                     │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 8080                                    │
├─────────────────────────────────────────────────────┤
│ HTTP Request                                         │
│  GET /api/users HTTP/1.1                            │
│  Host: example.com                                   │
│  X-Forwarded-For: 203.0.113.100                     │
│  X-Real-IP: 203.0.113.100                           │
└─────────────────────────────────────────────────────┘

컨테이너 수신 과정:
1. 커널이 netfilter 체인 통과 (PREROUTING → INPUT)
2. Socket Buffer에 패킷 저장
3. 애플리케이션이 read() 시스템 콜로 수신
```

**Step 6: 응답 경로 (역방향)**

```
Pod → kube-proxy → Node → NLB → 클라이언트

Pod 송신:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 10.244.1.50 (Pod)                        │
│  - Dst IP: 10.0.1.50 (NLB)                          │
├─────────────────────────────────────────────────────┤
│ HTTP Response 200 OK                                │
└─────────────────────────────────────────────────────┘

kube-proxy SNAT 역변환:
┌─────────────────────────────────────────────────────┐
│ IP Header (SNAT 후)                                 │
│  - Src IP: 10.0.3.100 (Node IP) ← 변경됨!           │
│  - Dst IP: 10.0.1.50 (NLB)                          │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 30080 ← 복원됨!                        │
└─────────────────────────────────────────────────────┘

NLB → 클라이언트:
- NLB가 Source IP를 자신의 Public IP로 변경
- 클라이언트에게 응답 전달
```

---

### 3. 주요 차이점 비교표

| 항목 | 일반 EC2 인스턴스 | Kubernetes |
|------|------------------|------------|
| **네트워크 계층 수** | 3계층 (클라이언트→LB→인스턴스) | 5계층 (클라이언트→LB→Node→kube-proxy→Pod) |
| **IP 주소 변환** | ALB Private IP ↔ EC2 Private IP | Node IP → Pod IP (10.244.x.x) |
| **포트 매핑** | ALB:443 → EC2:8080 | NodePort:30080 → Container:8080 |
| **로드밸런싱** | ALB (L7) | kube-proxy (iptables/IPVS L4) |
| **네트워크 네임스페이스** | 단일 (호스트) | 분리 (Pod마다 격리) |
| **MAC 주소** | 물리적 ENI MAC | veth pair 가상 MAC |
| **패킷 캡처 위치** | `tcpdump -i eth0` | `tcpdump -i eth0` (호스트)<br>`nsenter` + `tcpdump` (Pod) |
| **Source IP 보존** | X-Forwarded-For 헤더 | X-Forwarded-For + Service externalTrafficPolicy |

---

### 4. Kubernetes 네트워크 디버깅 실습

#### Pod 내부에서 패킷 캡처

```bash
# 1. Pod 찾기
kubectl get pods -o wide
# NAME                     READY   STATUS    IP            NODE
# webapp-7d8f9c-abcd       1/1     Running   10.244.1.50   node-1

# 2. Pod의 Network Namespace 확인
kubectl exec webapp-7d8f9c-abcd -- cat /proc/1/ns/net
# net:[4026532456]

# 3. 워커 노드에 SSH 접속 후 Pod Network Namespace에서 tcpdump
NODE_IP=$(kubectl get pod webapp-7d8f9c-abcd -o jsonpath='{.status.hostIP}')
ssh ec2-user@$NODE_IP

# Pod의 PID 찾기
docker inspect --format '{{.State.Pid}}' $(docker ps | grep webapp | awk '{print $1}')
# 12345

# nsenter로 Pod Network Namespace 진입
sudo nsenter -t 12345 -n tcpdump -i eth0 -nn port 8080

# 출력 예시:
# 10.0.1.50.54321 > 10.244.1.50.8080: Flags [P.], seq 1:100, ack 1, win 502
# GET /api/users HTTP/1.1
```

#### kube-proxy iptables 규칙 추적

```bash
# Service → Endpoint 매핑 확인
kubectl get svc webapp-service -o yaml
# clusterIP: 10.96.10.20
# ports:
# - port: 80
#   targetPort: 8080
#   nodePort: 30080

# iptables NAT 체인 확인
sudo iptables -t nat -L KUBE-SERVICES -n | grep 10.96.10.20
# KUBE-SVC-ABC123 tcp -- 0.0.0.0/0 10.96.10.20 tcp dpt:80

sudo iptables -t nat -L KUBE-SVC-ABC123 -n
# KUBE-SEP-POD1 all -- 0.0.0.0/0 0.0.0.0/0 statistic mode random probability 0.33
# KUBE-SEP-POD2 all -- 0.0.0.0/0 0.0.0.0/0 statistic mode random probability 0.50
# KUBE-SEP-POD3 all -- 0.0.0.0/0 0.0.0.0/0

sudo iptables -t nat -L KUBE-SEP-POD1 -n
# DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp to:10.244.1.50:8080
```

#### CNI 플러그인별 패킷 경로

```bash
# AWS VPC CNI: Secondary IP 방식
ip addr show eth0
# eth0: <BROADCAST,MULTICAST,UP>
#     inet 10.0.3.100/24 (Primary)
#     inet 10.244.1.50/32 (Pod IP - Secondary)

ip route show
# 10.244.1.50 dev eth0 scope link

# Calico: IP-in-IP 터널링
ip route show
# 10.244.2.0/24 via 10.0.3.101 dev tunl0 proto bird onlink

# Cilium: eBPF 기반 (iptables 우회)
cilium bpf lb list
# 10.96.10.20:80 => 
#   10.244.1.50:8080 (1/3)
#   10.244.2.30:8080 (1/3)
#   10.244.3.10:8080 (1/3)
```

---

### 5. 성능 및 보안 고려사항

#### 일반 인스턴스 장점
- 네트워크 홉 수 적음 (낮은 레이턴시)
- NAT/DNAT 오버헤드 없음
- 단순한 디버깅 (단일 네트워크 네임스페이스)

#### Kubernetes 장점
- Pod 간 네트워크 격리 (보안)
- Service Discovery (DNS 자동화)
- 동적 로드밸런싱 (Pod Autoscaling)
- Network Policy로 마이크로세그먼테이션

#### 성능 최적화
```yaml
# externalTrafficPolicy: Local (Source IP 보존 + 노드 간 홉 제거)
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local  # ← 패킷이 로컬 노드 Pod로만 전달
  ports:
  - port: 80
    targetPort: 8080
```

**패킷 경로 차이:**
```
Cluster (기본값):
클라이언트 → NLB → Node1 → kube-proxy → Node2 Pod (노드 간 이동 가능)

Local:
클라이언트 → NLB → Node1 → kube-proxy → Node1 Pod (동일 노드만)
                   → Node2 → kube-proxy → Node2 Pod
```

**디버깅 시나리오:**
```bash
# 문제: Pod로 트래픽이 안 들어옴

# 1. Service Endpoint 확인
kubectl get endpoints webapp-service
# NAME              ENDPOINTS
# webapp-service    10.244.1.50:8080,10.244.2.30:8080

# 2. kube-proxy 로그 확인
kubectl logs -n kube-system kube-proxy-xxxx
# I0106 sync iptables rules for service webapp-service

# 3. Pod에서 tcpdump (헬퍼 컨테이너 사용)
kubectl debug webapp-7d8f9c-abcd -it --image=nicolaka/netshoot
# 디버그 Pod에서:
tcpdump -i eth0 -nn port 8080

# 4. 노드에서 iptables NAT 추적
sudo iptables -t nat -nvL | grep 10.244.1.50
# 패킷 카운터 확인 (pkts bytes)

# 5. conntrack 테이블 확인
sudo conntrack -L | grep 10.244.1.50
# tcp 6 117 ESTABLISHED src=10.0.1.50 dst=10.244.1.50
```

---
