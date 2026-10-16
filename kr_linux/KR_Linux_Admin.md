# 리눅스 시스템 관리 (Q3-Q6)

<br/>

## Q3: Linux 파일 권한과 사용자 관리

**질문**: Linux의 파일 권한 시스템(rwx)을 설명하고, chmod, chown, umask, /etc/passwd, /etc/shadow, /etc/skel의 역할을 설명하세요.

**답변**:

### 파일 권한 구조

```bash
ls -l /etc/hosts
-rw-r--r-- 1 root root 220 Nov 6 10:00 /etc/hosts
│└┬┘└┬┘└┬┘ │ │    │    │   │          └─ 파일명
│ │  │  │  │ │    │    │   └─ 수정 시간
│ │  │  │  │ │    │    └─ 파일 크기
│ │  │  │  │ │    └─ 그룹
│ │  │  │  │ └─ 소유자
│ │  │  │  └─ 링크 수
│ │  │  └─ 기타 사용자 권한 (r--)
│ │  └─ 그룹 권한 (r--)
│ └─ 소유자 권한 (rw-)
└─ 파일 타입 (- = 일반 파일, d = 디렉터리, l = 심볼릭 링크)
# 특수 권한(setuid, setgid, sticky bit)은 별도 자리 없이 x 자리에 s/t로 표시 (예: -rwsr-xr-x)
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

### chown (소유자 변경)

파일이나 디렉터리의 소유자와 소유 그룹을 바꾼다.
소유자 변경은 root(또는 `sudo`)만 할 수 있고, 일반 사용자는 자신이 속한 그룹으로 소유 그룹만 바꿀 수 있다.

```bash
# 문법: chown [OPTION] USER[:GROUP] FILE
sudo chown exampleuser file.txt          # 소유자만 변경
sudo chown exampleuser:devops file.txt   # 소유자와 그룹 함께 변경
sudo chown :devops file.txt              # 그룹만 변경 (chgrp devops file.txt와 동일)
sudo chown -R www-data:www-data /var/www # -R: 하위 디렉터리까지 재귀 변경

# 결과 확인
ls -l file.txt
-rw-r--r-- 1 exampleuser devops 220 Nov 6 10:00 file.txt
```

### umask (기본 권한 마스크)

`umask`는 새로 만드는 파일과 디렉터리에서 뺄 권한을 지정하는 마스크다.
파일은 666(rw-rw-rw-), 디렉터리는 777(rwxrwxrwx)을 기준으로 umask에 켜진 비트를 끈다.
파일 기준이 666인 이유는 새 파일에 실행 권한을 기본으로 주지 않기 때문이다.
대부분의 배포판 기본값인 022를 적용하면 파일은 644, 디렉터리는 755가 된다.

```bash
# 현재 umask 확인
umask       # 0022 (8진수)
umask -S    # u=rwx,g=rx,o=rx (기호 표기)

# 계산 예시 (umask 022)
# 파일:     666 → 644 (rw-r--r--)
# 디렉터리: 777 → 755 (rwxr-xr-x)
# 뺄셈이 아니라 비트 마스킹이다: 기본값 AND (NOT umask)
# 예: umask 033이면 파일은 633이 아니라 644

# 현재 셸에서만 변경
umask 027   # 파일 640, 디렉터리 750 (기타 사용자 접근 차단)

# 영구 적용: 셸 프로필(~/.bashrc, ~/.profile, /etc/profile 등)에 추가
echo 'umask 027' >> ~/.bashrc

# systemd 서비스에만 적용: Unit 파일 [Service] 섹션에 지정
# UMask=0027
```

### /etc/passwd 구조

```bash
cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
exampleuser:x:1000:1000:Example User:/home/exampleuser:/bin/bash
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

**기존 사용자에게 /etc/skel 적용하기**

`-m` 없이 사용자를 만들었거나 다른 이유로 홈 디렉터리가 생성되지 않았다면 `/etc/skel` 내용도 복사되지 않는다.
이때는 홈 디렉터리를 만들고 직접 복사한다.

```bash
sudo mkdir /home/exampleuser
sudo cp -r /etc/skel/. /home/exampleuser   # skel/. 로 지정해야 숨김 파일까지 복사된다
sudo chown -R exampleuser:exampleuser /home/exampleuser

# 로그인 셸이 /bin/sh라면 bash로 변경 (/etc/passwd의 마지막 필드가 바뀐다)
sudo usermod -s /bin/bash exampleuser
# exampleuser:x:1001:1001::/home/exampleuser:/bin/sh
# → exampleuser:x:1001:1001::/home/exampleuser:/bin/bash
```

이렇게 하면 홈 디렉터리가 생기고, bash 셸이 적용되며, `/etc/skel`의 파일이 모두 홈 디렉터리에 들어간다.

---

<br/>

## Q4: systemd 서비스 관리

