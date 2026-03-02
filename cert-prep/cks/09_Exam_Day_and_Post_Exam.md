# CKS Exam Day & Post-Exam Guide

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
- [ ] **Memorize key tool commands:**
  - Falco rule syntax (condition, output, priority)
  - Trivy scanning commands and severity flags
  - kube-bench target flags
  - AppArmor profile loading commands
- [ ] **Review all 6 mental models** from Tips & Tricks (CIS pattern, audit logging pattern, etc.)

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

### First 30 Seconds: Environment Setup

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

### Task Execution Strategy

#### The 2-Pass Approach

```mermaid
flowchart TD
    Start["Exam Starts\n(2 hours)"] --> Setup["Setup Aliases & vim\n(~30 sec)"]
    Setup --> Task["Next Task"]

    Task --> Read["Read FULL Task"]
    Read --> Context["Switch Context\n& Namespace"]
    Context --> Recognize{{"Pattern\nRecognized?"}}

    Recognize -->|"Yes —\nexecute pattern"| Execute["Execute\n(3-8 min)"]
    Recognize -->|"Stuck\n> 3 min"| Flag["Flag\n& Skip"]

    Execute --> Verify["Verify\nSolution"]
    Verify --> More{{"More\nTasks?"}}
    Flag --> More

    More -->|"Yes"| Task
    More -->|"No"| Pass2["Pass 2:\nFlagged Tasks\n(~30 min)"]
    Pass2 --> Submit(("Submit"))

    style Start fill:#3498db,color:#fff
    style Flag fill:#f39c12,color:#fff
    style Execute fill:#2ecc71,color:#fff
    style Submit fill:#2ecc71,color:#fff,stroke-width:3px
```

**Pass 1 (90 minutes):**
- Work through tasks sequentially
- Spend max 8 minutes per task
- If stuck for >3 minutes → **flag it and move on**
- CKS tasks often take 5-7 minutes due to multi-step nature
- Aim to complete 11-13 tasks in this pass

**Pass 2 (30 minutes):**
- Return to flagged tasks
- Focus on getting partial credit where possible
- Even a partially correct answer may score some points
- Don't spend more than 10 minutes on any single task

#### Per-Task Workflow

```mermaid
flowchart TD
    Read["1. Read FULL task\n(15-20 sec)"] --> Context["2. Switch context\n& namespace\n(5 sec)"]
    Context --> SSH{{"Need SSH\nto node?"}}
    SSH -->|"Yes"| Node["SSH to\nspecified node"]
    SSH -->|"No"| Execute["3. Execute\nusing pattern"]
    Node --> Execute
    Execute --> Verify["4. Verify\nsolution works\n(30-60 sec)"]
    Verify --> Move["5. Move on\nDon't optimize"]

    style Read fill:#3498db,color:#fff
    style Verify fill:#2ecc71,color:#fff
```

For each task:
1. **Read the FULL task** (15-20 seconds) — CKS tasks often have hidden requirements at the end
2. **Switch context and namespace** (5 seconds)
3. **SSH to the correct node** if the task requires it (API server edits, AppArmor loading, Trivy scanning)
4. **Execute** using the mental model for that task type
5. **Verify** your solution works (30-60 seconds)
6. **Move on** — don't optimize

### CKS-Specific Execution Patterns

#### Pattern: API Server Manifest Edit
Many CKS tasks involve editing the API server manifest:

```
SSH to controlplane →
vi /etc/kubernetes/manifests/kube-apiserver.yaml →
Add/modify flag →
Add hostPath volume (if referencing new file) →
Add volumeMount →
Save →
Wait 10-30 sec →
ps -ef | grep kube-apiserver | grep <flag>
```

#### Pattern: Create Security Resource
For RBAC, NetworkPolicies, PSA:

```
kubectl create (imperative if possible) →
OR generate YAML with --dry-run=client -o yaml →
Edit YAML if needed →
kubectl apply -f →
Verify with kubectl auth can-i / kubectl describe
```

#### Pattern: Node-Level Task
For AppArmor, Trivy, Docker daemon:

```
SSH to specified node →
Run the tool/command →
Verify result →
Exit back (if needed for kubectl commands)
```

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

**NOT accessible during the exam:**
- Falco docs (falco.org)
- Trivy docs (aquasecurity.github.io)
- Cilium docs (docs.cilium.io)
- Helm docs (helm.sh)

**Efficient doc usage:**
1. Use the search bar on kubernetes.io/docs
2. Key searches: "network policies", "pod security admission", "audit", "rbac", "security context", "apparmor", "seccomp"
3. Find the YAML example → copy → paste and modify
4. Don't spend more than 2 minutes searching docs for any single task

---

## Common During-Exam Scenarios

### "The API Server Won't Come Back After My Edit"

```bash
# Check if the container is running
crictl ps -a | grep apiserver

# Check logs
crictl logs <container-id>
# or
cat /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log | tail -50

# Common issue: YAML syntax error
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Fix the error, save, wait again
```

### "I Can't Remember the YAML Structure"

