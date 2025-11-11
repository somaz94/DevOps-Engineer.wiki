# Linux 시스템 관리 면접 가이드

## 주요 용어 통합 정리

### Linux Kernel & 아키텍처

- **Kernel (커널)**: 하드웨어와 소프트웨어 간 통신을 담당하는 운영체제의 핵심 부분
- **Monolithic Kernel (모놀리식 커널)**: 파일 시스템, 장치 드라이버, 메모리 관리 등이 단일 바이너리에 포함된 커널 구조 (Linux)
- **Microkernel (마이크로커널)**: 핵심 기능을 별도 프로세스로 분리한 커널 구조 (Minix, QNX)
- **Kernel Space (커널 공간)**: 커널이 실행되는 메모리 영역 (하드웨어 직접 접근 가능)
- **User Space (유저 공간)**: 일반 애플리케이션이 실행되는 메모리 영역 (제한된 권한)
- **System Call (시스템 콜)**: 유저 공간 애플리케이션이 커널 서비스를 요청하는 인터페이스 (open, read, write, fork 등)

### Shell & CLI

- **Shell (셸)**: 사용자와 운영체제 간의 인터페이스 역할을 하는 명령줄 해석기
- **bash (Bourne Again Shell)**: 가장 널리 사용되는 Unix/Linux 셸
- **zsh (Z Shell)**: bash보다 강력한 자동완성과 플러그인을 제공하는 셸
- **sh (Bourne Shell)**: 초기 Unix 셸, POSIX 표준 기반
- **Terminal Emulator (터미널 에뮬레이터)**: 그래픽 환경에서 터미널을 제공하는 프로그램 (GNOME Terminal, iTerm2)
- **TTY (Teletype)**: 물리적 또는 가상 터미널 장치

### 파일 시스템

- **Filesystem (파일 시스템)**: 데이터를 저장하고 조직화하는 방법
- **ext4 (Fourth Extended Filesystem)**: Linux의 기본 저널링 파일 시스템
- **XFS**: 고성능 저널링 파일 시스템 (대용량 파일에 최적화)
- **Btrfs (B-tree Filesystem)**: 스냅샷, RAID, 압축 등을 지원하는 최신 파일 시스템
- **inode (Index Node)**: 파일의 메타데이터(권한, 소유자, 크기, 타임스탬프)를 저장하는 데이터 구조
- **Mount Point (마운트 포인트)**: 파일 시스템이 디렉터리 트리에 연결되는 위치
- **fstab (/etc/fstab)**: 부팅 시 자동으로 마운트할 파일 시스템 설정 파일
- **VFS (Virtual File System)**: 다양한 파일 시스템을 통합된 인터페이스로 제공하는 추상화 계층

### 패키지 관리

- **Package Manager (패키지 매니저)**: 소프트웨어 설치, 업데이트, 제거를 관리하는 도구
- **APT (Advanced Package Tool)**: Debian 계열의 패키지 관리 시스템
- **YUM (Yellowdog Updater Modified)**: Red Hat 계열의 전통적인 패키지 관리자
- **DNF (Dandified YUM)**: YUM의 차세대 패키지 관리자 (RHEL 8+, Fedora 22+)
- **RPM (Red Hat Package Manager)**: Red Hat 계열의 패키지 포맷 (.rpm)
- **DEB (Debian Package)**: Debian 계열의 패키지 포맷 (.deb)
- **Repository (저장소)**: 패키지가 저장된 서버
- **Dependency (의존성)**: 패키지가 동작하기 위해 필요한 다른 패키지

### 프로세스 관리

- **Process (프로세스)**: 실행 중인 프로그램의 인스턴스
- **PID (Process ID)**: 각 프로세스에 부여되는 고유 번호
- **PPID (Parent Process ID)**: 부모 프로세스의 PID
- **Daemon (데몬)**: 백그라운드에서 실행되는 프로세스 (예: sshd, httpd)
- **Fork**: 부모 프로세스가 자식 프로세스를 생성하는 시스템 콜
- **Zombie Process (좀비 프로세스)**: 종료되었지만 부모 프로세스가 종료 상태를 회수하지 않은 프로세스
- **Orphan Process (고아 프로세스)**: 부모 프로세스가 먼저 종료된 프로세스 (init/systemd가 입양)
- **Nice Value**: 프로세스 우선순위 (-20 ~ 19, 낮을수록 높은 우선순위)

