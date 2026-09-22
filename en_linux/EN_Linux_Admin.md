# Linux System Administration (Q3-Q6)

## Q3: Linux File Permissions and User Management

**Question**: Explain the Linux file permission system (rwx), and describe the roles of chmod, chown, /etc/passwd, /etc/shadow, and /etc/skel.

**Answer**:

### File Permission Structure

```bash
ls -l /etc/hosts
-rw-r--r-- 1 root root 220 Nov 6 10:00 /etc/hosts
│└┬┘└┬┘└┬┘ │ │    │    │   │          └─ file name
│ │  │  │  │ │    │    │   └─ modification time
│ │  │  │  │ │    │    └─ file size
│ │  │  │  │ │    └─ group
│ │  │  │  │ └─ owner
│ │  │  │  └─ link count
│ │  │  └─ other users' permissions (r--)
│ │  └─ group permissions (r--)
│ └─ owner permissions (rw-)
└─ file type (- = regular file, d = directory, l = symbolic link)
# Special permissions (setuid, setgid, sticky bit) have no slot of their own; they show as s/t in the x slot (e.g. -rwsr-xr-x)
```

### chmod (Change Permissions)

```bash
# Symbolic mode
chmod u+x file.sh       # add execute permission for the owner
chmod g-w file.txt      # remove write permission for the group
chmod o=r file.txt      # other users can only read

# Numeric mode (octal)
chmod 755 file.sh       # rwxr-xr-x
chmod 644 file.txt      # rw-r--r--
chmod 600 ~/.ssh/id_rsa # rw-------

# Calculating the permission digits
# r = 4, w = 2, x = 1
# 755 = rwxr-xr-x = (4+2+1)(4+0+1)(4+0+1)
```

### chown (Change Owner)

Changes the owner and the owning group of a file or directory.
Only root (or `sudo`) can change the owner; a regular user can only change the owning group, and only to a group they belong to.

```bash
# Syntax: chown [OPTION] USER[:GROUP] FILE
sudo chown exampleuser file.txt          # change the owner only
sudo chown exampleuser:devops file.txt   # change the owner and the group together
sudo chown :devops file.txt              # change the group only (same as chgrp devops file.txt)
sudo chown -R www-data:www-data /var/www # -R: apply recursively to subdirectories

# Check the result
ls -l file.txt
-rw-r--r-- 1 exampleuser devops 220 Nov 6 10:00 file.txt
```

### /etc/passwd Structure

```bash
cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
exampleuser:x:1000:1000:Example User:/home/exampleuser:/bin/bash
 │   │ │   │   │         │            └─ login shell
 │   │ │   │   │         └─ home directory
 │   │ │   │   └─ GECOS (user description)
 │   │ │   └─ GID (group ID)
 │   │ └─ UID (user ID, root=0)
 │   └─ password (x = stored in /etc/shadow)
 └─ user name
```

### /etc/shadow (Password Storage)

```bash
sudo cat /etc/shadow
root:$6$xyz...:19000:0:99999:7:::
 │    │        │     │  │    │
 │    │        │     │  │    └─ warning period
 │    │        │     │  └─ maximum password age
 │    │        │     └─ minimum password age
 │    │        └─ last change date
 │    └─ hashed password ($6$ = SHA-512)
 └─ user name
```

### /etc/skel (User Template)

```bash
# Contents of /etc/skel
ls -la /etc/skel/
.bash_logout
.bashrc
.profile

# Copied automatically when a new user is created
sudo useradd -m newuser
# → the contents of /etc/skel/ are copied into /home/newuser/
```

---

## Q4: systemd Service Management

**Question**: Explain the key concepts of systemd and how to manage services with it. Include how to write a unit file and the main commands.

**Answer**:

### systemd Basic Concepts

systemd is the **init system and service manager** of modern Linux distributions.

**Main unit types:**
- **Service**: daemon process (.service)
- **Socket**: IPC socket (.socket)
- **Target**: group that bundles several units (.target)
- **Mount**: file system mount (.mount)
- **Timer**: replacement for cron jobs (.timer)

### systemctl Commands

```bash
# Start / stop / restart a service
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx    # reload the configuration only

# Enable / disable start at boot
sudo systemctl enable nginx
sudo systemctl disable nginx

# Check status
systemctl status nginx
systemctl is-active nginx      # active/inactive
systemctl is-enabled nginx     # enabled/disabled

# List all services
systemctl list-units --type=service
systemctl list-unit-files --type=service
```

### Writing a Service Unit File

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

### Registering and Enabling the Service

```bash
# Reload unit files
sudo systemctl daemon-reload

# Start and enable the service
sudo systemctl enable --now myapp.service

# Check logs
journalctl -u myapp.service
journalctl -u myapp.service -f  # follow in real time
journalctl -u myapp.service --since today
```

---

## Q5: Network Management Commands

**Question**: Explain the Linux network management commands (ip, ss, route) and give practical use cases.

**Answer**:

### The ip Command (iproute2)

