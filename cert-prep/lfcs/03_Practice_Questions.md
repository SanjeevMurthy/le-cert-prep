# LFCS Practice Questions

50 scenario-based practice tasks organized by domain. Distribution mirrors exam weights:
- Domain 1 (Operations Deployment): 13 questions (25%)
- Domain 2 (Networking): 13 questions (25%)
- Domain 3 (Storage): 10 questions (20%)
- Domain 4 (Essential Commands): 10 questions (20%)
- Domain 5 (Users and Groups): 4 questions (10%)

All tasks are CLI-based — exactly like the real exam. Each includes a complete solution.

---

## Domain 1: Operations Deployment (25%)

### Q1. Create and Enable a Custom systemd Service

**Task:** Create a systemd service unit file for a web application located at `/opt/webapp/server`. The service should:
- Start after the network is available
- Restart on failure with a 5-second delay
- Run as user `webapp`
- Be enabled to start on boot
- Start the service immediately

<details>
<summary><b>Solution</b></summary>

```bash
cat <<EOF > /etc/systemd/system/webapp.service
[Unit]
Description=Web Application Server
After=network.target

[Service]
Type=simple
ExecStart=/opt/webapp/server
Restart=on-failure
RestartSec=5
User=webapp

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now webapp
systemctl status webapp
```
</details>

---

### Q2. Schedule a Recurring cron Job

**Task:** Create a cron job for user `backup` that runs `/usr/local/bin/db-backup.sh` every day at 2:30 AM. Also create a separate cron job that runs `/usr/local/bin/cleanup.sh` every 15 minutes on weekdays (Monday through Friday).

<details>
<summary><b>Solution</b></summary>

```bash
# Edit backup user's crontab
crontab -u backup -e

# Add these lines:
30 2 * * * /usr/local/bin/db-backup.sh
*/15 * * * 1-5 /usr/local/bin/cleanup.sh

# Verify
crontab -u backup -l
```
</details>

---

### Q3. Manage System Boot Target

**Task:** The system currently boots to a graphical target. Change the default boot target to multi-user (CLI only). Verify the change without rebooting.

<details>
<summary><b>Solution</b></summary>

```bash
# Check current default
systemctl get-default
# graphical.target

# Change to multi-user
systemctl set-default multi-user.target

# Verify
systemctl get-default
# multi-user.target

# Switch immediately (without reboot)
systemctl isolate multi-user.target
```
</details>

---

### Q4. Set Kernel Runtime Parameters Persistently

**Task:** Enable IP forwarding (`net.ipv4.ip_forward`) and set the swap tendency (`vm.swappiness`) to 10. Both changes must be persistent across reboots.

<details>
<summary><b>Solution</b></summary>

```bash
# Set immediately
sysctl -w net.ipv4.ip_forward=1
sysctl -w vm.swappiness=10

# Make persistent
cat <<EOF > /etc/sysctl.d/99-custom.conf
net.ipv4.ip_forward = 1
vm.swappiness = 10
EOF

sysctl -p /etc/sysctl.d/99-custom.conf

# Verify
sysctl net.ipv4.ip_forward
sysctl vm.swappiness
```
</details>

---

### Q5. Process Management — Find and Adjust Priority

**Task:** Find the process consuming the most CPU. Change its nice value to 10 (lower priority). Also, find any process running as user `nobody` and send it a SIGHUP signal.

<details>
<summary><b>Solution</b></summary>

```bash
# Find highest CPU process
ps aux --sort=-%cpu | head -5
# Or: top (press q to exit)

# Get the PID and renice
renice 10 -p <PID>

# Find processes running as nobody
ps -u nobody -o pid,cmd

# Send SIGHUP to those processes
pkill -HUP -u nobody
# Or for a specific PID:
kill -HUP <PID>

# Verify
ps -o pid,ni,cmd -p <PID>   # Check nice value changed
```
</details>

---

### Q6. Schedule a One-Time Task with at

**Task:** Schedule a script `/usr/local/bin/migrate.sh` to run once at 11:30 PM tonight. Verify the job is scheduled.

<details>
<summary><b>Solution</b></summary>

