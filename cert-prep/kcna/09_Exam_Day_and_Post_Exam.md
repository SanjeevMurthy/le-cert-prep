# KCNA Exam Day and Post-Exam Guide

Everything you need to know about the day of the exam, what to do during the test, and what comes after.

---

## Exam Day Checklist

### System Requirements (Verify 48 Hours Before)

The KCNA is delivered online via the **PSI Secure Browser.** Install and test it BEFORE exam day.

| Requirement | Details |
|---|---|
| **Operating System** | Windows 10/11 or macOS 10.15+ (Catalina or later). Linux is NOT supported. |
| **Browser** | PSI Secure Browser (downloaded from the PSI portal — not a regular browser) |
| **Internet** | Stable connection, minimum 2 Mbps upload and download. Wired Ethernet is strongly recommended over WiFi. |
| **Webcam** | Built-in or external USB webcam. Must be functional and movable to show your workspace. |
| **Microphone** | Required for proctor communication. Built-in is fine. |
| **Display** | Single monitor only. Dual monitors are NOT allowed. If you have a dual-monitor setup, disconnect the second monitor. |
| **Admin access** | You may need to close background applications. Ensure you can do this without IT restrictions. |

**Action items 48 hours before:**
1. Download and install PSI Secure Browser from your exam portal.
2. Run the PSI system check to verify webcam, microphone, and internet.
3. Close and disable any VPN, antivirus, or firewall that might interfere (re-enable after the exam).
4. Restart your computer to clear any background processes.
5. If using a work laptop, ensure it does not have restrictive policies that prevent PSI from running.

### Identification Requirements

You need **one valid government-issued photo ID** with the following:
- Your photo
- Your full name (must match the name on your Linux Foundation account EXACTLY)
- Not expired

Accepted IDs: Passport, driver's license, national identity card, military ID.

**Common issue:** If your name on the Linux Foundation account has a typo or differs from your ID (e.g., middle name included on one but not the other), update your Linux Foundation account BEFORE exam day. Mismatched names can result in being turned away from the exam.

### Workspace Environment

The proctor will ask you to show your workspace via webcam. Requirements:

| Rule | Detail |
|---|---|
| **Clear desk** | Only your computer, keyboard, mouse, and one blank piece of scratch paper (or whiteboard). Remove everything else — books, phones, papers, water bottles, sticky notes. |
| **Clear walls** | No posters, whiteboards with writing, or notes visible behind you. |
| **Room** | Private room with a closed door. No other people allowed in the room during the exam. |
| **Noise** | Quiet environment. No TV, music, or audible distractions. |
| **Phone** | Must be out of reach. Proctor may ask you to place it across the room or in a drawer. |
| **Earphones/earbuds** | NOT allowed. |
| **Watches** | Smart watches are NOT allowed. Remove them. |

**Pro tip:** Do a practice room scan before the exam. Sit at your desk, use your phone camera to simulate what the proctor will see. Remove anything that could raise questions.

### Morning of the Exam

**2 hours before:**
- Eat a proper meal. Low blood sugar impairs concentration.
- Review the last-minute cramming guide in `06_Tips_and_Tricks.md` (30-45 minutes).
- Do NOT try to learn new material. Review only what you have already studied.

**30 minutes before:**
- Close ALL applications on your computer except PSI Secure Browser.
- Disable notifications (macOS: Focus mode / Windows: Focus assist).
- Use the bathroom. You do NOT get breaks during the 90-minute exam.
- Have your ID ready at your desk.
- Log into the PSI portal and check in. You can check in up to 30 minutes early.

**15 minutes before:**
- The check-in process begins. The proctor will verify your ID, ask you to show your workspace, and confirm system readiness.
- This process takes 5-15 minutes. Be patient and follow instructions.

---

## During the Exam

### Mindset
- You have studied. You are prepared. The goal now is execution, not learning.
- If you encounter a question you do not know, that is normal. No one gets all 60 right. You need 45 correct (75%).
- Stay calm. Anxiety wastes time and impairs recall.

