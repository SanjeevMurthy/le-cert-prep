# Study Resources — HashiCorp Terraform Associate 004

A curated, ranked list of resources for preparing for the HCTA0-004 exam. Resources are organized by category with quality assessments, costs, and estimated time to complete.

---

## Official HashiCorp Resources

These should be your primary study materials. The exam is written by HashiCorp, and their documentation defines what is testable.

### 1. HashiCorp Developer Documentation (Terraform)
- **URL**: https://developer.hashicorp.com/terraform/docs
- **Cost**: Free
- **Coverage**: Complete — every testable concept is documented here
- **Quality**: Definitive reference. Dense but accurate. Not structured as a study guide.
- **Time**: 15-25 hours to read relevant sections
- **How to use**: Read the following sections cover-to-cover:
  - [Language](https://developer.hashicorp.com/terraform/language) — HCL syntax, resources, variables, modules, state, expressions, functions
  - [CLI](https://developer.hashicorp.com/terraform/cli) — all commands, environment variables, configuration files
  - [Internals](https://developer.hashicorp.com/terraform/internals) — provider architecture, state format, dependency graph
- **Exam relevance**: 10/10 — this is the source of truth

### 2. HashiCorp Terraform Tutorials (Get Started and Beyond)
- **URL**: https://developer.hashicorp.com/terraform/tutorials
- **Cost**: Free
- **Coverage**: Covers Domains 1-7 with hands-on labs. HCP Terraform tutorials cover Domain 8.
- **Quality**: Excellent. Step-by-step with explanations. Updated for current Terraform versions.
- **Time**: 20-40 hours depending on depth
- **Key tutorial paths**:
  - "Get Started" (AWS, Azure, or GCP) — 3-4 hours
  - "Configuration Language" — 5-8 hours
  - "Modules" — 3-5 hours
  - "State Management" — 3-5 hours
  - "Import" — 2 hours
  - "HCP Terraform" — 3-5 hours
- **Exam relevance**: 9/10 — closely mirrors exam objectives

### 3. Official Exam Study Guide
- **URL**: https://developer.hashicorp.com/certifications/infrastructure-automation
- **Cost**: Free
- **Coverage**: Lists all exam objectives with links to relevant documentation
- **Quality**: Essential starting point. Defines exactly what is in scope.
- **Time**: 1 hour to read; use as an ongoing checklist
- **How to use**: Print the objectives list. Check off each one as you study it. If you cannot explain an objective from memory, study it again.
- **Exam relevance**: 10/10 — this IS the exam blueprint

### 4. HashiCorp Official Practice Exam
- **URL**: Available through the certification registration portal on Certiverse
- **Cost**: Included with exam purchase (some practice exams may be separately available)
- **Coverage**: Representative sample of exam-style questions
- **Quality**: The closest you will get to real exam questions
- **Time**: 1-2 hours
- **How to use**: Take it under timed conditions. Review every wrong answer thoroughly.
- **Exam relevance**: 10/10

---

## Online Courses — Ranked by Quality

### Tier 1: Highly Recommended

#### 1. KodeKloud — Terraform Associate Certification Course
- **URL**: https://kodekloud.com
- **Cost**: ~$15-25/month subscription (includes all courses + labs)
- **Coverage**: All 8 domains, updated for 004 exam
- **Quality**: Excellent. Practical, hands-on approach. Built-in browser labs so you do not need your own cloud account. Clear explanations.
- **Time**: 15-20 hours (video) + 10-15 hours (labs)
- **Strengths**: Integrated hands-on labs, practice exams, mock tests. The labs are the differentiator.
- **Weaknesses**: Subscription model means you pay monthly.
- **Exam relevance**: 9/10
- **Verdict**: Best overall value if you want structured learning with labs included.

#### 2. Udemy — HashiCorp Certified: Terraform Associate (Bryan Krausen)
- **URL**: https://www.udemy.com/course/terraform-beginner-to-advanced/
- **Cost**: ~$15-20 (Udemy frequently runs sales; never pay full price)
- **Coverage**: All 8 domains. Bryan keeps the course updated for the latest exam version.
- **Quality**: Excellent. Bryan is a HashiCorp Ambassador and deeply knowledgeable. Clear delivery, well-structured.
- **Time**: 12-18 hours (video) + practice exams included
- **Strengths**: Comprehensive content, lifetime access, practice exam questions included, regularly updated.
- **Weaknesses**: No integrated labs — you need your own cloud account or use free tier.
- **Exam relevance**: 9/10
- **Verdict**: Best bang for the buck if you are comfortable setting up your own lab environment.

### Tier 2: Good Alternatives

#### 3. A Cloud Guru — HashiCorp Certified Terraform Associate
- **URL**: https://acloudguru.com (now part of Pluralsight)
- **Cost**: ~$35-49/month subscription (Pluralsight)
- **Coverage**: All exam domains
- **Quality**: Good. Well-produced videos, playground environments available. Content occasionally lags behind exam updates.
- **Time**: 10-15 hours (video) + labs
- **Strengths**: Cloud playground sandboxes, quizzes embedded in lessons.
- **Weaknesses**: More expensive than KodeKloud/Udemy. Content updates sometimes delayed after exam version changes. Now merged into Pluralsight, pricing may vary.
- **Exam relevance**: 7/10
- **Verdict**: Good if you already have a Pluralsight subscription.

#### 4. Pluralsight — Terraform Path
- **URL**: https://www.pluralsight.com
- **Cost**: ~$29-45/month subscription
- **Coverage**: Multiple Terraform courses covering different aspects
- **Quality**: Good. Multiple instructors, so quality varies by course. Ned Bellavance's courses are particularly strong.
- **Time**: 15-25 hours across multiple courses
- **Strengths**: Skill assessments, learning paths, multiple instructor perspectives.
- **Weaknesses**: Not a single unified exam prep course — you must piece together a learning path. Expensive.
- **Exam relevance**: 7/10
- **Verdict**: Good for deep learning; less efficient for targeted exam prep.

#### 5. Coursera — Introduction to Terraform (offered by various partners)
- **URL**: https://www.coursera.org
- **Cost**: Free to audit; ~$39-49/month for certificate
- **Coverage**: Varies by course — typically Domains 1-4
- **Quality**: Variable. Academic approach. Some courses focus on general IaC rather than exam-specific content.
- **Time**: 10-20 hours
- **Strengths**: Free audit option, university-backed content.
- **Weaknesses**: Not specifically designed for the certification exam. May not cover all 8 domains. Slower pace.
- **Exam relevance**: 5/10
- **Verdict**: Fine as a free supplement, but do NOT rely on it as your primary resource.

---

## Hands-On Lab Platforms

Hands-on practice is non-negotiable for this exam. You need to have run Terraform commands yourself.

### 1. KodeKloud Labs
- **Cost**: Included with KodeKloud subscription (~$15-25/month)
- **Quality**: Excellent. Pre-configured environments with automated validation.
- **Coverage**: Terraform-specific labs covering providers, state, modules, imports.
- **Verdict**: Best integrated lab experience for the certification.

### 2. HashiCorp Instruqt Labs
- **URL**: Linked from HashiCorp tutorials
- **Cost**: Free
- **Quality**: Good. Browser-based environments with guided instructions.
- **Coverage**: Specific tutorials; not comprehensive coverage of all domains.
- **Verdict**: Excellent free option. Use alongside the official tutorials.

### 3. Terraform Playground (local setup)
- **Cost**: Free (you pay for cloud resources)
- **Setup**: Install Terraform locally + use a cloud provider free tier
  - **AWS Free Tier**: 12 months free for many services (t2.micro, S3, DynamoDB)
  - **Azure Free Account**: $200 credit for 30 days + 12 months of free services
  - **GCP Free Tier**: $300 credit for 90 days + always-free tier
- **Quality**: Most realistic — this is how you use Terraform in production.
- **Coverage**: Complete — you can practice anything.
- **Verdict**: Essential. Even if you use a lab platform, spend time with real Terraform on a real provider.

### 4. HCP Terraform Free Tier
- **URL**: https://app.terraform.io
- **Cost**: Free for up to 500 managed resources
- **Quality**: The real product — best way to learn Domain 8.
- **Coverage**: Domain 8 (HCP Terraform) specifically.
- **Verdict**: Create a free account and set up at least one workspace with VCS integration.

### 5. LocalStack (local AWS emulation)
- **URL**: https://localstack.cloud
- **Cost**: Free (community edition)
- **Quality**: Good for basic AWS services (S3, DynamoDB, IAM, Lambda). Not all services supported.
- **Coverage**: AWS-specific Terraform practice without incurring cloud costs.
- **Verdict**: Useful if you want to avoid any cloud spending, but some services behave differently than real AWS.

---

## Books

### 1. Terraform: Up & Running, 3rd Edition — Yevgeniy Brikman (O'Reilly)
- **Cost**: ~$40-50 (print/ebook) or included with O'Reilly subscription
- **Coverage**: Comprehensive — IaC concepts, HCL, state, modules, team workflows, testing
- **Quality**: Excellent. The definitive Terraform book. Practical, opinionated, well-written. Covers real-world patterns beyond exam scope.
- **Time**: 15-25 hours to read cover-to-cover
- **Strengths**: Deep explanations of WHY things work the way they do. Excellent coverage of state management, modules, and team workflows.
- **Weaknesses**: Covers more than the exam requires. May not cover 004-specific topics (depends on edition update timing). AWS-centric examples.
- **Exam relevance**: 8/10
- **Verdict**: Best Terraform book available. Read it for deep understanding, not just exam prep.

### 2. HashiCorp Infrastructure Automation Certification Guide — Ravi Mishra
- **Cost**: ~$35-45
- **Coverage**: Specifically written for the Terraform Associate exam
- **Quality**: Good. Exam-focused with practice questions. Less depth than "Up & Running" but more targeted.
- **Time**: 10-15 hours
- **Strengths**: Directly mapped to exam objectives, includes practice questions.
- **Weaknesses**: May lag behind exam version updates. Less community recognition.
- **Exam relevance**: 7/10
- **Verdict**: Useful as a secondary resource if you want an exam-focused book.

---

## Community Resources

### 1. r/Terraform (Reddit)
- **URL**: https://www.reddit.com/r/Terraform/
- **Cost**: Free
- **What to look for**: Search for "associate 004" or "certification" posts. Exam experience reports are invaluable — people share what topics were heavily tested.
- **Quality**: Variable — some noise, but certification experience posts are gold.

### 2. HashiCorp Discuss Forum
- **URL**: https://discuss.hashicorp.com
- **Cost**: Free
- **What to look for**: Terraform category, certification threads. Official HashiCorp staff sometimes respond.
- **Quality**: Good. More signal, less noise than Reddit.

### 3. Discord Communities
- **HashiCorp Community Discord**: Official community channel
- **DevOps/Cloud Discord servers**: Search for Terraform study groups
- **Cost**: Free
- **Quality**: Good for real-time Q&A and study partners.

### 4. GitHub — Practice Exam Repositories
- Search GitHub for "terraform associate 004 practice"
- **Cost**: Free
- **Quality**: Highly variable. Verify answers against official documentation — community questions sometimes have incorrect answers.
- **Caveat**: Do NOT rely on brain dumps or exam leak repositories. They violate exam policy and answers may be wrong.

---

## Study Plan Integration: Which Resources for Which Timeline

### 2-Week Intensive
| Resource | Priority | Time |
|---|---|---|
| Official exam study guide | Required | 1 hr |
| File 01 (Exam Topics Deep Dive) | Required | 4-6 hrs |
| Bryan Krausen Udemy course (2x speed, focus on weak areas) | Recommended | 6-9 hrs |
| File 03 (Practice Questions) | Required | 3-4 hrs |
| File 04 (Mock Exam) | Required | 2-3 hrs |
| HashiCorp practice exam | Required | 1-2 hrs |
| Hands-on practice (local Terraform) | Required | 5-8 hrs |

### 4-Week Standard
| Resource | Priority | Time |
|---|---|---|
| Official exam study guide | Required | 1 hr |
| HashiCorp tutorials (Get Started + key paths) | Required | 15-20 hrs |
| File 01 (all domains) | Required | 6-8 hrs |
| KodeKloud or Bryan Krausen course | Recommended | 12-18 hrs |
| File 02 (this file — pick supplemental resources) | Required | 1 hr |
| File 03 (Practice Questions) | Required | 3-4 hrs |
| File 04 (Mock Exam) | Required | 2-3 hrs |
| HCP Terraform free tier setup | Recommended | 2-3 hrs |
| HashiCorp practice exam | Required | 1-2 hrs |

### 8-Week Relaxed
| Resource | Priority | Time |
|---|---|---|
| Official exam study guide | Required | 1 hr |
| Terraform: Up & Running (full book) | Recommended | 15-25 hrs |
| HashiCorp tutorials (all relevant paths) | Required | 20-30 hrs |
| KodeKloud course + labs | Recommended | 20-30 hrs |
| File 01 (all domains, read twice) | Required | 10-12 hrs |
| HCP Terraform free tier (build a real project) | Recommended | 5-8 hrs |
| Files 03 + 04 (practice questions + mock exam) | Required | 5-7 hrs |
| Community resources (Reddit exam reports) | Optional | 2-3 hrs |
| HashiCorp practice exam | Required | 1-2 hrs |

---

## Resource Comparison Matrix

| Resource | Cost | Domains Covered | Hands-On Labs | Practice Questions | Exam-Specific | Overall Rating |
|---|---|---|---|---|---|---|
| HashiCorp Docs | Free | All 8 | No (tutorials separately) | No | Reference, not study guide | Essential reference |
| HashiCorp Tutorials | Free | 1-8 | Yes (Instruqt) | No | No | Essential hands-on |
| KodeKloud | ~$20/mo | All 8 | Yes (built-in) | Yes | Yes | Best all-in-one |
| Bryan Krausen (Udemy) | ~$15 one-time | All 8 | No | Yes | Yes | Best value |
| A Cloud Guru | ~$40/mo | All 8 | Yes (playgrounds) | Yes | Partially | Good if subscribed |
| Pluralsight | ~$35/mo | Most | Limited | Skill assessments | Partially | Good for deep learning |
| Coursera | Free-$45/mo | 1-4 typically | Limited | Some | No | Supplement only |
| Terraform Up & Running | ~$45 one-time | 1-7 | No (code samples) | No | No | Best book |
| HCP Terraform Free Tier | Free | Domain 8 | Yes (real product) | No | Yes | Essential for Domain 8 |

---

## Key Takeaway

The minimum viable study stack for most candidates:
1. **Free**: Official exam study guide + HashiCorp tutorials + this study guide (files 00-04) + HCP Terraform free tier
2. **Add $15**: Bryan Krausen Udemy course for structured video learning
3. **Add $20/mo**: KodeKloud for integrated labs if you do not want to set up your own environment

Do NOT over-collect resources. Pick one primary course, supplement with official docs and tutorials, and spend the majority of your time on hands-on practice and practice questions.

---

*Last updated: 2026-03-18 | Aligned with HCTA0-004 exam objectives*