```bash
echo "/usr/local/bin/migrate.sh" | at 11:30 PM today

# Or interactively:
at 11:30 PM today
at> /usr/local/bin/migrate.sh
at> <Ctrl+D>

# Verify
atq
```
</details>

---

### Q7. Mask a Service to Prevent Starting

**Task:** The `bluetooth` service should not be able to start under any circumstances. Mask it and verify that attempts to start it fail.

<details>
<summary><b>Solution</b></summary>

```bash
systemctl stop bluetooth
systemctl mask bluetooth

# Verify — should fail
systemctl start bluetooth
# Failed to start bluetooth.service: Unit bluetooth.service is masked.

systemctl status bluetooth
# Loaded: masked
```
</details>

---

### Q8. Configure journalctl Persistent Logging

**Task:** Configure the system journal to persist across reboots by storing logs in `/var/log/journal`. View logs from the previous boot and filter to show only error-level and above messages from the `sshd` service.

<details>
<summary><b>Solution</b></summary>

```bash
# Create persistent journal directory
mkdir -p /var/log/journal
systemctl restart systemd-journald

# View logs from previous boot, sshd only, error and above
journalctl -b -1 -u sshd -p err

# Alternative: edit /etc/systemd/journald.conf
# Set Storage=persistent
sed -i 's/#Storage=auto/Storage=persistent/' /etc/systemd/journald.conf
systemctl restart systemd-journald
```
</details>

---

### Q9. Create a Timer Unit (systemd timer)

**Task:** Create a systemd timer that runs `/usr/local/bin/report.sh` every 6 hours. Create both the service and timer unit files, enable the timer.

<details>
<summary><b>Solution</b></summary>

```bash
# Service unit
cat <<EOF > /etc/systemd/system/report.service
[Unit]
Description=Generate Report

[Service]
Type=oneshot
ExecStart=/usr/local/bin/report.sh
EOF

# Timer unit
cat <<EOF > /etc/systemd/system/report.timer
[Unit]
Description=Run report every 6 hours

[Timer]
OnCalendar=*-*-* 0/6:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now report.timer

# Verify
systemctl list-timers | grep report
```
</details>

---

### Q10. Diagnose a Failed Service

**Task:** The service `myapp` is failing to start. Use journalctl and systemctl to diagnose the issue. Identify the error and describe what commands you would use.

<details>
<summary><b>Solution</b></summary>

```bash
# Check service status
systemctl status myapp

# View recent logs for the service
journalctl -u myapp -n 50 --no-pager

# Follow logs in real-time while trying to start
journalctl -u myapp -f &
systemctl start myapp

# Check the unit file for issues
systemctl cat myapp

# Common issues:
# - ExecStart path doesn't exist
# - Permission denied (wrong User=)
# - Dependency not met (After= target not reached)
# - Port already in use
```
</details>

---

### Q11. Configure Automatic Service Restart with Resource Limits

**Task:** Modify the `nginx` service to restart automatically if it crashes, with a maximum of 5 restart attempts within 60 seconds. Add memory limit of 512MB.

<details>
<summary><b>Solution</b></summary>

```bash
# Create override directory
mkdir -p /etc/systemd/system/nginx.service.d

cat <<EOF > /etc/systemd/system/nginx.service.d/override.conf
[Service]
Restart=on-failure
StartLimitBurst=5
StartLimitIntervalSec=60
MemoryMax=512M
EOF

systemctl daemon-reload
systemctl restart nginx
systemctl status nginx
```
</details>

---

### Q12. List All Enabled Services

**Task:** Generate a list of all enabled services and save the output to `/tmp/enabled-services.txt`.

<details>
<summary><b>Solution</b></summary>

```bash
systemctl list-unit-files --type=service --state=enabled > /tmp/enabled-services.txt

# Verify
cat /tmp/enabled-services.txt
```
</details>

---

### Q13. Kill Processes by Various Criteria

**Task:** Kill all processes owned by user `testuser`. Then find any process listening on port 8080 and kill it.

<details>
<summary><b>Solution</b></summary>

```bash
# Kill all processes for testuser
pkill -u testuser
# Or more aggressively:
pkill -9 -u testuser

# Find process on port 8080
ss -tlnp | grep :8080
# Or:
lsof -i :8080

# Kill it (replace PID)
kill <PID>

# Verify
ss -tlnp | grep :8080
```
</details>

