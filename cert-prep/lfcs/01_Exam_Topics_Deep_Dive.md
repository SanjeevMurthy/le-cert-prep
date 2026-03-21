# LFCS Exam Topics — Deep Dive

A thorough breakdown of every domain, including concepts you must know, hands-on skills tested, tricky areas, and sample scenarios.

---

## Domain 1: Operations Deployment (25%)

This is tied for the **heaviest domain**. Expect 4-5 tasks covering service management, process control, scheduling, and system configuration.

### Core Concepts

#### systemd Service Management

- `systemctl start/stop/restart/reload <service>`
- `systemctl enable/disable <service>` — persist across reboots
- `systemctl status <service>` — check running state
- `systemctl is-active/is-enabled <service>` — scriptable checks
- `systemctl mask/unmask <service>` — completely prevent starting
- `systemctl list-units --type=service` — list all services
- `systemctl list-unit-files --type=service` — list enabled/disabled
- `systemctl daemon-reload` — reload after editing unit files

#### Creating Custom systemd Unit Files

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Custom Application
After=network.target
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/myapp --config /etc/myapp.conf
Restart=on-failure
RestartSec=5
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp

[Install]
WantedBy=multi-user.target
```

Key `Type=` values: `simple` (default), `forking` (daemonizes), `oneshot` (runs once), `notify` (signals ready)

#### Process Management

- `ps aux` — all processes with details
- `ps -ef` — full format listing
- `ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem` — custom columns sorted
- `top` / `htop` — interactive process monitor
- `kill <PID>` — send SIGTERM (graceful)
- `kill -9 <PID>` — send SIGKILL (force)
- `kill -HUP <PID>` — send SIGHUP (reload config)
- `killall <name>` — kill by process name
- `pkill <pattern>` — kill by pattern
- `nice -n <value> <command>` — start with priority (-20 to 19, lower = higher priority)
- `renice <value> -p <PID>` — change priority of running process
- `nohup <command> &` — run in background, survives logout
- `jobs`, `fg`, `bg` — job control
- `Ctrl+Z` — suspend, `bg` — resume in background

#### Scheduling Tasks

**cron:**
```bash
# Edit crontab for current user
crontab -e

# Format: min hour day month weekday command
# Examples:
0 5 * * *    /usr/local/bin/backup.sh        # Daily at 5 AM
*/15 * * * * /usr/local/bin/check-health.sh  # Every 15 minutes
0 0 * * 0    /usr/local/bin/weekly-report.sh # Sunday midnight
30 8 1 * *   /usr/local/bin/monthly.sh       # 1st of month, 8:30 AM

# List crontab
crontab -l

# Remove crontab
crontab -r

# Edit another user's crontab (as root)
crontab -u username -e
```

System cron files: `/etc/crontab`, `/etc/cron.d/`, `/etc/cron.daily/`, `/etc/cron.hourly/`, etc.

**at (one-time scheduling):**
```bash
at 10:30 AM tomorrow
at> /usr/local/bin/run-once.sh
at> <Ctrl+D>

# Or from stdin
echo "/usr/local/bin/task.sh" | at now + 2 hours

# List pending jobs
atq

# Remove job
atrm <job-number>
```

#### Boot Targets (Run Levels)

- `systemctl get-default` — current default target
- `systemctl set-default multi-user.target` — boot to CLI
- `systemctl set-default graphical.target` — boot to GUI
- `systemctl isolate rescue.target` — switch to rescue mode immediately
- Common targets: `multi-user.target` (runlevel 3), `graphical.target` (runlevel 5), `rescue.target` (single user), `emergency.target`

#### Kernel Runtime Parameters

```bash
# View all kernel parameters
sysctl -a

# View specific parameter
sysctl net.ipv4.ip_forward

# Set temporarily (until reboot)
sysctl -w net.ipv4.ip_forward=1

