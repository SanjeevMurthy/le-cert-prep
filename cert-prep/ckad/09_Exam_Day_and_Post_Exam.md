# CKAD Exam Day & Post-Exam Guide

Everything you need to know about the check-in process, during-exam strategy, and what happens after.

---

## Pre-Exam Day Preparation

### 1 Week Before

- [ ] **Install PSI Secure Browser** and run the system compatibility check
- [ ] **Test your webcam and microphone** — both are required throughout the exam
- [ ] **Test your internet connection** — wired is strongly recommended over WiFi
- [ ] **Take your first Killer.sh session** if you haven't already
- [ ] **Memorize your aliases** — practice typing them without looking:
  ```bash
  alias k=kubectl
  source <(kubectl completion bash)
  complete -o default -F __start_kubectl k
  export do="--dry-run=client -o yaml"
  ```
- [ ] **Practice vim settings** from memory:
  ```bash
  echo 'set tabstop=2 shiftwidth=2 expandtab autoindent' >> ~/.vimrc
  ```

### 1 Day Before

- [ ] **Take your second Killer.sh session** (if not already used)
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

### Common Room Check Issues
- Proctor asks you to show all 4 walls with webcam
- Proctor asks you to show desk surface (including underneath)
- Proctor asks you to show your ears (no earbuds)
- Proctor may ask to see your phone to verify it's being put away
- Pictures on walls are generally fine

---

## Check-In Process (20-30 Minutes)

The check-in process typically takes 15-30 minutes. Budget accordingly.

### Step-by-Step

```mermaid
flowchart LR
    A["Launch PSI\nBrowser"] --> B["System\nCheck"]
    B --> C["Photo ID\nVerification"]
    C --> D["Face\nPhoto"]
    D --> E["Room\nScan 360°"]
    E --> F["Desk\nScan"]
    F --> G["Wait for\nProctor"]
    G --> H["Proctor\nApproval"]
    H --> I(("Exam\nBegins"))

    style A fill:#3498db,color:#fff
    style I fill:#2ecc71,color:#fff,stroke-width:3px
```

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
- **Multiple attempts:** If the system check fails, try refreshing. If persistent, contact PSI support

### Known Issues During Check-In

| Issue | Fix |
|-------|-----|
| Webcam not detected | Refresh browser, check permissions, try unplugging/replugging |
| "Another application is running" | Close all apps, check system tray, restart browser |
| Browser won't launch | Restart computer, reinstall PSI browser |
| Proctor not joining | Wait 5-10 minutes, then use the chat to ask for help |
| Name mismatch on ID | Contact Linux Foundation support BEFORE exam day to update |

---

## During the Exam — Strategy

### First 2 Minutes: Environment Setup

Immediately after the exam starts, set up your environment:

```bash
# 1. Aliases (type from memory)
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"

# 2. vim settings
cat <<'EOF' >> ~/.vimrc
set tabstop=2
set shiftwidth=2
set expandtab
set autoindent
EOF

# 3. Verify setup works
k version --short
```

This takes ~60 seconds and saves minutes throughout the exam.

### Task Execution Strategy

#### The 2-Pass Approach

**Pass 1 (first 90 minutes):**
- Work through tasks sequentially
- Spend max 7-8 minutes per task
- If stuck for >3 minutes → **flag it and move on**
- Quick tasks (simple pod, service, configmap) → do them in 3-4 minutes
- Aim to complete 12-14 tasks in this pass

**Pass 2 (final 30 minutes):**
- Return to flagged tasks
- Focus on getting partial credit where possible
- Even a partially correct answer may score some points
- Don't spend more than 10 minutes on any single task

#### Per-Task Workflow

For each task:

1. **Read the full task** (15-20 seconds)
2. **Switch context and namespace** (5 seconds)
   ```bash
   k config use-context <context>
   k config set-context --current --namespace=<namespace>
   ```
3. **Execute** using imperative commands where possible
4. **Verify** your solution works (30-60 seconds)
5. **Move on** — don't optimize

### Exam Interface Navigation

