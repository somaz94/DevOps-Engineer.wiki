# 리눅스 기본 개념 (Q1-Q2)

<br/>

## Q1: Linux의 기본 개념과 Monolithic Kernel 구조를 설명하세요

**질문**: Linux 운영체제의 기본 개념을 설명하고, Monolithic Kernel 아키텍처가 무엇인지 Microkernel과 비교하여 설명하세요. Linux Kernel의 5가지 주요 역할과 주요 구성요소를 포함해 주세요.

**답변**:

### 1. Linux 운영체제 개념

**Linux**는 1991년 Linus Torvalds가 개발한 **Unix 클론 운영체제**다.

커널은 하드웨어 자원을 관리하고, 프로세스를 효율적으로 실행하며, 애플리케이션이 의존하는 필수 서비스를 제공한다.

**Linux Kernel의 5가지 주요 역할:**

1. **프로세스 관리 (Process Management)**
   - CPU 스케줄링 및 프로세스 생성/종료
   - CFS (Completely Fair Scheduler) 사용

2. **메모리 관리 (Memory Management)**
   - 가상 메모리, 페이징, 스와핑
   - 각 프로세스에 독립적 주소 공간 제공

3. **장치 관리 (Device Management)**
   - 장치 드라이버로 하드웨어 제어
   - /dev/ 디렉터리에 장치 파일 제공

4. **파일 시스템 관리 (File System Management)**
   - VFS로 여러 파일 시스템 지원
   - ext4, XFS, Btrfs 등

5. **네트워크 스택 (Network Stack)**
   - TCP/IP 프로토콜 구현
   - 네트워크 인터페이스 관리

**Linux Kernel의 주요 구성요소:**

- **시스템 호출 인터페이스**: 사용자 공간 애플리케이션이 커널 기능을 요청하는 창구
- **커널 모듈**: 실행 중인 커널에 동적으로 로드할 수 있는 코드 (장치 드라이버, 파일 시스템 드라이버)
- **프로세스 간 통신(IPC)**: 파이프, 메시지 큐, 공유 메모리 등
- **보안 및 액세스 제어**: SELinux, AppArmor 등

### 2. Monolithic Kernel vs Microkernel

**Monolithic Kernel**은 프로세스 스케줄링, 메모리 관리, 파일 시스템, 장치 드라이버, 네트워크 스택 같은 핵심 기능을 모두 커널 공간(Kernel Space)의 단일 주소 공간에서 실행하는 구조다.
구성요소끼리 함수 호출로 직접 통신하므로 오버헤드가 작다.

**Microkernel**은 IPC, 기본 스케줄링, 주소 공간 관리처럼 최소한의 기능만 커널 공간에 두고, 장치 드라이버·파일 시스템·네트워크 스택은 사용자 공간(User Space)의 서버 프로세스로 실행하는 구조다.
구성요소끼리 메시지 전달(IPC)로 통신한다.
대표적인 예로 MINIX 3, QNX, seL4가 있다.

**Linux는 Monolithic Kernel이다.**
다만 커널 모듈(LKM, Loadable Kernel Module)을 지원하므로 드라이버나 파일 시스템을 재부팅 없이 `modprobe`로 로드·언로드할 수 있다.
모듈도 커널 공간에서 실행되므로, 버그가 있는 드라이버 하나가 커널 전체를 멈추게(Kernel Panic) 할 수 있다는 점은 그대로다.

| 항목 | Monolithic Kernel | Microkernel |
|------|------------------|-------------|
| **커널 공간에서 실행되는 기능** | 스케줄러, 메모리, 파일 시스템, 드라이버, 네트워크 스택 전부 | IPC, 기본 스케줄링, 주소 공간 관리만 |
| **구성요소 간 통신** | 함수 호출 (빠름) | IPC 메시지 전달 (컨텍스트 스위칭 비용) |
| **성능** | 높음 | 상대적으로 낮음 |
| **격리·안정성** | 드라이버 장애가 커널 전체 장애로 이어질 수 있음 | 드라이버 장애가 해당 서버 프로세스에 국한되어 재시작 가능 |
| **코드 규모** | 커널 코드가 큼 | 커널 코드가 작아 검증이 쉬움 (seL4는 정형 검증 완료) |
| **대표 예** | Linux, FreeBSD | MINIX 3, QNX, seL4 |

