# 네트워크 서비스 & 프록시 (Q24-Q25)

### Q24. Service Mesh와 API Gateway는 어떻게 다른가?

> 한 줄 답: **Service Mesh는 사이드카 프록시로 서비스 간(East-West) 트래픽의 mTLS·재시도·관측성을 투명하게 처리하고, API Gateway는 외부→내부(North-South) 진입점에서 인증·라우팅·rate limiting을 담당한다.**

#### Service Mesh

Service Mesh는 분산 애플리케이션에서 서비스 간의 통신을 관리하기 위한 인프라스트럭처 계층이다. 마이크로서비스 아키텍처에서 애플리케이션은 서로 통신하며 하나로 동작하는 여러 작은 서비스로 구성된다. 이러한 서비스 간 통신은 네트워크를 통해 발생하기 때문에 이를 관리하기 위한 인프라스트럭처가 필요하다.

Service Mesh는 이러한 서비스 간의 통신을 추상화해 관리하며, 서비스 간 통신에 필요한 네트워크 인프라를 손쉽게 다룰 수 있게 한다. 분산 추적, 보안, 로깅, 부하 분산과 같은 기능을 제공해 서비스 간의 통신을 안전하고 효율적으로 처리한다.

Service Mesh는 흔히 사이드카 패턴(sidecar pattern)으로 구현하며, 각 서비스 인스턴스에 사이드카 컨테이너를 배치해 이를 통해 통신을 관리한다. 이 컨테이너는 일반적으로 Service Mesh 솔루션에서 제공하는 프록시나 에이전트로 구성된다. Kubernetes 환경에서 널리 사용되는 Service Mesh 솔루션으로는 Istio와 Linkerd가 있다.

##### Service Mesh의 주요 기능

- **분산 추적(Distributed Tracing)**: 서비스 간의 통신을 추적하고 분석하여 문제 발생 시 신속하게 대응할 수 있다.
- **보안(Security)**: 트래픽 암호화, 인증, 인가, 접근 제어를 통해 보안을 강화한다.
- **로깅(Logging)**: 서비스 간 통신의 세부 내역을 기록하여 트러블슈팅에 활용한다.
- **부하 분산(Load Balancing)**: 여러 서비스 인스턴스에 트래픽을 분산하여 서비스를 안정적으로 제공한다.

주요 Service Mesh 솔루션으로는 Istio, Linkerd, Consul이 있으며, 이들은 Service Mesh의 구현과 운영을 단순화한다.

#### API Gateway

API Gateway는 마이크로서비스 아키텍처에서 단일 진입점(single point of entry) 역할을 하며, 여러 백엔드 서비스를 하나의 API로 노출한다. 클라이언트가 API Gateway에 HTTP 요청을 보내면, API Gateway는 내부 서비스를 호출하고 그 결과를 적절히 변환하여 클라이언트에게 반환한다.

##### API Gateway의 주요 기능

- **인증과 인가(Authentication and Authorization)**: 클라이언트 요청을 검증하고 사용자 인증 및 인가 검사를 수행하여 안전한 API 접근을 보장한다.
- **부하 분산(Load Balancing)**: 여러 서비스에 요청을 분산하여 서비스 가용성을 높인다.
- **캐싱(Caching)**: 반복적인 요청에 대해 캐시를 활용하여 백엔드 서비스의 부하를 줄인다.
- **로깅과 모니터링(Logging and Monitoring)**: 클라이언트 요청과 서비스 응답을 기록하고 모니터링하여 문제에 신속하게 대응할 수 있다.
- **API 관리(API Management)**: API와 그 버전을 관리하여 새로운 API 버전을 배포하거나 이전 버전을 제거할 수 있다.

API Gateway는 마이크로서비스 아키텍처에서 필수적인 구성 요소로, 효율적인 애플리케이션 관리와 운영을 위한 다양한 기능과 유연성을 제공한다.

#### Service Mesh와 API Gateway의 차이점

**API Gateway**와 **Service Mesh**는 모두 분산 애플리케이션에서 통신을 관리하기 위한 도구이지만, 목적과 구현 방법에서 차이가 있다.