```bash
# Check network interfaces
ip link show
ip addr show
ip addr show eth0

# Add / delete an IP address
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip addr del 192.168.1.100/24 dev eth0

# Bring an interface up / down
sudo ip link set eth0 up
sudo ip link set eth0 down

# Routing table
ip route show
sudo ip route add default via 192.168.1.1
sudo ip route add 10.0.0.0/8 via 192.168.1.254

# ARP table
ip neigh show
```

### The ss Command (Socket Statistics)

```bash
# Check TCP connections
ss -tunap
# -t: TCP
# -u: UDP
# -n: show numeric addresses and ports
# -a: all sockets
# -p: process information

# Check a specific port
ss -tunap | grep :80
ss -tulpn | grep :22

# Connection summary
ss -s
```

### Network Troubleshooting

```bash
# Connectivity test
ping -c 4 8.8.8.8
ping6 -c 4 2001:4860:4860::8888

# Path tracing
traceroute google.com
mtr google.com  # real-time traceroute

# DNS lookup
dig google.com
nslookup google.com
host google.com

# Port scan
nc -zv 192.168.1.1 22
nmap -p 22,80,443 192.168.1.1
```

---

## Q6: Process Management and Monitoring

**Question**: Explain the Linux process management commands (ps, top, htop, kill) and how to adjust process priority.

**Answer**:

### The ps Command

```bash
# Basic usage
ps aux
ps -ef

# Search for a specific process
ps aux | grep nginx
pgrep -a nginx

# Process tree
ps auxf
pstree -p
```

### top / htop

```bash
# Main keys in top
# P: sort by CPU usage
# M: sort by memory usage
# k: kill a process
# r: change the nice value
# q: quit

# htop (a more capable interface)
sudo apt install htop
htop
```

### kill Signals

```bash
# Main signals
kill -l  # list all signals

# SIGTERM (15): request a graceful shutdown
kill 1234
kill -15 1234
kill -TERM 1234

# SIGKILL (9): force kill
kill -9 1234
kill -KILL 1234

# SIGHUP (1): restart / reload configuration
kill -HUP 1234

# Kill by process name
pkill nginx
killall nginx
```

### Process Priority

```bash
# nice value: -20 to 19 (lower means higher priority)
# Regular users can only use 0 to 19

# Start with nice
nice -n 10 ./heavy-process.sh

# Change the priority of a running process
sudo renice -n -5 -p 1234
sudo renice -n 10 -u username
```

---

## Additional Notes (EN only)

Content from the previous English version of this page that the Q&A above does not cover. It has no Korean counterpart.

### System Information and Disk Usage Commands

| Command | Description |
|---|---|
| `vmstat` | Shows memory, processes, interrupts, and CPU activity. |
| `df` | Shows the disk space available on each file system. |
| `du` | Shows the disk space used by a specific directory or file. |
| `uname` | Displays system information (kernel name, release, architecture). |
| `lscpu` | Shows CPU architecture information. |
| `lsblk` | Lists block devices and their mount points. |
| `ifconfig` / `netstat` | Legacy `net-tools` equivalents of `ip` and `ss` (`sudo apt install net-tools` / `sudo yum install net-tools`). |

### Basic Shell Commands

| Command | Description |
|---|---|
| `ls` | Lists the contents of a directory. |
| `cd` | Changes the current directory. |
| `pwd` | Prints the current working directory path. |
| `mkdir` | Creates a new directory. |
| `rmdir` | Removes an empty directory. |
| `rm` | Removes files or directories. |
| `cp` | Copies files or directories. |
| `mv` | Moves or renames files or directories. |
| `touch` | Creates an empty file or updates the timestamp of an existing file. |
| `echo` | Prints the text passed as an argument. |
| `cat` | Concatenates and displays the content of files. |
| `more` | Displays the contents of a file one page at a time. |
| `less` | Like `more`, but allows moving backward as well as forward. |
| `head` | Displays the first part of files (the first 10 lines by default). |
| `tail` | Displays the last part of files (the last 10 lines by default). |
| `grep` | Searches for patterns in files. |
| `find` | Searches for files in a directory hierarchy. |
| `clear` | Clears the terminal screen. |
| `exit` | Exits the shell or the current session. |
| `history` | Displays the command history. |
| `sudo` | Executes a command as another user, by default as root. |
| `man` | Displays the manual pages for commands. |
| `which` | Shows the full path of shell commands. |

### Applying /etc/skel to an Existing User

If a user was created without `-m` (or the home directory was not created for another reason), the `/etc/skel` contents were never copied. Create the home directory and copy them by hand:

```bash
sudo mkdir /home/exampleuser
sudo cp -r /etc/skel/. /home/exampleuser
sudo chown -R exampleuser:exampleuser /home/exampleuser
# Edit /etc/passwd to switch the login shell to bash
exampleuser:x:1001:1001::/home/exampleuser:/bin/sh -> exampleuser:x:1001:1001::/home/exampleuser:/bin/bash
```

After this, the home directory exists, the bash shell is applied, and every file from `/etc/skel` is in the home directory.

---


## Reference

- [← Back to EN_Linux](EN_Linux)
