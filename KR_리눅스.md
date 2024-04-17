### 1. 리눅스란?

Linux는 1991년 Linus Torvals가 개발한 운영체제이다. Linux는 Unix 운영체제를 기반으로 만들어진 운영체제로 유닉스 클론 운영체제이다. 


Unix와 마찬가지로 다중 사용자, 다중작업 다중 스레드를 지원하는 네트워크 운영체제를 의미한다. 


또한 Unix가 애초부터 통신 네트워크를 지향해 설계된 것 처럼 Linux 역시 서버로 작동하는데 최적화 되어있다. 


또한 Linux는 자유 소프트 라이센스로 누구나 소스코드를 활용, 수정 및 재 배포가 가능해서 지속적인 업그레이드가 이루어진다.

- **커널**
  - 시스템 리소스 관리와 하드웨어와 소프트웨어 간의 통신을 담당하는 Linux의 핵심 부분이다.
- **Shell**
  - 운영 체제와 상호 작용하는 명령줄 인터페이스이다.
- **파일 시스템**
  - 데이터가 저장되고 검색되는 방식을 구성한다. Linux는 루트(**`/`**)부터 시작하는 계층적 디렉터리 구조를 사용한다.
- **프로세스** 
  - 프로그램의 실행 중인 인스턴스이다.   
- **사용자 및 그룹 관리**
  - Linux는 여러 사용자가 리소스를 공유하고 액세스할 수 있는 다중 사용자 시스템이다.

---

### 2. 레드햇 vs 데비안 (시스템)

| 특징 | 레드햇 | 데비안 |
|------------------------|-------------------------------------------|-------------------------------------------|
| **Package Manager** | `yum` / `dnf` | `apt` |
| **Package Format** | RPM | DEB |
| **Release Cycle** | RHEL로 고정, 페도라로 롤링 | 테스트 & 불안정 분기로 안정적인 릴리스 사이클 |
| **Default Init System** | `systemd` | `systemd` (데비안 8 제시 이후) |
| **Supported Architectures** | IBM Z 및 Power를 포함한 광범위한 범위 | i386 및 amd64에 중점을 둔 광범위한 범위 |
| **Security Updates** | Red Hat에서 구독과 함께 제공 | Debian Security Team에서 제공 |
| **Commercial Support** | 레드햇에서 제공 | 타사를 통해 제공 |
| **Community** | 커뮤니티 주도 혁신을 위한 페도라 | 데비안은 전적으로 커뮤니티 주도 |
| **Enterprise Focus** | Red Hat Enterprise Linux로 강력함 | Debian stable을 통해 제공 |

---

### 3. RedHat vs Debian (명령어 및 패키지 관리)
| 작업                             | Debian (APT 사용)                          | Red Hat (YUM/DNF 사용)                       |
|----------------------------------|--------------------------------------------|---------------------------------------------|
| **패키지 설치**                  | `sudo apt install package_name`            | `sudo yum install package_name` 또는 `sudo dnf install package_name` |
| **패키지 제거**                  | `sudo apt remove package_name`             | `sudo yum remove package_name` 또는 `sudo dnf remove package_name` |
| **패키지 검색**                  | `apt search package_name`                  | `yum search package_name` 또는 `dnf search package_name` |
| **패키지 인덱스 업데이트**       | `sudo apt update`                          | `sudo yum check-update` 또는 `sudo dnf check-update` |
| **패키지 업그레이드**            | `sudo apt upgrade`                         | `sudo yum update` 또는 `sudo dnf upgrade`   |
| **저장소 추가**                  | `sudo add-apt-repository 'deb [options] url distribution component'` | `sudo yum-config-manager --add-repo repository_url` 또는 `sudo dnf config-manager --add-repo repository_url` |
| **저장소 제거**                  | `sudo add-apt-repository --remove 'deb [options] url distribution component'` | `sudo yum-config-manager --remove-repo repository_url` 또는 `sudo dnf config-manager --remove-repo repository_url` |
| **설치된 패키지 목록**            | `apt list --installed`                     | `yum list installed` 또는 `dnf list installed` |
| **파일을 제공하는 패키지 찾기**   | `apt-file search filename`                 | `yum provides filename` 또는 `dnf provides filename` |
| **사용하지 않는 패키지 자동 제거** | `sudo apt autoremove`                     | `sudo yum autoremove` 또는 `sudo dnf autoremove` |
| **패키지 정보 보기**              | `apt show package_name`                    | `yum info package_name` 또는 `dnf info package_name` |
| **패키지 캐시 정리**              | `sudo apt clean`                           | `sudo yum clean all` 또는 `sudo dnf clean all` |
| **파손된 의존성 확인**            | `sudo apt check`                           | `sudo yum check` 또는 `sudo dnf check`      |

