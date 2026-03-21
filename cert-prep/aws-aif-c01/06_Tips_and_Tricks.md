# AWS Certified AI Practitioner (AIF-C01) - Tips and Tricks

> **Exam Code**: AIF-C01 (Version 1.4) | 65 questions | 90 minutes | Passing: 700/1000
> **Question Types**: Multiple choice, multiple response, ordering, matching, case study

---

## 1. Time Management Strategy

### The Math
- 65 questions in 90 minutes = **83 seconds per question** (~1 minute 23 seconds)
- Roughly 50 scored + 15 unscored (you cannot tell which are which)
- Treat every question as scored; do not try to guess which ones are unscored

### Pacing Plan

| Time Block | Questions | Cumulative | Strategy |
|-----------|-----------|------------|----------|
| 0-30 min | Q1-22 | 22 done | First pass: answer what you know, flag anything uncertain |
| 30-60 min | Q23-50 | 50 done | Continue first pass, maintain pace |
| 60-75 min | Q51-65 | 65 done | Finish remaining questions, flag tough ones |
| 75-90 min | Review | All reviewed | Return to flagged questions, review uncertain answers |

### Pacing Rules
1. **Never spend more than 2 minutes on a single question** on the first pass. If you cannot decide, make your best guess, flag it, and move on. A flagged question with a guess is better than running out of time.
2. **Answer every question immediately**, even if you plan to revisit it. There is no penalty for wrong answers, and you might not have time to return.
3. **Case studies**: Read the scenario once carefully, then answer all associated questions. Do not re-read the scenario for each sub-question.
4. **Track your pace at the 30-minute mark**. You should have completed approximately 22 questions. If you are behind, speed up on the next block by being more decisive.
5. **Reserve 15 minutes for review**. This time is for flagged questions only. Do not re-read questions you were confident about.

---

## 2. Question Reading Strategies

### Decoding AWS Exam Language

**Key phrases and what they mean:**
- **"MOST suitable"** / **"BEST"**: Multiple answers may technically work. Pick the one that is the best fit for the specific scenario described.
- **"LEAST operational overhead"** / **"LEAST effort"**: Choose the managed service or simplest approach. Avoid answers involving custom code, SageMaker training, or manual processes when a managed alternative exists.
- **"Choose TWO"** / **"Choose THREE"**: Read carefully. The question header and the question text both state how many to select. Missing this is a free point lost.
- **"Cost-effective"**: Do not pick the most powerful solution. Pick the one that meets requirements without excess capability.
- **"Secure"**: Look for encryption (KMS), access control (IAM), private networking (VPC endpoints), and audit logging (CloudTrail).
- **"Compliant"**: Think Audit Manager, AWS Artifact, Config rules, CloudTrail.

### Elimination Technique (Process of Elimination)

For every question, follow this sequence:

1. **Read the last sentence first** (the actual question). This focuses your reading of the scenario.
2. **Read the scenario** with the question in mind.
3. **Eliminate obviously wrong answers** immediately. On most questions, you can eliminate 1-2 options quickly:
   - An answer mentioning a service that does something completely different (e.g., Amazon Polly for text extraction)
   - An answer that contradicts the scenario's constraints (e.g., "fine-tune the model" when the scenario says "without fine-tuning")
   - An answer that is true in general but does not answer THIS question
4. **Between remaining options**, pick the one that most directly addresses the specific scenario.

### Common Distractors to Watch For

- **SageMaker custom training as an option when a managed service exists**: If Textract, Comprehend, or Rekognition can do the job, you do not need SageMaker custom training.
- **Overly complex architectures**: AWS exams favor managed services and simple architectures. An answer requiring four services when one will do is usually wrong.
- **Correct technology, wrong service**: "Use Amazon Comprehend for translation" -- Comprehend does NLP, not translation. Know each service's specific purpose.
- **Security answer in a performance question**: An answer about encryption does not solve a latency problem.

---

## 3. Domain-Specific Strategies

### Domain 1: Fundamentals of AI and ML (20%)

**What they test**: Whether you understand the foundational concepts and can match use cases to AWS services.