```bash
# Use kubectl explain
k explain networkpolicy.spec --recursive
k explain pod.spec.securityContext
k explain pod.spec.containers.securityContext

# Or generate a template
k run tmp --image=nginx $do > /tmp/template.yaml
```

### "My NetworkPolicy Isn't Working"

```bash
# Check the policy
k describe netpol <name> -n <ns>

# Check pod labels match the selector
k get pods -n <ns> --show-labels

# Check namespace labels (for namespaceSelector)
k get namespace <ns> --show-labels
```

### "I'm Running Out of Time"

- Skip to the easiest remaining tasks
- Do quick wins: PSA labels, RBAC creation, simple NetworkPolicies
- For complex flagged tasks, do what you can (partial credit is possible)
- Don't waste time perfecting completed tasks
- You need 67% — you can skip 5-6 tasks and still pass

---

## Exam Environment Technical Details

### Terminal
- Linux-based terminal (Ubuntu)
- `kubectl` is pre-installed and configured
- Multiple cluster contexts are available
- `vim`, `nano` editors available
- `bash` shell with standard utilities

### What You Have Access To
- `kubectl` and all subcommands
- Standard Linux commands (`cat`, `grep`, `awk`, `sed`, `curl`, `wget`, `jq`, `openssl`)
- Text editors (`vim`, `nano`)
- `crictl` (for container runtime debugging)
- Security tools as specified per task: `trivy`, `falco`, `kube-bench`, `apparmor_parser`, `cosign`
- `etcdctl` (for encryption verification)
- One browser tab for kubernetes.io docs
- Built-in notepad

### What You DON'T Have Access To
- Internet (except kubernetes.io)
- Falco documentation (falco.org)
- Trivy documentation (aquasecurity.github.io)
- Your own notes or bookmarks
- External tools not pre-installed
- ChatGPT, Stack Overflow, etc.

---

## After the Exam

### Results & Next Steps

```mermaid
flowchart TD
    Exam["Exam Complete"] --> Wait["Results within 24 hours"]
    Wait --> Result{{"Score ≥ 67%?"}}

    Result -->|"Pass"| Download["Download Certificate"]
    Download --> LinkedIn["Add to LinkedIn"]
    LinkedIn --> Credly["Claim Credly Badge"]
    Credly --> Next["Kubestronaut?"]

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
- Score is shown as a percentage (need ≥ 67% to pass)

### If You Pass

1. **Download your certificate** from the Linux Foundation portal
2. **Add it to LinkedIn** — search for "CKS" in certifications
3. **Update your resume** with the certification and validity dates
4. **Celebrate!** The CKS is the hardest Kubernetes certification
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

## Next Steps After CKS

### The Kubestronaut Path

If you've passed CKS, you're one step closer to **Kubestronaut** — the title awarded for passing all 5 Kubernetes certifications:

```mermaid
flowchart LR
    CKS["CKS ✓\n(Security)"] --> KCNA["KCNA\n(Associate)"]
    KCNA --> KCSA["KCSA\n(Security Assoc.)"]
    KCSA --> Kubestronaut(("Kubestronaut\n🏆"))

    CKAD["CKAD ✓\n(App Dev)"] --> CKA["CKA ✓\n(Admin)"]
    CKA --> CKS
    CKA --> KCNA

    style CKS fill:#e74c3c,color:#fff
    style CKA fill:#f39c12,color:#fff
    style CKAD fill:#3498db,color:#fff
    style KCNA fill:#95a5a6,color:#fff
    style KCSA fill:#95a5a6,color:#fff
    style Kubestronaut fill:#2ecc71,color:#fff,stroke-width:3px
```

### Related Certifications

| Certification | Focus | Difficulty vs CKS |
|--------------|-------|-------------------|
| **KCNA** (Kubernetes and Cloud Native Associate) | Cloud native concepts, K8s basics | Much easier — MCQ format |
| **KCSA** (Kubernetes and Cloud Native Security Associate) | Cloud native security basics | Easier — MCQ format |
| **CKA** (Certified Kubernetes Administrator) | Cluster administration | Easier — already a prerequisite |
| **CKAD** (Certified Kubernetes Application Developer) | App development on K8s | Easier — different focus |

### Maintaining Your Certification

- CKS is valid for **2 years**
- Renewal requires retaking the exam (at a discounted rate)
- Stay current with Kubernetes releases and security best practices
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
□ Mental models reviewed (CIS, audit, encryption, Falco, Trivy, PSA)
□ Tool commands memorized (Falco rule syntax, Trivy flags, kube-bench)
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

### First 30 Seconds of Exam
```
□ Set up aliases
□ Set up vim
□ Verify kubectl works
□ Begin Task 1
```

---

> **Remember:** You need 67% to pass. That means you can get 5-6 tasks wrong and still pass. The CKS is about **pattern recognition and execution speed**, not perfection. Don't panic if you hit a hard task — flag it and move on. The easy/medium tasks are where you win the exam.

> **Key insight from candidates:** "Killer.sh feels harder than the real exam. The real enemy is time, not trick questions. Most tasks are practical fixes with clear instructions." — DevOpsDynamo
