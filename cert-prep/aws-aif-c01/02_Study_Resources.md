# AIF-C01 Study Resources

A curated collection of courses, hands-on labs, practice exams, and community resources for AWS Certified AI Practitioner preparation.

---

## Official AWS Resources

These are the most authoritative and should be your starting point.

| Resource | Cost | Time | Notes |
|----------|------|------|-------|
| **AWS Skill Builder — AI Practitioner Essentials** | Free | 4-5 hrs | Official digital course covering all exam domains. Start here. Available at explore.skillbuilder.aws |
| **AWS Skill Builder — Exam Prep Standard Course (AIF-C01)** | Free | 3-4 hrs | Domain-by-domain review with practice questions. Highly targeted to the exam. |
| **AWS Skill Builder — Exam Prep Enhanced Course (AIF-C01)** | $29/month (Skill Builder subscription) | 5-6 hrs | Includes additional practice questions, flashcards, and a full practice exam |
| **Official Practice Question Set (AIF-C01)** | Free (20 questions) | 30 min | 20 official questions from AWS. Available on Skill Builder. Take this early to calibrate difficulty. |
| **Official Practice Exam (AIF-C01)** | $29/month (Skill Builder subscription) | 90 min | Full-length 65-question practice exam. Closest to the real exam in style and difficulty. |
| **AWS Certified AI Practitioner Exam Guide** | Free (PDF) | 30 min | The official exam guide with domain objectives, task statements, and in-scope services. Download from the certification page. Read this first. |
| **AWS Well-Architected Framework — ML Lens** | Free (Whitepaper) | 2-3 hrs | Best practices for ML workloads on AWS. Covers architecture, security, and operations. |
| **AWS Generative AI Use Cases Whitepaper** | Free | 1-2 hrs | Overview of GenAI use cases on AWS. Good for Domain 2 and 3. |

> **Top Pick:** The free **AI Practitioner Essentials** course + the free **Exam Prep Standard Course** + the free **20-question practice set** gives you solid coverage without spending anything beyond the $75 exam fee.

---

## Udemy Courses

Udemy courses go on sale frequently ($12-$18). Never pay full price — wait for a sale or use an incognito browser to get the discounted price.

| Course | Instructor | Regular/Sale Price | Time | Quality | Notes |
|--------|-----------|-------------------|------|---------|-------|
| **AWS Certified AI Practitioner (AIF-C01)** | Stephane Maarek | ~$90 / ~$15 sale | 10-12 hrs | Excellent | Maarek is the gold standard for AWS cert courses. Clear explanations, well-structured, updated regularly. Includes practice questions. **Best overall paid course.** |
| **AWS Certified AI Practitioner — Practice Exams** | Stephane Maarek | ~$40 / ~$13 sale | N/A | Excellent | 3 full practice exams (195 questions). Detailed explanations for every answer. Pair with his course. |
| **AWS Certified AI Practitioner (AIF-C01) Complete Course** | Neal Davis (Digital Cloud Training) | ~$85 / ~$15 sale | 8-10 hrs | Very Good | Thorough coverage, good diagrams, includes hands-on demos. Neal Davis produces consistently solid AWS content. |
| **AWS Certified AI Practitioner Practice Exams** | Tutorials Dojo (Jon Bonso) | ~$40 / ~$13 sale | N/A | Excellent | 5 practice exams (325 questions). Known for high-quality, exam-realistic questions with thorough explanations. Tutorials Dojo is the most trusted practice exam provider in the AWS cert community. |
| **AWS Certified AI Practitioner (AIF-C01) Exam Prep** | Tutorials Dojo (Jon Bonso) | ~$85 / ~$15 sale | 8-10 hrs | Very Good | Video course + cheat sheets + practice exams. Comprehensive package. |

> **Top Pick for Course:** Stephane Maarek's course for learning. **Top Pick for Practice Exams:** Tutorials Dojo practice exams for testing. Buy both on sale (~$28 total).

---

## Other Learning Platforms

