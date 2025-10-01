# Complete Linux and DevOps Commands Guide

This guide is a comprehensive resource for Linux commands, ranging from basic operations to advanced DevOps tasks, including file management, user administration, networking, containerization, orchestration, CI/CD pipelines, and advanced Kubernetes networking. It is designed for system administrators, DevOps engineers, and developers working in Linux-based environments.

## 📖 Table of Contents
- [Overview](#overview)
- [Basic Level Commands](#basic-level-commands)
  - [Navigation & Directory Operations](#navigation--directory-operations)
  - [File Operations](#file-operations)
  - [File Viewing and Editing](#file-viewing-and-editing)
- [Intermediate Level Commands](#intermediate-level-commands)
  - [Advanced File Operations](#advanced-file-operations)
  - [Text Processing](#text-processing)
- [User and Group Management](#user-and-group-management)
  - [User Management](#user-management)
  - [Group Management](#group-management)
- [Permissions and Security](#permissions-and-security)
  - [File Permissions](#file-permissions)
  - [Access Control Lists (ACL)](#access-control-lists-acl)
  - [SELinux Commands](#selinux-commands)
- [Package Management](#package-management)
  - [RPM-based Systems (RHEL, CentOS, Fedora)](#rpm-based-systems-rhel-centos-fedora)
  - [Debian-based Systems (Ubuntu, Debian)](#debian-based-systems-ubuntu-debian)
- [Networking Commands](#networking-commands)
  - [Network Configuration](#network-configuration)
  - [Network File Transfer](#network-file-transfer)
- [Process Management](#process-management)
  - [Process Monitoring](#process-monitoring)
  - [Process Control](#process-control)
- [Disk Management](#disk-management)
  - [Disk Usage](#disk-usage)
  - [Partition Management](#partition-management)
  - [LVM (Logical Volume Manager)](#lvm-logical-volume-manager)
- [System Services & Systemd](#system-services--systemd)
- [Advanced DevOps Commands](#advanced-devops-commands)
  - [SSH & Remote Management](#ssh--remote-management)
  - [Docker Commands](#docker-commands)
  - [Kubernetes Commands](#kubernetes-commands)
  - [Terraform Commands](#terraform-commands)
  - [Ansible Commands](#ansible-commands)
  - [Git Commands for DevOps](#git-commands-for-devops)
  - [CI/CD Pipeline Commands](#cicd-pipeline-commands)
  - [Monitoring & Performance](#monitoring--performance)
  - [Security & Hardening](#security--hardening)
  - [Scripting & Automation](#scripting--automation)
  - [Advanced Kubernetes Networking](#advanced-kubernetes-networking)
- [Contributing](#contributing)
- [License](#license)

## 📋 Overview
This guide covers Linux commands from beginner to expert levels, with a focus on DevOps workflows. It includes:
- **Basic Commands**: File and directory operations, navigation, and text editing.
- **Intermediate Commands**: Advanced file searching, text processing, and filtering.
- **System Administration**: User management, permissions, package management, and disk operations.
- **Networking**: Interface configuration, traffic monitoring, and file transfers.
- **DevOps Tools**: Containerization (Docker), orchestration (Kubernetes), infrastructure as code (Terraform), configuration management (Ansible), and CI/CD pipelines.
- **Advanced Kubernetes Networking**: Pod-to-pod communication, services, ingress, network policies, CNI plugins, and service meshes.

## 🖥️ Basic Level Commands

### Navigation & Directory Operations
```bash
# Present Working Directory
pwd                          # Show current directory path
pwd -P                       # Show physical path (resolve symlinks)

# List Files
ls                           # List files and directories
ls -l                        # Long format with details
ls -la                       # Include hidden files
ls -lh                       # Human readable file sizes
ls -lt                       # Sort by modification time
ls -ltr                      # Reverse time sort (oldest first)
ls -R                        # Recursive listing
ls -i                        # Show inode numbers
ls --color=auto              # Colored output

# Change Directory
cd /path/to/dir              # Change to specific directory
cd ~                         # Go to home directory
cd -                         # Go to previous directory
cd ..                        # Go up one level
cd ../..                     # Go up two levels

# Create Directories
mkdir dirname                # Create single directory
mkdir -p dir1/dir2/dir3      # Create nested directories
mkdir -m 755 dirname         # Create with specific permissions
mkdir {dir1,dir2,dir3}       # Create multiple directories

# Remove Directories
rmdir dirname                # Remove empty directory
rm -r dirname                # Remove directory and contents
rm -rf dirname               # Force remove (use carefully!)
rm -rI dirname               # Interactive with prompt
```

### File Operations
```bash
# Create Files
touch file.txt               # Create empty file or update timestamp
touch file{1..10}.txt        # Create multiple numbered files
touch -t 202301011200 file   # Set specific timestamp
touch -d "2 hours ago" file  # Set relative timestamp

# View File Contents
cat file.txt                 # Display entire file
cat -n file.txt              # Display with line numbers
cat -b file.txt              # Number non-empty lines
cat -A file.txt              # Show all characters including hidden

tac file.txt                 # Display file in reverse
more file.txt                # Page through file
less file.txt                # Advanced paging (better than more)
head file.txt                # First 10 lines
head -n 20 file.txt          # First 20 lines
tail file.txt                # Last 10 lines
tail -n 20 file.txt          # Last 20 lines
tail -f file.txt             # Follow file in real-time (logs)
tail -F file.txt             # Follow with retry (if file rotates)

# Copy, Move, Remove
cp source dest               # Copy file
cp -r source_dir dest_dir    # Copy directory recursively
cp -p file1 file2            # Preserve attributes
cp -u source dest            # Copy only if source is newer
cp -v source dest            # Verbose output
cp -i source dest            # Interactive (prompt before overwrite)

mv old_name new_name         # Rename file
mv file /new/path/           # Move file
mv -i source dest            # Interactive move
mv -v source dest            # Verbose move
mv -n source dest            # No overwrite

rm file.txt                  # Remove file
rm -i file.txt               # Interactive removal
rm -f file.txt               # Force removal
rm *.txt                     # Remove all .txt files
```

### File Viewing and Editing
```bash
# Text Editors
nano file.txt                # User-friendly editor
vi file.txt                  # Vi editor
vim file.txt                 # Vim editor (improved vi)
vim +10 file.txt             # Open at line 10
vim +/pattern file.txt       # Open at first pattern match

# Quick File Creation with Content
echo "text" > file.txt       # Overwrite file
echo "text" >> file.txt      # Append to file
cat > file.txt               # Write to file (Ctrl+D to save)
cat >> file.txt              # Append to file (Ctrl+D to save)
```

## 🔧 Intermediate Level Commands

### Advanced File Operations
```bash
# Find Files
find /path -name "*.txt"                    # Find by name
find /path -iname "*.txt"                   # Case-insensitive
find /path -type f                          # Find files only
find /path -type d                          # Find directories only
find /path -size +10M                       # Files larger than 10MB
find /path -size -10M                       # Files smaller than 10MB
find /path -mtime -7                        # Modified in last 7 days
find /path -atime +30                       # Accessed more than 30 days ago
find /path -user username                   # Find by owner
find /path -group groupname                 # Find by group
find /path -perm 644                        # Find by permission
find /path -name "*.log" -exec rm {} \;     # Find and execute command
find /path -name "*.txt" -delete            # Find and delete

# Locate (faster than find)
locate filename              # Find file in database
updatedb                     # Update locate database
locate -i filename           # Case-insensitive search
locate -c filename           # Count matches

# Which, Whereis, Type
which command                # Show command location
whereis command              # Show binary, source, manual locations
type command                 # Show command type
type -a command              # Show all locations
```

### Text Processing
```bash
# grep - Search Text
grep "pattern" file.txt                     # Search for pattern
grep -i "pattern" file.txt                  # Case-insensitive
grep -r "pattern" /path                     # Recursive search
grep -v "pattern" file.txt                  # Invert match (exclude)
grep -n "pattern" file.txt                  # Show line numbers
grep -c "pattern" file.txt                  # Count matches
grep -l "pattern" *.txt                     # Show filenames only
grep -w "word" file.txt                     # Match whole word
grep -A 3 "pattern" file.txt                # Show 3 lines after
grep -B 3 "pattern" file.txt                # Show 3 lines before
grep -C 3 "pattern" file.txt                # Show 3 lines context
grep -E "pat1|pat2" file.txt                # Extended regex (OR)
grep "^pattern" file.txt                    # Match start of line
grep "pattern$" file.txt                    # Match end of line

# egrep & fgrep
egrep "pattern1|pattern2" file              # Extended grep (same as grep -E)
fgrep "literal string" file                 # Fast grep (no regex)

# sed - Stream Editor
sed 's/old/new/' file.txt                   # Replace first occurrence
sed 's/old/new/g' file.txt                  # Replace all occurrences
sed 's/old/new/gi' file.txt                 # Case-insensitive replace
sed -n '5,10p' file.txt                     # Print lines 5 to 10
sed '5d' file.txt                           # Delete line 5
sed '/pattern/d' file.txt                   # Delete lines matching pattern
sed -i 's/old/new/g' file.txt               # In-place editing
sed -i.bak 's/old/new/g' file.txt          # In-place with backup

# awk - Pattern Scanning and Processing
awk '{print $1}' file.txt                   # Print first column
awk '{print $1,$3}' file.txt                # Print columns 1 and 3
awk -F: '{print $1}' /etc/passwd            # Custom delimiter
awk '$3 > 50' file.txt                      # Print lines where col3 > 50
awk '{sum+=$1} END {print sum}' file.txt    # Sum first column
awk 'NR==5' file.txt                        # Print line 5
awk 'NR>=5 && NR<=10' file.txt              # Print lines 5-10
awk '{print NF}' file.txt                   # Print number of fields
awk '{print NR, $0}' file.txt               # Print with line numbers

# cut - Cut Sections from Lines
cut -d: -f1 /etc/passwd                     # Cut by delimiter
cut -c1-5 file.txt                          # Cut characters 1-5
cut -f1,3 file.txt                          # Cut fields 1 and 3

# sort - Sort Lines
sort file.txt                               # Alphabetical sort
sort -r file.txt                            # Reverse sort
sort -n file.txt                            # Numeric sort
sort -u file.txt                            # Unique sort
sort -k2 file.txt                           # Sort by column 2
sort -t: -k3 -n /etc/passwd                 # Sort by field 3 numerically

# uniq - Remove Duplicates
uniq file.txt                               # Remove consecutive duplicates
uniq -c file.txt                            # Count occurrences
uniq -d file.txt                            # Show only duplicates
uniq -u file.txt                            # Show only unique lines

# wc - Word Count
wc file.txt                                 # Lines, words, characters
wc -l file.txt                              # Count lines
wc -w file.txt                              # Count words
wc -c file.txt                              # Count bytes
wc -m file.txt                              # Count characters

# tr - Translate Characters
tr 'a-z' 'A-Z' < file.txt                   # Convert to uppercase
tr -d '[:digit:]' < file.txt                # Delete digits
tr -s ' ' < file.txt                        # Squeeze spaces

# diff - Compare Files
diff file1 file2                            # Show differences
diff -u file1 file2                         # Unified format
diff -y file1 file2                         # Side by side
diff -r dir1 dir2                           # Compare directories
```

## 👥 User and Group Management

### User Management
```bash
# User Creation and Modification
useradd username                            # Create user
useradd -m username                         # Create user with home directory
useradd -m -s /bin/bash username            # Specify shell
useradd -m -G group1,group2 username        # Add to groups
useradd -e 2024-12-31 username              # Set expiry date
useradd -c "Full Name" username             # Add comment

usermod -l newname oldname                  # Rename user
usermod -d /new/home -m username            # Change home directory
usermod -s /bin/zsh username                # Change shell
usermod -L username                         # Lock account
usermod -U username                         # Unlock account
usermod -aG groupname username              # Add user to group
usermod -g groupname username               # Change primary group

userdel username                            # Delete user
userdel -r username                         # Delete user and home directory

# Password Management
passwd username                             # Set/change password
passwd -l username                          # Lock password
passwd -u username                          # Unlock password
passwd -d username                          # Delete password
passwd -e username                          # Force password change on next login
passwd -S username                          # Password status
chage -l username                           # List password aging info
chage -M 90 username                        # Max password age
chage -m 7 username                         # Min password age
chage -E 2024-12-31 username                # Account expiration

# User Information
id                                          # Show current user info
id username                                 # Show user info
whoami                                      # Current username
who                                         # Who is logged in
w                                           # Who is logged in (detailed)
last                                        # Last logged in users
lastlog                                     # Last login info
finger username                             # User information
users                                       # List logged in users
```

### Group Management
```bash
# Group Operations
groupadd groupname                          # Create group
groupadd -g 5000 groupname                  # Create with specific GID
groupmod -n newname oldname                 # Rename group
groupdel groupname                          # Delete group

# Group Membership
gpasswd -a username groupname               # Add user to group
gpasswd -d username groupname               # Remove user from group
gpasswd -A username groupname               # Make user admin
gpasswd groupname                           # Set group password

# Group Information
groups                                      # Show current user groups
groups username                             # Show user's groups
getent group groupname                      # Get group info
cat /etc/group                              # View all groups
grep groupname /etc/group                   # Check group members
```

## 🔐 Permissions and Security

### File Permissions
```bash
# Change Permissions
chmod 755 file.txt                          # rwxr-xr-x
chmod 644 file.txt                          # rw-r--r--
chmod u+x file.txt                          # Add execute for owner
chmod g-w file.txt                          # Remove write for group
chmod o=r file.txt                          # Set read only for others
chmod a+x file.txt                          # Add execute for all
chmod -R 755 directory                      # Recursive chmod

# Change Ownership
chown user file.txt                         # Change owner
chown user:group file.txt                   # Change owner and group
chown -R user:group directory               # Recursive chown
chgrp group file.txt                        # Change group only
chgrp -R group directory                    # Recursive chgrp

# Special Permissions
chmod u+s file                              # Set SUID
chmod g+s directory                         # Set SGID
chmod +t directory                          # Set Sticky bit
chmod 4755 file                             # SUID with 755
chmod 2755 directory                        # SGID with 755
chmod 1755 directory                        # Sticky with 755

# Find Special Permissions
find / -perm -4000                          # Find SUID files
find / -perm -2000                          # Find SGID files
find / -perm -1000                          # Find Sticky bit files

# Default Permissions
umask                                       # Show current umask
umask 022                                   # Set umask
umask -S                                    # Show umask symbolically
```

### Access Control Lists (ACL)
```bash
# ACL Operations
getfacl file.txt                            # View ACL
setfacl -m u:username:rwx file.txt          # Set user ACL
setfacl -m g:groupname:rx file.txt          # Set group ACL
setfacl -x u:username file.txt              # Remove user ACL
setfacl -b file.txt                         # Remove all ACL
setfacl -R -m u:username:rx directory       # Recursive ACL
setfacl -d -m u:username:rwx directory      # Default ACL for new files
setfacl -M acl_file.txt target              # Set ACL from file
```

### SELinux Commands
```bash
# SELinux Status
getenforce                                  # Get SELinux status
sestatus                                    # Detailed SELinux status
setenforce 0                                # Set permissive mode
setenforce 1                                # Set enforcing mode

# SELinux Context
ls -Z file.txt                              # View SELinux context
ps -eZ                                      # View process contexts
chcon -t httpd_sys_content_t file.txt       # Change context type
restorecon -Rv /path                        # Restore default context
semanage fcontext -l                        # List file contexts

# SELinux Booleans
getsebool -a                                # List all booleans
setsebool -P httpd_can_network_connect on   # Set boolean permanently
```

## 📦 Package Management

### RPM-based Systems (RHEL, CentOS, Fedora)
```bash
# YUM/DNF
yum install package                         # Install package
yum remove package                          # Remove package
yum update                                  # Update all packages
yum update package                          # Update specific package
yum search keyword                          # Search packages
yum info package                            # Package information
yum list installed                          # List installed packages
yum list available                          # List available packages
yum provides */filename                     # Find package providing file
yum clean all                               # Clean cache
yum history                                 # Show transaction history
yum history undo <id>                       # Undo transaction

dnf install package                         # DNF install (newer than yum)
dnf upgrade                                 # Upgrade all packages
dnf autoremove                              # Remove unneeded dependencies

# RPM
rpm -ivh package.rpm                        # Install RPM
rpm -Uvh package.rpm                        # Upgrade RPM
rpm -e package                              # Erase/remove package
rpm -qa                                     # Query all packages
rpm -qi package                             # Query package info
rpm -ql package                             # List package files
rpm -qf /path/to/file                       # Find package owning file
rpm -qc package                             # List config files
rpm -V package                              # Verify package
```

### Debian-based Systems (Ubuntu, Debian)
```bash
# APT
apt update                                  # Update package index
apt upgrade                                 # Upgrade packages
apt full-upgrade                            # Upgrade with dependency handling
apt install package                         # Install package
apt remove package                          # Remove package
apt purge package                           # Remove package with config
apt autoremove                              # Remove unused dependencies
apt search keyword                          # Search packages
apt show package                            # Package information
apt list --installed                        # List installed packages
apt list --upgradable                       # List upgradable packages

# APT-GET
apt-get update                              # Update package index
apt-get upgrade                             # Upgrade packages
apt-get dist-upgrade                        # Distribution upgrade
apt-get install package                     # Install package
apt-get remove package                      # Remove package
apt-get autoremove                          # Remove dependencies
apt-get clean                               # Clean package cache

# DPKG
dpkg -i package.deb                         # Install DEB
dpkg -r package                             # Remove package
dpkg -l                                     # List installed packages
dpkg -L package                             # List package files
dpkg -S /path/to/file                       # Find package owning file
dpkg --configure -a                         # Configure pending packages
```

## 🌐 Networking Commands

### Network Configuration
```bash
# IP Commands (modern)
ip addr show                                # Show IP addresses
ip addr add 192.168.1.10/24 dev eth0        # Add IP address
ip addr del 192.168.1.10/24 dev eth0        # Delete IP address
ip link show                                # Show network interfaces
ip link set eth0 up                         # Bring interface up
ip link set eth0 down                       # Bring interface down
ip route show                               # Show routing table
ip route add default via 192.168.1.1        # Add default gateway
ip route del default                        # Delete default route
ip neigh show                               # Show ARP table

# Legacy ifconfig (deprecated but still used)
ifconfig                                    # Show network interfaces
ifconfig eth0                               # Show specific interface
ifconfig eth0 192.168.1.10 netmask 255.255.255.0  # Set IP
ifconfig eth0 up                            # Bring interface up
ifconfig eth0 down                          # Bring interface down

# Network Testing
ping host                                   # Test connectivity
ping -c 4 host                              # Ping 4 times
ping -i 2 host                              # Ping interval 2 seconds
ping -s 1000 host                           # Ping with packet size
traceroute host                             # Trace route to host
tracepath host                              # Trace path (no root needed)
mtr host                                    # Continuous traceroute

# DNS
nslookup domain.com                         # DNS lookup
nslookup domain.com 8.8.8.8                 # Query specific DNS
dig domain.com                              # Detailed DNS query
dig +short domain.com                       # Short answer
dig @8.8.8.8 domain.com                     # Query specific DNS
dig -x IP_ADDRESS                           # Reverse DNS lookup
host domain.com                             # DNS lookup

# Network Connections
netstat -tuln                               # Show listening ports
netstat -tunap                              # Show all connections with PID
netstat -rn                                 # Show routing table
netstat -i                                  # Interface statistics
ss -tuln                                    # Show listening ports (faster)
ss -tunap                                   # Show all connections
ss -s                                       # Socket statistics

# Hostname
hostname                                    # Show hostname
hostname new-hostname                       # Set hostname (temporary)
hostnamectl                                 # Show system hostname
hostnamectl set-hostname new-hostname       # Set hostname permanently

# Network Manager (nmcli)
nmcli device status                         # Show device status
nmcli connection show                       # Show connections
nmcli connection up con-name                # Activate connection
nmcli connection down con-name              # Deactivate connection
nmcli device wifi list                      # List WiFi networks
nmcli device wifi connect SSID password PWD # Connect to WiFi
nmcli connection add type ethernet ifname eth0  # Add connection
nmcli connection modify con-name ipv4.addresses 192.168.1.10/24  # Set IP
nmcli connection modify con-name ipv4.gateway 192.168.1.1  # Set gateway
nmcli connection modify con-name ipv4.dns "8.8.8.8 8.8.4.4"  # Set DNS

# Firewall (firewalld)
firewall-cmd --state                        # Check firewall status
firewall-cmd --get-active-zones             # Show active zones
firewall-cmd --list-all                     # List all settings
firewall-cmd --add-service=http             # Allow HTTP (temporary)
firewall-cmd --add-service=http --permanent # Allow HTTP (permanent)
firewall-cmd --add-port=8080/tcp            # Open port
firewall-cmd --remove-service=http          # Block service
firewall-cmd --reload                       # Reload firewall

# iptables (legacy firewall)
iptables -L                                 # List rules
iptables -A INPUT -p tcp --dport 80 -j ACCEPT  # Allow port 80
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT  # Allow subnet
iptables -D INPUT -p tcp --dport 80 -j ACCEPT  # Delete rule
iptables-save > /etc/iptables/rules.v4      # Save rules
iptables-restore < /etc/iptables/rules.v4   # Restore rules
```

### Network File Transfer
```bash
# SCP (Secure Copy)
scp file.txt user@host:/path                # Copy file to remote
scp user@host:/path/file.txt .              # Copy file from remote
scp -r directory user@host:/path            # Copy directory
scp -P 2222 file.txt user@host:/path        # Use specific port
scp -i key.pem file.txt user@host:/path     # Use SSH key

# RSYNC (Efficient Transfer)
rsync -avz source/ dest/                    # Sync with archive, verbose, compress
rsync -avz --delete source/ dest/           # Sync and delete extra files
rsync -avz source/ user@host:/path          # Remote sync
rsync -avz --progress source/ dest/         # Show progress
rsync -avz --exclude='*.log' source/ dest/  # Exclude files
rsync -avz --dry-run source/ dest/          # Test run

# WGET
wget http://example.com/file.zip            # Download file
wget -O output.zip http://example.com/file  # Save with different name
wget -c http://example.com/file             # Continue interrupted download
wget -r http://example.com                  # Recursive download
wget --limit-rate=200k http://example.com   # Limit download speed
wget -b http://example.com/file             # Background download

# CURL
curl http://example.com                     # Display page content
curl -o file.zip http://example.com/file    # Download file
curl -O http://example.com/file.zip         # Save with original name
curl -I http://example.com                  # Show headers only
curl -L http://example.com                  # Follow redirects
curl -u user:pass http://example.com        # Authentication
curl -X POST -d "data" http://api.example.com  # POST request
curl -H "Header: value" http://example.com  # Custom header
```

## 🖥️ Process Management

### Process Monitoring
```bash
# PS (Process Status)
ps                                          # Show current user processes
ps aux                                      # All processes (BSD style)
ps -ef                                      # All processes (Unix style)
ps -u username                              # User processes
ps -C processname                           # Processes by name
ps --sort=-pcpu                             # Sort by CPU usage
ps --sort=-pmem                             # Sort by memory usage
ps -eo pid,user,%cpu,%mem,cmd               # Custom output format

# TOP (Real-time Process Monitoring)
top                                         # Interactive process viewer
top -u username                             # Show user processes
top -p PID                                  # Monitor specific process
htop                                        # Enhanced top (install required)

# Inside top:
# Press 'M' to sort by memory
# Press 'P' to sort by CPU
# Press 'k' to kill process
# Press '1' to show individual CPUs
# Press 'h' for help

# Process Tree
pstree                                      # Show process tree
pstree -p                                   # Show with PIDs
pstree username                             # User process tree

# System Load
uptime                                      # System uptime and load
w                                           # Who is logged in and load
```

### Process Control
```bash
# Kill Processes
kill PID                                    # Terminate process
kill -9 PID                                 # Force kill (SIGKILL)
kill -15 PID                                # Graceful terminate (SIGTERM)
kill -l                                     # List all signals
killall processname                         # Kill by name
killall -9 processname                      # Force kill by name
pkill pattern                               # Kill by pattern
pkill -u username                           # Kill user processes

# Process Priority
nice -n 10 command                          # Start with priority
renice -n 5 -p PID                          # Change priority
renice -n -5 -u username                    # Change user priority

# Background and Foreground
command &                                   # Run in background
jobs                                        # List background jobs
fg %1                                       # Bring job 1 to foreground
bg %1                                       # Resume job 1 in background
Ctrl+Z                                      # Suspend current process
disown %1                                   # Detach job from terminal

# Nohup (No Hangup)
nohup command &                             # Run immune to hangups
nohup command > output.log 2>&1 &           # With output redirect
```

## 💾 Disk Management

### Disk Usage
```bash
# Disk Free Space
df                                          # Show disk space
df -h                                       # Human readable
df -i                                       # Show inode usage
df -T                                       # Show filesystem type
df /path                                    # Specific filesystem

# Disk Usage
du /path                                    # Directory size
du -h /path                                 # Human readable
du -sh /path                                # Summary only
du -sh *                                    # All items in current dir
du -ah /path                                # All files with sizes
du -h --max-depth=1 /path                   # One level deep
du -h --exclude="*.log" /path               # Exclude pattern

# Find Large Files
find /path -type f -size +100M              # Files over 100MB
find /path -type f -size +1G -exec ls -lh {} \;  # Files over 1GB
du -ah /path | sort -rh | head -20          # Top 20 largest
ncdu /path                                  # Interactive disk usage (install req)
```

### Partition Management
```bash
# List Block Devices
lsblk                                       # List block devices
lsblk -f                                    # Show filesystems
blkid                                       # Show UUID and type

# Fdisk
fdisk -l                                    # List partitions
fdisk /dev/sda                              # Partition disk (interactive)
# Inside fdisk: n=new, d=delete, p=print, w=write, q=quit

# Parted
parted -l                                   # List partitions
parted /dev/sda print                       # Show partition table
parted /dev/sda mklabel gpt                 # Create GPT table
parted /dev/sda mkpart primary ext4 0% 100%  # Create partition

# Format Partitions
mkfs.ext4 /dev/sda1                         # Format as ext4
mkfs.xfs /dev/sda1                          # Format as xfs
mkfs.vfat /dev/sda1                         # Format as FAT32

# Mount/Unmount
mount /dev/sda1 /mnt                        # Mount partition
mount -t ext4 /dev/sda1 /mnt                # Mount with type
mount -o ro /dev/sda1 /mnt                  # Mount read-only
umount /mnt                                 # Unmount
umount -l /mnt                              # Lazy unmount
mount -a                                    # Mount all in /etc/fstab

# /etc/fstab
cat /etc/fstab                              # View mount config
# Format: device mountpoint fstype options dump pass
# /dev/sda1 /mnt ext4 defaults 0 2
```

### LVM (Logical Volume Manager)
```bash
# Physical Volumes
pvcreate /dev/sdb                           # Create PV
pvdisplay                                   # Display PVs
pvs                                         # PV summary
pvremove /dev/sdb                           # Remove PV

# Volume Groups
vgcreate vg_name /dev/sdb                   # Create VG
vgdisplay                                   # Display VGs
vgs                                         # VG summary
vgextend vg_name /dev/sdc                   # Add PV to VG
vgreduce vg_name /dev/sdc                   # Remove PV from VG

# Logical Volumes
lvcreate -L 10G -n lv_name vg_name          # Create LV
lvcreate -l 100%FREE -n lv_name vg_name     # Use all space
lvdisplay                                   # Display LVs
lvs                                         # LV summary
lvextend -L +5G /dev/vg_name/lv_name        # Extend LV
lvreduce -L -5G /dev/vg_name/lv_name        # Reduce LV
resize2fs /dev/vg_name/lv_name              # Resize filesystem
```

## 🔄 System Services & Systemd
```bash
# Service Management
systemctl start service                     # Start service
systemctl stop service                      # Stop service
systemctl restart service                   # Restart service
systemctl reload service                    # Reload config
systemctl status service                    # Service status
systemctl enable service                    # Enable at boot
systemctl disable service                   # Disable at boot
systemctl is-active service                 # Check if active
systemctl is-enabled service                # Check if enabled

# List Services
systemctl list-units                        # List active units
systemctl list-units --all                  # List all units
systemctl list-units --type=service         # List services
systemctl list-unit-files                   # List unit files
systemctl list-dependencies service         # Show dependencies

# System State
systemctl poweroff                          # Shutdown system
systemctl reboot                            # Reboot system
systemctl suspend                           # Suspend system
systemctl hibernate                         # Hibernate system
systemctl get-default                       # Get default target
systemctl set-default multi-user.target     # Set default target
systemctl isolate rescue.target             # Switch to rescue mode

# Journal Logs
journalctl                                  # View all logs
journalctl -u service                       # Service logs
journalctl -f                               # Follow logs (like tail -f)
journalctl -n 50                            # Last 50 entries
journalctl --since "2024-01-01"             # Logs since date
journalctl --since "1 hour ago"             # Recent logs
journalctl --until "2024-01-02"             # Logs until date
journalctl -p err                           # Error priority only
journalctl -k                               # Kernel messages
journalctl --disk-usage                     # Log disk usage
journalctl --vacuum-size=100M               # Clean logs to 100MB
journalctl --vacuum-time=2weeks             # Keep 2 weeks only
journalctl -b                               # Current boot logs
journalctl -b -1                            # Previous boot logs

# Create Custom Service
cat > /etc/systemd/system/myapp.service <<EOF
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=appuser
ExecStart=/usr/bin/myapp
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload                     # Reload systemd
systemctl start myapp                       # Start custom service
```

## 🚀 Advanced DevOps Commands

### SSH & Remote Management
```bash
# SSH Basics
ssh user@host                               # Connect to remote host
ssh -p 2222 user@host                       # Connect on specific port
ssh -i key.pem user@host                    # Use SSH key
ssh -X user@host                            # X11 forwarding
ssh -L 8080:localhost:80 user@host          # Local port forwarding
ssh -R 8080:localhost:80 user@host          # Remote port forwarding
ssh -D 1080 user@host                       # Dynamic port forwarding (SOCKS)
ssh -J jumphost user@target                 # Jump host (bastion)
ssh -o "StrictHostKeyChecking=no" user@host # Skip host key check

# SSH Key Management
ssh-keygen -t rsa -b 4096                   # Generate RSA key
ssh-keygen -t ed25519                       # Generate Ed25519 key
ssh-copy-id user@host                       # Copy public key
ssh-add ~/.ssh/id_rsa                       # Add key to agent
ssh-add -l                                  # List loaded keys
eval $(ssh-agent)                           # Start SSH agent

# SSH Config (~/.ssh/config)
cat > ~/.ssh/config <<EOF
Host myserver
    HostName 192.168.1.100
    User admin
    Port 2222
    IdentityFile ~/.ssh/my_key
    ServerAliveInterval 60
EOF

# Remote Command Execution
ssh user@host 'command'                     # Execute single command
ssh user@host 'bash -s' < script.sh         # Execute local script remotely
ssh user@host 'ls -la /var/log' > logs.txt  # Capture output

# SSH Tunneling
ssh -N -L 3306:localhost:3306 user@host     # MySQL tunnel (no shell)
ssh -N -R 8080:localhost:80 user@host       # Reverse tunnel
ssh -f -N -L 3306:localhost:3306 user@host  # Background tunnel
```

### Docker Commands
```bash
# Docker Container Management
docker ps                                   # List running containers
docker ps -a                                # List all containers
docker ps -q                                # List container IDs only
docker run -d nginx                         # Run container in background
docker run -it ubuntu bash                  # Interactive container
docker run -p 8080:80 nginx                 # Port mapping
docker run -v /host:/container nginx        # Volume mount
docker run --name myapp nginx               # Named container
docker run --rm nginx                       # Auto-remove on exit
docker run -e ENV_VAR=value nginx           # Environment variable
docker run --network mynet nginx            # Custom network

docker start container_id                   # Start stopped container
docker stop container_id                    # Stop container
docker restart container_id                 # Restart container
docker kill container_id                    # Force stop
docker pause container_id                   # Pause container
docker unpause container_id                 # Unpause container
docker rm container_id                      # Remove container
docker rm -f container_id                   # Force remove running
docker rm $(docker ps -aq)                  # Remove all containers

docker exec -it container_id bash           # Access running container
docker logs container_id                    # View container logs
docker logs -f container_id                 # Follow logs
docker logs --tail 100 container_id         # Last 100 lines
docker inspect container_id                 # Detailed info
docker stats                                # Container resource usage
docker top container_id                     # Container processes

# Docker Image Management
docker images                               # List images
docker pull image:tag                       # Pull image
docker push image:tag                       # Push image
docker build -t myimage:tag .               # Build image
docker build -t myimage:tag -f Dockerfile.prod .  # Custom Dockerfile
docker tag source target                    # Tag image
docker rmi image_id                         # Remove image
docker rmi $(docker images -q)              # Remove all images
docker image prune                          # Remove unused images
docker image prune -a                       # Remove all unused images

docker save -o image.tar myimage            # Save image to tar
docker load -i image.tar                    # Load image from tar
docker export container_id > container.tar  # Export container
docker import container.tar myimage         # Import container

# Docker Network
docker network ls                           # List networks
docker network create mynetwork             # Create network
docker network inspect mynetwork            # Network details
docker network connect mynetwork container  # Connect container
docker network disconnect mynetwork container # Disconnect
docker network rm mynetwork                 # Remove network

# Docker Volume
docker volume ls                            # List volumes
docker volume create myvolume               # Create volume
docker volume inspect myvolume              # Volume details
docker volume rm myvolume                   # Remove volume
docker volume prune                         # Remove unused volumes

# Docker Compose
docker-compose up                           # Start services
docker-compose up -d                        # Start in background
docker-compose down                         # Stop and remove
docker-compose ps                           # List services
docker-compose logs                         # View logs
docker-compose logs -f service              # Follow service logs
docker-compose exec service bash            # Access service
docker-compose build                        # Build images
docker-compose restart                      # Restart services
docker-compose scale service=3              # Scale service

# Docker System
docker system df                            # Disk usage
docker system prune                         # Clean unused data
docker system prune -a                      # Clean all unused data
docker system prune -a --volumes            # Clean everything
docker version                              # Docker version
docker info                                 # System info
```

### Kubernetes Commands
```bash
# Cluster Info
kubectl cluster-info                        # Cluster information
kubectl version                             # Client and server version
kubectl config view                         # View kubeconfig
kubectl config get-contexts                 # List contexts
kubectl config use-context context-name     # Switch context
kubectl config set-context --current --namespace=ns  # Set namespace

# Node Management
kubectl get nodes                           # List nodes
kubectl describe node node-name             # Node details
kubectl top nodes                           # Node resource usage
kubectl cordon node-name                    # Mark unschedulable
kubectl uncordon node-name                  # Mark schedulable
kubectl drain node-name                     # Drain node for maintenance

# Pod Management
kubectl get pods                            # List pods
kubectl get pods -n namespace               # Pods in namespace
kubectl get pods -o wide                    # More details
kubectl get pods --all-namespaces           # All namespaces
kubectl get pods -l app=myapp               # Filter by label
kubectl describe pod pod-name               # Pod details
kubectl logs pod-name                       # Pod logs
kubectl logs -f pod-name                    # Follow logs
kubectl logs pod-name -c container          # Container logs
kubectl logs --previous pod-name            # Previous instance logs
kubectl exec -it pod-name -- bash           # Access pod
kubectl exec -it pod-name -c container -- bash  # Specific container
kubectl port-forward pod-name 8080:80       # Port forward
kubectl top pods                            # Pod resource usage
kubectl delete pod pod-name                 # Delete pod
kubectl delete pods --all                   # Delete all pods

# Deployment Management
kubectl get deployments                     # List deployments
kubectl create deployment name --image=img  # Create deployment
kubectl describe deployment name            # Deployment details
kubectl scale deployment name --replicas=5  # Scale deployment
kubectl autoscale deployment name --min=2 --max=10 --cpu-percent=80  # HPA
kubectl set image deployment/name container=img:tag  # Update image
kubectl rollout status deployment/name      # Rollout status
kubectl rollout history deployment/name     # Rollout history
kubectl rollout undo deployment/name        # Rollback
kubectl rollout restart deployment/name     # Restart deployment
kubectl delete deployment name              # Delete deployment

# Service Management
kubectl get services                        # List services
kubectl get svc                             # List services (short)
kubectl expose deployment name --port=80 --type=LoadBalancer  # Expose
kubectl describe service name               # Service details
kubectl delete service name                 # Delete service

# ConfigMap & Secret
kubectl get configmaps                      # List configmaps
kubectl create configmap name --from-file=file  # From file
kubectl create configmap name --from-literal=key=value  # From literal
kubectl get secrets                         # List secrets
kubectl create secret generic name --from-literal=key=value  # Create secret
kubectl describe configmap name             # ConfigMap details
kubectl delete configmap name               # Delete configmap

# Namespace Management
kubectl get namespaces                      # List namespaces
kubectl create namespace name               # Create namespace
kubectl delete namespace name               # Delete namespace
kubectl config set-context --current --namespace=name  # Set default NS

# Apply & Create Resources
kubectl apply -f file.yaml                  # Apply config
kubectl apply -f directory/                 # Apply directory
kubectl create -f file.yaml                 # Create resource
kubectl delete -f file.yaml                 # Delete resource
kubectl replace -f file.yaml                # Replace resource
kubectl diff -f file.yaml                   # Show differences

# Other Resources
kubectl get all                             # All resources
kubectl get ingress                         # List ingress
kubectl get pv                              # Persistent volumes
kubectl get pvc                             # Persistent volume claims
kubectl get statefulsets                    # StatefulSets
kubectl get daemonsets                      # DaemonSets
kubectl get jobs                            # Jobs
kubectl get cronjobs                        # CronJobs

# Debugging
kubectl describe pod pod-name               # Detailed pod info
kubectl get events                          # Cluster events
kubectl get events --sort-by=.metadata.creationTimestamp  # Sorted events
kubectl run debug --rm -it --image=busybox -- sh  # Debug pod
kubectl debug pod-name -it --image=busybox  # Debug existing pod
```

### Terraform Commands
```bash
# Initialization
terraform init                              # Initialize working directory
terraform init -upgrade                     # Upgrade providers

# Planning
terraform plan                              # Show execution plan
terraform plan -out=plan.tfplan             # Save plan to file
terraform plan -target=resource.name        # Target specific resource

# Apply
terraform apply                             # Apply changes
terraform apply plan.tfplan                 # Apply saved plan
terraform apply -auto-approve               # Skip confirmation
terraform apply -var="key=value"            # Set variable
terraform apply -var-file="vars.tfvars"     # Variable file

# Destroy
terraform destroy                           # Destroy infrastructure
terraform destroy -auto-approve             # Skip confirmation
terraform destroy -target=resource.name     # Destroy specific resource

# State Management
terraform state list                        # List resources in state
terraform state show resource.name          # Show resource details
terraform state mv source dest              # Move resource in state
terraform state rm resource.name            # Remove from state
terraform state pull                        # Download state
terraform state push                        # Upload state

# Workspace
terraform workspace list                    # List workspaces
terraform workspace new name                # Create workspace
terraform workspace select name             # Switch workspace
terraform workspace delete name             # Delete workspace

# Other Commands
terraform validate                          # Validate configuration
terraform fmt                               # Format configuration
terraform fmt -recursive                    # Format recursively
terraform output                            # Show outputs
terraform output name                       # Specific output
terraform show                              # Show current state
terraform console                           # Interactive console
terraform graph                             # Generate dependency graph
terraform providers                         # List providers
```

### Ansible Commands
```bash
# Ad-hoc Commands
ansible all -m ping                         # Ping all hosts
ansible all -m shell -a "uptime"            # Run shell command
ansible webservers -m yum -a "name=httpd state=present"  # Install package
ansible all -m copy -a "src=/file dest=/dest"  # Copy file
ansible all -m service -a "name=httpd state=started"  # Manage service
ansible all -m user -a "name=john state=present"  # Manage user

# Playbook Execution
ansible-playbook playbook.yml               # Run playbook
ansible-playbook playbook.yml -i inventory  # Custom inventory
ansible-playbook playbook.yml --check       # Dry run
ansible-playbook playbook.yml --diff        # Show changes
ansible-playbook playbook.yml -v            # Verbose
ansible-playbook playbook.yml -vvv          # Very verbose
ansible-playbook playbook.yml --limit host  # Specific host
ansible-playbook playbook.yml --tags tag    # Specific tags
ansible-playbook playbook.yml --skip-tags tag  # Skip tags
ansible-playbook playbook.yml --start-at-task="task name"  # Start at task

# Inventory
ansible-inventory --list                    # List inventory
ansible-inventory --graph                   # Show graph
ansible all --list-hosts                    # List all hosts
ansible webservers --list-hosts             # List group hosts

# Vault (Encryption)
ansible-vault create secret.yml             # Create encrypted file
ansible-vault edit secret.yml               # Edit encrypted file
ansible-vault encrypt file.yml              # Encrypt existing file
ansible-vault decrypt file.yml              # Decrypt file
ansible-vault view secret.yml               # View encrypted file
ansible-vault rekey secret.yml              # Change password
ansible-playbook playbook.yml --ask-vault-pass  # Prompt for password
ansible-playbook playbook.yml --vault-password-file pass.txt  # From file

# Galaxy (Roles)
ansible-galaxy init role-name               # Create role structure
ansible-galaxy install author.role          # Install role
ansible-galaxy list                         # List installed roles
ansible-galaxy remove author.role           # Remove role
ansible-galaxy search keyword               # Search roles

# Configuration
ansible --version                           # Ansible version
ansible-config list                         # List config options
ansible-config dump                         # Show current config
ansible-doc -l                              # List modules
ansible-doc module-name                     # Module documentation
```

### Git Commands for DevOps
```bash
# Repository Setup
git init                                    # Initialize repository
git clone url                               # Clone repository
git clone -b branch url                     # Clone specific branch
git clone --depth 1 url                     # Shallow clone

# Basic Operations
git status                                  # Check status
git add file                                # Stage file
git add .                                   # Stage all files
git add -p                                  # Interactive staging
git commit -m "message"                     # Commit changes
git commit -am "message"                    # Stage and commit
git commit --amend                          # Amend last commit
git diff                                    # Show unstaged changes
git diff --staged                           # Show staged changes
git diff branch1 branch2                    # Compare branches

# Branch Management
git branch                                  # List local branches
git branch -a                               # List all branches
git branch name                             # Create branch
git branch -d name                          # Delete branch
git branch -D name                          # Force delete branch
git branch -m oldname newname               # Rename branch
git checkout branch                         # Switch branch
git checkout -b newbranch                   # Create and switch
git switch branch                           # Switch branch (new)
git switch -c newbranch                     # Create and switch (new)

# Merge & Rebase
git merge branch                            # Merge branch
git merge --no-ff branch                    # No fast-forward merge
git merge --squash branch                   # Squash merge
git rebase branch                           # Rebase onto branch
git rebase -i HEAD~3                        # Interactive rebase
git rebase --abort                          # Abort rebase
git rebase --continue                       # Continue rebase

# Remote Operations
git remote -v                               # List remotes
git remote add origin url                   # Add remote
git remote remove origin                    # Remove remote
git fetch                                   # Fetch from remote
git fetch --all                             # Fetch all remotes
git pull                                    # Fetch and merge
git pull --rebase                           # Fetch and rebase
git push                                    # Push to remote
git push -u origin branch                   # Push and set upstream
git push --force                            # Force push (careful!)
git push --force-with-lease                 # Safer force push
git push --tags                             # Push tags
git push origin --delete branch             # Delete remote branch

# Stash Operations
git stash                                   # Stash changes
git stash save "message"                    # Stash with message
git stash list                              # List stashes
git stash show                              # Show latest stash
git stash show stash@{0}                    # Show specific stash
git stash apply                             # Apply latest stash
git stash apply stash@{0}                   # Apply specific stash
git stash pop                               # Apply and remove stash
git stash drop stash@{0}                    # Delete stash
git stash clear                             # Clear all stashes

# Tags
git tag                                     # List tags
git tag v1.0.0                              # Create lightweight tag
git tag -a v1.0.0 -m "message"              # Create annotated tag
git show v1.0.0                             # Show tag info
git push origin v1.0.0                      # Push tag
git push --tags                             # Push all tags
git tag -d v1.0.0                           # Delete local tag
git push origin --delete v1.0.0             # Delete remote tag

# Log & History
git log                                     # Show commit history
git log --oneline                           # Compact log
git log --graph                             # Show graph
git log --graph --oneline --all             # Full graph
git log -p                                  # Show diffs
git log --author="name"                     # Filter by author
git log --since="2 weeks ago"               # Filter by date
git log --grep="pattern"                    # Search commits
git log file                                # File history
git blame file                              # Show line authors
git show commit                             # Show commit details

# Undo Changes
git checkout -- file                        # Discard unstaged changes
git restore file                            # Discard changes (new)
git reset file                              # Unstage file
git reset --soft HEAD~1                     # Undo commit, keep changes
git reset --hard HEAD~1                     # Undo commit, discard changes
git reset --hard origin/branch              # Reset to remote
git revert commit                           # Create revert commit
git clean -fd                               # Remove untracked files

# Advanced
git cherry-pick commit                      # Apply specific commit
git reflog                                  # Show reference log
git bisect start                            # Start binary search
git submodule add url                       # Add submodule
git submodule update --init --recursive     # Initialize submodules
```

### CI/CD Pipeline Commands
```bash
# Jenkins CLI
java -jar jenkins-cli.jar -s URL list-jobs  # List jobs
java -jar jenkins-cli.jar -s URL build job  # Build job
java -jar jenkins-cli.jar -s URL console job  # Show console output
java -jar jenkins-cli.jar -s URL create-job name < config.xml  # Create job
java -jar jenkins-cli.jar -s URL delete-job name  # Delete job
java -jar jenkins-cli.jar -s URL get-job name > config.xml  # Export job config
java -jar jenkins-cli.jar -s URL list-plugins  # List plugins
java -jar jenkins-cli.jar -s URL install-plugin plugin-name  # Install plugin
java -jar jenkins-cli.jar -s URL safe-restart  # Safe restart

# GitLab CI
gitlab-runner register                      # Register runner
gitlab-runner list                          # List runners
gitlab-runner verify                        # Verify runner
gitlab-runner run                           # Run runner
gitlab-runner unregister --name runner-name # Unregister runner
gitlab-runner unregister --all-runners      # Unregister all
gitlab-runner status                        # Runner status
gitlab-runner restart                       # Restart runner
gitlab-runner exec docker job-name          # Execute job locally
gitlab-runner --debug run                   # Run with debug output

# GitLab API
curl --header "PRIVATE-TOKEN: token" "https://gitlab.com/api/v4/projects"
curl --header "PRIVATE-TOKEN: token" "https://gitlab.com/api/v4/projects/ID/pipelines"
curl --request POST --header "PRIVATE-TOKEN: token" "https://gitlab.com/api/v4/projects/ID/pipeline"
curl --header "PRIVATE-TOKEN: token" "https://gitlab.com/api/v4/projects/ID/jobs"

# CircleCI CLI
circleci setup                              # Setup CircleCI CLI
circleci config validate                    # Validate config.yml
circleci config process .circleci/config.yml  # Process config
circleci local execute                      # Run job locally
circleci local execute --job job-name       # Run specific job
circleci follow                             # Follow build
circleci build                              # Trigger build
circleci orb list                           # List available orbs
circleci orb validate orb.yml               # Validate orb
circleci namespace create namespace         # Create namespace
circleci context list                       # List contexts
circleci context create context-name        # Create context
circleci project follow                     # Follow project

# CircleCI API
curl -X GET "https://circleci.com/api/v2/me" -H "Circle-Token: $TOKEN"
curl -X GET "https://circleci.com/api/v2/project/gh/user/repo/pipeline" -H "Circle-Token: $TOKEN"
curl -X POST "https://circleci.com/api/v2/project/gh/user/repo/pipeline" \
  -H "Circle-Token: $TOKEN" -H "Content-Type: application/json" \
  -d '{"branch":"main"}'

# ArgoCD CLI
argocd login argocd-server.example.com      # Login to ArgoCD
argocd app list                             # List applications
argocd app get app-name                     # Get application details
argocd app create app-name \
  --repo https://github.com/user/repo \
  --path manifests \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default                  # Create application
argocd app sync app-name                    # Sync application
argocd app sync app-name --prune            # Sync and prune resources
argocd app sync app-name --force            # Force sync
argocd app diff app-name                    # Show diff
argocd app history app-name                 # Show sync history
argocd app rollback app-name                # Rollback to previous version
argocd app rollback app-name 5              # Rollback to specific revision
argocd app delete app-name                  # Delete application
argocd app set app-name --parameter key=value  # Set parameter
argocd app wait app-name                    # Wait for sync to complete
argocd app manifests app-name               # Show manifests
argocd app terminate-op app-name            # Terminate running operation
argocd app logs app-name                    # Show application logs
argocd app patch app-name --patch '{"spec":{"syncPolicy":{"automated":{"prune":true}}}}'  # Patch app

# ArgoCD Application Management
argocd app create app-name --file app.yaml  # Create from file
argocd app edit app-name                    # Edit application
argocd app unset app-name --parameter key   # Unset parameter
argocd proj list                            # List projects
argocd proj create project-name             # Create project
argocd proj get project-name                # Get project details
argocd proj add-destination project-name \
  https://kubernetes.default.svc default    # Add destination
argocd proj add-source project-name \
  https://github.com/user/repo              # Add source repository

# ArgoCD Cluster Management
argocd cluster list                         # List clusters
argocd cluster add context-name             # Add cluster
argocd cluster get https://kubernetes.default.svc  # Get cluster info
argocd cluster rm https://kubernetes.default.svc  # Remove cluster

# ArgoCD Repository Management
argocd repo list                            # List repositories
argocd repo add https://github.com/user/repo  # Add repository
argocd repo add https://github.com/user/repo \
  --username user --password pass           # Add with credentials
argocd repo add https://github.com/user/repo \
  --ssh-private-key-path ~/.ssh/id_rsa      # Add with SSH key
argocd repo rm https://github.com/user/repo  # Remove repository

# ArgoCD Settings
argocd account update-password              # Update password
argocd account list                         # List accounts
argocd cert list                            # List certificates
argocd cert add-tls example.com --from /path/to/cert  # Add certificate
argocd gpg list                             # List GPG keys
argocd version                              # Show version

# Flux CD (GitOps)
flux check                                  # Check prerequisites
flux install                                # Install Flux
flux bootstrap github \
  --owner=user \
  --repository=repo \
  --path=clusters/production                # Bootstrap with GitHub
flux create source git app-repo \
  --url=https://github.com/user/repo \
  --branch=main                             # Create Git source
flux create kustomization app \
  --source=app-repo \
  --path="./deploy" \
  --prune=true                              # Create Kustomization
flux get sources git                        # Get Git sources
flux get kustomizations                     # Get Kustomizations
flux reconcile source git app-repo          # Trigger reconciliation
flux reconcile kustomization app            # Reconcile Kustomization
flux suspend kustomization app              # Suspend sync
flux resume kustomization app               # Resume sync
flux export kustomization app               # Export Kustomization
flux delete kustomization app               # Delete Kustomization
flux logs --follow --all-namespaces         # Follow all logs

# Tekton Pipelines
tkn pipeline list                           # List pipelines
tkn pipeline start pipeline-name            # Start pipeline
tkn pipeline start pipeline-name --showlog  # Start and show logs
tkn pipelinerun list                        # List pipeline runs
tkn pipelinerun logs pipelinerun-name       # Show logs
tkn pipelinerun logs -f pipelinerun-name    # Follow logs
tkn pipelinerun describe pipelinerun-name   # Describe pipeline run
tkn pipelinerun delete pipelinerun-name     # Delete pipeline run
tkn task list                               # List tasks
tkn task start task-name                    # Start task
tkn taskrun list                            # List task runs
tkn taskrun logs taskrun-name               # Show task logs
tkn clustertask list                        # List cluster tasks
tkn resource list                           # List pipeline resources
tkn condition list                          # List conditions
tkn triggerbinding list                     # List trigger bindings
tkn triggertemplate list                    # List trigger templates
tkn eventlistener list                      # List event listeners

# Spinnaker (halyard)
hal config version                          # Show Spinnaker version
hal deploy apply                            # Deploy configuration
hal config provider kubernetes enable       # Enable Kubernetes provider
hal config provider kubernetes account add account-name  # Add K8s account
hal config artifact github enable           # Enable GitHub artifacts
hal config artifact github account add account-name  # Add GitHub account
hal config storage s3 edit --bucket bucket-name  # Configure S3 storage
hal config security ui edit --override-base-url http://spinnaker.example.com
hal config security authn oauth2 enable     # Enable OAuth2
hal backup create                           # Create backup

# Travis CI
travis login                                # Login
travis sync                                 # Sync repositories
travis enable                               # Enable repository
travis disable                              # Disable repository
travis restart                              # Restart build
travis cancel                               # Cancel build
travis history                              # Show build history
travis logs                                 # Show build logs
travis status                               # Repository status
travis branches                             # Show branches
travis settings                             # Show settings

# Drone CI
drone info                                  # Server information
drone build ls user/repo                    # List builds
drone build start user/repo 1               # Start build
drone build stop user/repo 1                # Stop build
drone build logs user/repo 1                # Show logs
drone build promote user/repo 1 production  # Promote build
drone repo info user/repo                   # Repository info
drone repo sync                             # Sync repositories
drone repo enable user/repo                 # Enable repository
drone repo disable user/repo                # Disable repository
drone secret add --repository user/repo \
  --name secret_name --data secret_value    # Add secret
drone secret ls user/repo                   # List secrets
drone secret rm user/repo secret_name       # Remove secret
drone cron add user/repo job-name \
  --branch main --expr "0 0 * * *"          # Add cron job
drone cron ls user/repo                     # List cron jobs

# GitHub CLI (gh)
gh auth login                               # Authenticate
gh auth status                              # Check auth status
gh repo list                                # List repositories
gh repo create                              # Create repository
gh repo clone repo                          # Clone repository
gh repo fork                                # Fork repository
gh repo view                                # View repository
gh pr list                                  # List pull requests
gh pr create                                # Create PR
gh pr checkout number                       # Checkout PR
gh pr merge number                          # Merge PR
gh pr diff number                           # Show PR diff
gh pr review number --approve               # Approve PR
gh pr review number --comment               # Comment on PR
gh pr checks number                         # Show PR checks
gh issue list                               # List issues
gh issue create                             # Create issue
gh issue close number                       # Close issue
gh issue reopen number                      # Reopen issue
gh issue view number                        # View issue
gh workflow list                            # List workflows
gh workflow run name                        # Run workflow
gh workflow enable name                     # Enable workflow
gh workflow disable name                    # Disable workflow
gh run list                                 # List workflow runs
gh run view                                 # View run details
gh run watch                                # Watch run
gh run rerun run-id                         # Rerun workflow
gh run cancel run-id                        # Cancel run
gh run download run-id                      # Download artifacts
gh release list                             # List releases
gh release create v1.0.0                    # Create release
gh release upload v1.0.0 file.zip           # Upload asset
gh secret list                              # List secrets
gh secret set SECRET_NAME                   # Set secret
gh secret remove SECRET_NAME                # Remove secret
gh api /repos/owner/repo/actions/runs       # API request

# Bitbucket Pipelines
# In bitbucket-pipelines.yml
# No CLI tool, but API available:
curl -X GET -u username:app_password \
  https://api.bitbucket.org/2.0/repositories/workspace/repo/pipelines/
curl -X POST -u username:app_password \
  https://api.bitbucket.org/2.0/repositories/workspace/repo/pipelines/ \
  -H "Content-Type: application/json" \
  -d '{"target": {"ref_type": "branch", "type": "pipeline_ref_target", "ref_name": "main"}}'
```

### Monitoring & Performance
```bash
# System Performance
vmstat 1                                    # Virtual memory stats
vmstat 1 10                                 # 10 samples, 1 sec interval
iostat                                      # I/O statistics
iostat -x 1                                 # Extended I/O stats
iotop                                       # I/O by process
mpstat                                      # CPU statistics
mpstat -P ALL 1                             # All CPUs stats
sar                                         # System activity report
sar -u 1 5                                  # CPU usage 5 times
sar -r 1 5                                  # Memory usage
sar -n DEV 1 5                              # Network stats
pidstat 1                                   # Process statistics
pidstat -p PID 1                            # Specific process

# Memory Analysis
free -m                                     # Memory in MB
free -h                                     # Human readable
cat /proc/meminfo                           # Detailed memory info
pmap -x PID                                 # Process memory map
smem                                        # Memory reporting tool
vmstat -s                                   # Memory statistics

# Network Monitoring
iftop                                       # Network bandwidth by interface
nethogs                                     # Network bandwidth by process
nload                                       # Network load
bmon                                        # Bandwidth monitor
iperf -s                                    # Network throughput server
iperf -c host                               # Network throughput client
tcpdump -i eth0                             # Packet capture
tcpdump -i eth0 port 80                     # Capture port 80
tcpdump -w output.pcap                      # Save to file
tcpdump -r output.pcap                      # Read from file
wireshark                                   # GUI packet analyzer

# Process Monitoring
strace -p PID                               # Trace system calls
strace -c command                           # Summary of syscalls
ltrace command                              # Trace library calls
lsof                                        # List open files
lsof -p PID                                 # Open files by process
lsof -i :80                                 # Process using port 80
lsof -u username                            # User's open files
fuser -v /path                              # Processes using file
fuser -k /path                              # Kill processes using file

# Performance Profiling
perf top                                    # Real-time profiling
perf record command                         # Record performance
perf report                                 # Show report
perf stat command                           # Performance statistics
time command                                # Time command execution
/usr/bin/time -v command                    # Detailed timing

# Log Analysis
tail -f /var/log/syslog                     # Follow system log
tail -f /var/log/messages                   # Follow messages
grep -i error /var/log/syslog               # Search errors
awk '{print $1}' access.log | sort | uniq -c | sort -nr  # Top IPs
multitail /var/log/syslog /var/log/auth.log  # Multiple logs
```

### Security & Hardening
```bash
# User Security
last                                        # Last logged in users
lastb                                       # Failed login attempts
faillog                                     # Display failed logins
faillog -u username                         # User failed logins
who -a                                      # Who is logged in
w                                           # Logged in users activity

# File Integrity
md5sum file                                 # MD5 checksum
sha256sum file                              # SHA256 checksum
sha256sum -c checksums.txt                  # Verify checksums
find / -perm -4000                          # Find SUID files
find / -perm -2000                          # Find SGID files
find / -nouser -o -nogroup                  # Find orphaned files

# Firewall & Security
ufw status                                  # UFW firewall status
ufw enable                                  # Enable UFW
ufw allow 22                                # Allow port 22
ufw deny 80                                 # Deny port 80
ufw delete allow 22                         # Delete rule

# Network Security
nmap localhost                              # Scan localhost
nmap -sS host                               # SYN scan
nmap -sV host                               # Service version detection
nmap -p 1-65535 host                        # All ports
nc -zv host 80                              # Check if port open
nc -l 1234                                  # Listen on port
openssl s_client -connect host:443          # SSL connection test
openssl x509 -in cert.pem -text             # View certificate

# System Auditing
auditctl -l                                 # List audit rules
auditctl -w /etc/passwd -p wa               # Watch file
ausearch -m USER_LOGIN                      # Search audit logs
aureport                                    # Audit report
aide --init                                 # Initialize AIDE
aide --check                                # Check file integrity

# Encryption
gpg --gen-key                               # Generate GPG key
gpg --encrypt file                          # Encrypt file
gpg --decrypt file.gpg                      # Decrypt file
openssl enc -aes-256-cbc -in file -out file.enc  # Encrypt with OpenSSL
openssl enc -d -aes-256-cbc -in file.enc -out file  # Decrypt
```

### Scripting & Automation
```bash
# Bash Scripting Essentials
#!/bin/bash                                 # Shebang
set -e                                      # Exit on error
set -u                                      # Exit on undefined variable
set -x                                      # Print commands (debug)
set -o pipefail                             # Pipe failure detection

# Variables
VAR="value"                                 # Assign variable
echo $VAR                                   # Use variable
echo ${VAR}                                 # Use variable (explicit)
readonly VAR="value"                        # Read-only variable
unset VAR                                   # Unset variable

# Conditionals
if [ condition ]; then
    commands
elif [ condition ]; then
    commands
else
    commands
fi

[ -f file ]                                 # File exists
[ -d directory ]                            # Directory exists
[ -z "$VAR" ]                               # String is empty
[ -n "$VAR" ]                               # String is not empty
[ "$A" = "$B" ]                             # String equality
[ $A -eq $B ]                               # Numeric equality
[ $A -lt $B ]                               # Less than

# Loops
for i in {1..10}; do
    echo $i
done

for file in *.txt; do
    echo $file
done

while [ condition ]; do
    commands
done

until [ condition ]; do
    commands
done

# Functions
function_name() {
    echo "Param 1: $1"
    echo "Param 2: $2"
    echo "All params: $@"
    echo "Param count: $#"
    return 0
}

# Arrays
arr=(one two three)
echo ${arr[0]}                              # First element
echo ${arr[@]}                              # All elements
echo ${#arr[@]}                             # Array length
arr+=(four)                                 # Append element

# Command Substitution
output=$(command)                           # Capture output
output=`command`                            # Old syntax

# Input/Output
read -p "Enter name: " name                 # Read input
read -s -p "Password: " pass                # Silent input
echo "text" > file                          # Redirect output
echo "text" >> file                         # Append output
command 2> error.log                        # Redirect stderr
command &> output.log                       # Redirect both
command < input.txt                         # Redirect input

# Exit Codes
$?                                          # Last command exit code
exit 0                                      # Exit with code 0
exit 1                                      # Exit with code 1

# Debugging
bash -x script.sh                           # Debug mode
bash -n script.sh                           # Syntax check only
```

### Advanced Kubernetes Networking
Kubernetes networking enables efficient pod-to-pod, pod-to-service, and external communication. Below are commands for advanced networking tasks.

#### Viewing Network Resources
```bash
# List all services
kubectl get services --all-namespaces
kubectl get svc -n kube-system

# List endpoints
kubectl get endpoints
kubectl describe endpoints <service-name>

# List network policies
kubectl get networkpolicies --all-namespaces
kubectl describe networkpolicy <policy-name> -n <namespace>

# List Ingress resources
kubectl get ingress --all-namespaces
kubectl describe ingress <ingress-name> -n <namespace>
```

#### Debugging Networking
```bash
# Check pod networking
kubectl exec -it <pod-name> -- ip addr        # Show pod IP
kubectl exec -it <pod-name> -- ip route       # Show routing table
kubectl exec -it <pod-name> -- ping <ip>      # Test connectivity
kubectl exec -it <pod-name> -- curl <url>     # Test HTTP connectivity

# Check DNS resolution
kubectl exec -it <pod-name> -- nslookup <service-name>.<namespace>.svc.cluster.local

# Port forward for testing
kubectl port-forward svc/<service-name> 8080:80 -n <namespace>
kubectl port-forward pod/<pod-name> 8080:80 -n <namespace>

# View kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy
```

#### Network Troubleshooting
```bash
# Check CoreDNS status
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns

# Capture packets inside a pod
kubectl exec -it <pod-name> -- tcpdump -i eth0 -w /tmp/capture.pcap
kubectl cp <pod-name>:/tmp/capture.pcap ./capture.pcap

# Debug with netshoot
kubectl debug node/<node-name> -it --image=nicolaka/netshoot
```

#### Network Policies
```bash
# Apply network policy
kubectl apply -f policy.yaml

# Test connectivity
kubectl run --rm -it netshoot --image=nicolaka/netshoot --namespace=default -- curl http://web.default.svc.cluster.local

# Debug policy
kubectl describe networkpolicy <policy-name> -n <namespace>
```

#### Ingress Management
```bash
# Deploy NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

# Apply Ingress
kubectl apply -f ingress.yaml

# Check Ingress
kubectl get ingress -n <namespace>
kubectl describe ingress <ingress-name> -n <namespace>

# Test Ingress
curl -H "Host: example.com" http://<ingress-controller-ip>

# Create TLS secret
kubectl create secret tls example-tls --cert=cert.pem --key=key.pem -n default

# Verify TLS
openssl s_client -connect example.com:443
```

#### CNI Plugins
```bash
# Check CNI plugin status (e.g., Calico)
kubectl get pods -n kube-system -l k8s-app=calico-node

# View CNI configuration
kubectl get configmap -n kube-system kubeadm-config -o yaml

# Debug Calico
kubectl logs -n kube-system -l k8s-app=calico-node
calicoctl node status

# Install Cilium
cilium install
cilium status
```

#### Service Mesh (Istio/Linkerd)
##### Istio Commands
```bash
# Install Istio
istioctl install --set profile=demo
kubectl label namespace default istio-injection=enabled

# Check Istio components
kubectl get pods -n istio-system
kubectl get svc -n istio-system

# Analyze configuration
istioctl analyze

# Debug proxy
istioctl proxy-status
istioctl proxy-config routes <pod-name> -n <namespace>
```

##### Linkerd Commands
```bash
# Install Linkerd
linkerd install | kubectl apply -f -
linkerd check

# Inject proxy
kubectl get deploy -n default -o yaml | linkerd inject - | kubectl apply -f -

# Dashboard
linkerd dashboard
```

#### Observability and Monitoring
##### Cilium Hubble
```bash
# Enable Hubble
cilium hubble enable

# View flows
hubble observe --namespace default
hubble observe --pod web --protocol tcp

# Hubble UI
cilium hubble ui
```

##### Prometheus and Grafana
```bash
# Deploy Prometheus
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml

# Check Prometheus
kubectl get svc -n monitoring prometheus

# Expose Grafana
kubectl port-forward svc/grafana -n monitoring 3000:80

# Query Prometheus
curl http://<prometheus-ip>:9090/api/v1/query?query=rate(http_requests_total[5m])
```

##### Kube-state-metrics
```bash
# Deploy kube-state-metrics
kubectl apply -f https://raw.githubusercontent.com/kubernetes/kube-state-metrics/main/examples/standard/deployment.yaml

# Verify
kubectl get pods -n kube-system -l app.kubernetes.io/name=kube-state-metrics
```

#### Advanced Configurations
##### Multi-Cluster Networking
```bash
# Install Submariner
subctl deploy-broker
subctl join --clusterid cluster1 broker-info.yaml
```

##### Multus CNI
```bash
# Install Multus
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml
```

## 🤝 Contributing
Contributions are welcome! Please submit pull requests or issues to the repository to enhance this guide with additional commands, examples, or clarifications.

## 📜 License
This project is licensed under the MIT License.