### 사용자 & 권한 관리

- **/etc/passwd**: 사용자 계정 정보 파일 (username:x:UID:GID:GECOS:home:shell)
- **/etc/shadow**: 암호화된 비밀번호 저장 파일 (root만 읽기 가능)
- **/etc/group**: 그룹 정보 파일
- **/etc/skel**: 새 사용자 생성 시 홈 디렉터리에 복사되는 템플릿 파일들
- **UID (User ID)**: 사용자를 식별하는 숫자 (root=0)
- **GID (Group ID)**: 그룹을 식별하는 숫자
- **chmod**: 파일 권한 변경 명령어 (Symbolic: u+x, Numeric: 755)
- **chown**: 파일 소유자 변경 명령어
- **umask**: 새 파일 생성 시 기본 권한 마스크
- **sudo**: 다른 사용자(주로 root) 권한으로 명령 실행
- **sudoers (/etc/sudoers)**: sudo 권한 설정 파일

### Init 시스템 & 서비스 관리

- **systemd**: 최신 Linux 배포판의 init 시스템 및 서비스 매니저
- **systemctl**: systemd 서비스 제어 명령어
- **Unit**: systemd가 관리하는 개체 (Service, Socket, Device, Mount, Timer 등)
- **Target**: systemd의 런레벨 개념 (multi-user.target, graphical.target)
- **SysVinit**: 전통적인 Unix 스타일 init 시스템 (/etc/init.d/)
- **Upstart**: Ubuntu에서 사용했던 이벤트 기반 init 시스템 (현재는 systemd로 전환)

### 보안

- **SELinux (Security-Enhanced Linux)**: Red Hat 계열의 강제 접근 제어(MAC) 보안 모듈
- **AppArmor**: Debian/Ubuntu 계열의 MAC 보안 프레임워크
- **iptables**: 전통적인 Linux 방화벽 도구
- **firewalld**: iptables를 래핑한 동적 방화벽 관리 도구 (RHEL/CentOS)
- **UFW (Uncomplicated Firewall)**: iptables를 간편하게 사용하기 위한 도구 (Ubuntu)
- **SSH (Secure Shell)**: 암호화된 원격 접속 프로토콜
- **Key-based Authentication**: 비밀번호 대신 공개키/개인키로 인증하는 방식

### 네트워크 관리

- **ifconfig**: 네트워크 인터페이스 설정 명령어 (구형)
- **ip**: 네트워크 설정을 위한 최신 명령어 (iproute2 패키지)
- **netstat**: 네트워크 연결 및 통계 확인 (구형)
- **ss (Socket Statistics)**: netstat의 최신 대체 도구
- **NetworkManager**: 네트워크 연결을 자동으로 관리하는 서비스
- **nmcli**: NetworkManager CLI 도구
- **route**: 라우팅 테이블 관리 (구형, ip route로 대체)
- **/etc/hosts**: 정적 호스트 이름 매핑 파일
- **/etc/resolv.conf**: DNS 설정 파일

---

## Q1: Linux의 기본 개념과 Monolithic Kernel 구조를 설명하세요

**질문**: Linux 운영체제의 기본 개념을 설명하고, Monolithic Kernel 아키텍처가 무엇인지 Microkernel과 비교하여 설명하세요. Linux Kernel의 5가지 주요 역할과 주요 구성요소를 포함해 주세요.

**답변**:

### 1. Linux 운영체제 개념

**Linux**는 1991년 Linus Torvalds가 개발한 **Unix 클론 운영체제**로, 다음과 같은 특징을 가진다.

커널은 하드웨어 자원 관리, 프로세스의 효율적인 운영 보장, 애플리케이션이 의존하는 필수 서비스 제공을 담당한다.

**Linux Kernel의 5가지 주요 역할:**

1. **프로세스 관리 (Process Management)**
   - CPU 스케줄링 및 프로세스 생성/종료
   - CFS (Completely Fair Scheduler) 사용

2. **메모리 관리 (Memory Management)**
   - 가상 메모리, 페이징, 스와핑
   - 각 프로세스에 독립적 주소 공간 제공