| Platform | Resource | Cost | Time | Quality | Notes |
|----------|----------|------|------|---------|-------|
| **A Cloud Guru** (Pluralsight) | AIF-C01 Course | Subscription (~$35/month or ~$299/year) | 6-8 hrs | Good | Solid content with hands-on labs. ACG is strong for AWS certs. Worth it if you already have a subscription. |
| **Coursera** | AWS ML Foundations (various) | Free audit / $49/month for cert | 15-20 hrs | Good | More academic and broader than exam-specific. Good for building deep understanding. Not targeted to AIF-C01 specifically. |
| **Codecademy** | Learn AI on AWS | $35/month (Pro) | 5-8 hrs | Moderate | Interactive coding-based approach. More hands-on than video courses. Good for learners who prefer coding over reading. Less exam-specific. |
| **LinkedIn Learning** | AWS AI/ML Courses | Subscription (~$30/month) | Varies | Moderate | General AWS AI coverage. Not specifically targeted to AIF-C01. Useful if you already have a subscription through work. |
| **Cloud Academy** | AIF-C01 Learning Path | Subscription (~$39/month) | 8-12 hrs | Good | Structured learning paths with quizzes. Good lab environment. |
| **YouTube (FreeCodeCamp)** | AWS AI Practitioner Full Course | Free | 6-10 hrs | Moderate-Good | Free full-length courses uploaded by community educators. Quality varies. Search for "AIF-C01" on FreeCodeCamp's channel. |
| **YouTube (Andrew Brown / ExamPro)** | AIF-C01 Full Course | Free | 8-12 hrs | Good | Andrew Brown publishes full-length AWS cert courses for free. Comprehensive and regularly updated. |

> **Best Free Path:** Andrew Brown's YouTube course + AWS Skill Builder free courses + Tutorials Dojo sample questions. Total cost: $0 (excluding exam fee).

---

## Hands-On Labs and Practice Environments

### AWS Free Tier and Hands-On

| Resource | Cost | What You Do | Domain Coverage |
|----------|------|-------------|-----------------|
| **PartyRock (partyrock.aws)** | Free (no AWS account needed) | Build GenAI apps with a visual builder. Experiment with prompts, model parameters, and app design. | Domains 2, 3 |
| **Amazon Bedrock (Free Tier)** | Free tier includes limited model invocations for first 2 months | Invoke foundation models, set up Knowledge Bases, configure Guardrails, test prompt engineering. | Domains 2, 3, 4, 5 |
| **Amazon SageMaker Studio Lab** | Free (no AWS account needed) | Jupyter notebooks for ML experiments. 12 hrs CPU / 4 hrs GPU per session. | Domain 1 |
| **Amazon SageMaker Free Tier** | 250 hrs/month of ml.t3.medium notebook instance for first 2 months | Explore SageMaker features: Data Wrangler, Clarify, Model Cards. | Domains 1, 4 |
| **AWS Comprehend (Free Tier)** | 50K units/month for first 12 months | Run sentiment analysis, entity detection, and PII detection on sample text. | Domain 1 |
| **Amazon Rekognition (Free Tier)** | 5K images/month for first 12 months | Test image analysis, content moderation, facial detection. | Domain 1 |
| **Amazon Textract (Free Tier)** | 1K pages/month for first 3 months | Extract text and data from sample documents. | Domain 1 |

### Recommended Hands-On Exercises

1. **PartyRock** (30 min): Build a simple GenAI app. Experiment with different prompts and system instructions. See how temperature affects outputs. This gives intuition for Domains 2 and 3.

2. **Bedrock Console** (1 hr): Go to the Bedrock playground. Try different models (Claude, Titan, Llama). Compare outputs for the same prompt. Test Knowledge Bases with a small S3 document set. Configure Guardrails.

3. **Comprehend Console** (30 min): Paste sample text and run sentiment analysis, entity detection, and PII detection. Understand what pre-built AI services look like in practice.