# Set permanently
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.d/99-custom.conf
sysctl -p /etc/sysctl.d/99-custom.conf

# Or edit /etc/sysctl.conf and run sysctl -p
```

Common parameters: `net.ipv4.ip_forward`, `vm.swappiness`, `fs.file-max`, `kernel.hostname`

#### System Logging

```bash
# journalctl — systemd journal
journalctl                        # All logs
journalctl -u sshd                # Logs for specific unit
journalctl -u sshd --since today  # Since today
journalctl -p err                 # Priority: emerg, alert, crit, err, warning, notice, info, debug
journalctl -f                     # Follow (like tail -f)
journalctl --disk-usage           # Check journal size
journalctl -b                     # Current boot only
journalctl -b -1                  # Previous boot

# rsyslog — /etc/rsyslog.conf
# Log files: /var/log/syslog, /var/log/auth.log, /var/log/kern.log, etc.
```

### Tricky Areas

- **mask vs disable**: `disable` removes the symlink so the service won't auto-start but CAN be started manually. `mask` creates a symlink to `/dev/null` — the service CANNOT be started at all.
- **cron field gotchas**: Day-of-week: 0=Sunday (or 7=Sunday on some systems). Month and day-of-week fields use OR logic when both are specified (not AND).
- **sysctl persistence**: Changes via `sysctl -w` are lost on reboot. Must write to `/etc/sysctl.conf` or `/etc/sysctl.d/` for persistence.
- **nice values**: Lower = higher priority. Only root can set negative nice values. Default is 0.

### Sample Scenarios

**Scenario 1.1:** Create a systemd service unit file for an application at `/opt/webapp/server` that starts after the network is available, restarts on failure with a 10-second delay, and runs as user `webapp`. Enable the service to start on boot.

**Scenario 1.2:** A cron job needs to run `/usr/local/bin/cleanup.sh` every weekday (Monday-Friday) at 2:30 AM as the user `maintenance`. Set this up and verify it's scheduled.

**Scenario 1.3:** Set the kernel parameter `net.ipv4.ip_forward` to 1 both immediately and persistently across reboots.

---

## Domain 2: Networking (25%)

### Core Concepts

#### IP Address Configuration

```bash
# View IP addresses
ip addr show
ip -4 addr show          # IPv4 only
ip addr show eth0        # Specific interface

# Add/remove IP temporarily
ip addr add 192.168.1.100/24 dev eth0
ip addr del 192.168.1.100/24 dev eth0

# Bring interface up/down
ip link set eth0 up
ip link set eth0 down

# Persistent configuration (Netplan — Ubuntu)
# /etc/netplan/01-netcfg.yaml
```

Netplan example:
```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

```bash
netplan apply   # Apply Netplan configuration
```

#### Routing

```bash
# View routing table
ip route show
route -n        # Legacy command

# Add/delete routes
ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0
ip route del 10.0.0.0/8
ip route add default via 192.168.1.1

# Persistent routes — add to Netplan or /etc/network/interfaces
```

#### DNS Configuration

```bash
# /etc/resolv.conf — DNS resolver configuration
nameserver 8.8.8.8
nameserver 8.8.4.4
search example.com

# /etc/hosts — local hostname resolution (checked before DNS)
192.168.1.10  webserver.example.com  webserver

# /etc/nsswitch.conf — name resolution order
# hosts: files dns    (files = /etc/hosts, dns = resolv.conf)

# Test DNS
dig example.com
nslookup example.com
host example.com
getent hosts example.com
```

#### Firewall — firewalld

```bash
# Check status
firewall-cmd --state
systemctl status firewalld

# List active zones and rules
firewall-cmd --get-active-zones
firewall-cmd --list-all
firewall-cmd --zone=public --list-all

# Add service (temporary — current session)
firewall-cmd --zone=public --add-service=http

# Add service (permanent — survives reboot)
firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --reload

# Add port
firewall-cmd --zone=public --add-port=8080/tcp --permanent
firewall-cmd --reload

# Remove service/port
firewall-cmd --zone=public --remove-service=http --permanent

# Add rich rule
firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" service name="ssh" accept' --permanent
```

