# KCSA Exam Day & Post-Exam Guide

Everything you need to know about the check-in process, during-exam strategy, and what happens after.

---

## Pre-Exam Day Preparation

### 1 Week Before

- [ ] **Install PSI Secure Browser** and run the system compatibility check
- [ ] **Test your webcam and microphone** — both are required throughout the exam
- [ ] **Test your internet connection** — wired is strongly recommended over WiFi
- [ ] **Complete Mock Exam 1** (file 04) under timed conditions — 60 questions, 90 minutes
- [ ] **Review weak domains** identified from Mock Exam 1
- [ ] **Memorize the tool function matrix:**
  - Falco = detection (NOT prevention)
  - Trivy = scanning (images, YAML, IaC, SBOMs)
  - kube-bench = CIS Benchmarks
  - Cosign = image signing
  - OPA/Gatekeeper = Rego policies
  - Kyverno = YAML policies + image verification
- [ ] **Memorize key frameworks:**
  - 4Cs = Defense-in-Depth
  - STRIDE = 6 threat types
  - NIST CSF = 5 functions (Identify, Protect, Detect, Respond, Recover)
  - PSS = 3 levels (Privileged, Baseline, Restricted)
  - PSA = 3 modes (enforce, audit, warn)
- [ ] **Review the API request flow:** AuthN → AuthZ → Mutating Admission → Validating Admission → etcd

### 2-3 Days Before

- [ ] **Complete Mock Exam 2** (file 05) under timed conditions
- [ ] **Review Common Mistakes** (file 07) — know the top 15 pitfalls
- [ ] **Read Probable Questions** (file 08) — study likely exam topics
- [ ] **Review Tips & Tricks** (file 06) — internalize the strategies
- [ ] **Quick-review all 6 domains** at a high level — identify any remaining gaps

### 1 Day Before

- [ ] **Verify your government photo ID** — name must match exactly what you registered with (including middle names)
- [ ] **Prepare your physical space** (see room setup below)
- [ ] **Do a final quick review** of the tool matrix and framework mnemonics
- [ ] **Get a good night's sleep** — exam performance drops significantly when tired
- [ ] **Set multiple reminders** for your exam time (allow 30 minutes buffer for check-in)

### Day Of (Before Exam)

- [ ] **Clear your desk completely** — only allowed: computer, keyboard, mouse, single monitor
- [ ] **Clear the room** — remove papers, books, phones, smart devices, extra monitors
- [ ] **Water in clear container** — only clear glass/bottle allowed (no labels)
- [ ] **Close ALL applications** on your computer
- [ ] **Disable notifications** — system, email, messaging, Slack, Teams
- [ ] **Unplug second monitors** — not just turn off, physically disconnect
- [ ] **Use the bathroom** — once the exam starts, breaks are not straightforward
- [ ] **Eat a meal** — you cannot eat during the exam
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
- All phones and tablets (put them outside the room or in a drawer)
- Additional monitors (unplug, do not just turn off)
- Headphones/earbuds (not allowed — use speakers for proctor audio)
- Smart watches or any wearable tech
- Books, binders, reference materials
- Whiteboards with writing

### Common Room Check Issues
- Proctor asks you to show all 4 walls with webcam
- Proctor asks you to show desk surface (including underneath)
- Proctor asks you to show your ears (no earbuds)
- Proctor may ask to see your phone to verify it is being put away
- Pictures on walls are generally fine

---

## PSI Secure Browser — What to Expect

### Before the Exam Starts
1. Launch PSI Secure Browser at your scheduled time
2. The browser locks down your computer — other applications are blocked
3. You will be connected with a proctor via chat (sometimes audio)
4. The proctor verifies your identity (show government ID to webcam)
5. The proctor conducts a room scan (show your surroundings)
6. Once approved, the proctor releases the exam

### Technical Requirements
- **Operating System:** Windows 10/11 or macOS 10.15+
- **Browser:** PSI Secure Browser (must be downloaded in advance)
- **Camera:** Built-in or external webcam
- **Microphone:** Required for proctor communication
- **Internet:** Stable broadband (wired recommended)
- **Display:** Single monitor only

### Common Technical Issues and Solutions
- **Browser crashes:** The exam timer pauses if the browser crashes. Relaunch and reconnect — your progress is saved.
- **Webcam not detected:** Test before exam day. Ensure no other application is using the webcam.
- **Proctor delay:** Check-in can take 15-30 minutes. Do not panic — your exam time starts when the proctor releases the exam, not at your scheduled appointment time.

---

## During the Exam

### KCSA-Specific Strategy

The KCSA is a **closed-book, multiple-choice exam** — unlike CKA/CKS, you cannot access kubernetes.io or any external resources. Everything must come from memory.

### The 90-Minute Game Plan