3. **장치 관리 (Device Management)**
   - 장치 드라이버를 통한 하드웨어 제어
   - /dev/ 디렉터리를 통한 장치 파일 제공

4. **파일 시스템 관리 (File System Management)**
   - VFS를 통한 다양한 파일시스템 지원
   - ext4, XFS, Btrfs 등

5. **네트워크 스택 (Network Stack)**
   - TCP/IP 프로토콜 구현
   - 네트워크 인터페이스 관리

**Linux 커널의 주요 구성요소:**

- **시스템 호출 인터페이스**: 사용자 공간 애플리케이션과 커널 사이의 게이트웨이
- **커널 모듈**: 커널에서 동적으로 로드할 수 있는 부분 (장치 드라이버, 파일 시스템 드라이버)
- **프로세스 간 통신(IPC)**: 파이프, 메시지 큐, 공유 메모리 등
- **보안 및 액세스 제어**: SELinux, AppArmor 등

---

## Q2: RedHat 계열과 Debian 계열 배포판 비교

**질문**: RedHat 계열(RHEL, CentOS, Fedora)과 Debian 계열(Debian, Ubuntu) 배포판의 차이점을 패키지 관리자, 릴리스 정책, 상업적 지원 측면에서 비교 설명하세요.

**답변**:

### 배포판 비교표

| 특징 | RedHat 계열 | Debian 계열 |
|------|------------|-------------|
| **Package Manager** | `yum` / `dnf` | `apt` |
| **Package Format** | RPM | DEB |
| **Release Cycle** | RHEL: 3년, Fedora: 6개월 | Debian: 2년, Ubuntu LTS: 2년 |
| **Support Period** | RHEL: 10년 | Ubuntu LTS: 5년 |
| **Init System** | systemd | systemd |
| **Security Module** | SELinux | AppArmor |
| **Firewall** | firewalld | ufw |
| **Commercial Support** | Red Hat 공식 지원 | Canonical (Ubuntu) |

### 패키지 관리 명령어 비교

| 작업 | Debian (APT) | Red Hat (YUM/DNF) |
|------|-------------|-------------------|
| **패키지 설치** | `sudo apt install nginx` | `sudo dnf install nginx` |
| **패키지 제거** | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| **패키지 검색** | `apt search nginx` | `dnf search nginx` |
| **시스템 업데이트** | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` |
| **캐시 정리** | `sudo apt clean` | `sudo dnf clean all` |

---

## Q3: Linux 파일 권한과 사용자 관리

**질문**: Linux의 파일 권한 시스템(rwx)을 설명하고, chmod, chown, /etc/passwd, /etc/shadow, /etc/skel의 역할을 설명하세요.

**답변**:

### 파일 권한 구조

```bash
ls -l /etc/hosts
-rw-r--r-- 1 root root 220 Nov 6 10:00 /etc/hosts
│││││││││  │ │    │    │   │          └─ 파일명
│││││││││  │ │    │    │   └─ 수정 시간
│││││││││  │ │    │    └─ 파일 크기
│││││││││  │ │    └─ 그룹
│││││││││  │ └─ 소유자
│││││││││  └─ 링크 수
│││││││└─ 기타 사용자 권한 (r--)
││││││└─ 그룹 권한 (r--)
│││└─ 소유자 권한 (rw-)
││└─ 특수 권한 (setuid, setgid, sticky bit)
│└─ 파일 타입 (- = 일반 파일, d = 디렉터리, l = 심볼릭 링크)
```

### chmod (권한 변경)

```bash
# Symbolic 방식
chmod u+x file.sh       # 소유자에게 실행 권한 추가
chmod g-w file.txt      # 그룹 쓰기 권한 제거
chmod o=r file.txt      # 기타 사용자는 읽기만

# Numeric 방식 (8진수)
chmod 755 file.sh       # rwxr-xr-x
chmod 644 file.txt      # rw-r--r--
chmod 600 ~/.ssh/id_rsa # rw-------