#### Firewall — nftables/iptables

```bash
# iptables (legacy but may appear)
iptables -L -n -v                           # List rules
iptables -A INPUT -p tcp --dport 80 -j ACCEPT  # Allow HTTP
iptables -A INPUT -p tcp --dport 22 -j ACCEPT  # Allow SSH
iptables -A INPUT -j DROP                      # Drop everything else
iptables-save > /etc/iptables/rules.v4        # Persist

# nftables (modern replacement)
nft list ruleset                             # List all rules
nft add table inet filter
nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }
nft add rule inet filter input tcp dport 22 accept
nft add rule inet filter input tcp dport 80 accept
```

#### SSH

```bash
# SSH client
ssh user@host
ssh -p 2222 user@host                    # Custom port
ssh -i /path/to/key user@host            # Specific key

# SSH key generation
ssh-keygen -t ed25519 -C "comment"
ssh-copy-id user@remote-host             # Copy public key to remote

# SSH server config — /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
Port 2222
AllowUsers admin deploy

# After editing sshd_config:
systemctl restart sshd
```

#### Network Troubleshooting

```bash
# Connection testing
ping -c 4 8.8.8.8
traceroute 8.8.8.8
mtr 8.8.8.8                   # Combined ping + traceroute

# Port/socket inspection
ss -tlnp                       # TCP listening sockets with process
ss -ulnp                       # UDP listening sockets
ss -an                         # All connections
netstat -tlnp                  # Legacy equivalent

# DNS troubleshooting
dig +trace example.com
dig @8.8.8.8 example.com

# Connectivity testing
curl -v http://example.com
wget http://example.com
nc -zv host 80                 # Test if port is open
```

### Tricky Areas

- **firewalld `--permanent` flag**: Without `--permanent`, changes are lost on reload/reboot. But `--permanent` changes don't take effect until `--reload`. You often need BOTH: `--permanent` then `--reload`.
- **ip vs ifconfig**: The exam uses modern tools. `ifconfig`, `route`, `netstat` are legacy — prefer `ip`, `ss`.
- **DNS resolution order**: `/etc/nsswitch.conf` controls whether `/etc/hosts` or DNS is checked first. Default `files dns` means `/etc/hosts` wins.
- **Netplan vs NetworkManager vs ifupdown**: Know which your distribution uses. Ubuntu uses Netplan; CentOS/RHEL uses NetworkManager.

### Sample Scenarios

**Scenario 2.1:** Configure interface `eth0` with IP address `10.0.1.50/24`, default gateway `10.0.1.1`, and DNS server `10.0.1.2`. Make the configuration persistent.

**Scenario 2.2:** Configure the firewall to allow incoming SSH (port 22), HTTP (port 80), and HTTPS (port 443). Block all other incoming traffic. Ensure rules persist across reboots.

**Scenario 2.3:** A server cannot resolve hostnames. DNS is configured in `/etc/resolv.conf` but lookups fail. Troubleshoot and fix the issue.

---

## Domain 3: Storage (20%)

### Core Concepts

#### Disk Partitioning

```bash
# List disks and partitions
lsblk
fdisk -l
blkid                          # Show UUIDs and filesystem types

# MBR partitioning (fdisk)
fdisk /dev/sdb
# n — new partition
# p — primary (1-4) or e — extended
# +5G — size
# t — change type (82=swap, 83=Linux, 8e=LVM)
# w — write and exit

# GPT partitioning (gdisk)
gdisk /dev/sdb
# n — new partition
# +5G — size
# 8300 — Linux filesystem (8e00=LVM, 8200=swap)
# w — write
```

#### Filesystems