```mermaid
flowchart LR
    Phase1["Phase 1\nFirst Pass\n0-70 min\nAnswer all 60\nFlag uncertain"] --> Phase2["Phase 2\nReview\n70-85 min\nRevisit flagged\nquestions"]
    Phase2 --> Phase3["Phase 3\nFinal Check\n85-90 min\nVerify no blanks\nDouble-check flags"]

    style Phase1 fill:#3498db,color:#fff
    style Phase2 fill:#f39c12,color:#fff
    style Phase3 fill:#2ecc71,color:#fff
```

### Phase 1: First Pass (0-70 minutes)

**Goal:** Answer all 60 questions. Average 70 seconds per question.

- Read the question stem FIRST, form your answer, THEN read the options
- If you know the answer immediately: select it and move on (30-45 seconds)
- If you are unsure: eliminate wrong answers, select the best remaining, FLAG it (60-90 seconds)
- If you have no idea: select your best guess, FLAG it (30 seconds) — never leave blank
- **Hard rule:** Never spend more than 2 minutes on any question in Phase 1

### Phase 2: Review (70-85 minutes)

**Goal:** Revisit only flagged questions.

- Re-read flagged questions with fresh eyes
- Focus on the question qualifiers: "MOST," "BEST," "NOT," "EXCEPT"
- If you change your answer, make sure you have a strong reason — first instincts are often correct
- Do NOT review questions you answered confidently — this wastes time

### Phase 3: Final Check (85-90 minutes)

**Goal:** Ensure no questions are left blank.

- Quickly scroll through all 60 questions
- Verify every question has a selected answer
- If any are blank (accidentally skipped), select your best guess

### Pacing Checkpoints

| Time Elapsed | Questions Done | Status |
|-------------|---------------|--------|
| 15 min | 10+ | On pace |
| 30 min | 20+ | On pace |
| 45 min | 30+ | On pace |
| 60 min | 40+ | On pace |
| 70 min | 60 | First pass complete |

If you are behind: answer faster, guess more, flag more. Having all 60 answered with 20 minutes for review is better than perfectly answering 40 with 20 unanswered.

### Question Type Strategies

**"Which of the following is TRUE/FALSE"**
- Read carefully — TRUE and FALSE get swapped by nervous candidates
- If asking which is TRUE: eliminate statements you know are false
- If asking which is FALSE: identify the one incorrect statement among correct ones

**"What is the MOST effective / BEST practice"**
- Multiple answers may be partially correct
- Look for the most comprehensive, specific, or secure answer
- Answers with multiple controls (defense-in-depth) often beat single-control answers

**"By default, Kubernetes..."**
- Know what Kubernetes does OUT OF THE BOX (no configuration changes)
- Secrets: base64-encoded (not encrypted)
- Network: all traffic allowed (not denied)
- Service account tokens: mounted (automountServiceAccountToken is true by default)

**Scenario-based questions**
- Read the entire scenario before looking at answers
- Identify: what is the security concern, what domain does it fall under
- Map to the correct tool or framework

---

## Post-Exam

### Receiving Your Score

- **When:** Results are typically available within **24 hours** of completing the exam
- **Where:** You receive an email notification. Your score is available in your Linux Foundation training portal
- **What you see:** Pass/Fail status and your percentage score
- **Domain breakdown:** You may see a breakdown showing your performance per domain, which helps identify areas for improvement if you need to retake

### If You Passed

Congratulations. Here is what happens next:

1. **Certificate:** A digital certificate and badge are issued via Credly within a few days
2. **Verify:** Your certification can be verified by employers at the Linux Foundation Certification Verification page
3. **Validity:** Your KCSA certification is valid for **2 years** from the date you pass
4. **LinkedIn:** Add the Credly badge to your LinkedIn profile
5. **Next Steps:** Consider your next certification (see path below)

### If You Did Not Pass

Do not be discouraged — many candidates pass on their second attempt.

1. **Free Retake:** Your exam purchase includes **1 free retake** (must be used within 1 year of purchase)
2. **Review Results:** Check your domain-level breakdown to identify weak areas
3. **Study Plan:**
   - Focus study on your weakest domains
   - Re-read the relevant sections of file 01 (Exam Topics Deep Dive)
   - Retake the mock exams (files 04-05) after additional study
   - Review Common Mistakes (file 07) — many failures come from the same mistakes
4. **Timing:** Schedule your retake 2-4 weeks after your first attempt — enough time to study weak areas but not so long that you lose momentum
5. **Additional Retakes:** If you have used your free retake, you must purchase a new exam attempt ($250)

### Certification Renewal

- **Validity Period:** 2 years from the date of passing
- **Renewal Process:** Take the current version of the KCSA exam before your certification expires
- **Cost:** Standard exam fee ($250) for renewal
- **Changes:** The exam content is updated periodically — study the current curriculum when renewing

---

## Certification Path After KCSA