---

### 4. 리눅스 시스템 관리 명령어

#### 시스템 모니터링

| 명령어           | 설명                                                            | 설치 방법                                       |
|-----------------|-----------------------------------------------------------------|------------------------------------------------|
| `top`           | 시스템에서 가장 많은 CPU를 사용하는 프로세스 목록을 실시간으로 보준다. |                                                |
| `htop`          | `top` 명령어의 확장 버전으로, 사용자 인터페이스가 개선되어 있다. | `sudo apt install htop` / `sudo yum install htop` |
| `vmstat`        | 시스템의 메모리, 프로세스, 인터럽트, CPU 활동 등에 대한 정보를 보여준다. |                                                |

#### 디스크 사용량

| 명령어     | 설명                                                          |
|-----------|---------------------------------------------------------------|
| `df`      | 파일 시스템별로 사용 가능한 디스크 공간을 보여준다.          |
| `du`      | 특정 디렉토리나 파일이 사용하는 디스크 공간을 보여준다.      |

#### 프로세스 관리

| 명령어     | 설명                                                         |
|-----------|--------------------------------------------------------------|
| `ps`      | 현재 실행 중인 프로세스 목록을 보여준다.                    |
| `kill`    | 특정 PID(Process ID)를 가진 프로세스를 종료한다.            |
| `pkill`   | 프로세스 이름으로 프로세스를 종료한다.                      |

#### 네트워크 관리

| 명령어        | 설명                                                          | 설치 방법                                    |
|--------------|---------------------------------------------------------------|----------------------------------------------|
| `ifconfig`   | 네트워크 인터페이스 구성을 보거나 수정한다.                  | `sudo apt install net-tools` / `sudo yum install net-tools` |
| `netstat`    | 네트워크 연결, 라우팅 테이블, 인터페이스 통계 등을 보여준다.  |                                              |
| `ss`         | 소켓 통계를 보여주며, `netstat`보다 더 빠르다.               |                                              |

#### 시스템 정보

| 명령어     | 설명                                                        |
|-----------|-------------------------------------------------------------|
| `uname`   | 시스템에 대한 정보를 보여준다.                             |
| `lscpu`   | CPU 아키텍처 정보를 보여준다.                             |
| `lsblk`   | 장착된 블록 디바이스의 목록을 보여준다.                    |

---

### 5. 리눅스 기본 명령어

| 명령어 | 설명 |
|--------|------|
| `ls` | 디렉토리 내용을 나열한다. |
| `cd` | 현재 디렉토리를 변경한다. |
| `pwd` | 현재 작업 중인 디렉토리 경로를 출력한다. |
| `mkdir` | 새 디렉토리를 생성한다. |
| `rmdir` | 비어 있는 디렉토리를 제거한다. |
| `rm` | 파일이나 디렉토리를 제거한다. |
| `cp` | 파일이나 디렉토리를 복사한다. |
| `mv` | 파일이나 디렉토리를 이동하거나 이름을 변경한다. |
| `touch` | 비어 있는 파일을 생성하거나 기존 파일의 타임스탬프를 갱신한다. |
| `echo` | 인자로 전달된 텍스트/문자열을 출력한다. |
| `cat` | 파일의 내용을 연결하여 보여준다. |
| `more` | 파일 내용을 한 페이지씩 표시한다. |
| `less` | `more`와 유사하지만, 앞뒤로 움직일 수 있다. |
| `head` | 파일의 처음 부분을 표시한다, 기본적으로 처음 10줄을 보여준다. |
| `tail` | 파일의 마지막 부분을 표시한다, 기본적으로 마지막 10줄을 보여준다. |
| `grep` | 파일에서 패턴을 검색한다. |
| `find` | 디렉토리 계층에서 파일을 검색한다. |
| `chmod` | 파일 모드(권한)를 변경한다. |
| `chown` | 파일이나 디렉토리의 소유자를 변경한다. |
| `df` | 디스크 사용량을 표시한다. |
| `du` | 파일 공간 사용량을 추정한다. |
| `clear` | 터미널 화면을 지운다. |
| `exit` | 셸 또는 현재 세션을 종료한다. |
| `history` | 명령어 이력을 표시한다. |
| `sudo` | 다른 사용자의 권한으로 명령어를 실행한다, 기본적으로는 `root`이다. |
| `man` | 명령어의 매뉴얼 페이지를 표시한다. |
| `which` | 셸 명령어의 전체 경로를 보여준다. |

---