---

## Domain 2: Networking (25%)

### Q14. Configure a Static IP Address Persistently

**Task:** Configure interface `eth0` with IP address `192.168.10.50/24`, default gateway `192.168.10.1`, and DNS servers `8.8.8.8` and `8.8.4.4`. The configuration must persist across reboots.

<details>
<summary><b>Solution</b></summary>

```bash
cat <<EOF > /etc/netplan/01-static.yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 192.168.10.50/24
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
EOF

netplan apply

# Verify
ip addr show eth0
ip route show
cat /etc/resolv.conf
```
</details>

---

### Q15. Configure Firewall Rules with firewalld

**Task:** Configure the firewall to:
- Allow SSH (port 22), HTTP (port 80), HTTPS (port 443)
- Allow custom port 9090/tcp
- Block all other incoming traffic
- Ensure all rules persist across reboots

<details>
<summary><b>Solution</b></summary>

```bash
# Add services and ports permanently
firewall-cmd --permanent --add-service=ssh
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-port=9090/tcp

# Reload to apply
firewall-cmd --reload

# Verify
firewall-cmd --list-all
```

The default zone typically has a default policy of reject/drop for unlisted traffic, so "block all other" is already the default behavior.
</details>

---

### Q16. Add a Static Route

**Task:** Add a persistent static route so that traffic to the `10.20.0.0/16` network is routed via gateway `192.168.10.254` through interface `eth0`.

<details>
<summary><b>Solution</b></summary>

```bash
# Add temporarily
ip route add 10.20.0.0/16 via 192.168.10.254 dev eth0

# Add persistently via Netplan
# Edit /etc/netplan/01-static.yaml — add under eth0:
#   routes:
#     - to: 10.20.0.0/16
#       via: 192.168.10.254

netplan apply

# Verify
ip route show | grep 10.20
```
</details>

---

### Q17. Configure DNS Resolution

**Task:** Configure the system to use DNS servers `10.0.0.2` and `10.0.0.3`. Add a local hostname mapping: `192.168.10.100` should resolve to `db-server.example.com`.

<details>
<summary><b>Solution</b></summary>

```bash
# Local hostname mapping
echo "192.168.10.100  db-server.example.com  db-server" >> /etc/hosts

# DNS servers — configure via Netplan (persistent)
# Add to the interface section:
#   nameservers:
#     addresses: [10.0.0.2, 10.0.0.3]
# Then: netplan apply

# Or directly (may be overwritten by NetworkManager/Netplan):
cat <<EOF > /etc/resolv.conf
nameserver 10.0.0.2
nameserver 10.0.0.3
EOF

# Verify
getent hosts db-server.example.com
dig @10.0.0.2 example.com
```
</details>

---

### Q18. SSH Key-Based Authentication

**Task:** Generate an SSH key pair for user `deploy` (ed25519 type, no passphrase). Copy the public key to `remote-server` so that `deploy` can SSH without a password.

<details>
<summary><b>Solution</b></summary>

```bash
# Generate key pair as deploy user
su - deploy
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

# Copy to remote server
ssh-copy-id deploy@remote-server

# Verify
ssh deploy@remote-server "hostname"
# Should connect without password prompt
```
</details>

---

### Q19. Harden SSH Configuration

**Task:** Configure the SSH server to:
- Disable root login
- Disable password authentication
- Change the listening port to 2222
- Only allow users `admin` and `deploy` to connect

<details>
<summary><b>Solution</b></summary>

```bash
# Edit SSH server config
vi /etc/ssh/sshd_config

# Set these values:
# PermitRootLogin no
# PasswordAuthentication no
# Port 2222
# AllowUsers admin deploy

sed -i 's/#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/#Port 22/Port 2222/' /etc/ssh/sshd_config
echo "AllowUsers admin deploy" >> /etc/ssh/sshd_config

# Restart SSH
systemctl restart sshd

# Update firewall for new port
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --permanent --remove-service=ssh
firewall-cmd --reload

# Verify
ss -tlnp | grep 2222
```
</details>

---

### Q20. Troubleshoot Network Connectivity

**Task:** A server at `192.168.10.50` cannot reach `10.0.0.1`. Diagnose the issue. Check: IP configuration, routing, DNS, and firewall.