# 권한 숫자 계산
# r = 4, w = 2, x = 1
# 755 = rwxr-xr-x = (4+2+1)(4+0+1)(4+0+1)
```

### /etc/passwd 구조

```bash
cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
somaz:x:1000:1000:Somaz User:/home/somaz:/bin/bash
 │   │ │   │   │         │            └─ 기본 셸
 │   │ │   │   │         └─ 홈 디렉터리
 │   │ │   │   └─ GECOS (사용자 설명)
 │   │ │   └─ GID (그룹 ID)
 │   │ └─ UID (사용자 ID, root=0)
 │   └─ 비밀번호 (x = /etc/shadow에 저장)
 └─ 사용자명
```

### /etc/shadow (비밀번호 저장)

```bash
sudo cat /etc/shadow
root:$6$xyz...:19000:0:99999:7:::
 │    │        │     │  │    │
 │    │        │     │  │    └─ 경고 기간
 │    │        │     │  └─ 최대 사용 기간
 │    │        │     └─ 최소 사용 기간
 │    │        └─ 마지막 변경일
 │    └─ 암호화된 비밀번호 ($6$ = SHA-512)
 └─ 사용자명
```

### /etc/skel (사용자 템플릿)

```bash
# /etc/skel 내용
ls -la /etc/skel/
.bash_logout
.bashrc
.profile

# 새 사용자 생성 시 자동 복사
sudo useradd -m newuser
# → /home/newuser/에 /etc/skel/ 내용 복사됨
```

---

## Q4: systemd 서비스 관리

**질문**: systemd의 주요 개념과 서비스 관리 방법을 설명하세요. Unit 파일 작성 방법과 주요 명령어를 포함하세요.

**답변**:

### systemd 기본 개념

systemd는 최신 Linux 배포판의 **init 시스템 및 서비스 매니저**입니다.

**주요 Unit 타입:**
- **Service**: 데몬 프로세스 (.service)
- **Socket**: IPC 소켓 (.socket)
- **Target**: 여러 Unit 그룹 (.target)
- **Mount**: 파일시스템 마운트 (.mount)
- **Timer**: 크론 작업 대체 (.timer)

### systemctl 명령어

```bash
# 서비스 시작/중지/재시작
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx    # 설정만 재로드

# 부팅 시 자동 시작 설정
sudo systemctl enable nginx
sudo systemctl disable nginx

# 상태 확인
systemctl status nginx
systemctl is-active nginx      # active/inactive
systemctl is-enabled nginx     # enabled/disabled

# 전체 서비스 목록
systemctl list-units --type=service
systemctl list-unit-files --type=service
```

### Service Unit 파일 작성

```bash
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/start.sh
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

### 서비스 등록 및 활성화

```bash
# Unit 파일 리로드
sudo systemctl daemon-reload

# 서비스 시작 및 활성화
sudo systemctl enable --now myapp.service

# 로그 확인
journalctl -u myapp.service
journalctl -u myapp.service -f  # 실시간
journalctl -u myapp.service --since today
```

---

## Q5: 네트워크 관리 명령어

**질문**: Linux의 네트워크 관리 명령어(ip, ss, route)를 설명하고, 실무 활용 사례를 제시하세요.

**답변**:

### ip 명령어 (iproute2)

```bash
# 네트워크 인터페이스 확인
ip link show
ip addr show
ip addr show eth0

# IP 주소 추가/삭제
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip addr del 192.168.1.100/24 dev eth0

# 인터페이스 활성화/비활성화
sudo ip link set eth0 up
sudo ip link set eth0 down

# 라우팅 테이블
ip route show
sudo ip route add default via 192.168.1.1
sudo ip route add 10.0.0.0/8 via 192.168.1.254

# ARP 테이블
ip neigh show
```

### ss 명령어 (Socket Statistics)

```bash
# TCP 연결 확인
ss -tunap
# -t: TCP
# -u: UDP
# -n: 숫자로 표시
# -a: 모든 소켓
# -p: 프로세스 정보

# 특정 포트 확인
ss -tunap | grep :80
ss -tulpn | grep :22

# 연결 통계
ss -s
```

### 네트워크 트러블슈팅

```bash
# 연결 테스트
ping -c 4 8.8.8.8
ping6 -c 4 2001:4860:4860::8888

# 경로 추적
traceroute google.com
mtr google.com  # 실시간 traceroute

# DNS 조회
dig google.com
nslookup google.com
host google.com

# 포트 스캔
nc -zv 192.168.1.1 22
nmap -p 22,80,443 192.168.1.1
```

