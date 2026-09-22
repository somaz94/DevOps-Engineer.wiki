# Linux Basics

### 1. What is Linux?

Linux is an operating system developed by Linus Torvalds in 1991. It is based on the Unix operating system and can be considered a Unix clone.

Like Unix, Linux is a network operating system supporting multiple users, multitasking, and multithreading. It is optimized for server operation, reflecting its initial design for communication networks.

Additionally, Linux is under a free software license, allowing anyone to use, modify, and redistribute its source code. This encourages continuous improvements and upgrades.

Key Components of Linux:

- **Kernel**
  - The core part of Linux, responsible for managing system resources and facilitating communication between hardware and software.
- **Shell**
  - A command-line interface for interacting with the operating system.
- **File System**
  - Organizes how data is stored and retrieved. Linux uses a hierarchical directory structure starting from the root (**`/`**).
- **Processes**
  - Each instance of a running program.
- **User and Group Management**
  - Linux is a multi-user system, allowing multiple users to share resources and access the system simultaneously.

---

### 2. Monolithic Kernel vs Microkernel

A **monolithic kernel** runs every core service (process scheduling, memory management, file systems, device drivers, and the network stack) in kernel space, inside a single address space. Components talk to each other through direct function calls, so the overhead is low.

A **microkernel** keeps only the minimum in kernel space (IPC, basic scheduling, and address space management) and runs device drivers, file systems, and the network stack as server processes in user space. Components communicate by message passing (IPC). Well-known examples are MINIX 3, QNX, and seL4.

**Linux is a monolithic kernel.** It does support loadable kernel modules (LKMs), so drivers and file systems can be loaded and unloaded with `modprobe` without a reboot. Modules still run in kernel space, however, so a single buggy driver can still bring down the whole kernel (kernel panic).

| Aspect | Monolithic Kernel | Microkernel |
|------|------------------|-------------|
| **Runs in kernel space** | Scheduler, memory, file systems, drivers, network stack | Only IPC, basic scheduling, address space management |
| **Inter-component communication** | Function calls (fast) | IPC message passing (context-switch cost) |
| **Performance** | High | Relatively lower |
| **Isolation and stability** | A driver fault can take down the whole kernel | A driver fault stays inside its server process, which can be restarted |
| **Code size** | Large kernel code base | Small kernel, easier to verify (seL4 is formally verified) |
| **Examples** | Linux, FreeBSD | MINIX 3, QNX, seL4 |

---

### 3. RedHat vs Debian (System)

| Feature                     | Red Hat                                | Debian                                                |
| --------------------------- | -------------------------------------- | ----------------------------------------------------- |
| **Package Manager**         | `yum` / `dnf`                          | `apt`                                                 |
| **Package Format**          | RPM                                    | DEB                                                   |
| **Release Cycle**           | Fixed with RHEL; rolling with Fedora   | Stable release cycle with Testing & Unstable branches |
| **Default Init System**     | `systemd`                              | `systemd` (since Debian 8 Jessie)                     |
| **Supported Architectures** | Wide range, including IBM Z and Power  | Wide range, with focus on i386 and amd64              |
| **Security Updates**        | Provided by Red Hat with subscription  | Provided by the Debian Security Team                  |
| **Commercial Support**      | Available from Red Hat                 | Available through third parties                       |
| **Community**               | Fedora for community-driven innovation | Debian is entirely community-driven                   |
| **Enterprise Focus**        | Strong with Red Hat Enterprise Linux   | Available via Debian stable                           |

---

### 4. RedHat vs Debian (Commands and Package Management)

| Action                                    | Red Hat (using YUM/DNF)                                                                                          | Debian (using APT)                                                            |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Install a package**                     | `sudo yum install package_name` or `sudo dnf install package_name`                                               | `sudo apt install package_name`                                               |
| **Remove a package**                      | `sudo yum remove package_name` or `sudo dnf remove package_name`                                                 | `sudo apt remove package_name`                                                |
| **Search for a package**                  | `yum search package_name` or `dnf search package_name`                                                           | `apt search package_name`                                                     |
| **Update package index**                  | `sudo yum check-update` or `sudo dnf check-update`                                                               | `sudo apt update`                                                             |
| **Upgrade packages**                      | `sudo yum update` or `sudo dnf upgrade`                                                                          | `sudo apt upgrade`                                                            |
| **Add a repository**                      | `sudo yum-config-manager --add-repo repository_url` or `sudo dnf config-manager --add-repo repository_url`       | `sudo add-apt-repository 'deb [options] url distribution component'`          |
| **Remove a repository**                   | `sudo yum-config-manager --remove-repo repository_url` or `sudo dnf config-manager --remove-repo repository_url` | `sudo add-apt-repository --remove 'deb [options] url distribution component'` |
| **List installed packages**               | `yum list installed` or `dnf list installed`                                                                     | `apt list --installed`                                                        |
| **Find out what package provides a file** | `yum provides filename` or `dnf provides filename`                                                               | `apt-file search filename`                                                    |
| **Automatic removal of unused packages**  | `sudo yum autoremove` or `sudo dnf autoremove`                                                                   | `sudo apt autoremove`                                                         |
| **View package information**              | `yum info package_name` or `dnf info package_name`                                                               | `apt show package_name`                                                       |
| **Clean up package cache**                | `sudo yum clean all` or `sudo dnf clean all`                                                                     | `sudo apt clean`                                                              |
| **Verify Corrupted Dependencies**         | `sudo yum check` or `sudo dnf check`                                                                             | `sudo apt check`                                                              |

---


## Reference

- [← Back to EN_Linux](EN_Linux)