4. **SageMaker Clarify** (1 hr): Run the Clarify example notebook to see bias detection and SHAP feature attribution in action.

> **Note:** Hands-on experience is not strictly required to pass this exam (it is a knowledge-based exam, not performance-based). However, 1-2 hours in the Bedrock console will make GenAI questions much more intuitive.

---

## Practice Exam Platforms

Practice exams are the single highest-ROI study activity for this exam. Do as many as possible.

| Platform | Question Count | Cost | Quality | Notes |
|----------|---------------|------|---------|-------|
| **Tutorials Dojo** | 325 questions (5 exams) | ~$13 on Udemy sale | Excellent | Best practice exams for AWS certifications. Realistic difficulty, thorough explanations. Every incorrect answer is explained. **Top recommendation.** |
| **Stephane Maarek Practice Exams** | 195 questions (3 exams) | ~$13 on Udemy sale | Excellent | Matches his course perfectly. Great if you took his course. Slightly easier than Tutorials Dojo. |
| **AWS Official Practice Exam** | 65 questions | $29/month (Skill Builder sub) | Excellent | Closest to the real exam. Use as your final readiness check. |
| **AWS Official Practice Question Set** | 20 questions | Free | Excellent | Free calibration tool. Take this first to gauge the difficulty level. |
| **SkillCertPro** | 300+ questions | ~$20 | Good | Decent question bank with explanations. Good for additional volume after finishing Tutorials Dojo. |
| **ExamTopics** | Community-contributed | Free (basic) / $30 (premium) | Mixed | Large question bank but quality is inconsistent. Community-voted answers are sometimes wrong. Use only as a supplement, never as primary source. Verify answers independently. |
| **Digital Cloud Training Practice Exams** | 200+ questions | ~$15 on sale | Very Good | From Neal Davis. Good quality, well-explained. Pairs with his course. |
| **Whizlabs** | 200+ questions | ~$15 | Moderate-Good | Adequate question bank. Explanations are shorter than Tutorials Dojo. Fine as supplemental practice. |

### Practice Exam Strategy

1. **Calibration** (Week 1): Take the free AWS 20-question practice set. Score yourself. Identify weak domains.
2. **Learning phase** (While studying): After finishing each domain, take a domain-specific quiz (Tutorials Dojo and Maarek organize questions by domain).
3. **Full practice exams** (Final 1-2 weeks): Take full 65-question exams under timed conditions (90 minutes). Aim for 80%+ before scheduling the real exam.
4. **Review wrong answers thoroughly**: The learning happens in the review, not in the taking. For each wrong answer, understand WHY the correct answer is right AND why your choice was wrong.
5. **Final readiness check**: Take the AWS Official Practice Exam (if you have Skill Builder subscription) as your last practice 2-3 days before the exam.

> **Target Score:** Aim to consistently score 80%+ on practice exams before taking the real exam. The passing score is 700/1000, but practice exams may differ slightly in difficulty calibration.

---

## Books

| Book | Author | Cost | Notes |
|------|--------|------|-------|
| **AWS Certified AI Practitioner Study Guide (AIF-C01)** | Sybex/Wiley | ~$35-45 | Comprehensive coverage of all domains. Good reference material. Includes practice questions. Sybex study guides are well-respected for AWS certs. |
| **Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow** | Aurelien Geron | ~$55 | Overkill for this exam but excellent if you want deep ML understanding. Not AIF-C01 specific. |
| **Generative AI on AWS** | O'Reilly | ~$40-50 | Covers Bedrock, SageMaker, and GenAI on AWS. Good for Domains 2 and 3. More practical than exam-focused. |

> **Note:** Books are optional for this exam. The video courses and practice exams are more efficient for exam preparation. Books are better for building lasting knowledge.

---

## Community Resources

### Reddit and Forums

