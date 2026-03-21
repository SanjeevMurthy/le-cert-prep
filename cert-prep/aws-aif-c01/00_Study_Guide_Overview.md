# AWS Certified AI Practitioner Study Guide Overview

## AWS Certified AI Practitioner (AIF-C01)

The AWS Certified AI Practitioner validates your understanding of AI/ML concepts, generative AI technologies, and how to apply them using AWS services. This is a **foundational-level** knowledge-based exam — no coding, model building, or deep technical implementation is required. You need to understand what services exist, when to use them, and how they fit together.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Certification Body** | Amazon Web Services (AWS) |
| **Exam Code** | AIF-C01 (Version 1.4) |
| **Format** | Knowledge-based, multiple choice / multiple response / ordering / matching / case study |
| **Total Questions** | 65 (50 scored + 15 unscored) |
| **Duration** | 90 minutes |
| **Passing Score** | 700 out of 1000 (scaled scoring) |
| **Cost** | $75 USD |
| **Validity** | 3 years from date of passing |
| **Proctoring** | Pearson VUE (test center or online) |
| **Prerequisites** | None (recommended: 6 months AI/ML exposure on AWS) |
| **Languages** | English, Japanese, Korean, Simplified Chinese, Spanish |

### Question Types Explained

| Type | What It Looks Like |
|------|--------------------|
| **Multiple Choice** | 1 correct answer out of 4 options |
| **Multiple Response** | 2-3 correct answers out of 5-6 options (the number of correct answers is stated) |
| **Ordering** | Arrange steps in the correct sequence (e.g., ML lifecycle stages) |
| **Matching** | Match items from two lists (e.g., service to use case) |
| **Case Study** | Read a scenario, then answer 2-5 related questions |

> **Scoring Note:** 15 of the 65 questions are unscored (AWS uses them to evaluate future exam questions). You cannot tell which ones are unscored, so treat every question as if it counts.

---

## Exam Domains & Weights

```mermaid
pie title AIF-C01 Exam Domain Weights
    "Fundamentals of AI and ML" : 20
    "Fundamentals of Generative AI" : 24
    "Applications of Foundation Models" : 28
    "Guidelines for Responsible AI" : 14
    "Security, Compliance & Governance" : 14
```

| # | Domain | Weight | Task Statements |
|---|--------|--------|-----------------|
| 1 | **Fundamentals of AI and ML** | 20% | 1.1 Basic AI concepts, 1.2 Practical use cases, 1.3 ML development lifecycle |
| 2 | **Fundamentals of Generative AI** | 24% | 2.1 Basic GenAI concepts, 2.2 Capabilities and limitations, 2.3 AWS infrastructure for GenAI |
| 3 | **Applications of Foundation Models** | 28% | 3.1 Design considerations, 3.2 Prompt engineering, 3.3 Training and fine-tuning, 3.4 Evaluation methods |
| 4 | **Guidelines for Responsible AI** | 14% | 4.1 Responsible AI development, 4.2 Transparent and explainable models |
| 5 | **Security, Compliance, and Governance** | 14% | 5.1 Securing AI systems, 5.2 Governance and compliance regulations |

> **Where to focus:** Domains 2 and 3 together make up **52%** of the exam. Generative AI and foundation models are the centerpiece. Domains 4 and 5 are lighter but offer easy points if you learn the frameworks and service mappings.

---

## Prerequisites

### Official Prerequisites
- Up to 6 months of exposure to AI/ML technologies on AWS
- No prior AWS certification required
- No coding or data science background required

### Practical Prerequisites (What You Actually Need)
- **Basic AWS knowledge**: Understand what S3, IAM, EC2, and Lambda do at a high level
- **AI/ML vocabulary**: Know the difference between supervised, unsupervised, and reinforcement learning
- **Generative AI awareness**: Understand what foundation models, LLMs, transformers, and RAG are
- **Business sense**: Know when to use AI vs. traditional approaches
- **No math required**: No statistics, calculus, or linear algebra questions on the exam

---

## Study Timelines

### 2-Week Sprint (3-4 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Domains 1-3 | AI/ML fundamentals, GenAI concepts, foundation models, prompt engineering, AWS service mapping |
| 2 | Domains 4-5 + Review | Responsible AI, security/compliance, full review, practice exams, weak area drills |

