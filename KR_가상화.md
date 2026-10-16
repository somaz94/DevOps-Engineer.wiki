# 가상화 & 컨테이너 기술

DevOps 엔지니어를 위한 가상화 핵심 개념 정리. 상세 내용은 각 링크를 클릭하세요.

<br/>

## 주요 용어 통합 정리

### 가상화 개념

- **가상화**: 물리적 장치·리소스의 가상 버전을 소프트웨어로 생성하는 기술
- **하이퍼바이저 가상화 (Type 1)**: 하드웨어 위에서 직접 실행 — 베어메탈 가상화 (VMware ESXi, Hyper-V)
- **호스트 가상화 (Type 2)**: 호스트 OS 위에서 실행 — 개발·테스트용 (VirtualBox, VMware Workstation)
- **전 가상화**: 하드웨어 완전 에뮬레이션 — 게스트 OS 수정 불필요
- **반 가상화**: 게스트 OS가 하이퍼바이저 인식·직접 통신 — I/O 성능 우수
- **컨테이너 가상화**: 호스트 OS 커널 공유, 앱과 의존성만 격리 — VM보다 경량 (Docker, Kubernetes)

### 스토리지 가상화

- **RAID**: 복수 물리 디스크를 하나의 논리 장치로 결합 — 성능·이중화 향상
- **LVM (Logical Volume Manager)**: 물리 스토리지 위에 추상화 계층 — 유연한 크기 조정

### Docker 핵심 개념

- **Docker**: Linux cgroups·네임스페이스·OverlayFS를 활용한 컨테이너 실행 플랫폼
- **Dockerfile**: 이미지 빌드 명령을 정의하는 텍스트 파일 (FROM, RUN, COPY, CMD, EXPOSE, ENV)
- **Docker Compose**: `docker-compose.yml`로 멀티 컨테이너 앱을 정의·실행하는 도구
- **Docker Hub**: Docker 이미지 공개 저장소
- **cgroups**: 프로세스 그룹의 CPU·메모리·I/O 리소스 제한
- **네임스페이스**: PID·네트워크·마운트 등을 컨테이너별로 격리
- **Docker-in-Docker (DinD)**: CI 러너 컨테이너 안에서 별도 Docker 데몬(dockerd)을 띄워 이미지를 빌드하는 방식 — `docker:dind` 사이드카는 privileged로 실행해야 함(dockerd가 파일 시스템 마운트·cgroup 설정·장치 접근 등 호스트 수준 권한을 씀)
- **Kaniko**: Docker 데몬 없이(daemonless) userspace에서 Dockerfile을 실행해 이미지를 빌드하는 도구 — non-privileged로 동작해 CI/Kubernetes 친화적이며 레이어 캐시(`--cache`) 지원. 원 프로젝트는 2025-06-03에 보관(archive)되었고 Chainguard 포크가 보안 패치만 이어 감(공개 이미지 없음)
- **BuildKit**: Docker Engine 23.0부터 Linux의 기본 빌드 엔진(병렬 빌드·캐시 mount·멀티아치) — 드라이버: `docker`(내장), `docker-container`(로컬 컨테이너/DinD 위), `kubernetes`, `remote`
- **buildx**: BuildKit을 구동하는 Docker CLI 프론트엔드(`docker buildx`) — `binfmt`/QEMU로 amd64+arm64 멀티아치 manifest list 빌드

<br/>

## Q&A 목록

### Q1: 가상화란?

물리 리소스를 추상화하는 가상화 개념, RAID·LVM과의 차이, 전 가상화 vs 반 가상화, 그리고 호스트·컨테이너·하이퍼바이저 가상화의 특징과 활용 사례를 비교한다.

→ [상세 보기](KR_Virt_Basics)

---

### Q2: Docker & Dockerfile & Docker Compose

Docker의 동작 원리(cgroups·네임스페이스·OverlayFS), Dockerfile 문법과 이미지 빌드 과정, Docker Compose를 이용한 멀티 컨테이너 서비스 구성 방법을 정리한다.

→ [상세 보기](KR_Virt_Docker)

---

### Q3: CI에서 컨테이너 이미지를 어떻게 빌드하나? (DinD vs Kaniko vs BuildKit)

**핵심 문제**: CI 러너 자체가 컨테이너인데 그 안에서 `docker build`를 하려면 Docker 데몬이 필요하다 — 이를 해결하는 3가지 접근이 있다.