### Pacing (Revisited)
| Phase | Time | Questions |
|---|---|---|
| First pass | 0-65 min | All 60 questions. Answer every one. Flag uncertain ones. |
| Review | 65-85 min | Return to flagged questions. Reconsider with fresh eyes. |
| Final check | 85-90 min | Ensure all questions are answered. Submit. |

### Handling Uncertainty
- **If two answers seem equally correct:** Look for the more specific answer. Broad/vague answers are usually wrong. Also check if one answer contains an inaccuracy even if it is mostly right.
- **If you have no idea:** Eliminate what you can and guess. There is no penalty for wrong answers. NEVER leave a question blank.
- **If a question seems too easy:** It probably IS that easy. Do not overthink it. Simple questions exist because the exam must include easy questions as part of the difficulty distribution.
- **If a question uses terminology you have never seen:** It might be a distractor option. Focus on what you DO know and eliminate accordingly.

### Things You Cannot Do
- Open any other application or browser tab.
- Talk to anyone (except the proctor via the chat interface).
- Leave your seat (if you need a break, notify the proctor — but the timer does NOT pause).
- Use scratch paper beyond what was approved during check-in.
- Read questions aloud.
- Cover your face or look away from the screen for extended periods.

### Proctor Communication
- If you have a technical issue (screen freeze, browser crash), contact the proctor immediately via the chat interface.
- If the proctor messages you (e.g., to show your workspace again), comply promptly. Non-compliance can result in exam termination.
- Proctors are neutral. They cannot help with exam content but can assist with technical issues.

---

## Post-Exam

### Immediately After Submission
- The exam result is displayed immediately upon submission: **PASS or FAIL** with your score.
- Take a screenshot or note your score breakdown by domain. This information is valuable for identifying weak areas if you need to retake.
- The detailed score report is emailed to you within 24 hours.

### If You Passed

**Congratulations.** Here is what happens next:

1. **Certificate and badge:** Your digital certificate and Credly badge are issued within 24-48 hours. You will receive an email from Credly to claim your badge.

2. **Adding to LinkedIn:**
   - Go to your LinkedIn profile -> Add section -> Licenses & Certifications.
   - **Name:** Kubernetes and Cloud Native Associate (KCNA)
   - **Issuing organization:** The Linux Foundation
   - **Issue date:** Your exam date
   - **Expiration date:** 2 years from your exam date
   - **Credential ID:** From your certificate
   - **Credential URL:** Your Credly badge URL
   - Also share your Credly badge directly to LinkedIn for a post announcement.

3. **Adding to resume:**
   - List under Certifications: "KCNA — Kubernetes and Cloud Native Associate, CNCF/Linux Foundation, [Year]"
   - If space allows, add a brief description: "Validates foundational knowledge of Kubernetes, container orchestration, cloud native architecture, and application delivery."

4. **Next certifications to consider:**

| Certification | Level | Focus | Prerequisite | Recommended After KCNA? |
|---|---|---|---|---|
| **CKA** (Certified Kubernetes Administrator) | Intermediate | Cluster administration, troubleshooting, security | None (but KCNA knowledge is a strong foundation) | Yes — the natural next step |
| **CKAD** (Certified Kubernetes Application Developer) | Intermediate | Application development, deployment, debugging on Kubernetes | None | Yes — if your role is development-focused |
| **CKS** (Certified Kubernetes Security Specialist) | Advanced | Kubernetes security, supply chain, runtime, cluster hardening | CKA (required) | After passing CKA |
| **KCSA** (Kubernetes and Cloud Native Security Associate) | Entry-level | Cloud native security concepts | None | Optional — parallel to KCNA but security-focused |

**Recommended path:**
- Developer track: KCNA -> CKAD -> CKA -> CKS
- Operations track: KCNA -> CKA -> CKS -> CKAD
- Full Kubestronaut: All five (KCNA + KCSA + CKA + CKAD + CKS)

### If You Failed

**Do not panic.** This is a learning opportunity, not a judgment.

1. **Free retake:** Your exam purchase includes one free retake. You can schedule it as soon as you are ready (no mandatory waiting period, though the Linux Foundation may impose a 24-hour minimum).

2. **Analyze your score report:**
   - Note your percentage in each domain.
   - If you scored below 60% in any domain, that domain needs focused study.
   - If you scored 70-74% overall, you are close. Targeted review of your weakest domain may be enough.