### 3. User Space vs Kernel Space

CPU는 실행 중인 코드의 권한 수준(Privilege Level)을 하드웨어로 구분한다.
x86에서는 이를 링(Ring)이라 부르며, Ring 0이 가장 높은 권한이고 Ring 3이 가장 낮다.
Linux는 Ring 0과 Ring 3 두 단계만 사용한다(ARM64에서는 EL1과 EL0이 같은 역할을 한다).

- **커널 공간**: Ring 0에서 실행된다. 커널 본체, 커널 모듈, 장치 드라이버가 여기서 동작하며 모든 메모리와 특권 명령에 접근할 수 있다.
- **사용자 공간**: Ring 3에서 실행된다. 셸, 웹 서버, 데이터베이스 같은 애플리케이션과 glibc 같은 라이브러리가 여기서 동작하며, 하드웨어나 다른 프로세스의 메모리에 직접 접근할 수 없다.

사용자 프로그램은 **시스템 호출**로만 커널 기능을 쓸 수 있다.
예를 들어 프로그램이 `read()`를 호출하면 glibc 래퍼가 시스템 호출 번호와 인자를 레지스터에 넣고 `syscall` 명령(x86_64)을 실행한다.
CPU는 Ring 0으로 전환해 커널의 시스템 호출 핸들러로 진입하고, 커널은 인자를 검증한 뒤 VFS와 파일 시스템 드라이버를 거쳐 데이터를 읽어 사용자 버퍼로 복사한다.
작업이 끝나면 `sysret`으로 Ring 3에 복귀한다.
프로세스가 어떤 시스템 호출을 하는지는 `strace`로 관찰할 수 있다.

이렇게 나누는 이유는 **안정성**과 **보안**이다.
사용자 프로그램이 잘못된 포인터를 참조해도 해당 프로세스만 Segmentation fault로 종료되고 커널과 다른 프로세스는 계속 동작한다.
또한 파일 권한 검사나 자원 할당을 커널이 강제하므로 일반 프로세스가 이를 우회할 수 없다.
앞서 본 것처럼 Monolithic Kernel인 Linux에서는 드라이버도 커널 공간에서 실행되므로, 이 보호는 드라이버 버그에는 적용되지 않는다.

| 항목 | User Space | Kernel Space |
|------|-----------|--------------|
| **CPU 권한 수준** | Ring 3 (x86), EL0 (ARM64) | Ring 0 (x86), EL1 (ARM64) |
| **실행 주체** | 애플리케이션, 라이브러리 (glibc 등) | 커널 본체, 커널 모듈, 장치 드라이버 |
| **하드웨어·메모리 접근** | 직접 불가, 시스템 호출로 커널에 요청 | 직접 접근 가능 |
| **주소 공간** | 프로세스마다 독립 | 모든 프로세스가 공유하는 커널 영역 |
| **장애 영향** | 해당 프로세스만 종료 (Segmentation fault) | 시스템 전체 중단 가능 (Kernel Panic) |

---

<br/>

## Q2: Red Hat 계열과 Debian 계열 배포판 비교

**질문**: Red Hat 계열(RHEL, CentOS, Fedora)과 Debian 계열(Debian, Ubuntu) 배포판의 차이점을 패키지 관리자, 릴리스 정책, 상업적 지원 측면에서 비교 설명하세요.

**답변**:

### 배포판 비교표

| 특징 | Red Hat 계열 | Debian 계열 |
|------|------------|-------------|
| **패키지 관리자** | `yum` / `dnf` | `apt` |
| **패키지 형식** | RPM | DEB |
| **릴리스 주기** | RHEL: 3년, Fedora: 6개월 | Debian: 2년, Ubuntu LTS: 2년 |
| **지원 기간** | RHEL: 10년 | Ubuntu LTS: 5년 |
| **Init 시스템** | systemd | systemd |
| **레거시 서비스 명령** | `service`, `chkconfig` (RHEL 6 이하) | `service`, `update-rc.d` (Debian 7, Ubuntu 14.10 이하) |
| **현재 서비스 명령** | `systemctl` | `systemctl` |
| **네트워크 설정 도구** | NetworkManager (`nmcli`) | Ubuntu: netplan, Debian: ifupdown |
| **보안 모듈** | SELinux | AppArmor |
| **방화벽** | firewalld | ufw |
| **상업적 지원** | Red Hat 공식 지원 | Canonical (Ubuntu) |
| **지원 아키텍처** | x86_64, aarch64, IBM Power (ppc64le), IBM Z (s390x) | 공식 지원 범위가 넓음: amd64, arm64, armhf, ppc64el, s390x 등 |
| **보안 업데이트** | Red Hat이 구독자에게 제공 | Debian Security Team (Debian), Ubuntu Security Team (Ubuntu) |
| **커뮤니티** | Fedora가 커뮤니티 주도로 신기술을 먼저 검증하고 RHEL로 이어짐 | Debian 자체가 전적으로 커뮤니티 주도 |

