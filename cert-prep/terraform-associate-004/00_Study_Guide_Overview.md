# HashiCorp Terraform Associate 004 (HCTA0-004) — Study Guide Overview

## Certification At a Glance

| Field | Detail |
|---|---|
| **Certification** | HashiCorp Certified: Terraform Associate |
| **Exam Code** | HCTA0-004 |
| **Issuing Body** | HashiCorp (administered via Certiverse) |
| **Terraform Version** | 1.12 |
| **Supersedes** | HCTA0-003 (retired) |
| **Validity** | 2 years from date of passing |
| **Cost** | $70.50 USD + applicable tax |
| **Registration** | [HashiCorp Certifications Portal](https://developer.hashicorp.com/certifications/infrastructure-automation) |

---

## Exam Format

| Parameter | Value |
|---|---|
| **Total Questions** | ~57 (not officially published) |
| **Duration** | 60 minutes |
| **Passing Score** | ~70% (~40 of 57 correct; not officially published) |
| **Question Types** | Multiple-choice (single answer), Multi-select ("choose 2"), True/False |
| **Delivery** | Online proctored via Certiverse |
| **Open Book?** | No — closed book, no external resources |
| **Retake Policy** | 24-hour wait after first attempt; 14 days after second; check HashiCorp policy for further attempts |

---

## Exam Domains and Weights

The exam covers 8 domains. Domain 4 (Terraform Configuration) carries the heaviest weight at 25% and should receive proportional study time.

| # | Domain | Weight | Question Estimate |
|---|---|---|---|
| 1 | Infrastructure as Code | ~8% | ~5 |
| 2 | Terraform Fundamentals | ~12% | ~7 |
| 3 | Core Terraform Workflow | ~18% | ~10 |
| 4 | Terraform Configuration | ~25% | ~14 |
| 5 | Terraform Modules | ~12% | ~7 |
| 6 | Terraform State Management | ~12% | ~7 |
| 7 | Maintain Infrastructure | ~5% | ~3 |
| 8 | HCP Terraform | ~8% | ~5 |
| | **Total** | **~100%** | **~57** |

### Domain Objectives Quick Reference

**Domain 1 — Infrastructure as Code (~8%)**
- 1a: Explain what IaC is
- 1b: Describe advantages of IaC patterns
- 1c: Explain multi-cloud, hybrid cloud, service-agnostic workflows

**Domain 2 — Terraform Fundamentals (~12%)**
- 2a: Install and version Terraform providers
- 2b: Describe how Terraform uses providers
- 2c: Write configuration using multiple providers
- 2d: Explain how Terraform uses and manages state

**Domain 3 — Core Terraform Workflow (~18%)**
- 3a: Describe the Terraform workflow
- 3b: Initialize a working directory (`terraform init`)
- 3c: Validate a configuration (`terraform validate`)
- 3d: Generate and review execution plan (`terraform plan`)
- 3e: Apply changes (`terraform apply`)
- 3f: Destroy infrastructure (`terraform destroy`)
- 3g: Apply formatting and style (`terraform fmt`)

**Domain 4 — Terraform Configuration (~25%)**
- 4a: Use and differentiate resource and data blocks
- 4b: Refer to resource attributes, cross-resource references
- 4c: Use variables and outputs
- 4d: Understand and use complex types (lists, maps, objects)
- 4e: Write dynamic configuration using expressions and functions
- 4f: Define resource dependencies (`depends_on`) — **NEW in 004**
- 4g: Validate configuration using custom conditions — **NEW in 004**
- 4h: Best practices for sensitive data, secrets management with Vault

**Domain 5 — Terraform Modules (~12%)**
- 5a: Explain how Terraform sources modules
- 5b: Describe variable scope within modules
- 5c: Use modules in configuration
- 5d: Manage module versions

**Domain 6 — Terraform State Management (~12%)**
- 6a: Describe the local backend
- 6b: Describe state locking
- 6c: Configure remote state using backend block
- 6d: Manage resource drift and state (`moved`/`removed` blocks) — **NEW in 004**

**Domain 7 — Maintain Infrastructure (~5%)**
- 7a: Import existing infrastructure
- 7b: Use CLI to inspect state
- 7c: Describe when/how to use verbose logging (`TF_LOG`)

**Domain 8 — HCP Terraform (~8%)**
- 8a: Use HCP Terraform to create infrastructure
- 8b: Describe collaboration and governance features
- 8c: Organize and use workspaces and projects — **NEW in 004**
- 8d: Configure and use HCP Terraform integration

---

## What Changed: 004 vs 003

If you previously studied for the 003 exam, focus your attention on these new and modified areas:

| Topic | What Changed |
|---|---|
| `depends_on` + `create_before_destroy` | Now a standalone objective (4f) — know explicit vs implicit dependencies and lifecycle meta-arguments |
| Custom validation conditions | New objective (4g) — `validation` blocks in variables, `precondition`/`postcondition` in resources and data sources |
| Ephemeral values / write-only arguments | New concept aligned with Terraform 1.12 — understand `ephemeral` variables and write-only resource arguments |
| `moved` / `removed` blocks | New objective (6d) — declarative state refactoring without CLI state manipulation |
| HCP Terraform projects | Expanded objective (8c) — workspace organization into projects, project-level permissions |
| Terraform 1.12 alignment | All questions target 1.12 syntax and behavior |

---

## Prerequisites

### Official Prerequisites (per HashiCorp)
- Basic terminal skills (command-line navigation, environment variables)
- Understanding of on-premises and cloud architecture concepts

### Practical Prerequisites (what you actually need)
- Comfort editing HCL files in a text editor
- Ability to run CLI commands and read JSON output
- Familiarity with at least one cloud provider (AWS, Azure, or GCP) at a conceptual level
- Understanding of APIs, networking basics (CIDR, DNS), and compute/storage concepts
- Experience running `terraform init`, `plan`, `apply`, and `destroy` at least a few times

No prior HashiCorp certification is required. This is a foundational-level exam.

---

## Recommended Study Timelines

### 2-Week Intensive (for experienced Terraform users)

| Week | Focus | Hours/Day |
|---|---|---|
| **Week 1** | Read files 01-02. Review all 8 domains. Hands-on labs for any weak areas. Focus on NEW 004 topics. | 2-3 hrs |
| **Week 2** | Complete file 03 (practice questions). Take mock exam (file 04). Review wrong answers. Retake mock exam targeting 85%+. | 2-3 hrs |

### 4-Week Standard (for people with some Terraform exposure)

| Week | Focus | Hours/Day |
|---|---|---|
| **Week 1** | File 00 (this guide) + File 01 Domains 1-3. Set up a local Terraform workspace. Follow along with tutorials. | 1.5-2 hrs |
| **Week 2** | File 01 Domains 4-5. Build a multi-resource, multi-module project from scratch. Practice variables, outputs, expressions. | 1.5-2 hrs |
| **Week 3** | File 01 Domains 6-8. Practice state operations, imports, remote backends. Set up a free HCP Terraform account. File 02 for supplemental resources. | 1.5-2 hrs |
| **Week 4** | File 03 (practice questions) + File 04 (mock exam). Review all wrong answers deeply. Retake mock targeting 85%+. | 2 hrs |

### 8-Week Relaxed (for complete beginners to Terraform)

| Weeks | Focus | Hours/Day |
|---|---|---|
| **Weeks 1-2** | File 00. Install Terraform locally. Complete the official HashiCorp "Get Started" tutorials for your cloud of choice. Learn HCL syntax basics. | 1 hr |
| **Weeks 3-4** | File 01 Domains 1-4. Build progressively complex configurations: single resource, multiple resources, variables, outputs, expressions, data sources. | 1-1.5 hrs |
| **Weeks 5-6** | File 01 Domains 5-8. Build and consume a custom module. Configure remote state. Practice imports. Create an HCP Terraform workspace. File 02 for additional courses/labs. | 1-1.5 hrs |
| **Weeks 7-8** | File 03 (practice questions). File 04 (mock exam). Deep-review every wrong answer. Retake mock exam. Target 85%+ before scheduling the real exam. | 1.5 hrs |

---

## How to Use This Study Guide

This guide consists of 10 files (00-09). Read them in order for the best experience.

| File | Title | Purpose |
|---|---|---|
| **00** | Study Guide Overview (this file) | Orientation — exam details, study plans, reading order |
| **01** | Exam Topics Deep Dive | Comprehensive coverage of all 8 domains with key concepts, hands-on focus, tricky areas, and sample questions |
| **02** | Study Resources | Curated list of courses, labs, books, and communities ranked by quality and cost |
| **03** | Practice Questions | 50 domain-weighted practice questions with full explanations |
| **04** | Mock Exam 1 | 57-question full-length mock exam simulating real exam conditions |
| **05** | Mock Exam 2 | *(planned)* Second full-length mock exam |
| **06** | HCL Quick Reference | *(planned)* Syntax cheat sheet for blocks, expressions, functions |
| **07** | CLI Command Reference | *(planned)* Every `terraform` subcommand tested on the exam |
| **08** | State Operations Lab | *(planned)* Hands-on walkthrough for state manipulation scenarios |
| **09** | Exam Day Checklist | *(planned)* Final review checklist, tips for the proctored exam environment |

### Recommended reading flow:
1. **Start here** (file 00) to understand the exam structure and pick your study timeline.
2. **Read file 01** section by section — this is the core study material.
3. **Supplement with file 02** — pick 1-2 courses or lab platforms and work through them alongside file 01.
4. **Test yourself with file 03** — 50 practice questions. Score yourself and identify weak domains.
5. **Simulate the exam with file 04** — 57 questions, 60-minute timer. Do not look at answers until you finish.
6. **Review and repeat** — revisit weak domains in file 01, retake the mock exam until you consistently score 85%+.

---

## Exam Registration

1. Go to [https://developer.hashicorp.com/certifications/infrastructure-automation](https://developer.hashicorp.com/certifications/infrastructure-automation)
2. Create a HashiCorp account (or sign in)
3. Purchase the exam voucher ($70.50 USD + tax)
4. Schedule your exam through Certiverse
5. Complete the system check for online proctoring (webcam, microphone, stable internet, clean desk)

### Exam Day Tips
- Close all applications except the Certiverse proctoring client
- Have a valid government-issued photo ID ready
- Ensure your workspace is clear of papers, phones, and secondary monitors
- You cannot leave the camera frame during the exam
- Flag questions you are unsure about and revisit them if time permits
- There is no penalty for guessing — answer every question

---

## Score Interpretation

| Score Range | Interpretation |
|---|---|
| **85-100%** | Strong pass — solid across all domains |
| **70-84%** | Pass — but review your weaker domains before the cert expires |
| **60-69%** | Near miss — focus on your lowest-scoring domains and retake |
| **Below 60%** | Significant gaps — invest 2-4 more weeks of study before retaking |

After passing, your digital badge and certificate will be available through Credly within a few business days.

---

*Last updated: 2026-03-18 | Aligned with Terraform 1.12 and HCTA0-004 exam objectives*