<details>
<summary><b>Solution</b></summary>

```bash
# 1. Check IP configuration
ip addr show
# Is the interface up? Is the IP correct?

# 2. Check routing
ip route show
# Is there a route to 10.0.0.0/x network?
# Is there a default gateway?

# 3. Test basic connectivity
ping -c 2 192.168.10.1    # Can we reach the gateway?
ping -c 2 10.0.0.1        # Can we reach the target?

# 4. Trace the route
traceroute 10.0.0.1

# 5. Check DNS (if resolving names)
dig example.com
cat /etc/resolv.conf

# 6. Check firewall (is outbound traffic blocked?)
firewall-cmd --list-all
iptables -L -n

# Common fixes:
# - Add missing route: ip route add 10.0.0.0/8 via 192.168.10.1
# - Fix DNS: echo "nameserver 8.8.8.8" > /etc/resolv.conf
# - Open firewall: firewall-cmd --add-service=...
```
</details>

---

### Q21. Find Listening Ports and Associated Processes

**Task:** List all TCP ports currently listening on the system with their associated process names. Save the output to `/tmp/listening-ports.txt`.

<details>
<summary><b>Solution</b></summary>

```bash
ss -tlnp > /tmp/listening-ports.txt

# Verify
cat /tmp/listening-ports.txt
```
</details>

---

### Q22. Configure firewalld Rich Rules

**Task:** Add a firewall rich rule that allows SSH access only from the `10.0.0.0/8` network. Block SSH from all other sources. Make it permanent.

<details>
<summary><b>Solution</b></summary>

```bash
# Remove the default ssh service (allows from everywhere)
firewall-cmd --permanent --remove-service=ssh

# Add rich rule for specific network
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" service name="ssh" accept'

firewall-cmd --reload

# Verify
firewall-cmd --list-all
firewall-cmd --list-rich-rules
```
</details>

---

### Q23. Configure a Network Bridge

**Task:** Create a network bridge named `br0` that includes interface `eth1`. Assign IP `10.0.1.1/24` to the bridge. Make it persistent.

<details>
<summary><b>Solution</b></summary>

```bash
cat <<EOF > /etc/netplan/02-bridge.yaml
network:
  version: 2
  ethernets:
    eth1:
      dhcp4: false
  bridges:
    br0:
      interfaces: [eth1]
      addresses:
        - 10.0.1.1/24
      dhcp4: false
EOF

netplan apply

# Verify
ip addr show br0
bridge link show
```
</details>

---

### Q24. Test and Debug DNS

**Task:** The server cannot resolve `api.internal.corp`. The DNS server is `10.0.0.53`. Debug and fix the issue.

<details>
<summary><b>Solution</b></summary>

```bash
# Check current DNS config
cat /etc/resolv.conf

# Test direct query to the DNS server
dig @10.0.0.53 api.internal.corp

# If resolv.conf is wrong, fix it:
# For Netplan-managed systems, update the YAML:
# Add nameservers: addresses: [10.0.0.53] under the interface
# Then: netplan apply

# Or add search domain
# Add to resolv.conf or Netplan:
# search internal.corp

# Verify
getent hosts api.internal.corp
nslookup api.internal.corp
```
</details>

---

### Q25. Configure Port Forwarding

**Task:** Configure the system to forward incoming traffic on port 8080 to internal server `192.168.1.100` on port 80. Enable IP forwarding.

<details>
<summary><b>Solution</b></summary>

```bash
# Enable IP forwarding
sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.d/99-forward.conf

# Configure port forwarding with firewalld
firewall-cmd --permanent --add-masquerade
firewall-cmd --permanent --add-forward-port=port=8080:proto=tcp:toaddr=192.168.1.100:toport=80
firewall-cmd --reload

# Verify
firewall-cmd --list-all
firewall-cmd --list-forward-ports
sysctl net.ipv4.ip_forward
```
</details>

---

### Q26. Configure NTP Time Synchronization

**Task:** Configure the system to synchronize time with NTP servers `time.google.com` and `pool.ntp.org`. Verify time synchronization is active.

<details>
<summary><b>Solution</b></summary>

