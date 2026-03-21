# LFCS Common Mistakes

The top 15 mistakes candidates make on the LFCS exam, based on domain expertise and candidate reports. Each includes the technical explanation and how to avoid it.

---

## Mistake 1: Not Making Changes Persistent

**What happens:** You configure something correctly (IP address, firewall rule, mount, kernel parameter) but it doesn't survive a reboot. The autograder may test persistence.

**Why it happens:** Many Linux commands make temporary changes. Candidates forget to also write to the persistent config file.

**How to avoid it:**

| Task | Temporary Command | Persistent Method |
|------|-------------------|-------------------|
| IP address | `ip addr add ...` | Netplan `/etc/netplan/*.yaml` + `netplan apply` |
| Firewall rule | `firewall-cmd --add-service=http` | Add `--permanent` + `--reload` |
| Mount | `mount /dev/sdb1 /mnt` | Add to `/etc/fstab` |
| Kernel param | `sysctl -w param=value` | Write to `/etc/sysctl.d/` + `sysctl -p` |
| Swap | `swapon /swapfile` | Add to `/etc/fstab` |

**Rule of thumb:** After any temporary command, ask yourself: "Will this survive a reboot?" If the task says "persistent" or "permanent," write to the config file.

---

## Mistake 2: `usermod -G` Instead of `usermod -aG`

**What happens:** You add a user to a new group but accidentally remove them from ALL their existing groups.

**Technical explanation:**
- `usermod -G group1 user` → sets supplementary groups to ONLY `group1` (removes all others)
- `usermod -aG group1 user` → APPENDS `group1` to existing supplementary groups

```bash
# WRONG — removes user from all other groups!
usermod -G docker john

# CORRECT — keeps existing groups, adds docker
usermod -aG docker john
```

**How to avoid it:** Always use `-aG` (append to groups). The `-a` flag is critical. If you forget it, check with `id username` immediately.

---

## Mistake 3: LVM Extend — Wrong Order or Wrong Command

**What happens:** You extend the logical volume but the filesystem doesn't grow, or you use the wrong resize command for the filesystem type.

**Technical explanation:**

The correct workflow is:
1. Extend the LV: `lvextend -L +5G /dev/vg/lv`
2. Resize the filesystem:
   - **ext4**: `resize2fs /dev/vg/lv` (can use device path)
   - **XFS**: `xfs_growfs /mountpoint` (MUST use mount point, not device)

```bash
# WRONG — using resize2fs on XFS
lvextend -L +5G /dev/myvg/mylv
resize2fs /dev/myvg/mylv           # FAILS on XFS!

# WRONG — using mount point with resize2fs
resize2fs /mnt/data                # FAILS — needs device path

# CORRECT — ext4
lvextend -L +5G /dev/myvg/mylv
resize2fs /dev/myvg/mylv

# CORRECT — XFS
lvextend -L +5G /dev/myvg/mylv
xfs_growfs /mnt/data               # Uses mount point
```

**How to avoid it:**
1. Check the filesystem type first: `df -T /mountpoint` or `blkid /dev/vg/lv`
2. ext4 → `resize2fs` on device. XFS → `xfs_growfs` on mount point.
3. Remember: XFS cannot shrink. ext4 can shrink but must be unmounted.

---

## Mistake 4: fstab Errors That Prevent Boot

**What happens:** You add an entry to `/etc/fstab` with a typo. On next boot (or when the autograder tests), the system drops to emergency mode.

**Technical explanation:** If an fstab entry is incorrect (wrong device, wrong type, misspelled mount point), the system fails to mount it at boot. Unless the `nofail` option is used, this drops the system to emergency mode.

```bash
# DANGEROUS — typo in device name
/dev/sdb2  /mnt/data  ext4  defaults  0  2
# What if /dev/sdb2 doesn't exist? Boot failure.

# SAFER — use UUID
UUID=abc123-def456  /mnt/data  ext4  defaults  0  2

# SAFEST — add nofail for non-critical mounts
UUID=abc123-def456  /mnt/data  ext4  defaults,nofail  0  2
```

**How to avoid it:**
1. Always run `mount -a` after editing fstab — if it errors, fix it immediately
2. Use UUIDs (`blkid` to find them) instead of device names
3. Use `nofail` option for non-boot-critical mounts
4. Double-check mount points exist: `mkdir -p /mnt/data`

---

## Mistake 5: firewalld — Permanent Without Reload

**What happens:** You add a firewall rule with `--permanent` but it doesn't take effect until you reload, OR you add without `--permanent` and it's lost on reboot.

**Technical explanation:**
- Without `--permanent`: Takes effect immediately, lost on reload/reboot
- With `--permanent`: Saved to config, but NOT active until `--reload`
- You typically need BOTH:

```bash
# Apply and persist in one workflow
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

# Or apply immediately AND persist
firewall-cmd --add-service=http                  # Active now
firewall-cmd --permanent --add-service=http      # Persisted
```

**How to avoid it:** Always use `--permanent` then `--reload`. After reloading, verify with `firewall-cmd --list-all`.

---

## Mistake 6: Wrong cron Syntax

**What happens:** Your cron job runs at the wrong time or doesn't run at all.

**Technical explanation:**

The cron format is: `minute hour day-of-month month day-of-week command`

```
# Common gotchas:
* 5 * * *    # Every minute during the 5 AM hour (NOT once at 5 AM)
0 5 * * *    # Once at 5:00 AM (CORRECT)

# Day-of-week: 0 or 7 = Sunday
0 0 * * 0    # Sunday at midnight
0 0 * * 7    # Also Sunday at midnight

# "Every 15 minutes" vs "at minute 15"
*/15 * * * *  # Every 15 minutes (correct)
15 * * * *    # At minute 15 of every hour (different!)

# Day-of-month AND day-of-week: OR logic (not AND)
0 0 1 * 5    # 1st of month OR every Friday (not BOTH)
```

**How to avoid it:**
1. Memorize the format: `min hour dom month dow`
2. Test with `date` first: know what the current time is
3. Check `man 5 crontab` for format details during the exam

---

## Mistake 7: Not Creating the Mount Point Directory

**What happens:** `mount` fails because the target directory doesn't exist.

```bash
# WRONG — /mnt/data doesn't exist
mount /dev/sdb1 /mnt/data
# mount: /mnt/data: mount point does not exist.

# CORRECT
mkdir -p /mnt/data
mount /dev/sdb1 /mnt/data
```

**How to avoid it:** Always `mkdir -p /path/to/mountpoint` before mounting. The `-p` flag creates parent directories as needed and doesn't error if the directory exists.

---

## Mistake 8: Forgetting `systemctl daemon-reload`

**What happens:** You create or edit a systemd unit file, but `systemctl start myservice` uses the old/cached version.

**Technical explanation:** systemd caches unit files. After creating or modifying any file in `/etc/systemd/system/`, you must run `systemctl daemon-reload` for systemd to pick up the changes.

```bash
# WRONG — service uses cached version
vi /etc/systemd/system/myapp.service
systemctl start myapp           # May use old config or fail

# CORRECT
vi /etc/systemd/system/myapp.service
systemctl daemon-reload         # Reload unit file cache
systemctl start myapp
```

**How to avoid it:** Make it a habit: every time you touch a unit file → `systemctl daemon-reload`.

---

## Mistake 9: SUID/SGID/Sticky Bit Confusion

**What happens:** You set the wrong special permission, or apply it incorrectly.

**Technical explanation:**

| Permission | Numeric | Symbolic | On File | On Directory |
|------------|---------|----------|---------|-------------|
| SUID | 4xxx | u+s | Runs as file owner | (no effect) |
| SGID | 2xxx | g+s | Runs as file group | New files inherit directory's group |
| Sticky | 1xxx | +t | (no effect) | Only owner can delete their files |

```bash
# Set SUID on executable
chmod u+s /usr/bin/prog       # or chmod 4755 /usr/bin/prog

# Set SGID on directory (new files inherit group)
chmod g+s /shared/            # or chmod 2775 /shared/

# Set sticky bit on directory (like /tmp)
chmod +t /shared/             # or chmod 1777 /shared/

# Check — look for 's' or 't' in ls output
ls -la /usr/bin/prog          # -rwsr-xr-x (SUID)
ls -ld /shared/               # drwxrws--- (SGID)
ls -ld /tmp/                  # drwxrwxrwt (Sticky)
```

**How to avoid it:** Remember: SUID = files execute as owner. SGID on dir = group inheritance. Sticky = restrict deletion. `s` replaces `x` in the permission string; `t` replaces `x` in others.

---

## Mistake 10: Spending Too Long on One Task

**What happens:** You spend 15 minutes on a hard task, then run out of time with 4 easy tasks unanswered.

**Why it happens:** Tunnel vision. You feel like you're "almost there" and keep trying.

**How to avoid it:**
- **Strict 8-minute rule**: If you've spent 8 minutes on a task, flag it and move on
- Easy tasks are worth the same as hard tasks — do them first
- You need 67% to pass — you can skip about 6 tasks and still pass
- The 2-pass strategy: complete easy tasks first, return to hard ones

---

## Mistake 11: Using Legacy Commands

**What happens:** You use `ifconfig`, `route`, or `netstat` and they're not installed, or they give incomplete output.