### 4-Week Balanced Plan (1.5-2 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Domain 1 (AI/ML Fundamentals) | ML types, development lifecycle, AWS ML services (SageMaker, Comprehend, Rekognition, etc.) |
| 2 | Domain 2 (Generative AI) | Foundation models, transformers, embeddings, Amazon Bedrock, Amazon Q, PartyRock |
| 3 | Domain 3 (Foundation Model Applications) | Prompt engineering, RAG, fine-tuning, RLHF, evaluation metrics, hallucination mitigation |
| 4 | Domains 4-5 + Mock Exams | Responsible AI, bias/fairness, security, governance, practice exams, gap review |

### 8-Week Deep Dive (1 hr/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | AI/ML Foundations | Supervised/unsupervised/reinforcement learning, neural networks, classification vs regression |
| 2 | ML Development Lifecycle | Data prep, training, evaluation, deployment; SageMaker ecosystem |
| 3 | AWS ML Services | Comprehend, Rekognition, Textract, Translate, Polly, Lex, Personalize, Fraud Detector, Kendra |
| 4 | Generative AI Concepts | Transformers, attention mechanism, foundation models, LLMs, diffusion models, GANs, VAEs |
| 5 | Amazon Bedrock & GenAI Infrastructure | Bedrock features, model providers, Amazon Q, PartyRock, Agents, Knowledge Bases, Guardrails |
| 6 | Foundation Model Applications | Prompt engineering, RAG, fine-tuning, RLHF, evaluation (BLEU, ROUGE, BERTScore, human eval) |
| 7 | Responsible AI + Security | Bias detection, fairness, Clarify, Model Cards, IAM, KMS, Macie, compliance frameworks |
| 8 | Review & Practice Exams | Full-length practice exams, weak area review, service mapping flashcards |

> **Recommendation:** The 4-week plan works for most people with basic AWS and AI awareness. If you have zero AI/ML background, use the 8-week plan. If you work with AI/ML on AWS daily, the 2-week sprint is sufficient.

---

## How to Use These Study Materials

| File | Purpose |
|------|---------|
| `00_Study_Guide_Overview.md` | You are here — start here for orientation |
| `01_Exam_Topics_Deep_Dive.md` | Deep dive into all 5 domains and 13 task statements with key concepts, service mappings, and sample questions |
| `02_Study_Resources.md` | Courses, hands-on labs, practice exams, community resources with cost and quality ratings |

### Suggested Study Flow

```mermaid
flowchart TD
    A["1. Read Overview (00)"] --> B["2. Exam Topics Deep Dive (01)"]
    B --> C["3. Set Up Study Resources (02)"]
    C --> D["4. Study Domains 1-3 in depth"]
    D --> E["5. Study Domains 4-5"]
    E --> F["6. Practice Exams"]
    F --> G["7. Review weak areas using (01)"]
    G --> H["8. Final practice exam"]
    H --> I(("EXAM DAY"))

    style A fill:#4a9eff,color:#fff
    style I fill:#2ecc71,color:#fff,stroke-width:3px
```

### Where to Spend Your Time

| Priority | Domain | Weight | Difficulty | Time Investment |
|----------|--------|--------|------------|-----------------|
| 1 | Domain 3: Applications of Foundation Models | 28% | Medium-High | 30% of study time |
| 2 | Domain 2: Fundamentals of Generative AI | 24% | Medium | 25% of study time |
| 3 | Domain 1: Fundamentals of AI and ML | 20% | Low-Medium | 20% of study time |
| 4 | Domain 4: Guidelines for Responsible AI | 14% | Low | 12% of study time |
| 5 | Domain 5: Security, Compliance, and Governance | 14% | Low | 13% of study time |

---

## Registration & Logistics

### How to Register

