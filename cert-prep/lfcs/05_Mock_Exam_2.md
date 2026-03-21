# LFCS Mock Exam 2 — Advanced

**Duration:** 2 hours | **Tasks:** 18 | **Passing Score:** 67% (≥12/18) | **Difficulty:** Hard

> **Instructions:** This mock exam is intentionally harder than Mock Exam 1 and the real LFCS exam. If you can score 70%+ on this within the time limit, you are well-prepared. Complete all tasks using only CLI and man pages.

---

## Questions

### Task 1 — systemd Timer Unit [Domain 1]

Create a systemd timer that runs `/usr/local/bin/rotate-logs.sh` every 4 hours. Create both the service unit and timer unit files. The timer should be persistent (catch up on missed runs). Enable and start the timer.

---

### Task 2 — Process Priority and Signals [Domain 1]

1. Start the command `sleep 86400` in the background with a nice value of 15
2. Find the PID of this process
3. Change its nice value to 5
4. Send SIGHUP to the process
5. Finally, terminate it gracefully

---

### Task 3 — Troubleshoot a Failed Service [Domain 1]

A service file `/etc/systemd/system/webapp.service` exists but the service fails to start. The `ExecStart` path is `/opt/webapp/run` but the actual binary is at `/opt/webapp/start`. Fix the unit file and get the service running.

---

### Task 4 — systemd Service Override [Domain 1]

Without modifying the original `nginx.service` unit file, create an override that:
- Sets `Restart=always`
- Limits memory to 256M
- Sets environment variable `APP_ENV=production`

---

### Task 5 — Configure Network Bonding [Domain 2]

Create a network bond `bond0` using interfaces `eth1` and `eth2` in active-backup mode. Assign IP `10.0.10.1/24` to the bond. Make it persistent.

---

### Task 6 — iptables Firewall Rules [Domain 2]

Using iptables (not firewalld):
1. Allow established/related connections
2. Allow SSH from `10.0.0.0/8` only
3. Allow HTTP and HTTPS from anywhere
4. Drop all other incoming traffic
5. Persist the rules

---

### Task 7 — Configure Port Forwarding [Domain 2]

Configure the system to forward incoming TCP traffic on port 8443 to internal host `192.168.1.50` on port 443. Enable IP forwarding persistently.

---

### Task 8 — DNS Troubleshooting [Domain 2]

The system cannot resolve `app.internal.corp`. The DNS server should be `10.0.0.53` with search domain `internal.corp`. Fix the DNS configuration and verify resolution works.

---

### Task 9 — Reverse Proxy with Nginx [Domain 2]

Configure Nginx as a reverse proxy. Requests to `http://localhost/api` should be proxied to `http://127.0.0.1:3000`. Install Nginx if needed, configure, and verify.

---

### Task 10 — LVM with XFS [Domain 3]

1. Create a volume group `logs-vg` using `/dev/sdb1`
2. Create a 5GB logical volume `logs-lv`
3. Format as XFS
4. Mount persistently at `/var/log/appdata`
5. Extend by 2GB and grow the filesystem online

---

### Task 11 — RAID 5 Array [Domain 3]

Create a RAID 5 array `/dev/md0` using three partitions: `/dev/sdc1`, `/dev/sdd1`, `/dev/sde1`. Format as ext4. Mount at `/mnt/raid5`. Add to fstab and save the RAID configuration.

---

### Task 12 — Disk Quotas [Domain 3]

Enable user disk quotas on `/home`. Set quotas for user `intern`:
- Soft block limit: 200MB
- Hard block limit: 500MB
Verify the quotas are active.

---

### Task 13 — Encrypted Partition with LUKS [Domain 3]

1. Create a LUKS-encrypted partition on `/dev/sdf1`
2. Open it as `secure-vol`
3. Format as ext4
4. Mount at `/mnt/secure`
5. Configure `/etc/crypttab` for persistent unlock (passphrase-based)

---

### Task 14 — Complex find with exec [Domain 4]

1. Find all files owned by user `oldadmin` anywhere on the system and change ownership to `newadmin`
2. Find all empty directories under `/opt` and delete them
3. Find all `.log` files larger than 10MB under `/var/log`, compress them with gzip

---

### Task 15 — Advanced sed and awk [Domain 4]

1. Using sed, delete all comment lines (starting with `#`) and blank lines from `/etc/app/config.conf`, saving to `/tmp/clean-config.conf`
2. Using awk, print the username, UID, and shell from `/etc/passwd` for users with UID between 1000 and 2000, formatted as `username (UID) -> shell`
3. Sort the output of `df -h` by the "Use%" column numerically

---