```bash
# Create filesystem
mkfs.ext4 /dev/sdb1
mkfs.xfs /dev/sdb1
mkfs.vfat /dev/sdb1

# Mount
mount /dev/sdb1 /mnt/data
mount -t ext4 /dev/sdb1 /mnt/data
mount -o ro,noexec /dev/sdb1 /mnt/data    # Read-only, no execution

# Unmount
umount /mnt/data

# Persistent mounting — /etc/fstab
# device          mountpoint   type  options        dump  pass
/dev/sdb1         /mnt/data    ext4  defaults       0     2
UUID=abc123-...   /mnt/data    ext4  defaults       0     2

# Apply fstab without reboot
mount -a

# Filesystem repair
fsck /dev/sdb1           # Must be unmounted
e2fsck -f /dev/sdb1      # Force ext4 check
xfs_repair /dev/sdb1     # XFS repair
```

#### LVM (Logical Volume Manager)

```bash
# Create Physical Volume
pvcreate /dev/sdb1 /dev/sdc1
pvs                        # List PVs
pvdisplay                  # Detailed PV info

# Create Volume Group
vgcreate myvg /dev/sdb1 /dev/sdc1
vgs
vgdisplay myvg

# Create Logical Volume
lvcreate -n mylv -L 10G myvg       # Fixed size
lvcreate -n mylv -l 100%FREE myvg  # All remaining space
lvs
lvdisplay /dev/myvg/mylv

# Format and mount
mkfs.ext4 /dev/myvg/mylv
mkdir /mnt/lvdata
mount /dev/myvg/mylv /mnt/lvdata

# Extend LV (online for ext4 and xfs)
lvextend -L +5G /dev/myvg/mylv
resize2fs /dev/myvg/mylv            # ext4
xfs_growfs /mnt/lvdata              # xfs (uses mount point)

# Extend VG (add new disk)
pvcreate /dev/sdd1
vgextend myvg /dev/sdd1

# Reduce LV (ext4 only — XFS cannot shrink)
umount /mnt/lvdata
e2fsck -f /dev/myvg/mylv
resize2fs /dev/myvg/mylv 5G
lvreduce -L 5G /dev/myvg/mylv
mount /dev/myvg/mylv /mnt/lvdata
```

#### Swap

```bash
# Create swap partition
mkswap /dev/sdb2
swapon /dev/sdb2

# Create swap file
dd if=/dev/zero of=/swapfile bs=1M count=1024
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Persistent — add to /etc/fstab
/swapfile  none  swap  sw  0  0

# Check swap usage
swapon --show
free -h
```

#### RAID (mdadm)

```bash
# Create RAID 1 (mirror)
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1

# Create RAID 5
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1

# Check status
cat /proc/mdstat
mdadm --detail /dev/md0

# Save config
mdadm --detail --scan >> /etc/mdadm/mdadm.conf

# Format and mount like any block device
mkfs.ext4 /dev/md0
mount /dev/md0 /mnt/raid
```

### Tricky Areas

- **LVM extend workflow**: Extend the LV first (`lvextend`), THEN resize the filesystem (`resize2fs` for ext4, `xfs_growfs` for XFS). Order matters!
- **XFS cannot shrink**: You can grow XFS online but cannot shrink it. ext4 can shrink but must be unmounted first.
- **fstab errors can prevent boot**: A bad `/etc/fstab` entry can drop you to emergency mode. Always test with `mount -a` before rebooting. Use `nofail` option for non-critical mounts.
- **UUID vs device names**: Use UUIDs in fstab (`UUID=...`) because device names like `/dev/sdb1` can change across reboots. Find UUIDs with `blkid`.
- **resize2fs vs xfs_growfs**: ext4 uses `resize2fs` on the device path. XFS uses `xfs_growfs` on the mount point.

### Sample Scenarios

**Scenario 3.1:** Create a 2GB logical volume named `data-lv` in volume group `data-vg` using `/dev/sdb`. Format it as ext4 and mount it persistently at `/mnt/data`.

