# LFCS Study Guide Overview

## Linux Foundation Certified System Administrator (LFCS)

The LFCS certification validates your ability to perform system administration tasks on a Linux system. It is a **performance-based exam** — you solve real tasks from a command line in a live Linux environment. There are no multiple-choice questions.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Certification Body** | Linux Foundation |
| **Format** | Performance-based, 17-20 hands-on tasks in a terminal |
| **Duration** | 2 hours |
| **Passing Score** | 67% |
| **Cost** | $395 USD (includes 1 free retake) |
| **Validity** | 3 years from date of passing |
| **Proctoring** | Online via PSI Secure Browser |
| **Allowed Resources** | man pages and on-system documentation only |
| **Distribution** | Distribution-agnostic (Ubuntu-based environment) |
| **Prerequisites** | None officially, but solid Linux CLI experience is essential |

---

## Exam Domains & Weights

| # | Domain | Weight | Key Topics |
|---|--------|--------|------------|
| 1 | **Operations Deployment** | 25% | systemd services, process management, scheduling (cron/at), boot targets, kernel parameters, logging |
| 2 | **Networking** | 25% | IP configuration, routing, DNS, firewall (firewalld/iptables/nftables), SSH, network troubleshooting |
| 3 | **Storage** | 20% | Partitions, filesystems (ext4/xfs), LVM, mount/fstab, RAID, swap, disk quotas |
| 4 | **Essential Commands** | 20% | File operations, permissions, find/grep/sed/awk, archiving, I/O redirection, hard/soft links, documentation |
| 5 | **Users and Groups** | 10% | User/group management, passwd/shadow files, sudo, PAM basics, account policies |

---

## Study Timelines

### 8-Week Plan (Relaxed — 1-2 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Foundations | Linux basics review, set up a VM lab (Ubuntu/CentOS), practice CLI navigation |
| 2 | Essential Commands (Domain 4) | File operations, permissions, find, grep, sed, awk, archiving |
| 3 | Essential Commands continued | I/O redirection, piping, hard/soft links, man pages, regular expressions |
| 4 | Users and Groups (Domain 5) | useradd/usermod/userdel, groups, sudo, /etc/passwd, /etc/shadow, PAM |
| 5 | Storage (Domain 3) | Partitions (fdisk/gdisk), filesystems, mount/fstab, LVM create/extend/reduce |
| 6 | Operations Deployment (Domain 1) | systemd services, process management, cron/at, boot targets, kernel tuning |
| 7 | Networking (Domain 2) | IP config, routing, DNS, firewalld/nftables, SSH, ss/netstat, troubleshooting |
| 8 | Review & Mock Exams | Mock exams, weak-area drills, speed practice, exam-day prep |

### 4-Week Plan (Focused — 2-3 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Essential Commands + Users & Groups | File ops, permissions, find/grep/sed, user management, sudo |
| 2 | Storage | Partitions, filesystems, LVM, mount/fstab, RAID, swap |
| 3 | Operations + Networking | systemd, cron, process management, IP config, DNS, firewall, SSH |
| 4 | Mock Exams & Drill | Full mock exams, weak-area drills, speed practice |

### 2-Week Plan (Intensive — 4-6 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | All 5 Domains | Rapid coverage of all topics, hands-on labs for each domain daily |
| 2 | Practice & Polish | Mock exams daily, weak-area deep dives, speed drills |

> **Recommendation:** The 4-week plan works for most people with prior Linux experience. If you're relatively new to Linux administration, use the 8-week plan and supplement with a structured course (see `02_Study_Resources.md`).

---

## Registration & Logistics

### How to Register

1. Go to [training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/)
2. Create a Linux Foundation account (or log in)
3. Purchase the LFCS exam ($395)
4. Schedule your exam through the PSI portal (link provided after purchase)
5. You have **1 year from purchase** to schedule and take the exam

### What's Included

- 1 exam attempt
- 1 free retake (if you fail the first attempt)
- Access to the exam environment

### Exam Environment

- **Browser**: PSI Secure Browser (must be installed beforehand)
- **OS**: Linux terminal environment provided (Ubuntu-based)
- **Allowed**: man pages, info pages, files in `/usr/share/doc`, installed package documentation
- **Not Allowed**: External websites, notes, second monitors, other applications, other people in room
- **Webcam + Mic**: Required throughout the exam
- **ID**: Government-issued photo ID required

### Exam Interface

- Terminal with access to a Linux system (you work directly on the CLI)
- Tasks describe what needs to be accomplished — you execute commands to solve them
- Some tasks may require editing configuration files, creating scripts, or managing services
- No partial scoring — each task is scored independently by automated verification
- Flag questions to revisit later

---

## How to Use These Study Materials

| File | Purpose |
|------|---------|
| `00_Study_Guide_Overview.md` | You are here — start here for orientation |
| `01_Exam_Topics_Deep_Dive.md` | Deep dive into each domain's topics, tricky areas, and sample scenarios |
| `02_Study_Resources.md` | Courses, labs, documentation, and community resources |
| `03_Practice_Questions.md` | 50 scenario-based practice tasks with full solutions |
| `04_Mock_Exam_1.md` | 18-task timed mock exam (standard difficulty) |
| `05_Mock_Exam_2.md` | 18-task timed mock exam (harder difficulty) |
| `06_Tips_and_Tricks.md` | Time-saving techniques, command shortcuts, exam strategies |
| `07_Common_Mistakes.md` | Top 15 mistakes candidates make and how to avoid them |
| `08_Probable_Questions.md` | 40-50 likely exam tasks sourced from candidate reports |
| `09_Exam_Day_and_Post_Exam.md` | Check-in process, during-exam strategy, post-exam steps |

### Suggested Study Flow

1. Read this Overview (00)
2. Exam Topics Deep Dive (01) — understand what's tested
3. Set Up Study Resources (02) — get your lab environment ready
4. Practice Questions by Domain (03) — build skills
5. Tips & Tricks (06) — learn speed techniques
6. Common Mistakes (07) — avoid pitfalls
7. Mock Exam 1 (04) — 2hr timed attempt
8. Probable Questions (08) — real exam patterns
9. Mock Exam 2 (05) — aim for 80%+
10. Exam Day Guide (09) — final prep

---

## Key Competencies Tested

The LFCS tests your ability to:

- **Navigate and manipulate the filesystem** using CLI tools (ls, cp, mv, find, grep, sed, awk)
- **Manage users, groups, and permissions** including sudo configuration
- **Create and manage disk partitions** using fdisk/gdisk, format filesystems, configure LVM
- **Configure and troubleshoot networking** including IP addresses, routes, DNS, and firewalls
- **Manage systemd services** including enabling, starting, stopping, and creating unit files
- **Schedule tasks** using cron and at
- **Manage processes** using ps, top, kill, nice, and signals
- **Configure system logging** using journalctl and rsyslog
- **Use man pages effectively** — this is your only reference during the exam

> **Critical Insight:** Speed matters. You have roughly 6-7 minutes per task. Master common commands and their flags so you don't waste time searching man pages for basics. Save man pages for edge cases and less-common options.