### Task 16 — Hard Links, Soft Links, and Special Permissions [Domain 4]

1. Create a hard link `/opt/backup-link` to `/opt/data/critical.db`
2. Create a directory `/shared/dropbox` with sticky bit set and permissions 1777
3. Create a directory `/shared/teamwork` with SGID set, group `engineering`, permissions 2770
4. Verify all permissions and link counts

---

### Task 17 — User Account Policies [Domain 5]

1. Create user `contractor` with shell `/bin/rbash` (restricted bash)
2. Set password minimum age to 1 day, maximum to 45 days, warning 10 days
3. Lock the account after 3 failed login attempts (configure PAM `faillock`)
4. Set account to expire on 2026-09-30

---

### Task 18 — LDAP Client Configuration [Domain 5]

Configure the system to authenticate users against an LDAP server at `ldap://ldap.example.com`. The base DN is `dc=example,dc=com`. Install necessary packages and configure SSSD or nss-pam-ldapd.

---

## Answer Key

### Task 1 — Solution

```bash
cat <<EOF > /etc/systemd/system/rotate-logs.service
[Unit]
Description=Rotate application logs

[Service]
Type=oneshot
ExecStart=/usr/local/bin/rotate-logs.sh
EOF

cat <<EOF > /etc/systemd/system/rotate-logs.timer
[Unit]
Description=Run log rotation every 4 hours

[Timer]
OnCalendar=*-*-* 0/4:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now rotate-logs.timer
systemctl list-timers | grep rotate
```

---

### Task 2 — Solution

```bash
nice -n 15 sleep 86400 &
PID=$!
echo "PID: $PID"

renice 5 -p $PID
ps -o pid,ni,cmd -p $PID

kill -HUP $PID
kill $PID

# Verify
jobs
```

---

### Task 3 — Solution

```bash
systemctl status webapp
# See the error — ExecStart path wrong

sed -i 's|ExecStart=/opt/webapp/run|ExecStart=/opt/webapp/start|' /etc/systemd/system/webapp.service
systemctl daemon-reload
systemctl start webapp
systemctl status webapp
```

---

### Task 4 — Solution

```bash
systemctl edit nginx
# This opens an editor for the override file
# Or manually:
mkdir -p /etc/systemd/system/nginx.service.d
cat <<EOF > /etc/systemd/system/nginx.service.d/override.conf
[Service]
Restart=always
MemoryMax=256M
Environment=APP_ENV=production
EOF

systemctl daemon-reload
systemctl restart nginx
systemctl show nginx | grep -E "Restart=|MemoryMax=|Environment="
```

---

### Task 5 — Solution

```bash
cat <<EOF > /etc/netplan/02-bond.yaml
network:
  version: 2
  ethernets:
    eth1:
      dhcp4: false
    eth2:
      dhcp4: false
  bonds:
    bond0:
      interfaces: [eth1, eth2]
      addresses:
        - 10.0.10.1/24
      parameters:
        mode: active-backup
        primary: eth1
        mii-monitor-interval: 100
EOF

netplan apply
ip addr show bond0
cat /proc/net/bonding/bond0
```

---

### Task 6 — Solution

```bash
# Flush existing rules
iptables -F

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow established/related
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow SSH from 10.0.0.0/8
iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT

# Allow HTTP and HTTPS from anywhere
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Drop everything else
iptables -A INPUT -j DROP

# Persist
iptables-save > /etc/iptables/rules.v4
# Or on Ubuntu: apt install iptables-persistent
# netfilter-persistent save

# Verify
iptables -L -n -v
```

---

### Task 7 — Solution

```bash
sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-forward.conf

firewall-cmd --permanent --add-masquerade
firewall-cmd --permanent --add-forward-port=port=8443:proto=tcp:toaddr=192.168.1.50:toport=443
firewall-cmd --reload

# Or with iptables:
# iptables -t nat -A PREROUTING -p tcp --dport 8443 -j DNAT --to-destination 192.168.1.50:443
# iptables -t nat -A POSTROUTING -j MASQUERADE
```

---

### Task 8 — Solution

```bash
# Fix DNS — via Netplan or directly
cat <<EOF > /etc/netplan/01-dns-fix.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      nameservers:
        addresses: [10.0.0.53]
        search: [internal.corp]
EOF
netplan apply

# Verify
resolvectl status
dig app.internal.corp
getent hosts app.internal.corp
```

---

### Task 9 — Solution

```bash
apt install -y nginx

cat <<EOF > /etc/nginx/sites-available/reverse-proxy
server {
    listen 80;
    server_name localhost;

    location /api {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }
}
EOF

ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx

# Verify
curl http://localhost/api
```

---

### Task 10 — Solution