```bash
# Edit timesyncd config
cat <<EOF > /etc/systemd/timesyncd.conf
[Time]
NTP=time.google.com pool.ntp.org
EOF

# Restart and enable
systemctl restart systemd-timesyncd
systemctl enable systemd-timesyncd

# Verify
timedatectl
timedatectl show-timesync
```
</details>

---

## Domain 3: Storage (20%)

### Q27. Create LVM from Scratch

**Task:** Using disk `/dev/sdb`:
1. Create a 5GB partition of type LVM
2. Create a physical volume on it
3. Create a volume group named `data-vg`
4. Create a 3GB logical volume named `data-lv`
5. Format as ext4 and mount persistently at `/mnt/data`

<details>
<summary><b>Solution</b></summary>

```bash
# Partition
fdisk /dev/sdb
# n → p → 1 → default → +5G → t → 8e → w

# LVM setup
pvcreate /dev/sdb1
vgcreate data-vg /dev/sdb1
lvcreate -n data-lv -L 3G data-vg

# Format and mount
mkfs.ext4 /dev/data-vg/data-lv
mkdir -p /mnt/data
echo "/dev/data-vg/data-lv /mnt/data ext4 defaults 0 2" >> /etc/fstab
mount -a

# Verify
lvs
df -h /mnt/data
mount | grep /mnt/data
```
</details>

---

### Q28. Extend a Logical Volume

**Task:** Extend the logical volume `/dev/data-vg/data-lv` by 2GB and resize the ext4 filesystem to use the new space. Do NOT unmount the filesystem.

<details>
<summary><b>Solution</b></summary>

```bash
# Extend LV
lvextend -L +2G /dev/data-vg/data-lv

# Resize filesystem (online — no unmount needed for ext4)
resize2fs /dev/data-vg/data-lv

# Verify
lvs
df -h /mnt/data
```
</details>

---

### Q29. Create and Enable Swap

**Task:** Create a 1GB swap file at `/swapfile`. Enable it and configure it to mount automatically at boot.

<details>
<summary><b>Solution</b></summary>

```bash
dd if=/dev/zero of=/swapfile bs=1M count=1024
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Persist in fstab
echo "/swapfile none swap sw 0 0" >> /etc/fstab

# Verify
swapon --show
free -h
```
</details>

---

### Q30. Create a RAID 1 Array

**Task:** Create a RAID 1 (mirror) array `/dev/md0` using `/dev/sdc1` and `/dev/sdd1`. Format it as xfs, mount at `/mnt/raid`, and add to fstab.

<details>
<summary><b>Solution</b></summary>

```bash
# Create RAID 1
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdc1 /dev/sdd1

# Format
mkfs.xfs /dev/md0

# Mount
mkdir -p /mnt/raid
mount /dev/md0 /mnt/raid

# Save RAID config
mdadm --detail --scan >> /etc/mdadm/mdadm.conf

# Add to fstab
echo "/dev/md0 /mnt/raid xfs defaults 0 2" >> /etc/fstab

# Verify
cat /proc/mdstat
df -h /mnt/raid
mount -a
```
</details>

---

### Q31. Extend a Volume Group

**Task:** A new disk `/dev/sde` is available. Create a partition, add it to the existing volume group `data-vg`, then extend `data-lv` to use all the new space.

<details>
<summary><b>Solution</b></summary>

```bash
# Partition the new disk
fdisk /dev/sde
# n → p → 1 → defaults → t → 8e → w

# Create PV and extend VG
pvcreate /dev/sde1
vgextend data-vg /dev/sde1

# Extend LV to use all free space
lvextend -l +100%FREE /dev/data-vg/data-lv

# Resize filesystem
resize2fs /dev/data-vg/data-lv    # ext4
# OR
xfs_growfs /mnt/data              # xfs

# Verify
vgs
lvs
df -h /mnt/data
```
</details>

---

### Q32. Mount a Filesystem with Specific Options

**Task:** Mount `/dev/sdb1` (ext4) at `/mnt/secure` with options: read-only, no execution of binaries, no setuid allowed. Make it persistent.

<details>
<summary><b>Solution</b></summary>

```bash
mkdir -p /mnt/secure
mount -o ro,noexec,nosuid /dev/sdb1 /mnt/secure

# Persist in fstab
echo "/dev/sdb1 /mnt/secure ext4 ro,noexec,nosuid 0 2" >> /etc/fstab

# Verify
mount | grep /mnt/secure
mount -a
```
</details>

