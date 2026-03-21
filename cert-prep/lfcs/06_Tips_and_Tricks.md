# LFCS Tips and Tricks

Speed is everything on the LFCS. You have ~6-7 minutes per task. These tips can save you 20+ minutes across the exam.

---

## 1. man Pages — Your Only Reference

Unlike other exams, man pages are your ONLY documentation. Master them:

```bash
# Open man page
man command

# Search within man page
/pattern    # Search forward
?pattern    # Search backward
n           # Next match
N           # Previous match
q           # Quit

# Specific man page sections (critical for exam)
man 5 crontab       # crontab FILE FORMAT (not the crontab command)
man 5 fstab         # fstab file format
man 5 passwd        # passwd file format
man 5 sudoers       # sudoers file format
man 8 useradd       # useradd command (admin command)

# Search all man pages by keyword
man -k "keyword"
apropos "keyword"

# Example: find all LVM-related man pages
man -k lvm
```

**Pro tip:** man pages have EXAMPLES sections. Scroll to the bottom of a man page — the examples are often exactly what you need.

---

## 2. Command Quick References

### Must-Know Without Looking Up

These should be muscle memory — don't waste time on man pages for these:

```bash
# User management
useradd -m -s /bin/bash -G group1,group2 username
usermod -aG newgroup username     # -a is CRITICAL
userdel -r username
passwd username
chage -M 90 -W 14 username

# Permissions
chmod 755 file
chmod u+s,g+s /dir
chown user:group file
setfacl -m u:user:rwx /dir

# Services
systemctl start/stop/enable/disable/status service
systemctl daemon-reload

# Storage
lvcreate -n name -L 5G vgname
lvextend -L +3G /dev/vg/lv
resize2fs /dev/vg/lv           # ext4
xfs_growfs /mountpoint         # xfs

# Networking
ip addr show
ip route show
ss -tlnp
firewall-cmd --add-service=http --permanent && firewall-cmd --reload
```

### Look Up in man Pages When Needed

These have less-common options worth looking up:

```bash
# Complex find expressions
man find                     # -perm, -newer, -exec syntax

# sed advanced patterns
man sed                      # Address ranges, hold space

# awk field processing
man awk                      # Built-in variables, printf

# nftables/iptables rules
man nft / man iptables       # Complex rule syntax

# systemd unit file options
man systemd.service          # All [Service] directives

# Netplan config
# Check /usr/share/doc/netplan/ for examples
```

---

## 3. Time-Saving Shortcuts

### Tab Completion

Tab completion works for:
- Commands, file paths, usernames, service names
- Press TAB once for completion, TAB-TAB for all options

### Command History

```bash
history                    # Show command history
!n                         # Run command number n
!!                         # Repeat last command
!string                    # Run last command starting with "string"
Ctrl+R                     # Reverse search history (type to search)
```

### Quick File Editing

```bash
# Append a line to a file (faster than opening an editor)
echo "line content" >> /etc/some/config

# Replace a line using sed (faster than vi for simple changes)
sed -i 's/old/new/g' /etc/config

# Here document for multi-line content
cat <<EOF >> /etc/fstab
/dev/vg01/lv01  /mnt/data  ext4  defaults  0  2
EOF
```

### Redirect and Save Output

```bash
# Save output to file (useful for tasks that ask "save to file X")
command > /path/to/output.txt
command 2>&1 > /path/to/output.txt    # Include errors

# Append
command >> /path/to/output.txt
```

---

## 4. vim Essentials

The exam terminal has `vim` and `nano`. Know at least one well:

### vim Quick Reference
```
i          → Insert mode (start typing)
ESC        → Back to normal mode
:wq        → Save and quit
:q!        → Quit without saving
dd         → Delete current line
yy         → Copy current line
p          → Paste below
u          → Undo
/pattern   → Search forward
n          → Next search result
:set nu    → Show line numbers
G          → Go to last line
gg         → Go to first line
:5         → Go to line 5
o          → Open new line below and enter insert mode
O          → Open new line above and enter insert mode
```

### nano Quick Reference (easier alternative)
```
Ctrl+O     → Save
Ctrl+X     → Exit
Ctrl+K     → Cut line
Ctrl+U     → Paste line
Ctrl+W     → Search
Ctrl+G     → Help
```

---

## 5. Domain-Specific Speed Tips

### Operations Deployment