- **Task list:** Left panel shows all tasks
- **Task weight:** Each task shows its weight percentage (they're not all equal)
- **Flag button:** Mark tasks to revisit later
- **Notepad:** Available but rarely useful — most candidates don't use it
- **Timer:** Visible at the top — watch it
- **End exam:** Button available — don't click it accidentally

### Copy-Paste in the Exam

| Action | Shortcut |
|--------|----------|
| Copy from terminal | `Ctrl+Shift+C` or select and right-click |
| Paste in terminal | `Ctrl+Shift+V` or right-click paste |
| Copy from docs tab | `Ctrl+C` (standard) |
| Copy task text | Select and `Ctrl+C` |
| Paste in terminal from docs | `Ctrl+Shift+V` |

**Tip:** If paste doesn't work, try right-click → Paste. The PSI browser terminal can be finicky with keyboard shortcuts.

### Using the Documentation Tab

You have ONE extra tab for kubernetes.io resources:
- **kubernetes.io/docs** — full documentation
- **kubernetes.io/blog** — blog posts
- **github.com/kubernetes** — source code

**Efficient doc usage:**
1. Use the search bar on kubernetes.io/docs
2. Go directly to known pages (e.g., search "networkpolicy" → click the concept page)
3. Find the YAML example → copy it → paste and modify
4. Don't spend more than 2 minutes searching docs for any single task

**Bookmark these in your head:**
- kubectl cheat sheet
- NetworkPolicy examples
- Ingress examples
- Probe configuration
- RBAC setup

---

## Common During-Exam Scenarios

### "I Can't Remember the YAML Structure"

```bash
# Use kubectl explain
k explain pod.spec.containers.livenessProbe
k explain deployment.spec.strategy --recursive
k explain networkpolicy.spec --recursive

# Or generate a template
k run tmp --image=nginx $do > /tmp/template.yaml
```

### "My YAML Has an Error and I Can't Find It"

```bash
# kubectl apply will tell you the error
k apply -f /tmp/broken.yaml
# error: line 15: mapping values are not allowed in this context

# Fix the indentation on line 15
vi /tmp/broken.yaml
```

### "The Pod Is Not Running"

```bash
k describe pod <pod> -n <ns>
# Check Events section at the bottom
# Common issues:
# - ImagePullBackOff → wrong image name
# - Pending → no node has enough resources
# - CrashLoopBackOff → check logs
k logs <pod> -n <ns> --previous
```

### "My Service Isn't Working"

```bash
# Check endpoints
k get endpoints <svc> -n <ns>
# Empty = selector doesn't match pod labels

# Compare
k get pods -n <ns> --show-labels
k describe svc <svc> -n <ns> | grep Selector
```

### "I'm Running Out of Time"

- Skip to the easiest remaining tasks
- Do quick wins first (simple pod, configmap, expose service)
- For complex tasks, do what you can (partial credit is possible)
- Don't waste time perfecting completed tasks

---

## Exam Environment Technical Details

### Terminal
- Linux-based terminal (Ubuntu)
- `kubectl` is pre-installed and configured
- Multiple cluster contexts are available
- `vim`, `nano` editors available
- `bash` shell with standard utilities
- `helm` is available for Helm tasks

### What You Have Access To
- `kubectl` and all its subcommands
- `helm` CLI
- Standard Linux commands (`cat`, `grep`, `awk`, `sed`, `curl`, `wget`, `jq`)
- Text editors (`vim`, `nano`)
- One browser tab for kubernetes.io docs
- Built-in notepad

### What You DON'T Have Access To
- Internet (except kubernetes.io)
- Your own notes or bookmarks
- External tools (k9s, stern, kubectx, etc.)
- helm.sh documentation
- Any other documentation sites
- ChatGPT, Stack Overflow, etc.

---

## After the Exam

### Results & Next Steps

```mermaid
flowchart TD
    Exam["Exam Complete"] --> Wait["Results within 24 hours"]
    Wait --> Result{"Score ≥ 66%?"}

    Result -->|"Pass"| Download["Download Certificate"]
    Download --> LinkedIn["Add to LinkedIn"]
    LinkedIn --> Credly["Claim Credly Badge"]
    Credly --> Next["Plan Next Cert"]

    Result -->|"Fail"| Review["Review Score by Domain"]
    Review --> Identify["Identify Weak Domains"]
    Identify --> Restudy["Restudy 1-2 Weeks"]
    Restudy --> Retake["Free Retake\n(included)"]
    Retake --> Exam

    style Result fill:#9b59b6,color:#fff
    style Download fill:#2ecc71,color:#fff
    style Retake fill:#f39c12,color:#fff
```

### Results Timeline
- Results are typically available **within 24 hours** (often faster)
- You'll receive an email from the Linux Foundation
- Results are also visible in your Linux Foundation portal
- Score is shown as a percentage (need ≥ 66% to pass)

### If You Pass

1. **Download your certificate** from the Linux Foundation portal
2. **Add it to LinkedIn** — search for "CKAD" in certifications
3. **Update your resume** with the certification and validity dates
4. **Celebrate!** The CKAD has ~60-70% pass rate — you earned it
5. **Certificate validity:** 2 years from the date of passing
6. **Credly badge:** You'll receive a digital badge via Credly

### If You Don't Pass

1. **Don't panic** — you have 1 free retake included with your purchase
2. **Review your score report** — it shows performance by domain
3. **Identify weak domains** — focus your restudy on the lowest-scoring areas
4. **Wait at least 1-2 weeks** before retaking — give yourself time to study
5. **Your Killer.sh sessions** are still available if you haven't used them both
6. **Schedule the retake** through the PSI portal (same process)

### Retake Policy
- 1 free retake included with exam purchase
- Must be taken within 1 year of original purchase
- Same format, different questions
- No additional cost

---

## Next Steps After CKAD

### Related Certifications

| Certification | Focus | Difficulty vs CKAD |
|--------------|-------|-------------------|
| **CKA** (Certified Kubernetes Administrator) | Cluster administration, networking, storage, security | Harder — broader scope |
| **CKS** (Certified Kubernetes Security Specialist) | K8s security, supply chain, runtime, cluster hardening | Hardest — requires CKA first |
| **KCNA** (Kubernetes and Cloud Native Associate) | Cloud native concepts, K8s basics | Easier — MCQ format |
| **KCSA** (Kubernetes and Cloud Native Security Associate) | Cloud native security basics | Easier — MCQ format |

### Recommended Path

```mermaid
flowchart LR
    CKAD["CKAD\n(App Developer)"] --> CKA["CKA\n(Administrator)"]
    CKA --> CKS["CKS\n(Security Specialist)"]

    KCNA["KCNA\n(Associate)"] -.->|"easier\nalternative start"| CKAD

    CKA -->|"required\nprerequisite"| CKS

    style CKAD fill:#3498db,color:#fff
    style CKA fill:#f39c12,color:#fff
    style CKS fill:#e74c3c,color:#fff
    style KCNA fill:#95a5a6,color:#fff
```

- **CKAD → CKA:** Many overlapping topics. CKAD focuses on app development; CKA adds cluster admin tasks (etcd backup, kubeadm, node troubleshooting, networking internals)
- **CKA → CKS:** Requires valid CKA. Covers advanced security (Falco, Trivy, AppArmor, audit logging, supply chain security)

### Maintaining Your Certification

- CKAD is valid for **2 years**
- Renewal requires retaking the exam (at a discounted rate)
- Stay current with Kubernetes releases and best practices
- Continue hands-on practice to maintain your skills

---

## Final Checklist

### The Night Before
```
□ PSI browser installed and tested
□ ID ready (matches registration name)
□ Room clean and ready
□ Aliases memorized
□ vim settings memorized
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

### First 2 Minutes of Exam
```
□ Set up aliases
□ Set up vim
□ Verify kubectl works
□ Begin Task 1
```

---

> **Remember:** You need 66% to pass. That means you can get 5-6 tasks wrong and still pass. Don't panic if you hit a hard task — flag it and move on. Speed and accuracy on the easy/medium tasks is what wins the exam.
