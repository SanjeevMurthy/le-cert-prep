# LFCS Exam Day & Post-Exam Guide

Everything you need to know about the check-in process, during-exam strategy, and what happens after.

---

## Pre-Exam Day Preparation

### 1 Week Before

- [ ] **Install PSI Secure Browser** and run the system compatibility check
- [ ] **Test your webcam and microphone** — both are required throughout the exam
- [ ] **Test your internet connection** — wired is strongly recommended over WiFi
- [ ] **Practice in a VM** — do a timed run of 18 tasks from the mock exams
- [ ] **Memorize key man page navigation** — `/pattern`, `n`, `N`, `q`
- [ ] **Practice common commands from memory** — you should know `useradd`, `chmod`, `systemctl`, `lvcreate`, `ip addr`, `firewall-cmd` without looking them up

### 1 Day Before

- [ ] **Final practice session** — light review, don't cram
- [ ] **Verify your government photo ID** — name must match exactly what you registered with
- [ ] **Prepare your physical space** (see room setup below)
- [ ] **Get a good night's sleep** — exam performance drops significantly when tired
- [ ] **Set reminders** for your exam time (allow 30 minutes buffer for check-in)

### Day Of (Before Exam)

- [ ] **Clear your desk completely** — only allowed: computer, keyboard, mouse, single monitor
- [ ] **Clear the room** — remove papers, books, phones, smart devices, extra monitors
- [ ] **Water in clear container** — only clear glass/bottle allowed (no labels)
- [ ] **Close ALL applications** on your computer
- [ ] **Disable notifications** — system, email, messaging
- [ ] **Unplug second monitors** — not just turn off, physically disconnect
- [ ] **Use the bathroom** — once the exam starts, breaks are not straightforward
- [ ] **Eat a meal** — you can't eat during the exam
- [ ] **Launch PSI Secure Browser** 15-20 minutes before your scheduled time

---

## Room Setup Requirements

### Must Have
- Clean desk with only computer equipment
- Working webcam (built-in or external)
- Working microphone
- Adequate lighting (proctor needs to see you and your room)
- Door to the room (some proctors require it to be closed)