```bash
# Quickly check if a service exists and its state
systemctl list-unit-files | grep service-name

# Create a service unit file skeleton
cat <<EOF > /etc/systemd/system/myapp.service
[Unit]
Description=My App
After=network.target
[Service]
Type=simple
ExecStart=/path/to/app
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now myapp
```

### Networking

```bash
# Quick firewall rule (remember the reload!)
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

# Quick static IP (Netplan)
cat <<EOF > /etc/netplan/01-static.yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.1.100/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
EOF
netplan apply
```

### Storage

```bash
# Quick LVM workflow (most common exam task pattern)
pvcreate /dev/sdb1
vgcreate myvg /dev/sdb1
lvcreate -n mylv -L 5G myvg
mkfs.ext4 /dev/myvg/mylv
mkdir -p /mnt/data
echo "/dev/myvg/mylv /mnt/data ext4 defaults 0 2" >> /etc/fstab
mount -a

# Quick extend (no unmount needed for ext4/xfs)
lvextend -L +2G /dev/myvg/mylv
resize2fs /dev/myvg/mylv        # ext4
# OR
xfs_growfs /mnt/data            # xfs
```

### Essential Commands

```bash
# Quick find patterns
find /path -name "*.conf" -type f           # Files by name
find /path -size +100M                       # Large files
find /path -mtime -7                         # Modified last 7 days
find /path -user root -perm -4000           # SUID files owned by root

# Quick grep patterns
grep -r "pattern" /etc/                      # Recursive search
grep -l "pattern" /etc/*.conf                # Just filenames
```

### Users and Groups

```bash
# Quick user creation with all common options
useradd -m -s /bin/bash -G sudo,developers -c "Full Name" username
echo "username:password" | chpasswd          # Non-interactive password set

# Quick sudo setup
echo "username ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/username
chmod 440 /etc/sudoers.d/username
```

---

## 6. Time Management Strategy

### The 2-Pass Approach

**Pass 1 (first 90 minutes):**
- Work through tasks sequentially
- Spend max 7-8 minutes per task
- If stuck for >3 minutes → **flag it and move on**
- Aim to complete 14-16 tasks in this pass

**Pass 2 (final 30 minutes):**
- Return to flagged tasks
- Focus on getting partial solutions where possible
- Don't spend more than 10 minutes on any single task

### Time Allocation by Task Type

| Task Type | Target Time |
|-----------|-------------|
| Simple user/group creation | 2-3 min |
| Permission/ACL changes | 3-4 min |
| Service management (start/enable) | 2-3 min |
| Create systemd unit file | 5-7 min |
| LVM create/extend | 5-7 min |
| Networking configuration | 5-7 min |
| Firewall rules | 3-5 min |
| cron job setup | 2-3 min |
| find/grep/sed tasks | 3-5 min |

### Red Flags — You're Spending Too Long

- Scrolling through man pages for basic commands → you should know these
- Writing a script when a one-liner works → keep it simple
- Debugging why a config isn't working → check for typos first
- Trying to make it perfect → working = passing

---

## 7. Verification Commands

Always verify after completing a task:

```bash
# Services
systemctl is-active myservice
systemctl is-enabled myservice

# Mounts
mount | grep /mnt/data
df -h /mnt/data

# fstab validity
mount -a                    # If this errors, fix fstab before moving on!

# Users
id username
groups username
getent passwd username

# Permissions
ls -la /path/to/file
getfacl /path/to/file

# Networking
ip addr show eth0
ip route show
ss -tlnp | grep :80

# Firewall
firewall-cmd --list-all

# Cron
crontab -l
crontab -u username -l

# LVM
lvs
vgs
pvs

# Kernel params
sysctl parameter.name
```

---

## 8. Common Gotchas to Watch For

1. **`firewall-cmd --permanent` without `--reload`**: Rules won't take effect until reload
2. **`usermod -G` without `-a`**: Replaces ALL groups instead of appending
3. **fstab typo**: Can prevent system from booting — always test with `mount -a`
4. **Missing `systemctl daemon-reload`**: After creating/editing unit files
5. **Wrong resize command**: `resize2fs` for ext4, `xfs_growfs` for XFS
6. **LVM extend order**: Extend LV first, then resize filesystem (not the reverse)
7. **`chmod` numeric vs symbolic**: `755` = `u=rwx,g=rx,o=rx` — know both
8. **cron field order**: minute hour day-of-month month day-of-week
