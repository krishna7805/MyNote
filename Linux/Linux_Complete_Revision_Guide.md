# Linux Operating System - Complete Revision Guide
## Core Concepts, Architecture, Commands & Administration

---

## Table of Contents
1. [Linux Overview](#linux-overview)
2. [Linux Architecture](#linux-architecture)
3. [File System](#file-system)
4. [File Permissions](#file-permissions)
5. [User & Group Management](#user--group-management)
6. [Essential Commands](#essential-commands)
7. [Process Management](#process-management)
8. [Package Management](#package-management)
9. [Networking](#networking)
10. [Shell Scripting](#shell-scripting)
11. [System Administration](#system-administration)
12. [Security](#security)

---

# Linux Overview

## What is Linux?

Linux is a **free, open-source Unix-like operating system kernel** created by Linus Torvalds in 1991. It manages hardware resources and provides services to applications.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Open Source** | Source code available for anyone to view, modify, study |
| **Free** | No licensing cost required |
| **Portable** | Runs on any hardware (servers, desktops, embedded systems, smartphones) |
| **Multi-user** | Multiple users can use system simultaneously |
| **Multitasking** | Multiple processes run concurrently |
| **Unix-like** | Follows Unix design philosophy |
| **Stable & Secure** | Proven reliability and strong security model |

### Linux Distributions

```
Linux Kernel (Core)
        ↓
┌───────────────────────────────────────────┐
│                                           │
├─ Debian-based          ├─ Red Hat-based   ├─ Arch-based
│  - Ubuntu              │  - CentOS         │  - Arch
│  - Linux Mint          │  - Fedora         │  - Manjaro
│  - Elementary OS       │  - RHEL           │
│                        │                   │
└───────────────────────────────────────────┘
        ↓
GNU Utilities & Tools (GNU/Linux)
        ↓
Shell (bash, zsh, etc.)
        ↓
User Applications
```

### Why Linux?

```
✅ Free and open-source
✅ Highly secure with permission model
✅ Stable - runs for years without reboot
✅ Scalable - from IoT to supercomputers
✅ Fast and efficient
✅ Community support
✅ Runs 90% of cloud infrastructure
✅ Powers Android, IoT devices, servers
```

---

# Linux Architecture

## System Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│                  USER SPACE (Ring 3)                 │
│  ┌────────────────────────────────────────────────┐  │
│  │         User Applications & Utilities          │  │
│  │  (bash, gcc, X11, web servers, databases)     │  │
│  └────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────┐  │
│  │              System Libraries (libc)           │  │
│  │  (provides interface between apps and kernel) │  │
│  └────────────────────────────────────────────────┘  │
│                        ↓ (system calls)              │
├──────────────────────────────────────────────────────┤
│                  KERNEL SPACE (Ring 0)               │
│  ┌────────────────────────────────────────────────┐  │
│  │           Linux Kernel                         │  │
│  │  ┌──────────────────────────────────────────┐  │  │
│  │  │ Process/Thread Management | Scheduler    │  │  │
│  │  │ Memory Management | Virtual Memory       │  │  │
│  │  │ File System Management | I/O            │  │  │
│  │  │ Networking | Interrupt Handlers         │  │  │
│  │  │ Device Drivers | Security (SELinux)     │  │  │
│  │  └──────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────┘  │
│                        ↓                              │
│  ┌────────────────────────────────────────────────┐  │
│  │           Hardware Abstraction Layer           │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
                        ↓
┌──────────────────────────────────────────────────────┐
│              HARDWARE (CPU, RAM, Disk)               │
└──────────────────────────────────────────────────────┘
```

## Kernel vs User Space

```
KERNEL SPACE                      USER SPACE
- Direct hardware access          - Restricted hardware access
- Full CPU privileges             - Limited CPU privileges
- Executes kernel code            - Executes application code
- Can access all memory           - Can only access own memory
- System calls gateway            - Makes system calls to kernel
- Fast (no context switch)        - Slower (context switching)
```

## System Boot Process

```
1. BIOS/UEFI Initialization
   └─> Performs hardware checks
   
2. Boot Loader (GRUB/LILO)
   └─> Loads kernel into memory
   
3. Kernel Initialization
   └─> Initializes hardware
   └─> Mounts root filesystem
   └─> Starts init process (PID 1)
   
4. Init System (systemd/SysVinit)
   └─> Starts system services
   └─> Starts background processes
   
5. Login Prompt
   └─> Ready for user login
```

---

# File System

## Linux File System Hierarchy

```
/
├── bin/              # Essential command binaries (ls, cp, mkdir, etc.)
├── sbin/             # System binaries (root-only commands)
├── boot/             # Kernel and bootloader files
├── dev/              # Device files (drives, terminals, null, zero)
├── etc/              # Configuration files
│   ├── passwd        # User account information
│   ├── group         # Group information
│   ├── sudoers       # sudo configuration
│   └── fstab         # Filesystems to mount at boot
├── home/             # User home directories
│   ├── user1/
│   ├── user2/
│   └── user3/
├── lib/              # Shared libraries needed by programs
├── opt/              # Optional third-party software
├── proc/             # Virtual filesystem with process info (runtime data)
│   ├── cpuinfo       # CPU information
│   ├── meminfo       # Memory information
│   └── [PID]/        # Process-specific info
├── root/             # Root user's home directory
├── run/              # Runtime data (PID files, sockets)
├── srv/              # Service data
├── sys/              # Virtual filesystem with kernel/device info
├── tmp/              # Temporary files (cleaned on reboot)
├── usr/              # User programs and data
│   ├── bin/          # User command binaries
│   ├── lib/          # User libraries
│   └── local/        # Local programs installed by admin
├── var/              # Variable data
│   ├── log/          # System logs
│   ├── cache/        # Application cache
│   └── spool/        # Mail queues, printer jobs
└── media/            # Mounted removable media
```

## File Types in Linux

```bash
- (dash)              Regular file
d (directory)         Directory
l (link)              Symbolic link
b (block device)      Block device (hard drive, USB)
c (character device)  Character device (terminal, serial port)
p (pipe)              Named pipe (FIFO)
s (socket)            Socket (inter-process communication)

# Examples
-rw-r--r--  file.txt              Regular file
drwxr-xr-x  documents/            Directory
lrwxrwxrwx  link -> /path/to/file Symbolic link
brw-rw----  sda                   Block device
crw-rw-rw-  tty0                  Character device
```

## Inodes and Hard Links

```
Inode: Data structure storing file metadata

Inode contains:
┌─────────────────────────────┐
│ Inode Number                │ Unique identifier
│ File Type & Permissions     │ -rwxr-xr-x
│ Owner (UID) & Group (GID)   │ User and group IDs
│ File Size                   │ Size in bytes
│ Timestamps                  │ Created, modified, accessed
│ Link Count                  │ Number of hard links
│ Pointers to Data Blocks     │ Where file data is stored
└─────────────────────────────┘

Hard Link:
- Multiple filenames pointing to same inode
- Share same inode number
- Can't link across filesystems
- Deleting one doesn't delete file (until link count = 0)

Symbolic Link:
- Pointer to filename (not inode)
- Can link across filesystems
- Deleting target breaks symlink
```

## Filesystem Types

```bash
ext4              Linux native filesystem (most common)
btrfs             B-tree filesystem (modern, with snapshots)
XFS               High-performance filesystem
NTFS              Windows filesystem
FAT32             Legacy filesystem
iso9660           CD/DVD filesystem
tmpfs             In-memory filesystem
NFS               Network filesystem
```

---

# File Permissions

## Permission Model

```
-rw-r--r-- 1 user group 1024 Nov 5 10:30 file.txt
│││││││││ │ │    │     │    │   │  │    │
│││││││││ │ │    │     │    │   │  │    └─ Filename
│││││││││ │ │    │     │    │   │  └─ Minute
│││││││││ │ │    │     │    │   └─ Hour
│││││││││ │ │    │     │    └─ Date
│││││││││ │ │    │     └─ File size in bytes
│││││││││ │ │    └─ Group name
│││││││││ │ └─ Owner username
│││││││││ └─ Hard link count
└────────┴─ Permissions (10 characters)

First character: File type
  - = regular file
  d = directory
  l = symbolic link

Next 9 characters: Permissions (3 groups of 3)

Owner   Group   Others
rwx     r-x     r--

r = read (4)      - View file contents / List directory
w = write (2)     - Modify file / Create/delete files in directory
x = execute (1)   - Run file / Enter directory
- = no permission
```

## Permission Examples

```bash
-rw-r--r--  owner: read+write, group: read, others: read
-rw-------  owner: read+write, group: none, others: none
-rwxr-xr-x  owner: all, group: read+execute, others: read+execute
drwxr-xr-x  directory - owner: all, group: read+execute, others: read+execute

# Numeric representation
7 = rwx (4+2+1)
6 = rw- (4+2)
5 = r-x (4+1)
4 = r-- (4)
3 = -wx (2+1)
2 = -w- (2)
1 = --x (1)
0 = --- (0)

# Examples
chmod 644 file.txt    -rw-r--r-- (user read+write, group+others read)
chmod 755 script.sh   -rwxr-xr-x (user all, group+others read+execute)
chmod 700 private     -rwx------ (user all, others nothing)
chmod 777 public      -rwxrwxrwx (everyone all permissions)
```

## Special Permissions

```bash
# Setuid (Set User ID) - run as file owner
-rws------ or 4755 on chmod

# Setgid (Set Group ID) - run as file group
-rwxr-s--- or 2755 on chmod

# Sticky Bit - only owner/root can delete
-rwxrwxrwt or 1777 on chmod

# Examples
chmod 4755 script.sh  # Setuid
chmod 2755 script.sh  # Setgid
chmod 1777 /tmp       # Sticky bit
```

## Changing Permissions

```bash
# Using chmod (change mode)
chmod u+x file.txt              Add execute for user
chmod g-w file.txt              Remove write for group
chmod o=r file.txt              Set others to read-only
chmod a+x file.txt              Add execute for all
chmod 644 file.txt              Numeric notation
chmod -R 755 directory/         Recursive

# Using chown (change owner)
chown user file.txt             Change owner
chown user:group file.txt       Change owner and group
chown :group file.txt           Change group only
chown -R user:group directory/  Recursive

# Using chgrp (change group)
chgrp group file.txt            Change group
chgrp -R group directory/       Recursive
```

---

# User & Group Management

## User Basics

```bash
# User account stored in /etc/passwd
username:x:UID:GID:Comment:Home:Shell

root:x:0:0:root:/root:/bin/bash
user1:x:1000:1000:User One:/home/user1:/bin/bash
user2:x:1001:1001:User Two:/home/user2:/bin/bash

# Fields:
# username - Login name
# x - Password (stored in /etc/shadow)
# UID - User ID (0 = root, 1000+ = regular users)
# GID - Primary group ID
# Comment - Full name
# Home - Home directory path
# Shell - Login shell
```

## User Management Commands

```bash
# Add new user
useradd username              Basic user creation
useradd -m username           Create with home directory
useradd -m -s /bin/bash username  Specify shell
useradd -m -G group1,group2 username  Add to groups
useradd -u 1050 username      Set specific UID
useradd -e 2026-12-31 username Set expiration date

# Modify user
usermod -l newname oldname    Rename user
usermod -d /new/home username Change home directory
usermod -s /bin/zsh username  Change shell
usermod -aG group username    Add to group (keep others)
usermod -G group username     Set groups (replace all)
usermod -L username           Lock user account
usermod -U username           Unlock user account

# Delete user
userdel username              Delete user (keep home)
userdel -r username           Delete user and home directory

# Set password
passwd username               Set password (prompted)
passwd -d username            Remove password (no login)
passwd -l username            Lock user password
passwd -u username            Unlock user password
passwd -e username            Force password change on next login

# Display user info
id                            Show current user ID
id username                   Show user and group IDs
whoami                        Show current username
w                             Show logged-in users
last                          Show login history
finger username               Show user details
```

## Group Management

```bash
# /etc/group file format
groupname:x:GID:members

root:x:0:
sudo:x:27:user1,user2
developers:x:1001:user1,user3

# Group commands
groupadd groupname            Create group
groupadd -g 1050 groupname    Create with specific GID
groupmod -n newname oldname   Rename group
groupmod -g 1100 groupname    Change GID
groupdel groupname            Delete group
groups username               Show user's groups
getent group                  List all groups
```

## Sudo (Superuser Do)

```bash
# Configuration in /etc/sudoers (NEVER edit directly!)
visudo                        Safe way to edit sudoers

# Sudoers file syntax
# User/Group   Host = Commands
root ALL=(ALL:ALL) ALL        Root can run anything
%sudo ALL=(ALL:ALL) ALL       sudo group can run anything
user1 ALL=/usr/bin/ls         user1 can only run ls
user2 ALL=NOPASSWD: /usr/bin/shutdown  No password for shutdown

# sudo usage
sudo command                  Run command as root
sudo -u user command          Run as specific user
sudo -g group command         Run as specific group
sudo -l                       List available sudo commands
sudo -i                       Start root shell
sudo -s                       Start shell as root
sudo !!                       Re-run last command with sudo
```

---

# Essential Commands

## File & Directory Operations

### Navigation

```bash
pwd                          Print working directory
cd /path/to/directory        Change directory
cd ~                         Go to home directory
cd -                         Go to previous directory
cd ..                        Go to parent directory
ls                           List files
ls -la                       List with details (including hidden)
ls -lh                       Human-readable file sizes
ls -lt                       Sort by modification time
ls -lS                       Sort by file size
tree                         Tree view of directory
```

### File Operations

```bash
touch filename               Create empty file / update timestamp
cat filename                 View file contents
cat file1 file2 > merged     Merge files
less filename                View file with pagination
head -n 20 filename          Show first 20 lines
tail -n 20 filename          Show last 20 lines
tail -f filename             Follow file (live updates)
wc filename                  Count lines, words, characters
wc -l filename               Count lines only
```

### File Copying & Moving

```bash
cp source destination        Copy file
cp -i source destination     Prompt before overwrite
cp -r directory/ copy/       Copy directory recursively
cp -p source destination     Preserve permissions and timestamps
mv source destination        Move/rename file
mv -i source destination     Prompt before overwrite
rm filename                  Delete file
rm -i filename               Prompt before delete
rm -r directory/             Delete directory recursively
rm -f filename               Force delete without prompt
rmdir directory/             Delete empty directory
```

### Creating & Viewing

```bash
mkdir directory              Create directory
mkdir -p path/to/nested      Create nested directories
touch file.txt               Create empty file
echo "text" > file.txt       Create file with content
echo "text" >> file.txt      Append to file
nano filename                Edit with nano editor
vi filename                  Edit with vi/vim editor
```

## Search & Find

```bash
# find - search by name, type, size, permission, etc.
find /path -name filename             Find by name
find /path -name "*.txt"              Find by pattern
find /path -type f                    Find all files
find /path -type d                    Find all directories
find /path -size +1M                  Find files larger than 1MB
find /path -size -100k                Find files smaller than 100KB
find /path -user username             Find files owned by user
find /path -perm 644                  Find files with specific permissions
find /path -mtime -7                  Find modified in last 7 days
find /path -name "*.log" -delete      Find and delete

# locate - search in database (faster)
locate filename              Find file in database
updatedb                     Update locate database

# grep - search within file contents
grep "text" filename         Find lines containing text
grep -n "text" filename      Show line numbers
grep -i "text" filename      Case-insensitive search
grep -r "text" /path         Recursive search in directory
grep -v "text" filename      Lines NOT containing text
grep "^pattern" filename     Lines starting with pattern
grep "pattern$" filename     Lines ending with pattern
```

## File Content Comparison

```bash
diff file1 file2             Show differences between files
diff -u file1 file2          Unified format (for patches)
diff -c file1 file2          Context format
diff -r dir1/ dir2/          Compare directories
cmp file1 file2              Compare binary files
vimdiff file1 file2          Visual diff in vim
```

---

## Text Processing

```bash
# sed - stream editor
sed 's/old/new/' filename           Replace first occurrence per line
sed 's/old/new/g' filename          Replace all occurrences
sed '5d' filename                   Delete line 5
sed '1,5d' filename                 Delete lines 1-5
sed -n '10,20p' filename            Print lines 10-20
sed -i 's/old/new/g' filename       In-place replacement
sed 's/^/prefix: /' filename        Add prefix to each line

# awk - text/data processing
awk '{print $1}' filename           Print first field
awk -F: '{print $1}' /etc/passwd    Print first field (: delimiter)
awk '{sum+=$1} END {print sum}' filename  Sum first column
awk '$2 > 50 {print}' data.txt      Print lines where second field > 50

# sort - sort lines
sort filename                       Sort alphabetically
sort -n filename                    Sort numerically
sort -r filename                    Sort in reverse
sort -u filename                    Sort and remove duplicates
sort -k2 filename                   Sort by second column

# uniq - remove duplicate lines
uniq filename                       Remove consecutive duplicates
uniq -c filename                    Count duplicates
uniq -d filename                    Show only duplicates
sort filename | uniq                Remove all duplicates (with sort)

# tr - translate characters
tr 'a-z' 'A-Z' < filename           Convert to uppercase
tr -d '0-9' < filename              Delete all digits
tr ' ' '\n' < filename              Replace spaces with newlines

# cut - extract columns
cut -d: -f1 /etc/passwd             Extract first field (: delimiter)
cut -c1-5 filename                  Extract characters 1-5

# paste - merge lines from files
paste file1 file2                   Merge files side-by-side
paste -d, file1 file2               Use comma as delimiter
```

---

## Compression & Archiving

```bash
# tar - archive files
tar -cvf archive.tar file1 file2    Create archive
tar -xvf archive.tar                Extract archive
tar -tvf archive.tar                List contents
tar -czf archive.tar.gz files/      Create gzip compressed archive
tar -xzf archive.tar.gz             Extract gzip archive
tar -cjf archive.tar.bz2 files/     Create bzip2 compressed archive
tar -xjf archive.tar.bz2            Extract bzip2 archive

# gzip - compress files
gzip filename                       Compress file (creates .gz)
gunzip filename.gz                  Decompress file
gzip -d filename.gz                 Alternative decompress
zcat filename.gz                    View gzip contents

# bzip2 - better compression
bzip2 filename                      Compress file (creates .bz2)
bunzip2 filename.bz2                Decompress file
bzcat filename.bz2                  View bzip2 contents

# zip - Windows-compatible archive
zip archive.zip file1 file2         Create zip
unzip archive.zip                   Extract zip
unzip -l archive.zip                List contents
zip -r archive.zip directory/       Recursive zip
```

---

# Process Management

## Process Basics

```
Process (PID - Process ID)
- Running instance of a program
- Has unique identifier (1-32768)
- Consumes memory and CPU
- Associated with user/group
- Has state (running, stopped, zombie)
- Parent process (PPID)
- Can spawn child processes

Process Tree:
           init (PID 1)
            /  |  \
        bash  sshd  systemd
        /   \
     vim   python
     
Parent-Child relationship important for:
- Killing process and children
- Inheriting permissions
- Signal handling
```

## Process Commands

```bash
# ps - process snapshot
ps                          Show current shell processes
ps aux                      Show all processes with details
ps -ef                      Show all processes (different format)
ps -eo pid,ppid,cmd        Custom columns
ps -u username             Show user's processes
ps -p PID                  Show specific process
ps -C command              Show by command name
pgrep processname          Get PID of process
pidof processname          Alternative get PID

# top - monitor processes (real-time)
top                        Interactive process monitor
top -u username            Monitor user's processes
top -n 1 > top.txt        Single iteration, save to file
# Keys: q=quit, k=kill, r=renice, s=sort

# htop - enhanced top
htop                       Colored, interactive monitor
htop -u username           Monitor user processes
htop -p PID1,PID2         Monitor specific processes
```

## Process Priority

```bash
# Nice - process priority at start
nice -n 10 command         Start with lower priority (+10)
nice -n -5 command         Start with higher priority (-5)
# Range: -20 (highest) to +19 (lowest)

# Renice - change priority of running process
renice -n 5 -p PID         Increase priority level by 5
renice -n -5 -p PID        Decrease priority level by 5

# Background/Foreground
command &                  Run in background
Ctrl+Z                     Suspend current process
bg                         Resume suspended in background
fg                         Bring background to foreground
jobs                       List background jobs
```

## Signals & Process Control

```bash
# Signals
SIGHUP (1)    Hangup - reload configuration
SIGTERM (15)  Terminate - graceful shutdown (default)
SIGKILL (9)   Kill - forceful termination (cannot be caught)
SIGSTOP (19)  Stop - pause process
SIGCONT (18)  Continue - resume stopped process
SIGUSR1 (10)  User-defined signal 1
SIGUSR2 (12)  User-defined signal 2

# Sending signals
kill PID                   Send SIGTERM to process
kill -9 PID               Send SIGKILL (forceful)
kill -HUP PID             Send SIGHUP (reload config)
kill -STOP PID            Pause process
kill -CONT PID            Resume process
killall processname       Kill all instances of process
pkill processname         Kill process by name

# Wait for process
wait PID                  Wait for process to finish
wait                      Wait for all background jobs
```

## Daemon Processes & Services

```bash
# systemd - modern service management
systemctl start service           Start service
systemctl stop service            Stop service
systemctl restart service         Restart service
systemctl reload service          Reload without stopping
systemctl status service          Show service status
systemctl enable service          Enable at boot
systemctl disable service         Disable at boot
systemctl list-units --type=service  List all services
systemctl is-active service       Check if running
systemctl is-enabled service      Check if enabled at boot

# Service files location
/etc/systemd/system/              User-created services
/usr/lib/systemd/system/          System services
/run/systemd/system/              Runtime services

# Service file example
[Unit]
Description=My Web Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/myapp
ExecStop=/bin/kill $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

# Package Management

## Debian/Ubuntu (apt)

```bash
# apt - high-level package manager
apt update                         Update package list
apt upgrade                        Upgrade all packages
apt full-upgrade                   Major upgrade (removes packages if needed)
apt install package               Install package
apt install package1 package2     Install multiple packages
apt remove package                Remove package (keep config)
apt purge package                 Remove package and config
apt autoremove                    Remove unused dependencies
apt search keyword                Search for package
apt show package                  Show package details
apt list --installed              List installed packages
apt cache policy package           Show available versions

# apt-get - lower-level (still used)
apt-get update
apt-get upgrade
apt-get install package
apt-get remove package
apt-get autoremove
apt-get clean                     Clean package cache
```

## Red Hat/CentOS/Fedora (yum/dnf)

```bash
# yum - older Redhat package manager
yum update                        Update all packages
yum install package              Install package
yum remove package               Remove package
yum search keyword               Search for package
yum list installed               List installed packages
yum provides /path/to/file       Find package providing file

# dnf - newer package manager (replaces yum)
dnf update
dnf upgrade                      Includes obsolete packages
dnf install package
dnf remove package
dnf search keyword
dnf list installed
dnf autoremove
```

## Source Compilation

```bash
# Download and compile
wget https://example.com/software-1.0.tar.gz
tar -xzf software-1.0.tar.gz
cd software-1.0

# Configure
./configure --prefix=/usr/local   Specify installation path
./configure --help               Show all options

# Compile
make                             Compile source
make -j4                         Use 4 cores for faster compilation

# Install
make install                     Install compiled software
make uninstall                   Remove installed software (if available)

# Cleanup
make clean                       Remove compiled objects
```

---

# Networking

## Network Configuration

```bash
# ip command - show/configure network
ip addr                         Show IP addresses
ip addr show eth0               Show specific interface
ip link                         Show network interfaces
ip route                        Show routing table
ip route add default via 192.168.1.1  Set default gateway
ip addr add 192.168.1.10/24 dev eth0  Add IP address
ip addr del 192.168.1.10/24 dev eth0  Remove IP address
ip link set eth0 up             Enable interface
ip link set eth0 down           Disable interface

# ifconfig - legacy network configuration
ifconfig                        Show network interfaces
ifconfig eth0                   Show specific interface
ifconfig eth0 192.168.1.10      Set IP address
ifconfig eth0 up                Enable interface
ifconfig eth0 down              Disable interface

# hostname
hostname                        Show current hostname
hostnamectl set-hostname newname Set hostname (persistent)
cat /etc/hostname               View hostname file
```

## Connectivity Testing

```bash
# ping - test connectivity
ping -c 4 google.com           Send 4 ping packets
ping -i 0.5 google.com         0.5 second interval
ping -w 10000 google.com       10 second timeout

# traceroute - trace path to host
traceroute google.com          Show route to host
tracert google.com             Windows version

# nslookup - DNS lookup
nslookup google.com            Resolve domain to IP
nslookup 8.8.8.8              Reverse DNS lookup

# dig - DNS information
dig google.com                 Query DNS records
dig google.com +short         Short output
dig google.com MX             Query mail records
dig @8.8.8.8 google.com       Query specific nameserver

# nc (netcat) - network connections
nc -l -p 1234                 Listen on port 1234
nc localhost 1234             Connect to port 1234
echo "Hello" | nc localhost 1234  Send data

# netstat - network statistics (deprecated)
netstat -an                   All connections and sockets
netstat -an | grep LISTEN     Show listening ports
netstat -p                    Show process ID
netstat -tulpn                TCP/UDP, listening, program names

# ss - socket statistics (replacement)
ss -an                        All sockets
ss -tulpn                     TCP/UDP, listening, program names
ss -lt                        TCP listening sockets
ss -lut                       UDP listening sockets
ss -an | grep :22            Show connections on port 22
```

## Firewall (iptables/firewalld)

```bash
# firewalld (modern)
firewall-cmd --list-all        Show all rules
firewall-cmd --add-port=80/tcp Open port 80
firewall-cmd --remove-port=80/tcp  Close port 80
firewall-cmd --add-port=80/tcp --permanent  Permanent rule
firewall-cmd --reload          Reload rules
firewall-cmd --set-default-zone=public  Set zone

# iptables (direct kernel rules)
iptables -L                    List current rules
iptables -A INPUT -p tcp --dport 80 -j ACCEPT  Allow port 80
iptables -A INPUT -p tcp --dport 22 -j ACCEPT  Allow SSH
iptables -A INPUT -j DROP     Drop all other incoming
iptables -D INPUT 1           Delete rule 1
iptables-save > rules.txt      Save rules
iptables-restore < rules.txt   Restore rules
```

## SSH

```bash
# SSH - Secure Shell
ssh user@hostname              Connect to remote host
ssh -p 2222 user@hostname      Specify port
ssh -l username hostname       Alternative syntax
ssh user@hostname command      Run remote command
ssh -X user@hostname           X11 forwarding (GUI)
ssh -L 3306:localhost:3306 user@host  Port forwarding

# SSH Key Generation
ssh-keygen -t rsa -b 4096      Generate RSA key pair
ssh-keygen -t ed25519          Generate ED25519 key pair
ssh-copy-id user@hostname      Copy public key to remote
cat ~/.ssh/id_rsa.pub          View public key

# SCP - Secure Copy
scp file.txt user@host:/path   Copy to remote
scp user@host:/path/file.txt . Copy from remote
scp -r directory/ user@host:/path  Copy directory

# SFTP - Secure FTP
sftp user@hostname             Connect SFTP
sftp> get remotefile           Download file
sftp> put localfile            Upload file
sftp> ls                       List remote files
sftp> quit                     Exit SFTP
```

---

# Shell Scripting

## Bash Basics

```bash
#!/bin/bash                    Shebang (interpreter specification)
# This is a comment            Comments start with #

# Variables
name="John"                    String variable
age=30                         Numeric variable
echo $name                     Use variable
echo ${name}                   Alternative syntax
readonly constant="value"      Read-only variable

# Command substitution
date=$(date)                   Store command output
result=`echo "hello"`          Backtick method (legacy)

# Quoting
echo "Hello $name"             Double quotes - expands variables
echo 'Hello $name'             Single quotes - literal
echo "Path: $HOME"             Environment variables

# Arrays
fruits=("apple" "banana" "orange")
echo ${fruits[0]}             Access element (apple)
echo ${fruits[@]}             All elements
echo ${#fruits[@]}            Array length

# Arithmetic
count=$((count + 1))           Addition
result=$((10 * 5))            Multiplication
x=$((x - 1))                  Subtraction
```

## Control Structures

```bash
# if-else
if [ $age -ge 18 ]; then
    echo "Adult"
elif [ $age -ge 13 ]; then
    echo "Teenager"
else
    echo "Child"
fi

# Test conditions
[ $x -eq 5 ]                  Equal (numeric)
[ $x -ne 5 ]                  Not equal (numeric)
[ $x -lt 5 ]                  Less than
[ $x -le 5 ]                  Less than or equal
[ $x -gt 5 ]                  Greater than
[ $x -ge 5 ]                  Greater than or equal
[ "$str" = "hello" ]          String equal
[ "$str" != "hello" ]         String not equal
[ -f /path/file ]             File exists
[ -d /path/dir ]              Directory exists
[ -r /path/file ]             File readable
[ -w /path/file ]             File writable
[ -x /path/file ]             File executable
[ -z "$str" ]                 String is empty
[ -n "$str" ]                 String is not empty
[ $x -eq 5 ] && echo "yes"    AND operator
[ $x -eq 5 ] || echo "no"     OR operator
```

## Loops

```bash
# for loop - iterate over items
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

# for loop - C-style
for ((i=0; i<5; i++)); do
    echo "Count: $i"
done

# for loop - iterate over files
for file in *.txt; do
    echo "File: $file"
done

# while loop
count=0
while [ $count -lt 5 ]; do
    echo "Count: $count"
    ((count++))
done

# until loop (opposite of while)
count=0
until [ $count -ge 5 ]; do
    echo "Count: $count"
    ((count++))
done

# break and continue
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break              # Exit loop
    fi
    if [ $i -eq 3 ]; then
        continue           # Skip to next iteration
    fi
    echo $i
done
```

## Functions

```bash
# Function definition
function greet() {
    echo "Hello $1"           # $1 = first argument
}

# Call function
greet "John"

# Alternative syntax
greet() {
    local name=$1            # Local variable
    local greeting="Hello"
    echo "$greeting $name"
}

# Return values
add() {
    local sum=$(($1 + $2))
    echo $sum
}
result=$(add 5 3)
echo "Sum: $result"

# Function with return code
validate_number() {
    if [ $1 -ge 0 ] && [ $1 -le 100 ]; then
        return 0             # Success
    else
        return 1             # Failure
    fi
}

if validate_number 50; then
    echo "Valid"
fi
```

## Input/Output

```bash
# Read user input
read -p "Enter name: " name
echo "Hello $name"

# Read multiple values
read -p "Enter two numbers: " num1 num2

# Read file into variable
content=$(cat filename.txt)

# Command output
output=$(ls -la)

# Redirect output
echo "Text" > file.txt       # Redirect to file (overwrite)
echo "Text" >> file.txt      # Append to file
echo "Text" 2> error.log     # Redirect stderr
echo "Text" &> all.log       # Redirect stdout and stderr

# Redirect input
command < input.txt          # Use file as input

# Pipes
cat filename.txt | grep "pattern"  Pass output to another command
```

## Complete Script Example

```bash
#!/bin/bash

# Backup script
# Usage: ./backup.sh [source] [destination]

set -e  # Exit on error

SOURCE="${1:-.}"                    # Default to current directory
DESTINATION="${2:-.backups}"        # Default backup directory
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$DESTINATION/backup_$TIMESTAMP.tar.gz"

# Function to log messages
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

# Create destination if not exists
if [ ! -d "$DESTINATION" ]; then
    log "Creating backup directory: $DESTINATION"
    mkdir -p "$DESTINATION"
fi

# Check if source exists
if [ ! -e "$SOURCE" ]; then
    log "ERROR: Source does not exist: $SOURCE"
    exit 1
fi

# Create backup
log "Starting backup of $SOURCE"
tar -czf "$BACKUP_FILE" "$SOURCE" 2>/dev/null

# Check if successful
if [ $? -eq 0 ]; then
    SIZE=$(du -h "$BACKUP_FILE" | cut -f1)
    log "Backup completed successfully: $BACKUP_FILE ($SIZE)"
else
    log "ERROR: Backup failed"
    exit 1
fi

# Keep only last 5 backups
log "Cleaning old backups..."
ls -t "$DESTINATION"/backup_*.tar.gz | tail -n +6 | xargs rm -f 2>/dev/null || true

log "Backup script finished"
```

---

# System Administration

## System Information

```bash
# System info
uname -a                       Kernel information
uname -r                       Kernel release
cat /proc/version              Kernel version details
lsb_release -a                 Distribution information
cat /etc/os-release            Distribution details
hostnamectl                    Hostname and OS info

# CPU information
cat /proc/cpuinfo              CPU details
nproc                          Number of processors
lscpu                          CPU architecture

# Memory information
cat /proc/meminfo              Memory details
free                           Memory usage
free -h                        Human-readable format
vmstat                         Virtual memory statistics

# Disk information
df                             Disk space usage
df -h                          Human-readable format
df -i                          Inode usage
du -sh /path                   Directory size
lsblk                          Block devices/partitions
fdisk -l                       Disk partitions
```

## System Logs

```bash
# Log files
/var/log/syslog               System log (Debian/Ubuntu)
/var/log/messages             System log (Red Hat)
/var/log/auth.log             Authentication logs
/var/log/kern.log             Kernel logs
/var/log/cron                 Cron job logs
/var/log/secure               Secure/SSH logs
/var/log/apache2/error.log    Apache error logs
/var/log/apache2/access.log   Apache access logs

# Journal (systemd)
journalctl                     Show all journal logs
journalctl -xe                 Show recent errors
journalctl -u service          Show service logs
journalctl -f                  Follow journal
journalctl -n 20               Last 20 entries
journalctl --since "2 hours ago"  Recent entries
journalctl --until "1 hour ago"   Older entries
journalctl -p err              Error priority

# dmesg - kernel messages
dmesg                          Show kernel messages
dmesg | tail                   Recent kernel messages
dmesg | grep -i error          Kernel errors
```

## Cron Jobs

```bash
# crontab - schedule jobs
crontab -e                     Edit user's crontab
crontab -l                     List user's jobs
crontab -r                     Remove user's crontab
crontab -u user -e             Edit user's crontab (as root)

# Crontab syntax
# min hour day month weekday command
0   5    *   *     *         /usr/bin/backup.sh
# Every day at 5:00 AM

0   0    1   *     *         /usr/bin/monthly.sh
# First day of every month at midnight

*/5  *   *   *     *         /usr/bin/check.sh
# Every 5 minutes

0   9-17 *  *      1-5       /usr/bin/work.sh
# 9 AM to 5 PM on weekdays

# Special strings
@yearly                       Annually (0 0 1 1 *)
@monthly                      Monthly (0 0 1 * *)
@weekly                       Weekly (0 0 * * 0)
@daily                        Daily (0 0 * * *)
@hourly                       Hourly (0 * * * *)
@reboot                       At system boot
```

## Startup & Shutdown

```bash
# Power management
shutdown -h now                Shutdown immediately
shutdown -h +10               Shutdown in 10 minutes
shutdown -r now               Reboot immediately
shutdown -c                   Cancel shutdown
reboot                         Reboot system
halt                          Halt system
poweroff                       Power off system

# Run levels (SysVinit)
runlevel                       Show current run level
init 0                        Shutdown (runlevel 0)
init 1                        Single user (runlevel 1)
init 3                        Multi-user (runlevel 3)
init 5                        GUI (runlevel 5)
init 6                        Reboot (runlevel 6)

# Systemd targets
systemctl list-units --type=target      List targets
systemctl get-default                   Get default target
systemctl set-default multi-user.target Set default target
systemctl isolate rescue.target         Switch to rescue
systemctl isolate multi-user.target     Switch to CLI
systemctl isolate graphical.target      Switch to GUI
```

---

# Security

## File and Directory Security

```bash
# Viewing permissions
ls -la filename               View detailed permissions
stat filename                 Show file statistics
getfacl filename              Show ACLs (access control lists)

# File encryption
gpg -c filename              Encrypt file with GPG
gpg -d filename.gpg          Decrypt file

# Secure deletion
shred -v -f filename         Securely overwrite file
wipe filename                Wiping tool (if installed)

# Checking file integrity
md5sum filename              Generate MD5 hash
md5sum -c checksums.txt      Verify MD5
sha256sum filename           Generate SHA256 hash

# File access restrictions
lsattr filename              Show file attributes
chattr +i filename           Make immutable
chattr -i filename           Remove immutable
chattr +a filename           Append-only
```

## User Account Security

```bash
# Shadow password file
cat /etc/shadow               Password hashes (readable only by root)
# username:hash:date:min:max:warn:grace:expire:unused

# Password policy
cat /etc/login.defs           Login defaults and password policy
pwconv                        Convert passwords to shadow
pwunconv                      Move passwords from shadow

# Sudo security
visudo                        Safely edit sudoers
sudo -l -U user               Check user's sudo permissions
sudo -k                       Forget sudo password
sudo -i                       Start root shell with login

# Failed login attempts
faillog                       Show login failures
faillog -r username          Reset login failures for user
fallock                       Lock user after N failures
```

## SSH Security

```bash
# SSH key-based authentication (more secure than password)
ssh-keygen -t ed25519 -C "user@host"  Generate key pair
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host  Deploy key
chmod 700 ~/.ssh               Secure home directory
chmod 600 ~/.ssh/id_rsa        Secure private key
chmod 644 ~/.ssh/authorized_keys  Secure authorized keys

# SSH configuration (/etc/ssh/sshd_config)
PermitRootLogin no             Disable root SSH
PubkeyAuthentication yes       Enable key-based auth
PasswordAuthentication no      Disable password auth
Port 2222                      Non-standard port
MaxAuthTries 3                 Max login attempts
PermitEmptyPasswords no        Disable empty passwords
AllowUsers user1 user2         Whitelist users

# Apply SSH config changes
systemctl restart sshd         Restart SSH service
```

## System Audit

```bash
# Auditd - system audit daemon
auditctl -l                   List audit rules
auditctl -w /etc/passwd -p wa -k passwd_audit
# Watch /etc/passwd for write/attribute changes

auditctl -a exit,always -F arch=b64 -S execve -k exec_audit
# Log all executed commands

journalctl -u audit           Show audit logs
ausearch -k passwd_audit      Search audit logs by key

# Rootkit detection
rkhunter --check --skip-keypress  Rootkit hunter scan
chkrootkit                         Check for rootkits
aide --init                        Create file database
aide --check                       Check integrity
```

---

## Summary - Essential Linux Skills

| Category | Key Concepts |
|----------|--------------|
| **File System** | Hierarchy, inodes, permissions, links |
| **Users & Groups** | UIDs, GIDs, sudoers, authentication |
| **Commands** | Navigation, search, text processing, archiving |
| **Processes** | PIDs, priority, signals, daemons, systemd |
| **Packages** | apt/dnf, installation, dependencies |
| **Networking** | IP, DNS, SSH, firewall, routing |
| **Scripting** | Variables, loops, functions, automation |
| **Administration** | Logs, cron, startup, shutdown, backups |
| **Security** | Permissions, encryption, auditing, SSH keys |

---

## Best Practices

✅ Always backup before making system changes  
✅ Use proper permissions (least privilege)  
✅ Keep systems updated and patched  
✅ Monitor logs regularly  
✅ Use SSH keys instead of passwords  
✅ Restrict root access  
✅ Use sudo instead of becoming root  
✅ Enable firewall rules  
✅ Regular security audits  
✅ Document system configurations  
✅ Use version control for config files  
✅ Automate repetitive tasks with cron/scripts  
✅ Test changes in non-production first  
✅ Monitor system resources (CPU, memory, disk)  
✅ Keep software up-to-date
