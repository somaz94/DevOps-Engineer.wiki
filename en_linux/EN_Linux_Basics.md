# Linux Basic Concepts (Q1-Q2)

## Q1: Explain the Basic Concepts of Linux and the Monolithic Kernel Architecture

**Question**: Explain the basic concepts of the Linux operating system, and describe what a monolithic kernel architecture is by comparing it with a microkernel. Include the five main roles of the Linux kernel and its main components.

**Answer**:

### 1. The Linux Operating System

**Linux** is a **Unix-clone operating system** developed by Linus Torvalds in 1991.

The kernel manages hardware resources, runs processes efficiently, and provides the essential services that applications depend on.

**The five main roles of the Linux kernel:**

1. **Process Management**
   - CPU scheduling and process creation/termination
   - Uses CFS (Completely Fair Scheduler)

2. **Memory Management**
   - Virtual memory, paging, swapping
   - Gives each process its own independent address space

3. **Device Management**
   - Controls hardware through device drivers
   - Exposes device files under the /dev/ directory

4. **File System Management**
   - Supports many file systems through the VFS
   - ext4, XFS, Btrfs, and more

5. **Network Stack**
   - Implements the TCP/IP protocols
   - Manages network interfaces

**Main components of the Linux kernel:**

- **System call interface**: the entry point through which user-space applications request kernel functions
- **Kernel modules**: code that can be loaded dynamically into the running kernel (device drivers, file system drivers)
- **Inter-process communication (IPC)**: pipes, message queues, shared memory, and more
- **Security and access control**: SELinux, AppArmor, and more

### 2. Monolithic Kernel vs Microkernel

A **monolithic kernel** runs every core service (process scheduling, memory management, file systems, device drivers, and the network stack) in kernel space, inside a single address space.
Components talk to each other through direct function calls, so the overhead is low.

A **microkernel** keeps only the minimum in kernel space (IPC, basic scheduling, and address space management) and runs device drivers, file systems, and the network stack as server processes in user space.
Components communicate by message passing (IPC).
Well-known examples are MINIX 3, QNX, and seL4.

**Linux is a monolithic kernel.**
It does support loadable kernel modules (LKMs), so drivers and file systems can be loaded and unloaded with `modprobe` without a reboot.
Modules still run in kernel space, however, so a single buggy driver can still bring down the whole kernel (kernel panic).

| Aspect | Monolithic Kernel | Microkernel |
|------|------------------|-------------|
| **Runs in kernel space** | Scheduler, memory, file systems, drivers, network stack | Only IPC, basic scheduling, address space management |
| **Inter-component communication** | Function calls (fast) | IPC message passing (context-switch cost) |
| **Performance** | High | Relatively lower |
| **Isolation and stability** | A driver fault can take down the whole kernel | A driver fault stays inside its server process, which can be restarted |
| **Code size** | Large kernel code base | Small kernel, easier to verify (seL4 is formally verified) |
| **Examples** | Linux, FreeBSD | MINIX 3, QNX, seL4 |

---

## Q2: Comparing Red Hat-Based and Debian-Based Distributions

**Question**: Compare Red Hat-based (RHEL, CentOS, Fedora) and Debian-based (Debian, Ubuntu) distributions in terms of package manager, release policy, and commercial support.

**Answer**:

### Distribution Comparison

| Feature | Red Hat-based | Debian-based |
|------|------------|-------------|
| **Package Manager** | `yum` / `dnf` | `apt` |
| **Package Format** | RPM | DEB |
| **Release Cycle** | RHEL: 3 years, Fedora: 6 months | Debian: 2 years, Ubuntu LTS: 2 years |
| **Support Period** | RHEL: 10 years | Ubuntu LTS: 5 years |
| **Init System** | systemd | systemd |
| **Security Module** | SELinux | AppArmor |
| **Firewall** | firewalld | ufw |
| **Commercial Support** | Official Red Hat support | Canonical (Ubuntu) |

### Package Management Command Comparison

| Action | Red Hat (YUM/DNF) | Debian (APT) |
|------|-------------------|-------------|
| **Install a package** | `sudo dnf install nginx` | `sudo apt install nginx` |
| **Remove a package** | `sudo dnf remove nginx` | `sudo apt remove nginx` |
| **Search for a package** | `dnf search nginx` | `apt search nginx` |
| **System update** | `sudo dnf upgrade` | `sudo apt update && sudo apt upgrade` |
| **Clean up the cache** | `sudo dnf clean all` | `sudo apt clean` |

---

## Additional Notes (EN only)

Content from the previous English version of this page that the Q&A above does not cover. It has no Korean counterpart.

### Additional Distribution Differences

| Feature | Red Hat-based | Debian-based |
|---|---|---|
| **Supported Architectures** | Wide range, including IBM Z and Power | Wide range, with focus on i386 and amd64 |
| **Security Updates** | Provided by Red Hat with a subscription | Provided by the Debian Security Team |
| **Community** | Fedora for community-driven innovation | Debian is entirely community-driven |

### Additional Package Management Commands

| Action | Red Hat (YUM/DNF) | Debian (APT) |
|---|---|---|
| **Update the package index** | `sudo yum check-update` or `sudo dnf check-update` | `sudo apt update` |
| **Add a repository** | `sudo yum-config-manager --add-repo repository_url` or `sudo dnf config-manager --add-repo repository_url` | `sudo add-apt-repository 'deb [options] url distribution component'` |
| **List installed packages** | `yum list installed` or `dnf list installed` | `apt list --installed` |
| **Find which package provides a file** | `yum provides filename` or `dnf provides filename` | `apt-file search filename` |
| **Remove unused packages automatically** | `sudo yum autoremove` or `sudo dnf autoremove` | `sudo apt autoremove` |
| **View package information** | `yum info package_name` or `dnf info package_name` | `apt show package_name` |
| **Verify broken dependencies** | `sudo yum check` or `sudo dnf check` | `sudo apt-get check` |

---


## Reference

- [← Back to EN_Linux](EN_Linux)