**API Gateway**는 클라이언트와 백엔드 서비스 간의 통신을 중개하는 서버 역할을 한다. 클라이언트는 **API Gateway**를 통해 백엔드 서비스에 요청을 보내며, **API Gateway**는 이러한 요청을 전달하기 전에 필요한 인증, 인가, 로깅을 수행한다. **API Gateway**는 통합된 진입점을 제공하여 클라이언트와 백엔드 간의 통신을 단순화하고 보안과 모니터링을 강화한다.

반대로, **Service Mesh**는 분산 애플리케이션 내부의 서비스 간 통신을 관리한다. 각 서비스 인스턴스에는 서비스 간 통신을 중개하기 위한 사이드카 컨테이너가 있다. **Service Mesh**는 분산 추적, 보안, 로깅, 부하 분산과 같은 기능을 제공하여 서비스 간의 안전하고 효율적인 통신을 보장한다.

따라서 **API Gateway**는 클라이언트와 백엔드 서비스 간의 통신을 중개하여 외부에서 접근하는 서비스를 관리하고 보호한다. 반면, **Service Mesh**는 분산 애플리케이션 내부의 통신을 처리하여 애플리케이션을 보호하고 안정적으로 운영하게 한다.

#### Reference

- [Service Mesh vs Api Gateway](https://somaz.tistory.com/177)

---

### Q25. Reverse Proxy란?

> 한 줄 답: **서버 앞단에 위치해 클라이언트 요청을 대신 받아 백엔드로 전달하는 서버로, 로드밸런싱·SSL termination·캐싱·백엔드 은닉을 제공한다 (클라이언트를 대변하는 Forward Proxy와 방향이 반대).**

**역방향 프록시(Reverse Proxy)** 는 웹 서버 앞에 위치하여 클라이언트(예: 웹 브라우저)의 요청을 웹 서버로 전달하는 서버의 한 유형이다. 역방향 프록시와 순방향 프록시(forward proxy)의 주요 차이점은 서비스의 방향이다. 순방향 프록시는 사용자와 인터넷의 방대한 자원 사이의 게이트웨이 역할을 하는 반면, 역방향 프록시는 인터넷과 더 작은 서버 그룹 사이의 게이트웨이 역할을 한다.

#### 역방향 프록시의 기능

- **부하 분산(Load Balancing)**: 클라이언트 요청을 여러 서버에 고르게 분산해 처리 속도와 안정성을 높인다.
- **글로벌 서버 부하 분산(Global Server Load Balancing)**: 클라이언트의 지리적 위치를 기준으로 가장 가까운 서버로 요청을 라우팅하여 사용자 응답 시간을 단축한다.
- **SSL 암호화(SSL Encryption)**: SSL 인증서를 개별 서버마다 관리하는 대신 한 곳에서 중앙 집중식으로 관리한다.
- **콘텐츠 캐싱(Caching Content)**: 웹 서버의 정적·동적 콘텐츠를 프록시에 캐시해 제공하여 서버 부하를 줄인다.
- **압축(Compression)**: 클라이언트에 파일을 보내기 전에 압축하여 응답 대역폭을 줄인다.
- **보안 및 익명성(Security and Anonymity)**: 백엔드 서버의 특성과 출처를 숨겨 보안을 제공한다.

#### 역방향 프록시 도구의 예: Nginx

Nginx는 웹 서버, 로드 밸런서, HTTP 캐시, 메일 프록시로 쓰일 뿐만 아니라, 세계에서 가장 인기 있는 역방향 프록시 서버 중 하나이기도 하다. 고성능, 안정성, 풍부한 기능, 간단한 구성, 낮은 리소스 사용량으로 잘 알려져 있다.

```nginx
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

- `upstream backend`는 서로 다른 가중치를 가진 서버 백엔드 그룹을 정의한다(지정되지 않으면 각 가중치는 동일하다). 이를 통해 Nginx는 트래픽을 서로 다른 서버로 전달할 뿐만 아니라, 가중치가 더 높은 서버에 더 많은 트래픽을 할당함으로써 부하를 분산할 수 있다.
- `proxy_pass` 지시어는 요청을 업스트림 서버 그룹으로 전달한다.
- `proxy_set_header` 지시어는 백엔드 서버로 전달되는 요청 헤더를 수정한다. 여기에는 실제 클라이언트 IP 주소와 기타 세부 정보를 백엔드로 전달하는 것이 포함될 수 있다.

---

<br/>

## 참고 자료

- [← KR_네트워크.md로 돌아가기](KR_네트워크)