---

## Q6: 프로세스 관리 및 모니터링

**질문**: Linux의 프로세스 관리 명령어(ps, top, htop, kill)를 설명하고, 프로세스 우선순위 조정 방법을 설명하세요.

**답변**:

### ps 명령어

```bash
# 기본 사용법
ps aux
ps -ef

# 특정 프로세스 검색
ps aux | grep nginx
pgrep -a nginx

# 프로세스 트리
ps auxf
pstree -p
```

### top / htop

```bash
# top 주요 키
# P: CPU 사용률 정렬
# M: 메모리 사용률 정렬
# k: 프로세스 종료
# r: nice 값 변경
# q: 종료

# htop (더 강력한 인터페이스)
sudo apt install htop
htop
```

### kill 시그널

```bash
# 주요 시그널
kill -l  # 모든 시그널 목록

# SIGTERM (15): 정상 종료 요청
kill 1234
kill -15 1234
kill -TERM 1234

# SIGKILL (9): 강제 종료
kill -9 1234
kill -KILL 1234

# SIGHUP (1): 재시작/설정 리로드
kill -HUP 1234

# 프로세스 이름으로 종료
pkill nginx
killall nginx
```

### 프로세스 우선순위

```bash
# nice 값: -20 ~ 19 (낮을수록 높은 우선순위)
# 일반 사용자: 0 ~ 19만 가능

# nice로 시작
nice -n 10 ./heavy-process.sh

# 실행 중인 프로세스 우선순위 변경
sudo renice -n -5 -p 1234
sudo renice -n 10 -u username
```

---

## Q7: Linux Kernel 관리 및 보안

**질문**: Linux Kernel 모듈 관리 방법과 SELinux/AppArmor의 차이점을 설명하세요.

**답변**:

### Kernel 모듈 관리

```bash
# 로드된 모듈 확인
lsmod
lsmod | grep e1000

# 모듈 정보
modinfo e1000e
modinfo -p e1000e  # 파라미터

# 모듈 로드
sudo modprobe e1000e
sudo insmod /path/to/module.ko

# 모듈 언로드
sudo modprobe -r e1000e
sudo rmmod e1000e

# 부팅 시 자동 로드
echo "e1000e" | sudo tee -a /etc/modules

# 모듈 블랙리스트
echo "blacklist nouveau" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
```

### SELinux vs AppArmor

**SELinux (Red Hat 계열):**

```bash
# 상태 확인
getenforce
sestatus

# 모드 변경
sudo setenforce 0  # Permissive
sudo setenforce 1  # Enforcing

# 영구 설정
sudo vi /etc/selinux/config
SELINUX=enforcing

# 컨텍스트 확인
ls -Z /var/www/html
ps -eZ | grep httpd

# 컨텍스트 변경
sudo chcon -t httpd_sys_content_t /var/www/html/index.html
sudo restorecon -Rv /var/www/html
```

**AppArmor (Debian/Ubuntu 계열):**

```bash
# 상태 확인
sudo aa-status

# 프로파일 모드
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx    # Enforce
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx   # Complain

# 프로파일 비활성화
sudo ln -s /etc/apparmor.d/usr.sbin.nginx /etc/apparmor.d/disable/
sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.nginx
```

---

## Q8: 리눅스 커널 파라미터 튜닝

**질문**: 리눅스에서 자주 사용하는 커널 파라미터(sysctl)를 설명하고, 네트워크 성능 최적화와 시스템 안정성 향상을 위한 주요 설정값을 제시하세요.

**답변**:

### 1. sysctl 기본 사용법

```bash
# 모든 커널 파라미터 확인
sysctl -a

# 특정 파라미터 확인
sysctl net.ipv4.ip_forward
sysctl vm.swappiness

# 파라미터 변경 (임시)
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w vm.swappiness=10

# 파라미터 변경 (영구)
sudo vi /etc/sysctl.conf
sudo sysctl -p  # 적용
```

---

### 2. 네트워크 성능 최적화