### Must Remove
- All papers, notebooks, sticky notes
- All phones and tablets (put them outside the room)
- Additional monitors (unplug, don't just turn off)
- Headphones/earbuds (not allowed — use speakers for proctor audio)
- Smart watches or any wearable tech
- Books, binders, reference materials
- Whiteboards with writing

---

## Check-In Process (20-30 Minutes)

1. **Launch PSI Secure Browser** at your scheduled time
2. **System check** — browser verifies webcam, mic, and internet
3. **Photo ID verification** — hold your ID up to the webcam
4. **Face photo** — take a selfie via webcam
5. **Room scan** — show your room with the webcam (360 degrees)
6. **Desk scan** — show your desk surface and underneath
7. **Wait for proctor** — a proctor will join and may ask additional questions
8. **Proctor approval** — once approved, the exam begins

### Check-In Tips

- **Name match:** Your ID name must match your Linux Foundation account name exactly
- **Lighting:** Make sure your face and ID are well-lit for the camera
- **Patience:** The process can be slow. Don't panic if it takes 20+ minutes
- **Communication:** The proctor communicates via chat. Check the chat if you hear a notification

---

## During the Exam — Strategy

### First 30 Seconds: Orient Yourself

- Read the exam instructions
- Familiarize yourself with the task list and navigation
- Note how many tasks there are and the weight of each

### Task Execution Strategy

#### The 2-Pass Approach

**Pass 1 (first 90 minutes):**
- Work through tasks sequentially
- Spend max 7-8 minutes per task
- If stuck for >3 minutes → **flag it and move on**
- Quick tasks (simple user creation, file permission changes) → do them in 2-3 minutes
- Aim to complete 14-16 tasks in this pass

**Pass 2 (final 30 minutes):**
- Return to flagged tasks
- Focus on getting partial solutions where possible
- Don't spend more than 10 minutes on any single task

#### Per-Task Workflow

For each task:

1. **Read the full task** (15-20 seconds)
2. **Plan your approach** — what commands do you need?
3. **Execute** — type commands carefully
4. **Verify** your solution works (30-60 seconds)
5. **Move on** — don't optimize

### Using man Pages During the Exam

You have access to man pages — use them wisely:

```bash
# Search for a command's man page
man command

# Search within a man page
/pattern    # Search forward
n           # Next match
N           # Previous match
q           # Quit

# Find which man page has info about a topic
man -k "keyword"    # Search man page descriptions
apropos "keyword"   # Same as man -k

# Specific sections
man 5 crontab       # File format (not the command)
man 5 fstab         # fstab file format
man 5 passwd        # passwd file format (not the command)
```

**Rule:** Use man pages for edge cases and less-common options only. If you're looking up basic commands like `chmod` or `useradd`, you're too slow — these should be memorized.

### Copy-Paste in the Exam

| Action | Shortcut |
|--------|----------|
| Copy from terminal | `Ctrl+Shift+C` or select text |
| Paste in terminal | `Ctrl+Shift+V` |
| Copy task text | Select and `Ctrl+C` |

### Common During-Exam Scenarios

**"I can't remember the crontab format"**
```bash
man 5 crontab
# Or remember: min hour day month weekday
```

**"I can't remember fstab columns"**
```bash
man 5 fstab
# device  mountpoint  type  options  dump  pass
```

**"LVM command syntax?"**
```bash
man lvcreate
man lvextend
# Or: lvcreate --help
```

**"What's the firewall-cmd syntax?"**
```bash
firewall-cmd --help
man firewall-cmd
```

---

## Exam Environment Technical Details

### Terminal
- Linux-based terminal (Ubuntu environment)
- Standard Linux commands available
- `sudo` access for privileged operations
- `vim`, `nano` editors available
- `man` pages and `/usr/share/doc/` accessible

### What You Have Access To
- All standard Linux commands and utilities
- `man` pages and `info` pages
- `--help` flags on commands
- `/usr/share/doc/` package documentation
- Text editors (`vim`, `nano`, `vi`)
- Standard system tools (`systemctl`, `ip`, `firewall-cmd`, etc.)

### What You DON'T Have Access To
- Internet (no web browser)
- External documentation or websites
- Your own notes or bookmarks
- Any external tools or software
- ChatGPT, Stack Overflow, etc.

---

## After the Exam

### Results Timeline
- Results are typically available **within 24 hours** (often faster)
- You'll receive an email from the Linux Foundation
- Results are also visible in your Linux Foundation portal
- Score is shown as a percentage (need ≥ 67% to pass)

### If You Pass

1. **Download your certificate** from the Linux Foundation portal
2. **Add it to LinkedIn** — search for "LFCS" in certifications
3. **Update your resume** with the certification and validity dates
4. **Certificate validity:** 3 years from the date of passing
5. **Credly badge:** You'll receive a digital badge via Credly

### If You Don't Pass

1. **Don't panic** — you have 1 free retake included with your purchase
2. **Review your score report** — it shows performance by domain
3. **Identify weak domains** — focus your restudy on the lowest-scoring areas
4. **Wait at least 1-2 weeks** before retaking — give yourself time to study
5. **Schedule the retake** through the PSI portal (same process)

### Retake Policy
- 1 free retake included with exam purchase
- Must be taken within 1 year of original purchase
- Same format, different tasks
- No additional cost

---

## Next Steps After LFCS

### Related Certifications

| Certification | Focus | Difficulty vs LFCS |
|--------------|-------|-------------------|
| **LFCE** (Linux Foundation Certified Engineer) | Advanced Linux engineering | Harder — broader scope, deeper topics |
| **RHCSA** (Red Hat Certified System Administrator) | Red Hat-specific sysadmin | Similar level — Red Hat focused |
| **RHCE** (Red Hat Certified Engineer) | Advanced Red Hat engineering | Harder — includes Ansible automation |
| **CKA** (Certified Kubernetes Administrator) | Container orchestration | Different domain — builds on Linux foundation |
| **CompTIA Linux+** | Linux fundamentals | Easier — MCQ format |

### Recommended Path

- **LFCS → LFCE:** Natural progression; LFCE covers advanced networking, security, and system design
- **LFCS → CKA:** If moving toward cloud-native/DevOps; Kubernetes builds on strong Linux skills
- **LFCS → RHCSA:** If working in Red Hat environments; significant overlap but Red Hat-specific tools

### Maintaining Your Certification

- LFCS is valid for **3 years**
- Renewal requires retaking the exam (at a discounted rate)
- Stay current with Linux updates and best practices
- Continue hands-on practice to maintain your skills

---

## Final Checklist

### The Night Before
```
□ PSI browser installed and tested
□ ID ready (matches registration name)
□ Room clean and ready
□ Key commands memorized
□ man page navigation practiced
□ 2-pass strategy reviewed
□ Good sleep scheduled
```

### 30 Minutes Before
```
□ Room cleared
□ Desk cleared
□ Phone removed from room
□ Second monitor unplugged
□ All apps closed
□ Notifications disabled
□ Water in clear container (optional)
□ Bathroom visited
□ PSI browser launched
```

---

> **Remember:** You need 67% to pass. That means you can get about 6 tasks wrong and still pass. Don't panic if you hit a hard task — flag it and move on. Speed and accuracy on the easy/medium tasks is what wins the exam.