1. Go to [aws.amazon.com/certification/certified-ai-practitioner/](https://aws.amazon.com/certification/certified-ai-practitioner/)
2. Sign in with your AWS Certification account (or create one)
3. Schedule through Pearson VUE (test center or online proctored)
4. Pay $75 USD
5. Choose your date, time, and location

### Exam Environment (Online Proctored)

- **Software**: Pearson VUE OnVUE (must be installed and system-tested beforehand)
- **Workspace**: Clean desk, no papers, no second monitors, no other devices
- **Webcam + Mic**: Required throughout the exam
- **ID**: Government-issued photo ID required
- **Not Allowed**: Notes, books, phones, other people in the room, food or drink
- **Breaks**: No scheduled breaks during the 90-minute exam
- **Flagging**: You can flag questions and return to them before submitting

### Exam Day Tips

- Run the Pearson VUE system check 24 hours before your exam
- Close all applications before launching OnVUE
- Check in 30 minutes early
- Read each question carefully — some questions have "EXCEPT" or "NOT" qualifiers
- For case studies, read all associated questions first before reading the scenario
- Flag uncertain questions and return to them — do not spend more than 2 minutes on any single question
- You have 90 minutes for 65 questions — that is roughly 1 minute 23 seconds per question

---

## Out-of-Scope Topics

The following topics are explicitly **not tested** on the AIF-C01 exam. Do not waste study time on them:

- Writing or debugging ML code (Python, TensorFlow, PyTorch)
- Building ML models from scratch
- Data engineering or ETL pipeline implementation
- Hyperparameter tuning procedures
- Building or managing ML pipelines in SageMaker
- Statistical analysis or mathematical derivations
- Implementing security protocols (configuring IAM policies, KMS keys)
- Developing governance frameworks from scratch
- Deep neural network architecture design
- Cost optimization calculations
- Infrastructure as Code (CloudFormation, Terraform)

> **Key Insight:** This is a foundational exam. You need to know WHAT these things are, WHEN to use them, and WHICH AWS service provides them — but you do not need to know HOW to implement them at a technical level.

---

## Key AWS Services to Know

### Must-Know Services (appear frequently on the exam)

| Service | Category | Primary Use |
|---------|----------|-------------|
| **Amazon Bedrock** | GenAI | Access foundation models (Claude, Titan, Llama, etc.), Guardrails, Knowledge Bases, Agents |
| **Amazon Q** | GenAI | AI assistant for business and developers |
| **Amazon SageMaker** | ML Platform | End-to-end ML lifecycle (JumpStart, Clarify, Model Cards, Model Monitor, Data Wrangler) |
| **Amazon Comprehend** | NLP | Sentiment analysis, entity recognition, topic modeling |
| **Amazon Rekognition** | Computer Vision | Image/video analysis, facial recognition, content moderation |
| **Amazon Textract** | Document AI | Extract text and data from documents |
| **Amazon Lex** | Conversational AI | Build chatbots and voice bots |
| **Amazon Polly** | Speech | Text-to-speech |
| **Amazon Transcribe** | Speech | Speech-to-text |
| **Amazon Translate** | Language | Neural machine translation |
| **Amazon Personalize** | Recommendations | Real-time personalization and recommendations |
| **Amazon Kendra** | Search | Intelligent enterprise search |
| **Amazon Fraud Detector** | Fraud | ML-based fraud detection |
| **Amazon A2I** | Human Review | Human review workflows for ML predictions |

### Supporting Services (context-dependent questions)

| Service | Category | Relevance to AI |
|---------|----------|-----------------|
| **AWS Glue / DataBrew** | Data Prep | Data preparation and ETL for ML |
| **Amazon S3** | Storage | Training data, model artifacts |
| **AWS IAM** | Security | Access control for AI services |
| **AWS KMS** | Encryption | Encrypting data and model artifacts |
| **Amazon Macie** | Data Protection | Discovering sensitive data in training sets |
| **AWS CloudTrail** | Audit | Logging API calls to AI services |
| **Amazon CloudWatch** | Monitoring | Monitoring model endpoints and metrics |
| **Amazon OpenSearch** | Search/Vector | Vector database for RAG implementations |
| **Amazon DynamoDB** | Database | Metadata storage, feature serving |
| **Amazon Neptune** | Graph DB | Knowledge graphs for AI applications |
| **Amazon QuickSight** | BI | Visualizing ML results and dashboards (QuickSight Q for natural language queries) |