```bash
# /etc/sysctl.conf 또는 /etc/sysctl.d/99-network.conf

# TCP/IP 스택 최적화
net.core.rmem_max = 134217728               # TCP 수신 버퍼 최대값 (128MB)
net.core.wmem_max = 134217728               # TCP 송신 버퍼 최대값 (128MB)
net.core.rmem_default = 16777216            # 기본 수신 버퍼 (16MB)
net.core.wmem_default = 16777216            # 기본 송신 버퍼 (16MB)

# TCP 메모리 튜닝 (최소, 기본, 최대)
net.ipv4.tcp_rmem = 4096 87380 134217728
net.ipv4.tcp_wmem = 4096 65536 134217728

# 최대 연결 수 증가
net.core.somaxconn = 65535                  # Listen backlog 크기
net.core.netdev_max_backlog = 100000        # 네트워크 장치 큐 크기
net.ipv4.tcp_max_syn_backlog = 8192         # SYN 요청 대기열

# TIME_WAIT 소켓 재사용 (웹 서버, API 서버에 유용)
net.ipv4.tcp_tw_reuse = 1                   # TIME_WAIT 소켓 재사용 활성화
net.ipv4.tcp_fin_timeout = 30               # FIN-WAIT-2 타임아웃 (기본 60초)

# TCP keepalive 설정
net.ipv4.tcp_keepalive_time = 600           # Keepalive 시작 시간 (초)
net.ipv4.tcp_keepalive_intvl = 30           # Keepalive 간격
net.ipv4.tcp_keepalive_probes = 3           # Keepalive 재시도 횟수

# TCP Fast Open (TFO) - 연결 지연 감소
net.ipv4.tcp_fastopen = 3                   # 클라이언트(1) + 서버(2)

# IP 포워딩 (라우터, 쿠버네티스 노드)
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1

# 로컬 포트 범위 확대
net.ipv4.ip_local_port_range = 10000 65535
```

---

### 3. 보안 관련 설정

```bash
# SYN Flood 공격 방어
net.ipv4.tcp_syncookies = 1                 # SYN Cookie 활성화
net.ipv4.tcp_max_syn_backlog = 8192

# ICMP Redirect 비활성화 (MitM 공격 방지)
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0

# Source Routing 비활성화
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

# ICMP Echo 응답 비활성화 (선택적)
net.ipv4.icmp_echo_ignore_all = 0           # 0=활성화, 1=비활성화

# Reverse Path Filtering (스푸핑 방지)
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# 로그 기록 (Martian Packets)
net.ipv4.conf.all.log_martians = 1
```

---

### 4. 메모리 관리

```bash
# Swappiness (0~100, 낮을수록 RAM 우선 사용)
vm.swappiness = 10                          # 기본값: 60
# 0: 메모리 부족 시에만 Swap 사용
# 10: 성능 중시 (DB 서버 권장)
# 60: 기본값
# 100: 적극적으로 Swap 사용

# Dirty Page 관리 (파일 캐시)
vm.dirty_ratio = 15                         # 더티 페이지 비율 (전체 RAM 대비)
vm.dirty_background_ratio = 5               # 백그라운드 쓰기 시작 비율
vm.dirty_expire_centisecs = 3000            # 더티 페이지 만료 시간 (30초)
vm.dirty_writeback_centisecs = 500          # 쓰기 간격 (5초)

# OOM Killer 동작
vm.overcommit_memory = 0                    # 0=휴리스틱, 1=항상 허용, 2=엄격 제한
vm.panic_on_oom = 0                         # OOM 시 커널 패닉 여부

# Huge Pages (대용량 메모리 애플리케이션)
vm.nr_hugepages = 1024                      # Huge Page 개수
vm.hugetlb_shm_group = 1001                 # Huge Page 사용 그룹
```

---

### 5. 파일 시스템 및 커널 제한

```bash
# 파일 디스크립터 제한
fs.file-max = 2097152                       # 시스템 전체 최대 FD
fs.nr_open = 1048576                        # 프로세스당 최대 FD

# inotify 제한 (파일 감시)
fs.inotify.max_user_watches = 524288        # 사용자당 최대 감시 수
fs.inotify.max_user_instances = 512         # 인스턴스 수

# AIO (비동기 I/O)
fs.aio-max-nr = 1048576

# 커널 메시지 버퍼
kernel.printk = 4 4 1 7                     # 콘솔 로그 레벨

# 코어 덤프 설정
kernel.core_uses_pid = 1                    # 코어 덤프에 PID 포함
kernel.core_pattern = /var/crash/core.%e.%p.%h.%t
```

