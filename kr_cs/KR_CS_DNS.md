# Q3: DNS의 동작 원리

**질문**: DNS가 도메인 이름을 IP 주소로 변환하는 전체 과정을 Recursive Query와 Iterative Query 방식으로 구분하여 설명하세요. 주요 DNS 레코드 타입의 실무 활용 사례도 함께 답하세요.

<br/>

## 주요 용어

| 용어 | 설명 |
|------|------|
| **DNS** | 도메인 이름을 IP 주소로 변환하는 분산 계층 시스템 |
| **Root DNS** | 최상위 DNS 서버 (13개 루트 서버 식별자 A~M, Anycast로 전 세계에 분산) |
| **TLD DNS** | .com, .net, .kr 등 최상위 도메인 관리 서버 |
| **Authoritative DNS** | 도메인의 실제 IP 주소를 보유한 권한 서버 |
| **Recursive DNS** | 클라이언트 대신 전체 조회를 수행하고 캐시를 보유하는 서버 |
| **TTL** | Time To Live — 캐시 유효 시간(초) |

<br/>

## DNS 계층 구조

```
Root DNS (.)
├── .com (TLD)
│   ├── google.com (Authoritative)
│   └── example.com (Authoritative)
├── .net (TLD)
└── .kr (TLD)
```

<br/>

## DNS 조회 과정

### Recursive Query (재귀 질의) — 실무 표준

클라이언트는 Recursive DNS에 한 번만 요청하고, Recursive DNS가 전체 조회를 대신 수행한다.

```
클라이언트 ──① www.example.com?──→ Recursive DNS
                                        ├──② .com NS?──→ Root DNS
                                        ├──③ example.com NS?──→ TLD DNS
                                        └──④ www.example.com A?──→ Authoritative DNS
클라이언트 ←──⑤ 93.184.216.34──────── Recursive DNS
```

### Iterative Query (반복 질의)

질의하는 쪽이 Root → TLD → Authoritative DNS에 차례로 직접 질의. 클라이언트가 직접 쓰는 경우는 드물지만, 위 도식의 ②~④처럼 Recursive DNS가 캐시 미스 때마다 사용하는 방식이다.

<br/>

## DNS 캐싱

| 계층 | 위치 | TTL |
|------|------|-----|
| 브라우저 캐시 | 클라이언트 | 60초 (Chrome 기본) |
| OS 캐시 | 클라이언트 | TTL 따름 |
| Recursive DNS | ISP/기업 | TTL 따름 (보통 수분~수시간) |

캐시 히트 시 1 RTT만으로 IP 반환.

<br/>

## 주요 DNS 레코드 타입

| 레코드 | 설명 | 예시 |
|--------|------|------|
| **A** | 도메인 → IPv4 주소 | `www.example.com → 93.184.216.34` |
| **AAAA** | 도메인 → IPv6 주소 | `www.example.com → 2606:2800::1` |
| **CNAME** | 도메인 → 다른 도메인 (별칭) | `blog.example.com → example.com` |
| **MX** | 메일 서버 지정 (우선순위 포함) | `example.com MX 10 mail.example.com` |
| **TXT** | 임의 텍스트 (SPF, DKIM, 도메인 인증) | `v=spf1 include:_spf.google.com ~all` |
| **NS** | 권한 네임서버 지정 | `example.com NS ns1.example.com` |
| **SOA** | Zone 파일 메타데이터 (Serial, Refresh 등) | - |

### CNAME 주의사항

- apex 도메인(`example.com`)에는 CNAME 사용 불가 (다른 레코드와 충돌)
- 서브도메인(`www.example.com`)에만 사용 가능

<br/>

## 고급 DNS 기능

| 기능 | 설명 |
|------|------|
| **GeoDNS** | 사용자 위치에 따라 다른 IP 반환 (AWS Route 53 Geolocation) |
| **Weighted Routing** | 가중치 기반 트래픽 분배 (Canary 배포) |
| **Failover Routing** | Health Check 실패 시 Secondary로 자동 전환 |
| **DNSSEC** | DNS 응답에 전자 서명을 붙여 스푸핑 방지 |

<br/>

## 트러블슈팅 명령어

```bash
dig www.example.com              # 기본 조회
dig @8.8.8.8 www.example.com     # 특정 DNS 서버 쿼리
dig +trace www.example.com       # 전체 조회 경로 추적
dig -x 93.184.216.34             # 역방향 조회 (IP → 도메인)

# DNS 캐시 초기화
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder  # Mac
sudo systemd-resolve --flush-caches                               # Linux
```

<br/>

## 참고

- [← KR_CS지식.md로 돌아가기](KR_CS지식)
