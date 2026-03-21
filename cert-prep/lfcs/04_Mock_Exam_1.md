# LFCS Mock Exam 1

**Duration:** 2 hours | **Tasks:** 18 | **Passing Score:** 67% (≥12/18) | **Difficulty:** Standard

> **Instructions:** This mock exam simulates the real LFCS exam. Complete all tasks using only the command line and man pages. Time yourself strictly — 2 hours maximum. Do NOT look at the answer key until you've attempted all tasks.

---

## Questions

### Task 1 — Create a systemd Service [Domain 1]

Create a systemd service unit file for an application at `/opt/monitor/agent`. The service should:
- Start after `network-online.target`
- Restart on failure with a 10-second delay
- Run as user `monitor`
- Be enabled to start on boot and started immediately

---

### Task 2 — Schedule a Cron Job [Domain 1]

Create a cron job for user `reports` that runs `/usr/local/bin/generate-report.sh` at 6:15 AM every Monday and Thursday.

---

### Task 3 — Set Kernel Parameters [Domain 1]

Set the following kernel parameters both immediately and persistently:
- `net.ipv4.ip_forward = 1`
- `net.ipv6.conf.all.forwarding = 1`
- `vm.swappiness = 10`

---

### Task 4 — Change Default Boot Target [Domain 1]

Change the system's default boot target to `multi-user.target`. Verify the change.

---

### Task 5 — Configure a Static IP [Domain 2]

Configure interface `eth0` with:
- IP: `10.0.5.100/24`
- Gateway: `10.0.5.1`
- DNS: `10.0.5.2` and `8.8.8.8`

Make the configuration persistent using Netplan.

---

### Task 6 — Configure Firewall Rules [Domain 2]

Using firewalld:
- Allow SSH, HTTP, and HTTPS
- Allow TCP port 9200
- Block all other incoming traffic
- Ensure rules persist across reboots

---

### Task 7 — Harden SSH [Domain 2]

Modify the SSH server configuration to:
- Disable root login
- Disable password authentication
- Set `MaxAuthTries` to 3
- Restart the SSH service

---

### Task 8 — Add a Static Route [Domain 2]

Add a persistent route so traffic destined for `172.16.0.0/12` goes through gateway `10.0.5.254`.

---

### Task 9 — Create LVM Storage [Domain 3]

Using `/dev/sdb`:
1. Create a single partition spanning the entire disk, type LVM
2. Create a physical volume, volume group `app-vg`, and a 4GB logical volume `app-data`
3. Format as ext4
4. Mount persistently at `/srv/appdata`

---

### Task 10 — Extend a Logical Volume [Domain 3]

Extend `/dev/app-vg/app-data` by 2GB. Resize the ext4 filesystem to use the additional space without unmounting.

---

### Task 11 — Create Swap [Domain 3]

Create a 512MB swap file at `/swapfile`. Enable it and ensure it's activated at boot.

---

### Task 12 — Repair a Filesystem [Domain 3]

The ext4 filesystem on `/dev/sdc1` has errors. Unmount it, repair it, and remount it at `/mnt/recovery`.

---

### Task 13 — Find Files [Domain 4]

1. Find all files larger than 20MB under `/var` — save the list to `/tmp/bigfiles.txt`
2. Find all files with SUID bit set under `/usr` — save to `/tmp/suid-files.txt`
3. Find all `.conf` files modified in the last 48 hours under `/etc`

---

### Task 14 — Text Processing [Domain 4]

1. Extract all usernames with UID ≥ 1000 from `/etc/passwd` and save to `/tmp/regular-users.txt`
2. Replace all occurrences of `debug=true` with `debug=false` in `/opt/app/config.ini` (in-place)
3. Count the number of unique IP addresses in `/var/log/access.log`

---

### Task 15 — File Permissions and ACLs [Domain 4]

On directory `/projects/alpha`:
1. Set owner to `lead` and group to `alpha-team`
2. Set permissions: owner full, group read-write, others none
3. Enable SGID so new files inherit the group
4. Add an ACL giving user `auditor` read-only access (including for new files)

---

### Task 16 — Create an Archive [Domain 4]

Create a bzip2-compressed tar archive of `/etc` saved as `/backup/etc-backup.tar.bz2`. Then list its contents without extracting.

---

### Task 17 — User Management [Domain 5]

Create a user `appuser` with:
- UID 3000, shell `/bin/bash`, home `/opt/appuser`
- Member of groups `developers` and `docker` (create if needed)
- Password expires every 60 days with 7-day warning
- Account expires 2027-01-01

---

### Task 18 — Configure sudo [Domain 5]

Configure sudo so:
1. User `deployer` can run `/usr/bin/systemctl restart nginx` without a password
2. All members of the `ops` group can run any command with sudo (password required)

---