```mermaid
flowchart TD
    KCSA["KCSA\n(You are here)\nSecurity Associate\nMCQ | 90 min"]
    CKS["CKS\nSecurity Specialist\nHands-on | 2 hrs\n(requires CKA)"]
    CKA["CKA\nAdministrator\nHands-on | 2 hrs"]
    CKAD["CKAD\nApp Developer\nHands-on | 2 hrs"]
    KCNA["KCNA\nCloud Native Associate\nMCQ | 90 min"]
    Kubestronaut["Kubestronaut\n(all 5 certs)"]

    KCSA -->|"security depth"| CKS
    KCSA -.->|"need CKA first"| CKA
    CKA -->|"prerequisite"| CKS
    CKA --> CKAD
    KCNA --> KCSA

    KCNA --> Kubestronaut
    KCSA --> Kubestronaut
    CKA --> Kubestronaut
    CKAD --> Kubestronaut
    CKS --> Kubestronaut

    style KCSA fill:#f39c12,color:#fff,stroke-width:3px
    style CKS fill:#e74c3c,color:#fff
    style CKA fill:#9b59b6,color:#fff
    style CKAD fill:#3498db,color:#fff
    style KCNA fill:#1abc9c,color:#fff
    style Kubestronaut fill:#2ecc71,color:#fff,stroke-width:3px
```

### Recommended Next Steps

**If your goal is Kubernetes security depth:**

| Step | Certification | Why |
|------|--------------|-----|
| 1 | **CKA** (if not already passed) | Required prerequisite for CKS |
| 2 | **CKS** | The KCSA gives you the conceptual foundation; CKS tests hands-on implementation |

**If your goal is Kubestronaut:**

| Step | Certification | Difficulty |
|------|--------------|-----------|
| 1 | KCNA | Easy (if KCSA is done) |
| 2 | CKA | Moderate-Hard |
| 3 | CKAD | Moderate |
| 4 | CKS | Hard (requires CKA) |

> **Note:** All five certifications must be active simultaneously for Kubestronaut status. Plan your exam schedule so none expire before you complete all five.

### KCSA to CKS Transition

The KCSA and CKS share many topic areas, but the format is completely different:

| Aspect | KCSA | CKS |
|--------|------|-----|
| Format | ~60 MCQ (closed book) | 15-20 CLI tasks (open book — kubernetes.io) |
| Tests | Conceptual understanding | Hands-on implementation |
| Duration | 90 minutes | 2 hours |
| Passing | 75% | 67% |
| Prerequisite | None | CKA |

**Shared topics:** RBAC, Pod Security Standards, Network Policies, Falco, Trivy, CIS Benchmarks, supply chain security, admission controllers, etcd encryption, API server hardening.

**CKS adds:** AppArmor profiles, seccomp profiles, Cilium hands-on, static pod manifest editing, live cluster troubleshooting, incident response scenarios.

**Study advantage:** If you passed KCSA, you already have the conceptual foundation for CKS. Your CKS study can focus on tool proficiency (writing YAML, editing configs, running CLI commands) rather than learning concepts from scratch.

---

## Frequently Asked Questions

### Exam Logistics

**Q: Can I use a virtual machine for the exam?**
A: No. The PSI Secure Browser detects and blocks virtual machines. You must use a physical computer.

**Q: Can I use an external monitor?**
A: You can use ONE external monitor, but your laptop lid must be closed (or you must use only the external). You cannot use two screens. Additional monitors must be physically unplugged.

**Q: What if my internet disconnects during the exam?**
A: Your progress is saved. Reconnect and relaunch the PSI Secure Browser. Contact PSI support if you cannot reconnect. The timer may pause during a disconnect.

**Q: Can I take bathroom breaks?**
A: Technically yes, but it is complicated. You must inform the proctor, and the timer does not stop. It is best to use the bathroom before the exam starts.

**Q: Can I use scratch paper?**
A: No physical scratch paper or whiteboards. Some PSI exams provide a digital notepad within the browser — check your exam interface.

### Exam Content

**Q: Is the KCSA harder than KCNA?**
A: Yes, moderately. KCNA tests general Kubernetes knowledge. KCSA goes deeper into security concepts, threat modeling, and security tooling. If you passed KCNA, expect to study 2-4 weeks for KCSA.

**Q: Do I need to know how to write YAML for the KCSA?**
A: You need to READ and UNDERSTAND YAML (e.g., recognize a NetworkPolicy, SecurityContext, or RBAC configuration in YAML), but you do not need to WRITE YAML from scratch. This is MCQ, not hands-on.

**Q: Are questions reused between attempts?**
A: The question pool is large, and questions rotate. You may see some similar questions on a retake, but the exam is not identical.

**Q: How often does the exam content update?**
A: The CNCF updates the KCSA curriculum periodically. Check the official curriculum on the CNCF GitHub repository for the latest version before studying.

---

> **Bottom Line:** The KCSA is a closed-book MCQ exam with a 75% passing threshold. Your success depends on conceptual understanding and pattern recognition — not memorizing CLI commands. Arrive well-rested, with your room prepared and distractions eliminated. Use the first pass to answer everything (flag uncertain ones), then use review time strategically. If you have completed the mock exams in this guide and scored 75%+, you are ready.