```bash
pvcreate /dev/sdb1
vgcreate logs-vg /dev/sdb1
lvcreate -n logs-lv -L 5G logs-vg
mkfs.xfs /dev/logs-vg/logs-lv
mkdir -p /var/log/appdata
echo "/dev/logs-vg/logs-lv /var/log/appdata xfs defaults 0 2" >> /etc/fstab
mount -a

# Extend
lvextend -L +2G /dev/logs-vg/logs-lv
xfs_growfs /var/log/appdata    # XFS uses mount point

df -h /var/log/appdata
```

---

### Task 11 — Solution

```bash
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdc1 /dev/sdd1 /dev/sde1
mkfs.ext4 /dev/md0
mkdir -p /mnt/raid5
mount /dev/md0 /mnt/raid5

mdadm --detail --scan >> /etc/mdadm/mdadm.conf
echo "/dev/md0 /mnt/raid5 ext4 defaults 0 2" >> /etc/fstab
mount -a

cat /proc/mdstat
df -h /mnt/raid5
```

---

### Task 12 — Solution

```bash
# Add usrquota to /home in fstab
sed -i '/\/home/ s/defaults/defaults,usrquota/' /etc/fstab
mount -o remount /home

quotacheck -cmu /home
quotaon /home

# 200MB soft, 500MB hard (in KB: 204800, 512000)
setquota -u intern 204800 512000 0 0 /home

quota -u intern
repquota /home
```

---

### Task 13 — Solution

```bash
# Format with LUKS
cryptsetup luksFormat /dev/sdf1
# Confirm with YES, enter passphrase

# Open
cryptsetup luksOpen /dev/sdf1 secure-vol

# Format the mapped device
mkfs.ext4 /dev/mapper/secure-vol

# Mount
mkdir -p /mnt/secure
mount /dev/mapper/secure-vol /mnt/secure

# Persist — crypttab
echo "secure-vol /dev/sdf1 none luks" >> /etc/crypttab

# fstab
echo "/dev/mapper/secure-vol /mnt/secure ext4 defaults 0 2" >> /etc/fstab

df -h /mnt/secure
```

---

### Task 14 — Solution

```bash
# Change ownership
find / -user oldadmin -exec chown newadmin {} + 2>/dev/null

# Delete empty directories
find /opt -type d -empty -delete

# Compress large log files
find /var/log -name "*.log" -size +10M -exec gzip {} +
```

---

### Task 15 — Solution

```bash
# Remove comments and blank lines
sed '/^#/d; /^$/d' /etc/app/config.conf > /tmp/clean-config.conf

# awk formatted output for UIDs 1000-2000
awk -F: '$3 >= 1000 && $3 <= 2000 {printf "%s (%s) -> %s\n", $1, $3, $7}' /etc/passwd

# Sort df by Use%
df -h | head -1; df -h | tail -n +2 | sort -k5 -n
```

---

### Task 16 — Solution

```bash
# Hard link
ln /opt/data/critical.db /opt/backup-link

# Sticky bit directory
mkdir -p /shared/dropbox
chmod 1777 /shared/dropbox

# SGID directory
groupadd engineering 2>/dev/null
mkdir -p /shared/teamwork
chown :engineering /shared/teamwork
chmod 2770 /shared/teamwork

# Verify
ls -li /opt/data/critical.db /opt/backup-link   # Same inode
ls -ld /shared/dropbox     # drwxrwxrwt
ls -ld /shared/teamwork    # drwxrws---
```

---

### Task 17 — Solution

```bash
useradd -s /bin/rbash contractor
passwd contractor

chage -m 1 -M 45 -W 10 contractor
chage -E 2026-09-30 contractor

# Configure PAM faillock (Ubuntu/RHEL)
# Edit /etc/pam.d/common-auth or /etc/pam.d/system-auth
# Add before pam_unix:
# auth required pam_faillock.so preauth deny=3 unlock_time=600
# auth [default=die] pam_faillock.so authfail deny=3 unlock_time=600

# Or via /etc/security/faillock.conf:
echo "deny = 3" >> /etc/security/faillock.conf
echo "unlock_time = 600" >> /etc/security/faillock.conf

chage -l contractor
```

---

### Task 18 — Solution

```bash
# Install packages
apt install -y sssd sssd-ldap ldap-utils

# Configure SSSD
cat <<EOF > /etc/sssd/sssd.conf
[sssd]
services = nss, pam
domains = example.com

[domain/example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_tls_reqcert = allow
EOF

chmod 600 /etc/sssd/sssd.conf
systemctl enable --now sssd

# Verify
getent passwd    # Should show LDAP users
id ldapuser      # Test an LDAP user
```