---

### Q33. Configure Disk Quotas

**Task:** Enable user disk quotas on the filesystem mounted at `/home`. Set a soft limit of 500MB and hard limit of 1GB for user `developer`.

<details>
<summary><b>Solution</b></summary>

```bash
# Add quota option to fstab
# Change the /home entry options from 'defaults' to 'defaults,usrquota'
sed -i '/\/home/ s/defaults/defaults,usrquota/' /etc/fstab

# Remount
mount -o remount /home

# Initialize quota database
quotacheck -cmu /home

# Enable quotas
quotaon /home

# Set quotas for developer (soft=500M, hard=1G)
setquota -u developer 500M 1G 0 0 /home

# Verify
quota -u developer
repquota /home
```
</details>

---

### Q34. Find Filesystem UUID and Repair

**Task:** Find the UUID of `/dev/sdb1`. If the filesystem has errors, repair it. Add the filesystem to fstab using its UUID.

<details>
<summary><b>Solution</b></summary>

```bash
# Find UUID
blkid /dev/sdb1
# /dev/sdb1: UUID="abc123-def456-..." TYPE="ext4"

# Check and repair (must be unmounted)
umount /dev/sdb1
e2fsck -f /dev/sdb1       # ext4
# Or: xfs_repair /dev/sdb1  # xfs

# Add to fstab using UUID
echo "UUID=abc123-def456 /mnt/data ext4 defaults 0 2" >> /etc/fstab
mount -a

# Verify
df -h /mnt/data
```
</details>

---

### Q35. Create XFS Filesystem and Grow Online

**Task:** Create an XFS filesystem on `/dev/data-vg/logs-lv`. Mount at `/var/logs-data`. Extend the LV by 1GB and grow the filesystem without unmounting.

<details>
<summary><b>Solution</b></summary>

```bash
mkfs.xfs /dev/data-vg/logs-lv
mkdir -p /var/logs-data
mount /dev/data-vg/logs-lv /var/logs-data

# Extend LV
lvextend -L +1G /dev/data-vg/logs-lv

# Grow XFS (uses mount point, NOT device)
xfs_growfs /var/logs-data

# Verify
df -h /var/logs-data
```
</details>

---

### Q36. Configure Automount with autofs

**Task:** Configure autofs to automatically mount the NFS share `nfs-server:/exports/data` at `/mnt/auto/data` when accessed.

<details>
<summary><b>Solution</b></summary>

```bash
# Install autofs if needed
apt install autofs   # or yum install autofs

# Configure master map
echo "/mnt/auto /etc/auto.data" >> /etc/auto.master

# Configure map file
echo "data -rw,soft nfs-server:/exports/data" > /etc/auto.data

# Start and enable autofs
systemctl enable --now autofs

# Verify (access triggers mount)
ls /mnt/auto/data
mount | grep auto
```
</details>

---

## Domain 4: Essential Commands (20%)

### Q37. Find Files by Various Criteria

**Task:**
1. Find all files larger than 50MB in `/var` and save the list to `/tmp/large-files.txt`
2. Find all files with SUID permission set
3. Find all `.log` files modified in the last 3 days under `/var/log`

<details>
<summary><b>Solution</b></summary>

```bash
# Large files
find /var -type f -size +50M > /tmp/large-files.txt

# SUID files
find / -perm -4000 -type f 2>/dev/null

# Recent log files
find /var/log -name "*.log" -mtime -3 -type f
```
</details>

---

### Q38. Text Processing with grep, sed, awk

**Task:**
1. Find all lines in `/etc/passwd` where the shell is `/bin/bash`
2. Replace all occurrences of `server1` with `server2` in `/etc/hosts` (in-place)
3. Print the username and UID (columns 1 and 3) from `/etc/passwd`

<details>
<summary><b>Solution</b></summary>

```bash
# grep — bash users
grep '/bin/bash$' /etc/passwd

# sed — in-place replace
sed -i 's/server1/server2/g' /etc/hosts

# awk — specific columns
awk -F: '{print $1, $3}' /etc/passwd
```
</details>

---