**질문**: systemd의 주요 개념과 서비스 관리 방법을 설명하세요. Unit 파일 작성 방법과 주요 명령어를 포함하세요.

**답변**:

### systemd 기본 개념

systemd는 최신 Linux 배포판의 **init 시스템이자 서비스 매니저**다.

**주요 Unit 타입:**
- **Service**: 데몬 프로세스 (.service)
- **Socket**: IPC 소켓 (.socket)
- **Target**: 여러 Unit을 묶는 그룹 (.target)
- **Mount**: 파일 시스템 마운트 (.mount)
- **Timer**: 크론 작업 대체 (.timer)

### systemctl 명령어

```bash
# 서비스 시작/중지/재시작
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx    # 설정만 리로드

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
After=network-online.target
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

<br/>

## Q5: 네트워크 관리 명령어

**질문**: Linux의 네트워크 관리 명령어(ip, ss, route, nmcli)를 설명하고, 실무 활용 사례를 제시하세요.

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

`ifconfig`와 `netstat`는 각각 `ip`와 `ss`의 레거시 버전(net-tools 패키지)이다.
최신 배포판에는 기본 설치되지 않으므로 필요하면 `sudo apt install net-tools` 또는 `sudo dnf install net-tools`로 설치한다.

### nmcli (NetworkManager CLI)

`nmcli`는 NetworkManager를 제어하는 CLI다.
`ip`로 바꾼 설정은 재부팅하면 사라지지만, `nmcli`로 바꾼 연결(connection) 프로필은 저장되어 재부팅 후에도 유지된다.
RHEL 계열과 데스크톱 Ubuntu처럼 NetworkManager를 쓰는 시스템에서 사용한다.
netplan과 systemd-networkd로 네트워크를 구성하는 Ubuntu Server 등에서는 `/etc/netplan/*.yaml`을 수정하고 `sudo netplan apply`로 적용한다.

```bash
# 장치와 연결 상태 확인
nmcli device status
nmcli connection show
nmcli connection show eth0      # 특정 연결의 상세 설정

# 기존 연결에 고정 IP 설정
sudo nmcli con mod eth0 ipv4.addresses 192.0.2.10/24 ipv4.gateway 192.0.2.1 ipv4.method manual
sudo nmcli con mod eth0 ipv4.dns 192.0.2.53
sudo nmcli con up eth0          # 변경 내용 적용

# 새 연결 프로필 추가
sudo nmcli con add type ethernet ifname eth1 con-name static-eth1 \
  ipv4.addresses 192.0.2.20/24 ipv4.gateway 192.0.2.1 ipv4.method manual
sudo nmcli con up static-eth1
```

연결 이름은 장치 이름과 다를 수 있으므로(예: `Wired connection 1`) `nmcli connection show`로 먼저 확인한다.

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

<br/>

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

### 시스템 정보와 디스크 사용량

| 명령어 | 설명 |
|---|---|
| `vmstat 1 5` | 메모리, 프로세스, 인터럽트, CPU 활동을 1초 간격으로 5번 출력 |
| `df -h` | 파일 시스템별 남은 디스크 공간 |
| `du -sh /var/log` | 특정 디렉터리나 파일이 차지하는 디스크 공간 |
| `uname -a` | 커널 이름, 릴리스, 아키텍처 등 시스템 정보 |
| `lscpu` | CPU 아키텍처 정보 |
| `lsblk` | 블록 장치와 마운트 위치 목록 |

### 자주 쓰는 명령어 요약

| 분류 | 명령어 | 설명 |
|---|---|---|
| 디렉터리 이동 | `ls`, `cd`, `pwd` | 디렉터리 내용 보기, 현재 디렉터리 변경, 현재 경로 출력 |
| 생성·삭제 | `mkdir`, `rmdir`, `rm`, `touch` | 디렉터리 생성, 빈 디렉터리 삭제, 파일·디렉터리 삭제, 빈 파일 생성 또는 타임스탬프 갱신 |
| 복사·이동 | `cp`, `mv` | 파일·디렉터리 복사, 이동 또는 이름 변경 |
| 내용 보기 | `cat`, `more`, `less`, `head`, `tail` | 파일 출력, 페이지 단위 보기(`less`는 뒤로 이동 가능), 앞·뒤 10줄 보기 |
| 검색 | `grep`, `find`, `which` | 파일 안 패턴 검색, 디렉터리 계층에서 파일 검색, 명령어의 전체 경로 확인 |
| 셸 | `echo`, `history`, `clear`, `exit` | 인자 출력, 명령 기록 보기, 화면 지우기, 셸 종료 |
| 권한·도움말 | `sudo`, `man` | 다른 사용자(기본 root)로 명령 실행, 매뉴얼 페이지 보기 |

---

<br/>

## 참고 자료

- [← KR_리눅스.md로 돌아가기](KR_리눅스)