**Scenario 3.2:** Extend an existing logical volume `/dev/vg01/lv01` by 3GB and resize the ext4 filesystem to use the new space without unmounting.

**Scenario 3.3:** Create a 1GB swap file at `/swapfile`, enable it, and configure it to be mounted automatically at boot.

---

## Domain 4: Essential Commands (20%)

### Core Concepts

#### File and Directory Operations

```bash
# Navigation
cd /path/to/dir
pwd
ls -la                     # Long listing, all files (including hidden)
ls -lhS                    # Human-readable sizes, sorted by size

# Copy, Move, Delete
cp -r /src /dest           # Recursive copy
cp -a /src /dest           # Archive (preserves permissions, ownership, timestamps)
mv /old /new               # Move/rename
rm -rf /path               # Force recursive delete
mkdir -p /a/b/c            # Create nested directories

# File info
file /path/to/file         # Detect file type
stat /path/to/file         # Detailed file metadata
wc -l file                 # Line count
du -sh /path               # Directory size
df -h                      # Filesystem usage
```

#### File Permissions and Ownership

```bash
# Change permissions
chmod 755 file             # rwxr-xr-x
chmod u+x file             # Add execute for user
chmod g-w file             # Remove write for group
chmod o=r file             # Set others to read-only
chmod -R 750 /dir          # Recursive

# Change ownership
chown user:group file
chown -R user:group /dir

# Special permissions
chmod u+s /usr/bin/prog    # SUID — runs as file owner
chmod g+s /dir             # SGID — new files inherit group
chmod +t /dir              # Sticky bit — only owner can delete

# Numeric special permissions
chmod 4755 file            # SUID + rwxr-xr-x
chmod 2755 dir             # SGID + rwxr-xr-x
chmod 1777 dir             # Sticky + rwxrwxrwx

# Default permissions
umask                      # View current umask
umask 027                  # Set umask (files: 640, dirs: 750)

# ACLs (Access Control Lists)
setfacl -m u:john:rwx /dir      # Grant john rwx
setfacl -m g:devs:rx /dir       # Grant devs group rx
getfacl /dir                     # View ACLs
setfacl -x u:john /dir          # Remove ACL entry
setfacl -b /dir                  # Remove all ACLs
setfacl -d -m g:devs:rwx /dir   # Default ACL for new files
```

#### find Command

```bash
# By name
find / -name "*.conf"
find /etc -iname "*.CONF"        # Case insensitive

# By type
find /var -type f                 # Files
find /var -type d                 # Directories
find /var -type l                 # Symlinks

# By size
find / -size +100M                # Larger than 100MB
find / -size -1k                  # Smaller than 1KB

# By time
find /var -mtime -7               # Modified in last 7 days
find /tmp -atime +30              # Accessed more than 30 days ago
find / -newer /etc/passwd         # Newer than file

# By permissions/owner
find / -perm 777
find / -perm -u+s                 # SUID set
find / -user john
find / -group admin
find / -nouser                    # Files with no valid owner

# Actions
find /tmp -name "*.tmp" -delete
find /var -name "*.log" -exec gzip {} \;
find / -name "*.bak" -exec rm {} +
```

#### grep, sed, awk

