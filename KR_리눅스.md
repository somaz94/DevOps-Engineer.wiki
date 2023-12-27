### 1. 레드햇 vs 데비안 (시스템)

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

<br/>

---

### 2. RedHat vs Debian (명령어 및 패키지 관리)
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

<br/>