- **DinD**: `docker:dind` 사이드카를 **privileged**로 실행. 실제 dockerd가 실행되므로 privileged 비용을 감수하는 대신 완전한 Docker 호환성을 얻는다 — 보안 트레이드오프에도 여전히 널리 쓰이는 이유다. 장점:
  - **완전한 Docker 호환성**: 모든 Docker 기능·명령을 그대로 사용 — buildx 멀티아치, `docker compose`, BuildKit 고급 기능, 특수 빌드 등. Kaniko의 일부 Dockerfile 명령·기능 제약이 없다.
  - **빌드 후 즉시 실행·테스트**: 방금 빌드한 이미지를 같은 잡 안에서 바로 `docker run`으로 띄워 통합/스모크 테스트가 가능하다(데몬리스 빌더는 이미지 실행 불가).
  - **익숙한 워크플로우**: 로컬에서 쓰던 `docker build` 명령·Dockerfile을 CI에서 그대로 사용 — 학습 곡선이 낮고 로컬↔CI 동작이 일치한다.
  - **잡별 격리된 데몬**: 각 CI 잡이 독립된 dockerd 사이드카를 가져 빌드 환경이 격리되고, 다른 잡의 데몬 상태·캐시 오염이 없다.

  단점: privileged는 호스트 커널 접근을 뜻해 보안상 영향 범위(blast radius)가 커지고, 중첩 오버헤드가 있으며, 잡마다 새 데몬이 떠서 레이어 캐시가 남지 않는다 — 기본으로는 빌드마다 이미지의 모든 레이어를 다시 받으므로 `--cache-from`으로 레지스트리 이미지를 캐시로 지정해야 하고, `/var/lib/docker` 볼륨을 여러 데몬이 함께 쓰게 하는 것은 위험하다(데몬은 그 디렉터리를 혼자 쓴다고 가정한다).
- **Kaniko**: 데몬리스·**non-privileged**. 장점: 보안(privileged 불필요), Kubernetes 친화, 레이어 캐시. 단점: 멀티아치·고급 BuildKit 기능 제약, 일부 Dockerfile 명령의 호환성 문제, 그리고 원 프로젝트가 2025-06-03에 보관(archive)되어 더는 개발되지 않는다는 점(Chainguard 포크가 보안 패치만 이어 가고, `gcr.io/kaniko-project/executor` 이미지는 더 갱신되지 않는다).
- **BuildKit + buildx**: Docker의 기본 빌더. `docker-container` 드라이버는 (DinD 등) 로컬 컨테이너 위에서, `remote`/`kubernetes` 드라이버는 별도 BuildKit 파드에 연결한다. 멀티아치(binfmt)·병렬 빌드·캐시 mount에 강점이 있다.

| 빌더 | Docker 데몬 | privileged | 멀티아치 | 캐시 | CI·K8s 적합성 |
|---|---|---|---|---|---|
| DinD | 필요 (dockerd) | 필요 | 가능 (buildx) | 레지스트리 캐시 (`--cache-from`) | 동작하나 privileged |
| Kaniko | 불필요 | 불필요 | 제약 | 레이어 캐시 (`--cache`) | 우수 (단, 원 프로젝트는 2025-06 보관) |
| BuildKit (buildx) | 드라이버에 따라 다름 | 띄우는 방식에 따라 다름 (rootless 모드면 privileged는 불필요하나, 컨테이너 안에서는 seccomp·AppArmor 제한을 풀고 `systempaths=unconfined` 또는 `--oci-worker-no-process-sandbox`가 필요) | 가능 (binfmt) | 캐시 mount | 우수 (remote/k8s 드라이버) |

**실무 패턴**: 용도별로 나눠 쓰는 게 흔하다 — 애플리케이션 이미지는 **Kaniko**(non-privileged)로, amd64+arm64 멀티아치 공용 이미지는 **DinD + buildx(docker-container 드라이버)**로 빌드한다. 다만 Kaniko 원 프로젝트가 2025-06-03에 보관된 뒤로는, 새로 구성한다면 non-privileged 쪽에 **BuildKit rootless**나 **Buildah**를 쓰는 편이 낫다 — GitLab 문서도 Kaniko 페이지를 removed로 표시해 Buildah 등을 대안으로 들고, BuildKit 페이지는 BuildKit rootless를 Kaniko를 대신할 방법으로 소개한다(2026-10 확인).

<br/>

## 참고 자료

- [Docker 공식 문서](https://docs.docker.com/)
- [Docker Compose 공식 문서](https://docs.docker.com/compose/)
- [Kaniko (GitHub, 2025-06-03 보관)](https://github.com/GoogleContainerTools/kaniko)
- [Kaniko 포크 (Chainguard)](https://github.com/chainguard-dev/kaniko)
- [Docker BuildKit 문서](https://docs.docker.com/build/buildkit/)
- [BuildKit rootless 모드](https://github.com/moby/buildkit/blob/master/docs/rootless.md)
- [Docker buildx 문서](https://docs.docker.com/reference/cli/docker/buildx/)
- [가상화란?](https://somaz.tistory.com/178)