```bash
# grep — search file contents
grep "pattern" file
grep -r "pattern" /dir             # Recursive
grep -i "pattern" file             # Case insensitive
grep -n "pattern" file             # Show line numbers
grep -v "pattern" file             # Invert (lines NOT matching)
grep -c "pattern" file             # Count matches
grep -l "pattern" /dir/*           # Files containing pattern
grep -E "regex|pattern" file       # Extended regex (same as egrep)
grep -w "word" file                # Whole word match

# sed — stream editor
sed 's/old/new/' file              # Replace first occurrence per line
sed 's/old/new/g' file             # Replace all occurrences
sed -i 's/old/new/g' file          # In-place edit
sed -i.bak 's/old/new/g' file     # In-place with backup
sed '5d' file                      # Delete line 5
sed '/pattern/d' file              # Delete lines matching pattern
sed -n '10,20p' file               # Print lines 10-20
sed '3i\new line' file             # Insert before line 3
sed '3a\new line' file             # Append after line 3

# awk — text processing
awk '{print $1}' file              # First column
awk -F: '{print $1, $3}' /etc/passwd  # Custom delimiter
awk '$3 > 1000' /etc/passwd        # Filter by column value
awk '{sum+=$1} END {print sum}' file   # Sum a column
awk 'NR==5' file                   # Print line 5
awk '/pattern/ {print $0}' file    # Lines matching pattern
```

#### I/O Redirection and Piping

```bash
# Redirection
command > file               # Stdout to file (overwrite)
command >> file              # Stdout to file (append)
command 2> file              # Stderr to file
command 2>&1                 # Stderr to stdout
command &> file              # Both stdout and stderr to file
command < file               # Stdin from file

# Piping
command1 | command2          # Pipe stdout
command1 |& command2         # Pipe both stdout and stderr

# tee — write to file AND stdout
command | tee file           # Write to file and display
command | tee -a file        # Append mode

# Here document
cat <<EOF > /etc/myconfig
line1
line2
EOF
```

#### Links

```bash
# Hard link (same inode, cannot cross filesystems, no directories)
ln /path/to/original /path/to/hardlink

# Soft/symbolic link (pointer, can cross filesystems, can link directories)
ln -s /path/to/original /path/to/symlink

# Check links
ls -li file                  # Show inode number
readlink -f /path/to/symlink # Resolve symlink to absolute path
```

#### Archiving and Compression

```bash
# tar
tar cf archive.tar /dir            # Create
tar czf archive.tar.gz /dir        # Create + gzip
tar cjf archive.tar.bz2 /dir      # Create + bzip2
tar cJf archive.tar.xz /dir       # Create + xz
tar xf archive.tar                 # Extract
tar xf archive.tar.gz -C /dest    # Extract to directory
tar tf archive.tar                 # List contents

# Compression standalone
gzip file          # file → file.gz (removes original)
gunzip file.gz
bzip2 file         # file → file.bz2
bunzip2 file.bz2
xz file            # file → file.xz
unxz file.xz
```

### Tricky Areas

- **find -exec {} \; vs {} +**: `\;` runs the command once per file found; `+` batches files into one command (much faster for many files).
- **sed -i on symlinks**: `sed -i` replaces the symlink with a new regular file. Use `sed -i` cautiously with symlinks.
- **Hard link limitations**: Cannot span filesystems, cannot link to directories (to prevent circular references).
- **umask math**: Files max permission is 666 (no execute). Dirs max is 777. umask 022 → files: 644, dirs: 755.
- **SUID/SGID/Sticky**: SUID on executable = runs as owner. SGID on directory = new files inherit group. Sticky on directory = only owner can delete their files.

### Sample Scenarios

**Scenario 4.1:** Find all files larger than 50MB in `/var` that were modified in the last 7 days. Save the list to `/tmp/large-files.txt`.

**Scenario 4.2:** Using sed, replace all occurrences of `HOSTNAME=old-server` with `HOSTNAME=new-server` in `/etc/sysconfig/network` in-place.

**Scenario 4.3:** Set up ACLs on `/shared/project` so that user `alice` has read-write access and group `developers` has read-only access, regardless of standard permissions.

---

## Domain 5: Users and Groups (10%)

This is the **lightest domain** by weight but tasks here are often straightforward — easy points if you know the commands.

### Core Concepts

#### User Management