### 서비스 관리와 디렉터리 구조 비교

지금은 두 계열 모두 systemd를 쓰므로 서비스 제어 명령은 `systemctl`로 같다.
systemd 이전에는 `/etc/init.d/`의 SysV init 스크립트를 `service`로 제어했고, RHEL 6과 Ubuntu 9.10~14.10은 Upstart를 썼다.
`service` 명령은 지금도 `systemctl`을 호출하는 호환용 래퍼로 남아 있다.
차이는 주로 패키지 이름과 설정 파일 위치에서 드러난다.

| 항목 | Red Hat 계열 | Debian 계열 |
|------|------------|-------------|
| **서비스 기본 옵션 파일** | `/etc/sysconfig/<service>` | `/etc/default/<service>` |
| **네트워크 인터페이스 설정** | `/etc/sysconfig/network-scripts/ifcfg-*` (레거시), `/etc/NetworkManager/system-connections/` | `/etc/network/interfaces` (Debian), `/etc/netplan/*.yaml` (Ubuntu) |
| **Apache 패키지·서비스 이름** | `httpd` | `apache2` |
| **Apache 설정 디렉터리** | `/etc/httpd/` | `/etc/apache2/` |
| **시스템 로그** | `/var/log/messages` | `/var/log/syslog` |
| **인증 로그** | `/var/log/secure` | `/var/log/auth.log` |

RHEL 9부터 `ifcfg` 형식은 폐기 예정(deprecated)이며, NetworkManager의 keyfile 형식(`.nmconnection`)이 기본이다.
Ubuntu의 netplan은 YAML 설정을 읽어 systemd-networkd나 NetworkManager용 설정으로 변환한다.
Debian 12부터는 rsyslog가 기본 설치되지 않아 `/var/log/syslog` 대신 `journalctl`로 로그를 본다.

### 패키지 관리 명령어 비교

| 작업 | Red Hat (YUM/DNF) | Debian (APT) |
|------|-------------------|-------------|
| **패키지 설치** | `sudo dnf install nginx` | `sudo apt install nginx` |
| **패키지 제거** | `sudo dnf remove nginx` | `sudo apt remove nginx` |
| **패키지 검색** | `dnf search nginx` | `apt search nginx` |
| **시스템 업데이트** | `sudo dnf upgrade` | `sudo apt update && sudo apt upgrade` |
| **캐시 정리** | `sudo dnf clean all` | `sudo apt clean` |
| **패키지 인덱스 갱신** | `sudo dnf check-update` | `sudo apt update` |
| **저장소 추가** | `sudo dnf config-manager --add-repo <repo-url>` | `sudo add-apt-repository '<deb-line>'` |
| **설치된 패키지 목록** | `dnf list installed` / `rpm -qa` | `apt list --installed` |
| **파일을 제공하는 패키지 찾기** | `dnf provides /usr/sbin/nginx` | `apt-file search /usr/sbin/nginx` |
| **사용하지 않는 의존성 제거** | `sudo dnf autoremove` | `sudo apt autoremove` |
| **패키지 상세 정보** | `dnf info nginx` | `apt show nginx` |
| **깨진 의존성 검사** | `dnf check` | `sudo apt-get check` |

`apt-file`은 기본 설치되어 있지 않으므로 `sudo apt install apt-file`로 설치하고 `sudo apt-file update`로 인덱스를 먼저 받아야 한다.
구버전 RHEL/CentOS에서는 `dnf` 대신 `yum`을 쓴다(`dnf config-manager`는 `dnf-plugins-core` 패키지, `yum-config-manager`는 `yum-utils` 패키지에 들어 있다).

---

<br/>

## 참고 자료

- [← KR_리눅스.md로 돌아가기](KR_리눅스)
