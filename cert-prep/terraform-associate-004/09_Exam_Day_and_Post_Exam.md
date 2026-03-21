# Terraform Associate 004 — Exam Day & Post-Exam Guide

Everything you need to know about the exam day process, during-exam strategy, and what happens after — specific to the HCTA0-004 exam on the Certiverse platform.

---

## Pre-Exam Day Preparation

### 1 Week Before

- [ ] **Run the Certiverse system check** at [certiverse.com](https://www.certiverse.com) — verify browser, webcam, and microphone compatibility
- [ ] **Test your internet connection** — minimum 1 Mbps upload/download; wired connection strongly recommended over WiFi
- [ ] **Verify your government-issued photo ID** — the name must match your HashiCorp certification account exactly
- [ ] **Complete Mock Exam 1** — score yourself, identify weak domains
- [ ] **Review weak domains** — focus on the specific topics you missed
- [ ] **Practice hands-on** — build and destroy infrastructure with Terraform CLI at least once per day to keep commands fresh in muscle memory

### 2 Days Before

- [ ] **Complete Mock Exam 2** — score yourself, do a final gap analysis
- [ ] **Review all wrong answers** from both mock exams — understand WHY each wrong answer is wrong
- [ ] **Verify your exam appointment** — check date, time, and timezone in your HashiCorp certification portal
- [ ] **Prepare your physical space** (see room setup below)

### Day Of (Before Exam)

- [ ] **Clear your desk completely** — only allowed: computer, keyboard, mouse, one monitor
- [ ] **Clear the room** — remove papers, books, phones, smart devices, extra monitors, whiteboards
- [ ] **Water in a clear container** — typically allowed (no labels), but check current Certiverse policies
- [ ] **Close ALL applications** on your computer
- [ ] **Disable all notifications** — system, email, Slack, messaging apps
- [ ] **Disconnect/remove second monitors** — do not just turn off; physically disconnect or cover
- [ ] **Use the bathroom** — you cannot pause the exam once it starts
- [ ] **Eat a meal** — 60 minutes is not long, but low blood sugar affects concentration
- [ ] **Log into Certiverse** 15-20 minutes before your scheduled exam time

---

## System Requirements

### Hardware

| Requirement | Minimum |
|------------|---------|
| Webcam | Required — built-in or external, must be functional |
| Microphone | Required — proctor communicates via audio/chat |
| Speaker/audio output | Required — must be able to hear proctor (headphones may not be allowed) |
| Display | Single monitor only |
| Internet | Stable broadband; wired > WiFi |

### Software

- **Supported browsers:** Check Certiverse's current system requirements page (typically Chrome or a proprietary secure browser)
- **Operating systems:** Windows 10+, macOS 10.15+, certain Linux distributions
- **Permissions:** Browser needs access to webcam, microphone, and screen sharing
- Close ALL other applications before starting — background processes can trigger warnings

### Common Pre-Exam System Issues

| Issue | Fix |
|-------|-----|
| Webcam not detected | Refresh browser, check browser permissions, try a different USB port |
| Microphone not working | Check system audio settings, grant browser permission, try restarting browser |
| "Another application detected" | Close ALL apps including system tray apps; restart browser |
| Browser compatibility error | Update browser to latest version; try Chrome if using another browser |
| Slow internet causing video lag | Switch from WiFi to wired; close other devices using bandwidth |

---

## Room Setup Requirements

### Must Have
- Clean desk with only computer equipment
- Working webcam and microphone
- Adequate lighting — proctor needs to see your face clearly
- Quiet environment — background noise can cause issues
- Closed door (proctors may require this)

### Must Remove
- All papers, notebooks, sticky notes
- All phones and tablets — put them outside the room or in a drawer
- Additional monitors — disconnect, do not just turn off
- Headphones/earbuds — typically not allowed (check current Certiverse policy)
- Smart watches or wearable tech
- Books, binders, any reference materials
- Whiteboards or cork boards with content

### Room Scan
The proctor will ask you to show your environment via webcam:
- 360-degree room scan
- Desk surface (top and underneath)
- Your ears (no hidden earbuds)
- Your ID held up to camera

---

## Check-In Process

Budget **15-20 minutes** for check-in. Log in early.

```mermaid
flowchart LR
    A["Log Into\nCertiverse"] --> B["System\nCheck"]
    B --> C["Photo ID\nVerification"]
    C --> D["Face\nPhoto"]
    D --> E["Room\nScan 360°"]
    E --> F["Proctor\nReview"]
    F --> G(("Exam\nBegins"))

    style A fill:#3498db,color:#fff
    style G fill:#2ecc71,color:#fff,stroke-width:3px
```

### Step by Step

1. **Log into Certiverse** at your scheduled time (or 15 min early)
2. **System check** — browser verifies webcam, mic, and internet
3. **Photo ID verification** — hold your government-issued ID up to webcam
4. **Face photo** — webcam captures your face for identity verification
5. **Room scan** — show the proctor your environment (desk, room, ears)
6. **Proctor review** — proctor verifies everything and grants access
7. **Exam begins** — timer starts

### ID Requirements
- Must be a government-issued photo ID (passport, driver's license, national ID)
- Name on ID must **exactly match** the name on your HashiCorp certification account
- ID must not be expired
- If names do not match, contact HashiCorp support BEFORE exam day to update your account

---

## During the Exam — Strategy

### Overview

```
Questions:     ~57
Time:          60 minutes
Pace:          ~63 seconds per question
Format:        MCQ + Multi-Select + True/False
Passing:       ~70% (~40/57)
```

### The Two-Pass Approach

**Pass 1 (0-45 minutes):**
- Work through ALL questions sequentially
- Answer everything you are confident about
- **Flag** anything you are unsure about — do NOT spend more than 90 seconds on any single question
- For multi-select questions you're unsure of, make your best guess and flag
- For True/False, always answer (50% chance even if guessing)

**Pass 2 (45-55 minutes):**
- Return to flagged questions only
- With fresh eyes, re-read the question carefully
- Use elimination: cross off wrong answers first, then choose from what remains
- If still unsure after 60 seconds, go with your gut and move on

**Final Review (55-60 minutes):**
- Use the review screen to check for unanswered questions
- Never leave a question blank — there is no penalty for guessing
- Do NOT change answers unless you are certain your original answer was wrong — first instinct is usually correct

### Question Type Strategies

**Multiple Choice (4 options):**
1. Read the question stem carefully
2. Before looking at options, think about what the answer should be
3. Scan all 4 options
4. Eliminate obviously wrong answers
5. Choose the best remaining option

**Multi-Select ("Choose 2 of 5"):**
1. Evaluate each option independently as if it were True/False
2. Identify and eliminate clearly wrong options first
3. Look for absolute language (always, never, guarantees) — usually wrong
4. Select the number of answers the question asks for — no more, no less
5. The correct answers are typically complementary, not overlapping

**True/False:**
1. Read carefully for absolute statements
2. One word can change the truth value
3. These are the fastest questions — answer quickly and move on

**Code-Heavy Questions:**
1. Read the QUESTION first (know what you're looking for)
2. Then examine the HCL code
3. Focus on the specific block or line the question targets
4. Watch for common traps: missing `toset()`, wrong nesting, incorrect references
5. Do not trace the entire code if the question only asks about one part

### Handling Uncertainty

- If you can eliminate 2 of 4 options, you have a 50% chance — answer and flag
- If you can eliminate 1 of 4 options, you have a 33% chance — still answer and flag
- Never leave a question blank
- Do not second-guess yourself excessively — changing answers without strong reason reduces scores

### Break Policy

- The HCTA0-004 is a 60-minute exam with no scheduled breaks
- If you leave for the bathroom, the timer continues
- Plan accordingly — use the bathroom before starting

### Common During-Exam Issues

| Issue | What to Do |
|-------|------------|
| Browser freezes | Wait 30 seconds; if unresponsive, contact proctor via chat |
| Lost internet | Reconnect and log back in; your progress is saved |
| Proctor message interrupts | Read and respond; they may ask about suspicious behavior |
| Question seems ambiguous | Choose the BEST answer; flag it and revisit |
| Running out of time | Stop flagging, just answer everything; any answer > no answer |

---

## Post-Exam: Reading Your Results

### Immediate Results

After submitting your exam, you receive your results **immediately** (or within minutes):
- **Pass/Fail** status
- **Score** (percentage)
- **Domain-level breakdown** — shows your performance in each of the 8 domains

### Score Report Breakdown

The score report shows something like:

| Domain | Weight | Your Score |
|--------|--------|------------|
| 1. Infrastructure as Code | 8% | Strong / Adequate / Needs Improvement |
| 2. Terraform Fundamentals | 12% | Strong / Adequate / Needs Improvement |
| 3. Core Terraform Workflow | 18% | Strong / Adequate / Needs Improvement |
| 4. Terraform Configuration | 25% | Strong / Adequate / Needs Improvement |
| 5. Terraform Modules | 12% | Strong / Adequate / Needs Improvement |
| 6. State Management | 12% | Strong / Adequate / Needs Improvement |
| 7. Maintain Infrastructure | 5% | Strong / Adequate / Needs Improvement |
| 8. HCP Terraform | 8% | Strong / Adequate / Needs Improvement |

### How to Read the Domain Breakdown
- **Strong:** You answered most questions correctly in this domain
- **Adequate:** You met the threshold but have room for improvement
- **Needs Improvement:** This domain pulled your score down

Use this breakdown whether you passed or failed. It tells you exactly where your knowledge is solid and where it is weak.

---

## If You Passed

Congratulations. Here is what to do next.

### Claiming Your Certification

1. **Credly digital badge:** You will receive an email from Credly within a few days. Accept the badge.
2. **Certification portal:** Your certification status updates in the HashiCorp certification portal.
3. **PDF certificate:** Downloadable from your certification account.

### Adding to LinkedIn

1. Go to your LinkedIn profile → **Add profile section** → **Licenses & Certifications**
2. Fill in:
   - **Name:** HashiCorp Certified: Terraform Associate (004)
   - **Issuing organization:** HashiCorp
   - **Issue date:** Your exam date
   - **Expiration date:** 2 years from issue date
   - **Credential ID:** From your Credly badge or certification portal
   - **Credential URL:** Your Credly badge URL
3. Alternatively, share directly from Credly — it can auto-populate LinkedIn.

### Adding to Your Resume

```
Certifications
- HashiCorp Certified: Terraform Associate (004) — [Month Year]
  Credential ID: [ID from Credly/HashiCorp portal]
```

### Credly Badge

Your Credly badge is a verifiable digital credential. You can:
- Share it on LinkedIn, Twitter, email
- Embed it in your email signature
- Add it to your personal website
- Employers can verify it by clicking the badge link

### What to Pursue Next

**HashiCorp Certification Path:**

```mermaid
flowchart TD
    A["Terraform Associate\n(004) ✅"] --> B["Terraform Authoring and\nOperations Professional"]
    A --> C["Vault Associate\n(003)"]
    A --> D["Consul Associate\n(003)"]

    B --> E["Staff/Principal\nInfra Engineer Roles"]
    C --> F["Security Engineering\nRoles"]
    D --> G["Platform Engineering\nRoles"]

    style A fill:#2ecc71,color:#fff,stroke-width:3px
    style B fill:#3498db,color:#fff
    style C fill:#9b59b6,color:#fff
    style D fill:#e67e22,color:#fff
```

**Recommended next certifications:**

1. **Terraform Authoring and Operations Professional** — The natural progression. Covers advanced Terraform (workspaces, Sentinel, complex modules, team workflows). Significantly harder than Associate.

2. **HashiCorp Vault Associate** — If you work with secrets management, encryption, or security. Complements Terraform knowledge well.

3. **Cloud provider certifications** — AWS Solutions Architect Associate, Azure Administrator, or GCP Cloud Engineer pair well with Terraform Associate for infrastructure roles.

4. **Kubernetes certifications (CKA/CKAD)** — If you work with containers. Terraform + Kubernetes is a powerful combination for platform engineering.

### Renewal

- **Validity period:** 2 years from the date you pass
- **Renewal:** You must retake the current version of the exam before your certification expires
- **Cost:** Same as the original exam ($70.50 + tax)
- **No continuing education credits** — renewal is exam-based only
- **Set a reminder** 3 months before expiration to start studying
- The exam may have changed (new version, new topics) by the time you renew — study the current exam objectives

---

## If You Did Not Pass

This is normal. Many candidates do not pass on the first attempt. Here is your action plan.

### Retake Policy

- **Wait period:** Typically 24 hours before you can reschedule (check HashiCorp's current retake policy)
- **Cost:** Full exam fee ($70.50 + tax) for each attempt
- **No limit** on number of attempts
- **No penalty** for previous failures — only your passing result matters

### Analyzing Your Results

1. **Review your domain-level breakdown** — identify every domain marked "Needs Improvement"
2. **Prioritize by weight:**
   - Domain 4 (Configuration, 25%) — if this is weak, it alone can cause failure
   - Domain 3 (Core Workflow, 18%) — second highest impact
   - Domains 2, 5, 6 (12% each) — significant impact
   - Domains 1, 8 (8% each) — lower but still matters
   - Domain 7 (5%) — lowest impact but easy points

3. **Map weak domains to study activities:**

| Weak Domain | Study Action |
|-------------|-------------|
| Domain 1 (IaC Concepts) | Re-read IaC fundamentals; focus on "why" not "how" |
| Domain 2 (Fundamentals) | Practice provider config, version constraints, lock file |
| Domain 3 (Core Workflow) | Run every CLI command hands-on; memorize flags |
| Domain 4 (Configuration) | Build infrastructure using variables, for_each, count, lifecycle blocks |
| Domain 5 (Modules) | Build a local module, use a registry module, practice versioning |
| Domain 6 (State) | Set up remote backend, practice state commands, use moved/removed |
| Domain 7 (Maintain) | Practice import, set TF_LOG, inspect state with CLI |
| Domain 8 (HCP Terraform) | Study HCP Terraform docs, understand workspace types and projects |

### Study Adjustments for Retake

1. **Switch to hands-on practice** if you primarily studied by reading. Build real infrastructure.
2. **Focus on the mock exam questions you got wrong** — these reveal specific knowledge gaps.
3. **Re-read wrong answer explanations** — understanding WHY wrong answers are wrong is more valuable than memorizing right answers.
4. **Time yourself** on mock exams — if time pressure caused errors, practice pacing.
5. **Give yourself 1-2 weeks** of focused study before retaking.

### Do NOT
- Retake immediately without studying — you will likely get a similar score
- Study only the topics you missed — you may forget other topics
- Skip hands-on practice — reading alone does not build the pattern recognition needed for exam questions

---

## Quick Reference: Exam Day Timeline

| Time | Action |
|------|--------|
| T-60 min | Final review of last-minute cramming guide (20 items) |
| T-30 min | Clear desk, close apps, disable notifications, bathroom |
| T-20 min | Log into Certiverse, start system check |
| T-15 min | Complete check-in process |
| T-0 | Exam begins — start Pass 1 |
| T+45 min | Start Pass 2 (flagged questions) |
| T+55 min | Final review — check for unanswered questions |
| T+60 min | Exam auto-submits (or submit manually when done) |
| T+61 min | Results displayed |

---

## Exam Day Mindset

- **You are prepared.** If you scored 70%+ on both mock exams, you have the knowledge.
- **Read carefully.** Most wrong answers come from misreading the question, not lack of knowledge.
- **Move on.** Do not spend 3 minutes on a question worth 1.75% of the exam. Flag it and return later.
- **First instinct is usually right.** Do not change answers unless you have a concrete reason.
- **No single question determines pass/fail.** You can miss 17 questions and still pass.