**Must-know concepts:**
- **AI vs ML vs Deep Learning hierarchy**: AI is the broadest field. ML is a subset of AI that learns from data. Deep learning is a subset of ML using multi-layered neural networks.
- **Supervised learning**: Labeled data, predicts outcomes. Two types: classification (discrete categories) and regression (continuous values).
- **Unsupervised learning**: No labels. Clustering (group similar items), anomaly detection, dimensionality reduction.
- **Reinforcement learning**: Agent + environment + reward signal. Used for game playing, robotics, recommendation optimization.
- **Key ML metrics**: Accuracy (overall correctness), precision (of predicted positives, how many are correct), recall (of actual positives, how many were found), F1 (harmonic mean of precision and recall), AUC-ROC (classification threshold tradeoff).

**Service matching strategy**: When a question describes a use case, immediately map it to the purpose-built service:
- Text in image/document -> Textract
- NLP on text (sentiment, entities) -> Comprehend
- Speech to text -> Transcribe
- Text to speech -> Polly
- Language translation -> Translate
- Image/video analysis -> Rekognition
- Chatbot/conversational -> Lex
- Recommendations -> Personalize
- Fraud detection -> Fraud Detector
- Enterprise search -> Kendra
- Custom ML -> SageMaker

### Domain 2: Fundamentals of Generative AI (24%)

**What they test**: Understanding of GenAI concepts, foundation models, Amazon Bedrock, and cost considerations.

**Must-know concepts:**
- **Foundation model**: Large model pre-trained on broad data, adaptable to many tasks.
- **Tokens**: Units of text the model processes. ~4 characters per token in English. Pricing is per-token (input + output separately).
- **Embeddings**: Dense numerical vector representations of text/data capturing semantic meaning. Used for similarity search, RAG retrieval.
- **Context window**: Maximum tokens (input + output) a model can handle per request. Larger windows cost more per request.
- **Inference parameters**:
  - `temperature`: 0 = deterministic, 1 = creative/random. For factual tasks use low temperature; for creative tasks use higher.
  - `top_p`: Nucleus sampling. 0.1 = only top 10% probability mass considered. Lower = more focused.
  - `top_k`: Consider only top k tokens at each step.
  - `max_tokens`: Maximum output length.
  - `stop_sequences`: Strings that trigger generation to stop.

**Amazon Bedrock deep dive** (this gets tested heavily):
- Single API for multiple foundation model providers (Anthropic, Meta, Mistral, Amazon, Cohere, Stability AI)
- Bedrock Knowledge Bases = managed RAG (chunking, embedding, vector store, retrieval)
- Bedrock Agents = multi-step task orchestration with action groups (API integration)
- Bedrock Guardrails = content filtering, PII detection, denied topics, grounding checks
- Bedrock Model Evaluation = automated and human evaluation of model quality
- Bedrock fine-tuning = customize models with your data (supported for select models)
- No infrastructure to manage; serverless pay-per-use

**Cost tradeoffs to remember:**
- Smaller model + concise prompt = cheapest per request
- Larger model = higher per-token cost but potentially better quality
- Fine-tuning = upfront training cost + custom model hosting cost, but can reduce prompt size
- RAG = adds retrieval cost + more input tokens, but avoids fine-tuning cost
- Provisioned throughput = lower per-token for high volume, higher commitment

### Domain 3: Applications of Foundation Models (28%)

**What they test**: Practical application of GenAI, RAG architecture, prompt engineering, and model evaluation. This is the largest domain -- expect ~18 questions on the real exam.

**RAG architecture (know this cold):**
1. Documents ingested -> chunked -> embedded (vectorized) -> stored in vector database
2. User query -> embedded -> similarity search against vector database -> top-k relevant chunks retrieved
3. Retrieved chunks + user query -> combined into prompt -> sent to foundation model -> response generated

**RAG components on AWS:**
- Document source: S3
- Chunking: Bedrock Knowledge Bases (fixed, semantic, or hierarchical)
- Embedding model: Amazon Titan Embeddings or third-party on Bedrock
- Vector store: Amazon OpenSearch (vector search), Aurora PostgreSQL (pgvector), Pinecone
- Foundation model: Any model on Bedrock
- Orchestration: Bedrock Knowledge Bases (managed) or custom

**Prompt engineering techniques:**
- **Zero-shot**: Task instructions only, no examples. Quick but may be less accurate for complex tasks.
- **Few-shot**: Include 2-5 examples of input-output pairs. More accurate but uses more tokens (costs more).
- **Chain-of-thought (CoT)**: "Think step by step" or show reasoning examples. Improves accuracy on reasoning tasks.
- **Prompt chaining**: Output of one prompt feeds into the next prompt. For multi-step workflows.
- **System prompt**: Persistent instructions setting behavior, persona, constraints.

**Fine-tuning vs. pre-training vs. in-context learning:**