## Answer Key

### Task 1 — Solution

```bash
cat <<EOF > /etc/systemd/system/monitor-agent.service
[Unit]
Description=Monitor Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/opt/monitor/agent
Restart=on-failure
RestartSec=10
User=monitor

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now monitor-agent
systemctl status monitor-agent
```

---

### Task 2 — Solution

```bash
crontab -u reports -e
# Add:
15 6 * * 1,4 /usr/local/bin/generate-report.sh

# Verify
crontab -u reports -l
```

---

### Task 3 — Solution

```bash
sysctl -w net.ipv4.ip_forward=1
sysctl -w net.ipv6.conf.all.forwarding=1
sysctl -w vm.swappiness=10

cat <<EOF > /etc/sysctl.d/99-custom.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
vm.swappiness = 10
EOF

sysctl -p /etc/sysctl.d/99-custom.conf
```

---

### Task 4 — Solution

```bash
systemctl set-default multi-user.target
systemctl get-default
```

---

### Task 5 — Solution

```bash
cat <<EOF > /etc/netplan/01-static.yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 10.0.5.100/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
        addresses:
          - 10.0.5.2
          - 8.8.8.8
EOF

netplan apply
ip addr show eth0
ip route show
```

---

### Task 6 — Solution

```bash
firewall-cmd --permanent --add-service=ssh
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-port=9200/tcp
firewall-cmd --reload
firewall-cmd --list-all
```

---

### Task 7 — Solution

```bash
sed -i 's/#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/#MaxAuthTries.*/MaxAuthTries 3/' /etc/ssh/sshd_config

systemctl restart sshd
sshd -T | grep -E "permitrootlogin|passwordauthentication|maxauthtries"
```

---

### Task 8 — Solution

```bash
ip route add 172.16.0.0/12 via 10.0.5.254

# Persist via Netplan — add to eth0 section:
#   routes:
#     - to: 172.16.0.0/12
#       via: 10.0.5.254
netplan apply
ip route show | grep 172.16
```

---

### Task 9 — Solution

```bash
fdisk /dev/sdb
# n → p → 1 → defaults → t → 8e → w

pvcreate /dev/sdb1
vgcreate app-vg /dev/sdb1
lvcreate -n app-data -L 4G app-vg
mkfs.ext4 /dev/app-vg/app-data
mkdir -p /srv/appdata
echo "/dev/app-vg/app-data /srv/appdata ext4 defaults 0 2" >> /etc/fstab
mount -a
df -h /srv/appdata
```

---

### Task 10 — Solution

```bash
lvextend -L +2G /dev/app-vg/app-data
resize2fs /dev/app-vg/app-data
df -h /srv/appdata
```

---

### Task 11 — Solution

```bash
dd if=/dev/zero of=/swapfile bs=1M count=512
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo "/swapfile none swap sw 0 0" >> /etc/fstab
swapon --show
```

---

### Task 12 — Solution

```bash
umount /dev/sdc1
e2fsck -f /dev/sdc1
mkdir -p /mnt/recovery
mount /dev/sdc1 /mnt/recovery
df -h /mnt/recovery
```

---

### Task 13 — Solution

```bash
find /var -type f -size +20M > /tmp/bigfiles.txt
find /usr -type f -perm -4000 > /tmp/suid-files.txt
find /etc -name "*.conf" -mtime -2 -type f
```

---

### Task 14 — Solution

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd > /tmp/regular-users.txt
sed -i 's/debug=true/debug=false/g' /opt/app/config.ini
awk '{print $1}' /var/log/access.log | sort -u | wc -l
```

---

### Task 15 — Solution

```bash
chown lead:alpha-team /projects/alpha
chmod 2770 /projects/alpha
setfacl -m u:auditor:rx /projects/alpha
setfacl -d -m u:auditor:rx /projects/alpha
ls -ld /projects/alpha
getfacl /projects/alpha
```

---

### Task 16 — Solution

```bash
mkdir -p /backup
tar cjf /backup/etc-backup.tar.bz2 /etc
tar tjf /backup/etc-backup.tar.bz2
```

---

### Task 17 — Solution

```bash
groupadd developers 2>/dev/null
groupadd docker 2>/dev/null
useradd -u 3000 -s /bin/bash -d /opt/appuser -m -G developers,docker appuser
passwd appuser
chage -M 60 -W 7 appuser
chage -E 2027-01-01 appuser
id appuser
chage -l appuser
```

---

### Task 18 — Solution

```bash
cat <<EOF > /etc/sudoers.d/deployer
deployer ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
EOF
chmod 440 /etc/sudoers.d/deployer

cat <<EOF > /etc/sudoers.d/ops
%ops ALL=(ALL:ALL) ALL
EOF
chmod 440 /etc/sudoers.d/ops

visudo -c
```