---

### 6. 쿠버네티스/Docker 환경 최적화

```bash
# 쿠버네티스 노드에서 필수 설정
net.bridge.bridge-nf-call-iptables = 1      # 브릿지 트래픽 iptables 통과
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1                     # IP 포워딩 활성화

# Conntrack 테이블 크기 (많은 Pod/Service 환경)
net.netfilter.nf_conntrack_max = 1048576
net.nf_conntrack_max = 1048576

# ARP 테이블 크기
net.ipv4.neigh.default.gc_thresh1 = 8192
net.ipv4.neigh.default.gc_thresh2 = 32768
net.ipv4.neigh.default.gc_thresh3 = 65536
```

---

### 7. 실무 적용 예제

**고성능 웹 서버 (Nginx/Apache):**

```bash
# /etc/sysctl.d/99-web-server.conf
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 100000
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 10000 65535
vm.swappiness = 10
fs.file-max = 2097152

# 적용
sudo sysctl -p /etc/sysctl.d/99-web-server.conf
```

**데이터베이스 서버 (MySQL/PostgreSQL):**

```bash
# /etc/sysctl.d/99-database.conf
vm.swappiness = 1                           # Swap 최소화
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5
kernel.shmmax = 68719476736                 # 공유 메모리 최대값 (64GB)
kernel.shmall = 4294967296
fs.file-max = 2097152

# Huge Pages (예: 10GB)
vm.nr_hugepages = 5120
```

**쿠버네티스 워커 노드:**

```bash
# /etc/sysctl.d/99-kubernetes.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
net.netfilter.nf_conntrack_max = 1048576
vm.swappiness = 0
fs.inotify.max_user_watches = 524288
fs.file-max = 2097152
```

---

### 8. 커널 파라미터 확인 및 검증

```bash
# 현재 설정 확인
sysctl -a | grep tcp_rmem
sysctl net.ipv4.tcp_tw_reuse

# 적용된 설정 검증
cat /proc/sys/net/ipv4/tcp_tw_reuse
cat /proc/sys/vm/swappiness

# 부팅 시 자동 적용 확인
sudo sysctl --system

# 설정 파일 위치
/etc/sysctl.conf                # 전통적 위치
/etc/sysctl.d/*.conf            # 우선 적용 (권장)
/run/sysctl.d/*.conf            # 런타임 설정
/usr/lib/sysctl.d/*.conf        # 시스템 기본값
```

---

### 9. 주요 파라미터 빠른 참조표

| 파라미터 | 기본값 | 권장값 | 용도 |
|---------|--------|--------|------|
| `vm.swappiness` | 60 | 10 | 웹/DB 서버 |
| `net.core.somaxconn` | 128 | 65535 | 고성능 웹 서버 |
| `net.ipv4.tcp_tw_reuse` | 0 | 1 | TIME_WAIT 재사용 |
| `fs.file-max` | 수십만 | 2097152 | 파일 디스크립터 |
| `net.ipv4.ip_forward` | 0 | 1 | 라우터/쿠버네티스 |
| `net.netfilter.nf_conntrack_max` | 65536 | 1048576 | 쿠버네티스 |
| `fs.inotify.max_user_watches` | 8192 | 524288 | IDE/빌드 툴 |

**주의사항:**
- 변경 전 반드시 백업 필요
- 프로덕션 환경은 테스트 후 적용
- 시스템 재부팅 시에도 유지되는지 확인 (`/etc/sysctl.conf` 또는 `/etc/sysctl.d/`)

---

## 참고 자료

- [What is Linux Kernel?](https://somaz.tistory.com/345)
- Linux Documentation: https://www.kernel.org/doc/
- RedHat Documentation: https://access.redhat.com/documentation
- Ubuntu Server Guide: https://ubuntu.com/server/docs
- sysctl Documentation: https://www.kernel.org/doc/Documentation/sysctl/