3. **Adjust your study plan:**

| Your Score | Recommended Action |
|---|---|
| 70-74% | Review your weakest domain. Retake practice questions for that domain. Retake in 1-2 weeks. |
| 60-69% | Review your two weakest domains thoroughly. Take Mock Exam 2 as a diagnostic. Retake in 2-3 weeks. |
| Below 60% | Go through `01_Exam_Topics_Deep_Dive.md` again for all domains. Consider taking a structured course. Retake in 3-4 weeks. |

4. **Common reasons for failing (and fixes):**
   - **Did not study Domain 4:** It is only 12% but losing all 7 questions drops your score significantly. Fix: Spend 2-3 hours on CNCF landscape, observability, 12-factor, service mesh.
   - **Rushed through questions:** Misread "NOT" questions or picked answers too quickly. Fix: Practice reading questions deliberately. Use the full 90 minutes.
   - **Studied outdated material:** Answers reflected old Kubernetes versions (Docker as runtime, Tiller in Helm). Fix: Use current resources. Check the curriculum version.
   - **Conceptual gaps in K8s architecture:** Could not trace the flow from kubectl to running container. Fix: Hands-on practice with minikube. Deploy, scale, update, and observe.

5. **If your free retake also fails:** You need to purchase a new exam ($250). Before doing so, invest in a structured course (KodeKloud or Linux Foundation LFS250) and spend at least 4 weeks in focused preparation.

---

## Certification Renewal

### Validity
The KCNA certification is **valid for 2 years** from the date you pass.

### Renewal Process
- Before your certification expires, the Linux Foundation will email you a renewal reminder.
- Renewal requires passing a renewal exam (shorter than the original) or repurchasing and retaking the full exam.
- Check the Linux Foundation website for current renewal policies, as they may change.

### If You Let It Expire
- Your certification status changes to "expired" on the Linux Foundation verification portal.
- Your Credly badge will show an expiration date.
- You can retake the full exam at any time to re-certify.

### Best Practice
Set a calendar reminder for 3 months before your certification expiration date. This gives you time to schedule and prepare for renewal without rushing.

---

## Path to Kubestronaut

### What is Kubestronaut?
Kubestronaut is a recognition title awarded by the CNCF to individuals who hold ALL five Kubernetes certifications simultaneously:

1. **KCNA** — Kubernetes and Cloud Native Associate
2. **KCSA** — Kubernetes and Cloud Native Security Associate
3. **CKA** — Certified Kubernetes Administrator
4. **CKAD** — Certified Kubernetes Application Developer
5. **CKS** — Certified Kubernetes Security Specialist

### Requirements
- All five certifications must be active (not expired) at the same time.
- CKS requires CKA as a prerequisite — you cannot take CKS without passing CKA first.

### Recommended Order
1. **KCNA** (entry-level, conceptual, builds your foundation)
2. **KCSA** (entry-level, security-focused, similar format to KCNA)
3. **CKA** (intermediate, performance-based labs, required before CKS)
4. **CKAD** (intermediate, performance-based labs, application focus)
5. **CKS** (advanced, performance-based labs, security hardening)

### Timeline
- Aggressive: 6-9 months (if you have strong prior experience)
- Comfortable: 12-18 months
- Key constraint: All 5 must be valid simultaneously. Since each lasts 2 years, you have time, but plan ahead.

### Benefits of Kubestronaut
- Listed on the official CNCF Kubestronaut page.
- Recognized at KubeCon events.
- Demonstrates comprehensive Kubernetes expertise to employers.
- Exclusive Kubestronaut merchandise and community access.
- Significant career differentiation — fewer than a few thousand people worldwide hold this title.

---

## Final Words

The KCNA is an achievable certification for anyone willing to put in focused study. It validates knowledge that is genuinely useful — understanding Kubernetes architecture, container orchestration, cloud native patterns, and the CNCF ecosystem.

The knowledge you build studying for the KCNA directly transfers to CKA, CKAD, and CKS preparation. Nothing you learn here is wasted.

Go take the exam. You are ready.
