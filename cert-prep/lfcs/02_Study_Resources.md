# LFCS Study Resources

A curated collection of courses, labs, documentation, and community resources for LFCS preparation.

---

## Courses

### Paid Courses

| Course | Platform | Cost | Notes |
|--------|----------|------|-------|
| **LFCS Prep Course** (Mumshad Mannambeth) | KodeKloud/Udemy | ~$15 (sale) | Best overall LFCS prep; built-in lab environment with auto-grading |
| **Linux Foundation Certified System Administrator (LFCS)** | Udemy (various instructors) | ~$15 (sale) | Multiple options; look for ones with hands-on labs |
| **Essentials of Linux System Administration (LFS201)** | Linux Foundation | $299 (or bundled with exam) | Official course; comprehensive but expensive |
| **Linux System Administration** | Pluralsight | Subscription | Good conceptual coverage, less exam-focused |
| **Linux Administration Bootcamp** | A Cloud Guru | Subscription | Solid foundation, covers all domains |

> **Top Pick:** KodeKloud's **LFCS Prep Course** is the most recommended across candidate reports. The built-in labs with auto-grading closely match the exam experience.

### Free Courses & Tutorials

| Resource | Notes |
|----------|-------|
| **Introduction to Linux (LFS101x)** | Free on edX, from Linux Foundation — great for beginners |
| **Linux Journey** (linuxjourney.com) | Interactive browser-based Linux tutorial, covers fundamentals |
| **The Linux Command Line** (William Shotts) | Free online book, excellent for Essential Commands domain |
| **Linux Survival** (linuxsurvival.com) | Browser-based interactive Linux tutorial |
| **Linux Upskill Challenge** (GitHub) | Free 20-day Linux admin challenge |

---

## Hands-On Labs & Practice Environments

### Lab Platforms

| Platform | Cost | Description |
|----------|------|-------------|
| **KodeKloud Labs** | Included with course (~$15) | Built-in labs for each topic; auto-graded; most popular |
| **Killercoda** | Free | Browser-based Linux scenarios; great for quick practice |
| **KataCoda** (archived) | Free | Some scenarios still accessible; being migrated to Killercoda |

### Local Lab Setup (Recommended)

| Tool | Best For | Setup |
|------|----------|-------|
| **VirtualBox + Ubuntu/CentOS VM** | Full exam-like environment | Install VirtualBox, download Ubuntu Server ISO, create a VM |
| **Vagrant** | Reproducible VMs | `vagrant init ubuntu/jammy64 && vagrant up` |
| **Multipass** (Ubuntu) | Quick Ubuntu VMs | `multipass launch --name lfcs-lab` |
| **Docker** | Quick Linux containers | `docker run -it ubuntu:22.04 /bin/bash` (limited — no systemd) |
| **WSL2** (Windows) | Linux on Windows | Good for file/command practice, limited for systemd/networking |

> **Recommendation:** Use a **full VM** (VirtualBox + Ubuntu Server) for daily practice. This gives you the closest experience to the exam environment — systemd, networking, storage, everything works. Docker containers lack systemd and real networking, making them insufficient for full LFCS prep.

### Lab Setup Checklist

Set up a VM with:
- [ ] Ubuntu Server 22.04+ (exam environment is Ubuntu-based)
- [ ] At least 2 virtual disks (for LVM and storage practice)
- [ ] Network adapter configured (for networking practice)
- [ ] Snapshot taken before each practice session (easy rollback)

---

## Official Documentation

These are the resources accessible during the exam (man pages and on-system docs):

| Resource | How to Access | What It Covers |
|----------|---------------|----------------|
| **man pages** | `man command` | Command syntax, options, examples |
| **info pages** | `info command` | Detailed documentation (some commands) |
| **/usr/share/doc/** | `ls /usr/share/doc/` | Package documentation |
| **--help flag** | `command --help` | Quick option reference |

### Key man Pages to Practice Navigating

Pre-exam, practice quickly finding information in these man pages:

- `man crontab` (section 5 for format: `man 5 crontab`)
- `man fstab`
- `man systemd.service`
- `man sshd_config`
- `man sudoers`
- `man lvm`
- `man iptables`
- `man firewall-cmd`
- `man find`
- `man chmod`
- `man useradd`
- `man nftables`

**Tip:** Use `/pattern` to search within man pages. Use `n` for next match, `N` for previous.

---

## Books

| Book | Author | Notes |
|------|--------|-------|
| **The Linux Command Line** | William Shotts | Free online; excellent for Essential Commands |
| **How Linux Works** (3rd ed.) | Brian Ward | Great conceptual understanding of Linux internals |
| **UNIX and Linux System Administration Handbook** (5th ed.) | Evi Nemeth et al. | Comprehensive reference; overkill for LFCS but excellent resource |
| **Linux Bible** (10th ed.) | Christopher Negus | Beginner-friendly, covers all LFCS topics |
| **LFCS Study Guide** | O'Reilly | Exam-focused with practice exercises |

---

## Community Resources

### Reddit & Forums

| Forum | Notes |
|-------|-------|
| **r/linuxadmin** | General Linux admin discussion, LFCS experiences |
| **r/linux** | Broader Linux community |
| **r/linuxquestions** | Help with specific Linux questions |
| **Linux Foundation Community** | Official forums for certification questions |
| **KodeKloud Community** | Course-specific Q&A, LFCS discussions |

### GitHub Repos

| Repo | Notes |
|------|-------|
| **kodekloudhub/linux-basics-course** | KodeKloud's Linux basics materials |
| **Various LFCS prep repos** | Search GitHub for "LFCS" — many study note collections |

---

## Recommended Study Order

### If You're New to Linux

1. Linux Foundation LFS101x on edX (1-2 weeks)
2. KodeKloud LFCS Prep Course + Labs (3-4 weeks)
3. Practice questions from this guide (1 week)
4. Mock exams + weak-area drills (1 week)

### If You Have Linux Experience

1. KodeKloud LFCS Prep Course or skim topics (1-2 weeks)
2. Practice questions + hands-on labs (1 week)
3. Mock exams + weak-area drills (1 week)

### If You're Very Experienced

1. Review exam domains and identify gaps (1-2 days)
2. Practice questions + mock exams (3-4 days)
3. Speed drills on weak areas (2-3 days)

---

## Free vs Paid Summary

| Need | Free Option | Paid Option |
|------|-------------|-------------|
| **Learning Linux** | LFS101x on edX, Linux Journey | KodeKloud course (~$15) |
| **Practice labs** | Killercoda, local VM, Vagrant | KodeKloud labs (with course) |
| **Practice exams** | This study guide | KodeKloud practice exams |
| **Community support** | Reddit, Linux Foundation forums | KodeKloud community |

> **Bottom Line:** The minimum investment for effective LFCS prep is the exam fee ($395) plus the KodeKloud course (~$15 on sale). Total: ~$410.