**Technical explanation:** Modern Linux distributions use `iproute2` tools. Legacy `net-tools` may not be installed.

| Legacy (avoid) | Modern (use) |
|----------------|-------------|
| `ifconfig` | `ip addr show` |
| `route` | `ip route show` |
| `netstat` | `ss` |
| `arp` | `ip neigh` |

**How to avoid it:** Always use `ip` and `ss` commands. They're guaranteed to be available.

---

## Mistake 12: ACL Mistakes — Missing Default ACLs

**What happens:** You set ACLs on a directory, but new files created inside don't inherit them.

**Technical explanation:**
- Regular ACLs: Apply to the file/directory itself
- Default ACLs: Apply to new files/directories created inside (inheritance)

```bash
# WRONG — only affects existing files/dirs in /shared
setfacl -m u:john:rwx /shared

# CORRECT — sets default ACL for new files too
setfacl -m u:john:rwx /shared           # Current permissions
setfacl -d -m u:john:rwx /shared        # Default (inherited) permissions
```

**How to avoid it:** If the task says something like "ensure new files also get these permissions," you need default ACLs with `-d`.

---

## Mistake 13: Wrong Swap File Permissions

**What happens:** You create a swap file but `swapon` warns about insecure permissions, or fails.

**Technical explanation:** Swap files must have mode 600 (read-write for root only). Using `dd` or `fallocate` may create files with broader permissions.

```bash
# WRONG — insecure permissions
dd if=/dev/zero of=/swapfile bs=1M count=1024
mkswap /swapfile
swapon /swapfile     # Warning: insecure permissions 0644

# CORRECT
dd if=/dev/zero of=/swapfile bs=1M count=1024
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```

**How to avoid it:** Always `chmod 600` the swap file before `mkswap`.

---

## Mistake 14: Not Verifying Your Work

**What happens:** You complete a task and move on without checking. The autograder marks it wrong because of a subtle error (typo, wrong path, missing persistence).

**How to avoid it:** Spend 30-60 seconds verifying after each task:

```bash
# After service tasks:       systemctl is-active/is-enabled
# After mount tasks:         mount | grep, df -h
# After user tasks:          id username, groups username
# After permission tasks:    ls -la, getfacl
# After networking tasks:    ip addr show, ss -tlnp
# After firewall tasks:      firewall-cmd --list-all
# After cron tasks:          crontab -l
# After fstab changes:       mount -a (CRITICAL!)
```

---

## Mistake 15: Ignoring man Page Section Numbers

**What happens:** You look up `man passwd` and get the command man page instead of the file format, or vice versa.

**Technical explanation:** Some names have man pages in multiple sections:

| Section | Content | Example |
|---------|---------|---------|
| 1 | User commands | `man 1 passwd` (the `passwd` command) |
| 5 | File formats | `man 5 passwd` (the `/etc/passwd` file) |
| 8 | Admin commands | `man 8 useradd` |

```bash
# WRONG — might get the wrong section
man passwd              # Gets section 1 (the command)

# CORRECT — specify section for file format
man 5 passwd            # File format of /etc/passwd
man 5 crontab           # crontab file format
man 5 fstab             # fstab file format
man 5 sudoers           # sudoers file format
```

**How to avoid it:** When looking up file formats, always specify section 5: `man 5 filename`.

---

## Summary Table

| # | Mistake | Impact | Fix |
|---|---------|--------|-----|
| 1 | Changes not persistent | Task fails on reboot test | Write to config files |
| 2 | `usermod -G` without `-a` | Removes user from all groups | Always use `-aG` |
| 3 | Wrong LVM resize command | Filesystem doesn't grow | ext4=resize2fs, xfs=xfs_growfs |
| 4 | fstab typos | System won't boot | Always `mount -a` after editing |
| 5 | firewalld --permanent without --reload | Rules not active | `--permanent` then `--reload` |
| 6 | Wrong cron syntax | Job runs wrong time | Memorize: min hour dom mon dow |
| 7 | Missing mount point directory | Mount fails | `mkdir -p` before mount |
| 8 | No daemon-reload | Service uses old config | daemon-reload after unit file edits |
| 9 | SUID/SGID/Sticky confusion | Wrong permissions | Know what each does on files vs dirs |
| 10 | Too long on one task | Run out of time | 8-minute rule, flag and move on |
| 11 | Legacy commands | Not installed / incomplete | Use `ip`, `ss` instead |
| 12 | Missing default ACLs | New files don't inherit | Use `-d` flag with setfacl |
| 13 | Swap file permissions | swapon warning/failure | `chmod 600` before mkswap |
| 14 | Not verifying work | Silent failures | Always verify after creating |
| 15 | Wrong man page section | Get wrong documentation | Use `man 5` for file formats |