| Aspect | Pre-training | Fine-tuning | In-context learning |
|--------|-------------|-------------|-------------------|
| What changes | Model built from scratch | Model weights updated | Nothing; examples in prompt |
| Data needed | Massive (TB of text) | Moderate (hundreds to thousands of examples) | None to a few examples |
| Cost | Millions of dollars | Thousands of dollars | Per-request token cost |
| Time | Weeks to months | Hours to days | Instant |
| When to use | Never (use existing FMs) | Domain specialization, consistent format | Quick experimentation, flexible tasks |

**Model evaluation metrics for text generation:**
- **ROUGE**: Recall-oriented, standard for summarization. Measures overlap with reference.
- **BLEU**: Precision-oriented, standard for translation. Measures n-gram precision.
- **BERTScore**: Uses embeddings for semantic similarity between generated and reference text.
- **Human evaluation**: Gold standard but expensive and slow.
- **LLM-as-a-judge**: Uses another FM to evaluate quality. Scalable, consistent, but may have biases.

### Domain 4: Guidelines for Responsible AI (14%)

**What they test**: Bias detection, fairness, transparency, explainability, and AWS tools for responsible AI.

**Core responsible AI principles:**
1. **Fairness**: Model treats all groups equitably. Detect with SageMaker Clarify bias metrics.
2. **Explainability**: Can explain why a prediction was made. SageMaker Clarify SHAP values.
3. **Transparency**: Document model capabilities and limitations. SageMaker Model Cards.
4. **Human oversight**: Humans review critical decisions. Amazon A2I (Augmented AI).
5. **Safety**: Prevent harmful outputs. Guardrails for Amazon Bedrock.
6. **Privacy**: Protect personal data. PII redaction in Guardrails, Amazon Macie.
7. **Robustness**: Model performs reliably. SageMaker Model Monitor for drift detection.

**Bias types to know:**
- **Selection bias**: Training data does not represent the real population
- **Measurement bias**: Features are measured differently across groups
- **Label bias**: Labels are systematically wrong for some groups
- **Proxy bias**: Neutral features (zip code) correlate with protected attributes (race)
- **Algorithmic bias**: Model amplifies existing data biases

**Key AWS responsible AI services:**
- **SageMaker Clarify**: Pre-training bias detection (data), post-training bias detection (model), feature attribution (SHAP)
- **SageMaker Model Cards**: Documentation of model metadata, intended use, evaluation results, limitations
- **SageMaker Model Monitor**: Detect data drift, model quality degradation, bias drift in production
- **Guardrails for Bedrock**: Content filtering, PII handling, denied topics, grounding checks
- **Amazon A2I**: Human review workflows for low-confidence ML predictions

**Important concept -- fairness through unawareness does NOT work**: Simply removing protected attributes (race, gender) from features does not eliminate bias because proxy features (zip code, name) correlate with protected attributes.

### Domain 5: Security, Compliance, and Governance (14%)

**What they test**: IAM for AI services, encryption, audit logging, compliance frameworks, and governance tools.

**IAM for ML/AI:**
- IAM policies control who can invoke Bedrock models (`bedrock:InvokeModel`), create SageMaker resources, access training data
- Resource-level permissions can restrict access to specific model IDs
- Service-linked roles for SageMaker, Bedrock
- VPC endpoints for private connectivity to Bedrock (no internet traversal)

**Encryption:**
- **At rest**: KMS keys encrypt S3 data, EBS volumes, SageMaker artifacts, Bedrock custom model data
- **In transit**: TLS encryption for all API calls (automatic)
- **Customer managed keys (CMK)**: Use for sensitive workloads where you need key rotation control

**Audit and governance stack:**
- **CloudTrail**: API call logging (who, what, when, from where). Essential for all compliance frameworks.
- **AWS Config**: Resource configuration tracking, compliance rules (Config Rules), configuration drift detection
- **CloudWatch**: Operational monitoring (metrics, logs, alarms). Model endpoint performance.
- **AWS Audit Manager**: Automates compliance evidence collection for SOC 2, HIPAA, GDPR, etc.
- **AWS Artifact**: Access AWS compliance reports and agreements (BAA for HIPAA, SOC reports)
- **AWS Trusted Advisor**: Best practice recommendations across cost, performance, security