| Resource | URL | Value |
|----------|-----|-------|
| **r/AWSCertifications** | reddit.com/r/AWSCertifications | Best community for AWS cert prep. Search for "AIF-C01" to find candidate experience reports, study plans, and resource recommendations. Post your own questions. |
| **AWS re:Post** | repost.aws | Official AWS community forum. Good for technical questions about specific AWS services. Less exam-focused, more practical. |
| **Discord — AWS Certification Study Group** | Various Discord servers (search "AWS certification") | Real-time help, study groups, and resource sharing. Good for accountability. |
| **Tutorials Dojo Community** | tutorialsdojo.com/forums | Q&A for Tutorials Dojo practice exams. Useful for understanding tricky questions. |
| **r/MachineLearning** | reddit.com/r/MachineLearning | For deeper ML understanding. Not exam-specific but helpful for Domain 1 foundations. |

### Candidate Experience Reports

Reading pass/fail reports from other candidates is extremely valuable. Search for:
- "AIF-C01 passed" on r/AWSCertifications
- "AWS AI Practitioner exam experience" on Medium and dev.to
- Focus on reports from the last 6 months (exam content evolves)

**What to look for in experience reports:**
- Which resources they used and found most helpful
- Which domains they found hardest
- Topics they were surprised to see on the exam
- Time management tips
- Specific services they were heavily tested on

### AWS Blogs and Whitepapers

| Resource | URL | Relevance |
|----------|-----|-----------|
| **AWS Machine Learning Blog** | aws.amazon.com/blogs/machine-learning/ | Service updates, use cases, best practices. Good for staying current. |
| **Amazon Bedrock User Guide** | docs.aws.amazon.com/bedrock/ | Official documentation. Skim the key features: Knowledge Bases, Agents, Guardrails, Fine-tuning. |
| **Amazon SageMaker Documentation** | docs.aws.amazon.com/sagemaker/ | Focus on Clarify, Model Cards, Model Monitor, JumpStart sections. |
| **AWS Responsible AI resources** | aws.amazon.com/ai/responsible-ai/ | Covers AWS's approach to responsible AI. Good for Domain 4. |
| **AWS Security Best Practices Whitepaper** | Available on AWS whitepapers page | General security principles applied to AI. Good for Domain 5. |

---

## Free vs Paid Summary

| Need | Free Option | Paid Option | Recommendation |
|------|-------------|-------------|----------------|
| **Core learning** | AWS Skill Builder free courses, YouTube (Andrew Brown / ExamPro) | Stephane Maarek Udemy course (~$15 sale) | Free is sufficient; paid is better structured |
| **GenAI hands-on** | PartyRock, Bedrock Free Tier | A Cloud Guru labs (~$35/month) | PartyRock + Bedrock free tier is enough |
| **Practice exams** | AWS 20-question set (free), ExamTopics (free tier) | Tutorials Dojo (~$13 sale), Maarek practice exams (~$13 sale) | **Buy Tutorials Dojo** — highest ROI purchase |
| **Official practice exam** | AWS 20-question set (free) | AWS Official Practice Exam ($29/month Skill Builder) | Nice to have, not essential |
| **Reference material** | AWS documentation, exam guide PDF | Sybex study guide (~$40) | AWS docs are free and comprehensive |
| **Community support** | Reddit, Discord, re:Post | KodeKloud community, Tutorials Dojo forums | Free options are excellent |

### Minimum Viable Study Budget

| Item | Cost |
|------|------|
| Exam fee | $75 |
| Tutorials Dojo practice exams (Udemy sale) | $13 |
| **Total** | **$88** |

### Recommended Study Budget

| Item | Cost |
|------|------|
| Exam fee | $75 |
| Stephane Maarek course (Udemy sale) | $15 |
| Tutorials Dojo practice exams (Udemy sale) | $13 |
| Stephane Maarek practice exams (Udemy sale) | $13 |
| **Total** | **$116** |

---

## Recommended Study Order