### Q39. File Permissions and ACLs

**Task:** On directory `/shared/project`:
1. Set ownership to user `projlead` and group `devteam`
2. Set permissions so owner has full access, group has read-write, others have no access
3. Set SGID so new files inherit the `devteam` group
4. Add an ACL giving user `contractor` read-only access
5. Set default ACL so new files also give `contractor` read access

<details>
<summary><b>Solution</b></summary>

```bash
chown projlead:devteam /shared/project
chmod 2770 /shared/project              # 2=SGID, 770=rwxrwx---

# ACL for contractor
setfacl -m u:contractor:rx /shared/project

# Default ACL for new files
setfacl -d -m u:contractor:rx /shared/project

# Verify
ls -ld /shared/project
getfacl /shared/project
```
</details>

---

### Q40. I/O Redirection

**Task:**
1. Run `find / -name "*.conf"` and save stdout to `/tmp/configs.txt` and stderr to `/tmp/errors.txt`
2. Append the output of `date` to `/tmp/configs.txt`
3. Use a here document to create `/etc/motd` with the message "Welcome to Production Server"

<details>
<summary><b>Solution</b></summary>

```bash
# Separate stdout and stderr
find / -name "*.conf" > /tmp/configs.txt 2> /tmp/errors.txt

# Append
date >> /tmp/configs.txt

# Here document
cat <<EOF > /etc/motd
Welcome to Production Server
EOF
```
</details>

---

### Q41. Hard and Soft Links

**Task:**
1. Create a hard link `/opt/data-hardlink` pointing to `/opt/data/important.txt`
2. Create a symbolic link `/opt/data-symlink` pointing to `/opt/data/`
3. Verify the link types and inode numbers

<details>
<summary><b>Solution</b></summary>

```bash
ln /opt/data/important.txt /opt/data-hardlink
ln -s /opt/data/ /opt/data-symlink

# Verify
ls -li /opt/data/important.txt /opt/data-hardlink
# Same inode number = hard link confirmed

ls -la /opt/data-symlink
# Shows -> /opt/data/ = symlink confirmed

readlink -f /opt/data-symlink
```
</details>

---

### Q42. Archiving and Compression

**Task:**
1. Create a gzip-compressed tar archive of `/etc/` at `/tmp/etc-backup.tar.gz`
2. List the contents of the archive without extracting
3. Extract only the file `etc/hostname` from the archive to `/tmp/extracted/`

<details>
<summary><b>Solution</b></summary>

```bash
# Create compressed archive
tar czf /tmp/etc-backup.tar.gz /etc/

# List contents
tar tzf /tmp/etc-backup.tar.gz

# Extract specific file
mkdir -p /tmp/extracted
tar xzf /tmp/etc-backup.tar.gz -C /tmp/extracted etc/hostname

# Verify
ls -la /tmp/etc-backup.tar.gz
ls -la /tmp/extracted/etc/hostname
```
</details>

---

### Q43. Use Regular Expressions

**Task:**
1. Find all lines in `/var/log/syslog` that start with a date in March
2. Find all email addresses in a file `/opt/data/contacts.txt`
3. Count the number of lines in `/etc/passwd` that have a 4-digit UID

<details>
<summary><b>Solution</b></summary>

```bash
# Lines starting with March date
grep '^Mar' /var/log/syslog

# Email addresses (basic pattern)
grep -E '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}' /opt/data/contacts.txt

# 4-digit UIDs (field 3 in /etc/passwd)
awk -F: '$3 ~ /^[0-9]{4}$/' /etc/passwd | wc -l
```
</details>

---

### Q44. sort, uniq, cut, wc

**Task:**
1. Sort `/etc/passwd` by UID (3rd field) numerically
2. Find duplicate lines in `/var/log/access.log` and count occurrences
3. Extract only the username field from `/etc/passwd`
4. Count the total number of user accounts on the system

<details>
<summary><b>Solution</b></summary>

```bash
# Sort by UID
sort -t: -k3 -n /etc/passwd

# Duplicate lines with count
sort /var/log/access.log | uniq -c | sort -rn | head

# Extract usernames
cut -d: -f1 /etc/passwd

# Count user accounts
wc -l /etc/passwd
# Or: getent passwd | wc -l
```
</details>