**Compliance standards to recognize:**
- **HIPAA**: Healthcare data. Requires BAA with AWS. Encryption, access controls, audit logging mandatory.
- **SOC 2**: Service organization controls for security, availability, processing integrity, confidentiality, privacy.
- **GDPR**: EU data protection. Data residency, right to erasure, consent management.
- **PCI DSS**: Payment card data. Encryption, access controls, network segmentation.

**Prompt injection defense** (increasingly tested):
- Guardrails for Bedrock (input/output filtering)
- Application-layer input validation and sanitization
- System prompt design that resists override attempts
- Separation of system instructions from user input
- Monitoring and logging of suspicious prompt patterns

---

## 4. Question Type Strategies

### Multiple Choice (1 correct out of 4)
- Eliminate two obviously wrong answers first
- Between the remaining two, re-read the question's specific constraints
- Look for qualifier words: "MOST", "BEST", "LEAST"

### Multiple Response (Choose 2 or 3 out of 5)
- Evaluate each option independently as true/false first
- The correct options usually complement each other (e.g., one addresses detection, the other addresses remediation)
- Wrong options often address a different problem than what the question asks
- You must select the exact number specified; partial credit is not given

### Ordering Questions (Rank 3-5 items)
- Identify the obvious first and last steps
- The middle steps usually follow logical dependency (you cannot do step C before step B if C depends on B's output)
- Common ordering topics: ML pipeline steps, incident response steps, RAG pipeline flow

### Matching Questions (3-7 pairs)
- Start with the matches you are most confident about
- Each item is used exactly once (unless stated otherwise)
- Eliminate options as you match them
- Common matching topics: Service-to-use-case mapping, metric-to-evaluation-type mapping

### Case Study Questions
- Read the entire scenario ONCE, carefully. Note: company size, industry, constraints, current architecture, pain points.
- Answer all sub-questions before moving on. They share the same context.
- Sub-questions often cover different domains (one on architecture, one on security, one on cost)
- The scenario usually provides more detail than you need. Focus on the constraints and requirements stated.

---

## 5. AWS Service Cheat Sheet

### AI/ML Services - Quick Reference

| Service | What It Does | When to Pick It |
|---------|-------------|----------------|
| **Amazon Bedrock** | Managed FM access, RAG, agents, guardrails | GenAI applications, chatbots, text generation |
| **Amazon Q Business** | GenAI assistant for enterprise data | Internal Q&A over company documents |
| **Amazon Q Developer** | AI coding assistant | Code generation, debugging, transformation |
| **SageMaker** | Full ML platform (build, train, deploy) | Custom ML models, MLOps pipelines |
| **SageMaker JumpStart** | Pre-trained model hub within SageMaker | Deploy pre-built models with SageMaker infra |
| **SageMaker Clarify** | Bias detection and explainability | Fairness audits, feature attribution |
| **SageMaker Model Monitor** | Production model monitoring | Detect data drift, model quality degradation |
| **SageMaker Model Cards** | Model documentation | Compliance, transparency, model governance |
| **SageMaker Data Wrangler** | Data preparation for ML | Clean, transform, visualize data for training |
| **SageMaker Feature Store** | Feature management | Store and share ML features across teams |
| **Amazon A2I** | Human review workflows | Human-in-the-loop for low-confidence predictions |
| **Amazon Comprehend** | NLP (sentiment, entities, topics, PII) | Text analysis on existing text |
| **Amazon Fraud Detector** | Fraud detection | Online fraud, account takeover, payment fraud |
| **Amazon Kendra** | Intelligent enterprise search | Search across document repositories |
| **Amazon Lex** | Conversational AI (chatbots) | Build chatbots, IVR systems |
| **Amazon Personalize** | Real-time recommendations | Product recommendations, content personalization |
| **Amazon Polly** | Text to speech | Voice interfaces, accessibility |
| **Amazon Rekognition** | Image and video analysis | Face detection, object detection, content moderation |
| **Amazon Textract** | Document text extraction (OCR+) | Extract text, tables, forms from documents |
| **Amazon Transcribe** | Speech to text | Transcription, subtitles, call analytics |
| **Amazon Translate** | Language translation | Real-time and batch translation |

### Data and Analytics Services

| Service | What It Does | ML/AI Relevance |
|---------|-------------|----------------|
| **AWS Glue** | ETL service | Data preparation pipelines for ML |
| **AWS Glue DataBrew** | Visual data preparation | No-code data cleaning for ML datasets |
| **AWS Lake Formation** | Data lake governance | Secure data access for ML training |
| **Amazon OpenSearch** | Search and analytics | Vector search for RAG, semantic search |
| **Amazon QuickSight** | Business intelligence | Visualize ML results, QuickSight Q for NL queries |
| **Amazon Redshift** | Data warehouse | Aggregate data for ML feature engineering |

### Database Services

| Service | ML/AI Relevance |
|---------|----------------|
| **Amazon DynamoDB** | Session storage for chatbots, metadata |
| **Amazon MemoryDB** | Vector search, caching for real-time ML |
| **Amazon Neptune** | Graph database for knowledge graphs in RAG |
| **Amazon Aurora** | pgvector extension for vector search |

### Security and Governance Services

| Service | AI/ML Use |
|---------|----------|
| **IAM** | Access control for all AI/ML services |
| **KMS** | Encryption keys for data at rest |
| **Macie** | Discover PII in S3 training data |
| **Secrets Manager** | Store API keys, model endpoint credentials |
| **CloudTrail** | Audit trail of all API calls |
| **CloudWatch** | Monitor model endpoints, operational metrics |
| **AWS Config** | Track resource configuration, compliance rules |
| **Audit Manager** | Compliance evidence collection (SOC 2, HIPAA) |
| **AWS Artifact** | Access AWS compliance reports and agreements |
| **Inspector** | Vulnerability scanning (not AI-specific) |
| **Trusted Advisor** | Best practice recommendations |

---

## 6. Last-Minute Cramming Guide (The Night Before)

Review these 20 items. If you know all of these, you cover the highest-frequency exam topics.

### 1. AI/ML/DL Hierarchy
AI (broadest) > ML (learns from data) > Deep Learning (neural networks with multiple layers). Know examples of each.

### 2. Supervised vs. Unsupervised vs. Reinforcement
- Supervised: labeled data, classification or regression
- Unsupervised: no labels, clustering or anomaly detection
- Reinforcement: agent, environment, reward, sequential decisions

### 3. Amazon Bedrock Architecture
Single API, multiple FM providers, serverless, pay-per-use. Know the four pillars: Knowledge Bases (RAG), Agents (orchestration), Guardrails (safety), Model Evaluation.

### 4. RAG Pipeline
Documents -> chunk -> embed -> vector store -> query embeds -> similarity search -> retrieve -> augment prompt -> generate. Know each component's AWS service mapping.

### 5. Prompt Engineering Techniques
Zero-shot (no examples), few-shot (with examples), chain-of-thought (step-by-step reasoning), system prompt (persistent instructions).

### 6. Temperature and Top-p
Temperature: 0 = deterministic, 1 = random. Top-p: lower = more focused. For factual tasks: low temperature. For creative tasks: higher temperature.

### 7. Fine-tuning vs. In-Context Learning
Fine-tuning changes model weights (permanent, costs money to train). In-context learning provides examples in the prompt (temporary, per-request cost only).

### 8. Tokens and Context Windows
~4 chars per English token. Context window = max input + output tokens. Pricing is per token (input and output priced separately on Bedrock).

### 9. Embeddings and Vector Databases
Embeddings are dense numerical representations of text/data. Store in vector databases (OpenSearch, Aurora pgvector, MemoryDB). Used for semantic similarity search in RAG.

### 10. SageMaker Clarify
Detects bias in data (pre-training) and model predictions (post-training). Provides SHAP-based feature attributions for explainability. Know it is the answer for any bias/fairness question.

### 11. Guardrails for Amazon Bedrock
Content filters (hate, violence, sexual, misconduct), PII detection/redaction, denied topics, word filters, grounding checks. Works on both input and output.

### 12. Amazon A2I
Human review workflows. Routes low-confidence ML predictions to human reviewers. Used for human-in-the-loop scenarios.

### 13. SageMaker Model Cards
Documentation for ML models: intended use, training details, evaluation results, ethical considerations, limitations. Answers for transparency/documentation questions.

### 14. Evaluation Metrics
ROUGE (summarization, recall-focused), BLEU (translation, precision-focused), BERTScore (semantic similarity), accuracy/precision/recall/F1 (classification). LLM-as-a-judge uses another FM to evaluate.

### 15. The Accuracy Paradox
High accuracy on imbalanced datasets is meaningless. A model predicting the majority class always gets high accuracy. Use F1, precision, recall, or AUC instead.

### 16. Overfitting vs. Underfitting
Overfitting: great on training, poor on validation (high variance). Fix with regularization, more data, simpler model. Underfitting: poor on both (high bias). Fix with more complex model, better features.

### 17. IAM for Bedrock
IAM policies control model access. Resource-level permissions on model IDs. VPC endpoints for private connectivity.

### 18. CloudTrail + Config + Audit Manager
CloudTrail = who did what (API logs). Config = what changed (resource configuration). Audit Manager = prove compliance (evidence collection). Know the difference.

### 19. Hallucination Mitigation
RAG (ground in facts), Guardrails (grounding checks), lower temperature, clear instructions, validation layers. Know that RAG + Guardrails is the standard answer.

### 20. Service-to-Use-Case Mapping
If the question says "extract text from documents" -> Textract. "Sentiment analysis" -> Comprehend. "Build a chatbot" -> Lex. "Recommendations" -> Personalize. "Fraud" -> Fraud Detector. "GenAI application" -> Bedrock. Know these cold.

---

## 7. Exam Platform Tips (Pearson VUE)

### Before the Exam
- **Arrive 15 minutes early** for in-person testing. For online proctoring, start the check-in process 30 minutes before.
- **Bring two forms of ID** (one with photo). For online: clear your desk, close all applications, ensure stable internet.
- **The NDA screen comes first**. Read and accept it quickly to maximize your exam time.

### During the Exam
- **Flag button**: Use it aggressively. Flag any question where you are less than 80% confident. Flags do not affect scoring.
- **Review screen**: At the end, you see a list of all questions with flags. You can jump to any question directly from this screen.
- **Strikethrough**: Right-click (or use the strikethrough button) to visually eliminate wrong answers. This helps you think clearly and is especially useful for multiple-response questions.
- **Calculator**: Not provided and not needed. This exam does not require mathematical calculations.
- **Highlight text**: You can highlight text in the question. Use this for key constraints in long scenarios.
- **Question counter**: Top of screen shows "Question X of 65" and remaining time. Glance at it every 10 questions to maintain pace.

### Navigation
- **Next/Previous buttons**: Move between questions freely. You can go back to any question at any time before submitting.
- **End exam button**: Only click when you are finished with your review. You will see a confirmation dialog. Once confirmed, results are immediately shown (pass/fail).
- **Do not end early**: Use remaining time to review flagged questions. There is no benefit to finishing early.

### After the Exam
- **Pass/fail result is shown immediately** on screen. Your exact score is emailed within 5 business days.
- **Score report**: Sent to your AWS Certification account. Breaks down performance by domain so you know where to improve if retaking.
- **Passing score**: 700 out of 1000. This is scaled scoring, not a simple percentage. Harder questions are weighted more.
- **If you do not pass**: 14-day waiting period before retaking. No limit on attempts.

### Online Proctoring Specific Tips
- Use a wired internet connection if possible
- Close all browser tabs and background applications
- Do not talk aloud while reading questions (proctors may flag this)
- Keep your face visible to the webcam at all times
- If you need a break, raise your hand or use the chat feature to contact the proctor

---

## 8. Common Pitfalls to Avoid

1. **Confusing Bedrock with SageMaker JumpStart**: Bedrock is serverless with a unified API. JumpStart deploys models within SageMaker infrastructure requiring endpoint management. If the question mentions "managed" or "serverless" or "no infrastructure," think Bedrock.

2. **Mixing up Comprehend and Textract**: Comprehend analyzes text that already exists (sentiment, entities). Textract extracts text from images/documents. If the input is a scanned document, the answer is Textract. If the input is already text, consider Comprehend.

3. **Forgetting that Kendra is search, not generation**: Kendra retrieves documents but does not generate answers from them. For question-answering, you need Kendra (or Bedrock Knowledge Bases) plus a foundation model.

4. **Thinking bigger model = always better**: The exam tests cost-performance tradeoffs. A smaller model that meets requirements at lower cost is often the correct answer.

5. **Choosing fine-tuning when RAG or prompt engineering suffices**: Fine-tuning is the most expensive and complex option. The exam often presents scenarios where RAG or few-shot prompting is sufficient and preferred.

6. **Ignoring the "LEAST effort" qualifier**: When a question says "least effort" or "least operational overhead," the answer is almost always the most managed, most automated AWS service option.

7. **Selecting encryption when the question asks about access control**: KMS solves encryption problems. IAM solves access control problems. These are different. Read what the question is actually asking.

8. **Confusing CloudTrail, Config, and CloudWatch**: CloudTrail = API audit logs. Config = resource configuration tracking. CloudWatch = operational monitoring and metrics. They each solve a different governance problem.