```mermaid
flowchart TD
    Start{"Your AI/ML\nExperience?"} -->|None| N1["1. AWS AI Practitioner\nEssentials (free)\n(5 hrs)"]
    Start -->|Some| S1["1. Skim Exam Guide +\nExam Prep Standard (free)\n(3 hrs)"]
    Start -->|Experienced| X1["1. Read Exam Guide +\nTake 20-question set\n(1 hr)"]

    N1 --> N2["2. Maarek or Davis\nUdemy Course\n(10 hrs)"]
    N2 --> Common

    S1 --> S2["2. Maarek Course\nor Deep Dive doc\n(8 hrs)"]
    S2 --> Common

    X1 --> X2["2. Deep Dive doc\n+ PartyRock hands-on\n(3 hrs)"]
    X2 --> Practice

    Common["3. Hands-On:\nPartyRock + Bedrock\nConsole (2 hrs)"] --> Practice

    Practice["4. Practice Exams:\nTutorials Dojo\n(10 hrs)"] --> Review

    Review["5. Review Weak\nAreas + Retake\n(5 hrs)"] --> Exam(("EXAM"))

    style Start fill:#9b59b6,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
    style N1 fill:#3498db,color:#fff
    style S1 fill:#f39c12,color:#fff
    style X1 fill:#e74c3c,color:#fff
```

### If You Have No AI/ML Background (4-6 weeks)

1. **Week 1**: AWS Skill Builder — AI Practitioner Essentials (free, 5 hrs)
2. **Week 2-3**: Stephane Maarek or Neal Davis Udemy course (10-12 hrs)
3. **Week 3**: PartyRock playground + Bedrock console exploration (2 hrs)
4. **Week 4**: Read `01_Exam_Topics_Deep_Dive.md` from this guide. Fill gaps.
5. **Week 4-5**: Tutorials Dojo practice exams. Review all wrong answers. (10 hrs)
6. **Week 5-6**: Retake weak-area practice questions. Take official 20-question set as final check.

### If You Have Some AI/ML or AWS Experience (2-4 weeks)

1. **Day 1**: Read the official exam guide PDF. Take the free 20-question practice set. Score yourself.
2. **Week 1**: AWS Exam Prep Standard Course (free, 3 hrs) + Maarek Udemy course at 1.5x speed (6 hrs)
3. **Week 2**: `01_Exam_Topics_Deep_Dive.md` from this guide. PartyRock hands-on. Bedrock console.
4. **Week 2-3**: Tutorials Dojo practice exams (full exams, timed). Review all wrong answers.
5. **Week 3-4**: Retake weak domains. Final practice exam 2-3 days before exam.

### If You Work with AI/ML on AWS Daily (1-2 weeks)

1. **Day 1**: Read the official exam guide. Take the free 20-question practice set + one Tutorials Dojo practice exam. Score yourself.
2. **Day 2-4**: Read `01_Exam_Topics_Deep_Dive.md`. Focus on gaps (likely Domain 4 Responsible AI and Domain 5 Governance — these catch experienced practitioners off guard).
3. **Day 5-7**: Remaining Tutorials Dojo practice exams. Drill weak areas.
4. **Day 8-10**: Final review. Take one more full practice exam. Score 80%+ = ready.

---

## Quick Reference: Resource by Domain

| Domain | Best Resources |
|--------|---------------|
| **Domain 1: AI/ML Fundamentals** | AWS Skill Builder Essentials, Maarek course (ML section), Comprehend/Rekognition hands-on |
| **Domain 2: Generative AI** | Maarek course (GenAI section), PartyRock, Bedrock console, AWS GenAI whitepaper |
| **Domain 3: Foundation Models** | Bedrock documentation, PartyRock (prompt engineering), Maarek course, `01_Exam_Topics_Deep_Dive.md` |
| **Domain 4: Responsible AI** | AWS Responsible AI page, SageMaker Clarify docs, Bedrock Guardrails docs, `01_Exam_Topics_Deep_Dive.md` |
| **Domain 5: Security/Compliance** | AWS Shared Responsibility Model, CloudTrail/IAM docs, AWS Artifact, `01_Exam_Topics_Deep_Dive.md` |