---

### Q45. Compare and Patch Files

**Task:** Compare files `/opt/config-v1.conf` and `/opt/config-v2.conf`. Generate a diff patch file. Apply the patch to `config-v1.conf`.

<details>
<summary><b>Solution</b></summary>

```bash
# Compare
diff /opt/config-v1.conf /opt/config-v2.conf

# Generate patch
diff -u /opt/config-v1.conf /opt/config-v2.conf > /tmp/config.patch

# Apply patch
patch /opt/config-v1.conf < /tmp/config.patch

# Verify
diff /opt/config-v1.conf /opt/config-v2.conf
# Should show no differences
```
</details>

---

### Q46. Transfer Files with rsync and scp

**Task:** Copy directory `/opt/data/` to remote server `backup-server` at `/backup/data/` using rsync, preserving permissions. Also copy a single file `/etc/hosts` to the remote server using scp.

<details>
<summary><b>Solution</b></summary>

```bash
# rsync with permissions preserved
rsync -avz /opt/data/ backup-server:/backup/data/

# scp single file
scp /etc/hosts backup-server:/tmp/

# Verify
ssh backup-server "ls -la /backup/data/"
```
</details>

---

## Domain 5: Users and Groups (10%)

### Q47. Create Users with Specific Requirements

**Task:** Create user `developer` with:
- UID 2500
- Home directory `/opt/developer`
- Shell `/bin/bash`
- Member of groups `sudo` and `devteam` (create `devteam` if needed)
- Password expires every 90 days with 14-day warning
- Account expires on 2026-12-31

<details>
<summary><b>Solution</b></summary>

```bash
# Create group if needed
groupadd devteam

# Create user
useradd -u 2500 -d /opt/developer -m -s /bin/bash -G sudo,devteam developer

# Set password
passwd developer

# Set password aging
chage -M 90 -W 14 developer

# Set account expiry
chage -E 2026-12-31 developer

# Verify
id developer
chage -l developer
```
</details>

---

### Q48. Configure sudo Access

**Task:**
1. Allow user `operator` to run `systemctl restart nginx` and `systemctl restart postgresql` without a password
2. Allow all members of group `wheel` to run any command with sudo (with password)

<details>
<summary><b>Solution</b></summary>

```bash
# Operator — specific commands, no password
cat <<EOF > /etc/sudoers.d/operator
operator ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart postgresql
EOF
chmod 440 /etc/sudoers.d/operator

# Wheel group — all commands
cat <<EOF > /etc/sudoers.d/wheel
%wheel ALL=(ALL:ALL) ALL
EOF
chmod 440 /etc/sudoers.d/wheel

# Verify
visudo -c   # Check syntax
sudo -l -U operator
```
</details>

---

### Q49. Lock and Expire User Accounts

**Task:**
1. Lock the account of user `temp-user` so they cannot log in
2. Set user `intern` account to expire on 2026-06-30
3. Force user `newuser` to change their password on next login

<details>
<summary><b>Solution</b></summary>

```bash
# Lock account
usermod -L temp-user

# Set expiry
chage -E 2026-06-30 intern

# Force password change
chage -d 0 newuser

# Verify
passwd -S temp-user    # Shows LK (locked)
chage -l intern        # Shows expiry date
chage -l newuser       # Shows "password must be changed"
```
</details>

---

### Q50. Manage Group Ownership for Shared Directory

**Task:** Create a shared directory `/shared/team` owned by group `engineering`. Configure it so that:
- All members of `engineering` can read, write, and create files
- New files automatically belong to the `engineering` group
- Users can only delete their own files

<details>
<summary><b>Solution</b></summary>

```bash
groupadd engineering
mkdir -p /shared/team

chown :engineering /shared/team
chmod 3770 /shared/team
# 3 = SGID (2) + Sticky (1)
# 770 = rwxrwx---

# Verify
ls -ld /shared/team
# drwxrws--T

# Test: create file as member
su - member1 -c "touch /shared/team/test"
ls -la /shared/team/test
# Should show group = engineering (SGID effect)
```

Explanation:
- SGID (2): New files inherit `engineering` group
- Sticky bit (1): Only file owner can delete their files
- 770: Owner and group have full access, others have none
</details>