```bash
# Create user
useradd john                        # Create with defaults
useradd -m -s /bin/bash -G sudo,developers -c "John Doe" john
# -m: create home dir
# -s: login shell
# -G: supplementary groups
# -c: comment/full name
# -d: custom home directory
# -u: specific UID
# -e: account expiry date (YYYY-MM-DD)

# Modify user
usermod -aG docker john              # Add to group (keep existing)
usermod -s /sbin/nologin john        # Disable login shell
usermod -L john                      # Lock account
usermod -U john                      # Unlock account
usermod -e 2026-12-31 john           # Set expiry

# Delete user
userdel john                         # Remove user (keep home)
userdel -r john                      # Remove user + home directory

# Password management
passwd john                          # Set password interactively
chage -l john                        # View password aging info
chage -M 90 john                     # Max password age 90 days
chage -m 7 john                      # Min password age 7 days
chage -W 14 john                     # Warning 14 days before expiry
chage -E 2026-12-31 john             # Account expiry date
chage -d 0 john                      # Force password change on next login
```

#### Group Management

```bash
# Create group
groupadd developers
groupadd -g 5000 developers          # Specific GID

# Modify group
groupmod -n newname oldname           # Rename group

# Delete group
groupdel developers

# View group membership
groups john                           # Groups for user
id john                               # UID, GID, groups
getent group developers               # Members of group
```

#### Key Files

```bash
# /etc/passwd — user accounts
# username:x:UID:GID:comment:home:shell
john:x:1001:1001:John Doe:/home/john:/bin/bash

# /etc/shadow — encrypted passwords
# username:password:lastchange:min:max:warn:inactive:expire
john:$6$salt$hash:19000:0:99999:7:::

# /etc/group — group definitions
# groupname:x:GID:members
developers:x:5000:john,alice

# /etc/gshadow — group passwords (rarely used)
```

#### sudo Configuration

```bash
# Edit sudoers safely
visudo

# /etc/sudoers entries
john    ALL=(ALL:ALL) ALL                    # Full sudo access
%developers ALL=(ALL) /usr/bin/systemctl     # Group can run systemctl
alice   ALL=(ALL) NOPASSWD: ALL              # No password required
deploy  ALL=(ALL) NOPASSWD: /usr/bin/apt     # Specific command, no password

# /etc/sudoers.d/ — drop-in files
echo "john ALL=(ALL:ALL) ALL" > /etc/sudoers.d/john
chmod 440 /etc/sudoers.d/john
```

### Tricky Areas

- **usermod -G vs -aG**: `-G` REPLACES all supplementary groups. `-aG` APPENDS to existing groups. Forgetting `-a` is a very common and destructive mistake.
- **userdel without -r**: Leaves the home directory and mail spool behind. Use `-r` for full cleanup.
- **chage -d 0**: Forces password change on next login. `-d 0` sets "last changed" to epoch, making the password expired immediately.
- **/etc/shadow password field**: `!` or `*` means account is locked. `!!` means password has never been set.

### Sample Scenarios

**Scenario 5.1:** Create a user `deploy` with UID 2000, home directory `/opt/deploy`, shell `/bin/bash`, and add them to the `sudo` and `webadmin` groups. Set the password to expire every 60 days with a 7-day warning.

**Scenario 5.2:** Configure sudo so that all members of the `operators` group can run `systemctl restart nginx` and `systemctl restart postgresql` without a password.

**Scenario 5.3:** Lock the user account `temp-contractor` and set it to expire on 2026-06-30.

---

## Cross-Domain Tips

1. **man pages are your lifeline**: You can access them during the exam. Practice using `man command`, searching within man pages with `/pattern`, and finding options quickly.
2. **Use tab completion**: Saves time and prevents typos on long paths and command options.
3. **Test before making persistent**: Configure temporarily first, verify it works, then make persistent (add to config files, fstab, crontab, etc.).
4. **Check your work**: After every task, verify the result. `systemctl status`, `mount | grep`, `ip addr show`, `crontab -l`, etc.
5. **Read the full task first**: Some tasks have multiple parts. Plan your approach before typing.
