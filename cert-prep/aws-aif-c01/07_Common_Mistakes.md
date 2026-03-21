# AWS Certified AI Practitioner (AIF-C01) - Common Mistakes

> **Exam Code**: AIF-C01 (Version 1.4) | 65 questions | 90 minutes | Passing: 700/1000
> **Question Types**: Multiple choice, multiple response, ordering, matching, case study

This document covers the 15 most common mistakes candidates make on the AIF-C01 exam, along with knowledge gaps and trap question patterns that catch underprepared test-takers.

---

## Mistake 1: Confusing Amazon Bedrock vs SageMaker JumpStart

### What candidates do wrong
Candidates treat Amazon Bedrock and SageMaker JumpStart as interchangeable because both provide access to pre-trained foundation models. When a question asks "which service should you use to deploy a foundation model," they pick whichever one they remembered last.

### Why it's wrong
These services have fundamentally different operational models:
- **Amazon Bedrock** is fully serverless. You call an API, pay per token, and manage zero infrastructure. It provides a unified API across multiple model providers (Anthropic Claude, Meta Llama, Mistral, Amazon Titan, Cohere, Stability AI). Bedrock also includes managed RAG (Knowledge Bases), orchestration (Agents), and safety (Guardrails) as integrated features.
- **SageMaker JumpStart** is a model hub within the SageMaker ecosystem. When you deploy a model from JumpStart, it provisions a SageMaker endpoint (an EC2 instance behind the scenes) that you must manage, scale, and pay for by the hour -- whether or not it receives requests. JumpStart gives you more control over the deployment environment and supports a wider range of open-source models, but with operational overhead.

### What to do instead
Apply this decision rule:
- If the question mentions "serverless," "no infrastructure," "fully managed," "pay-per-use," or "minimal operational overhead" -- the answer is **Bedrock**.
- If the question mentions "full control over the hosting environment," "custom inference logic," "deploy to a SageMaker endpoint," or "existing SageMaker pipelines" -- the answer is **SageMaker JumpStart**.
- If the question mentions Guardrails, Knowledge Bases, or Agents -- the answer is **Bedrock** (these are Bedrock-specific features).

### Example question
> A startup wants to build a GenAI-powered customer support chatbot. They have a small team with no ML infrastructure experience and want the lowest operational overhead. The chatbot needs content filtering to prevent inappropriate responses. Which approach should they use?
>
> A. Deploy a foundation model from SageMaker JumpStart and build a custom content filtering layer
> B. Use Amazon Bedrock with Guardrails for content filtering
> C. Train a custom model in SageMaker and deploy it with a content moderation endpoint
> D. Use Amazon Bedrock and build a custom Lambda function for content filtering
>
> **Correct Answer: B** -- Bedrock is serverless (lowest operational overhead), and Guardrails is the native Bedrock feature for content filtering. A is wrong because JumpStart requires endpoint management. C is wrong because custom training is unnecessary and high-effort. D is wrong because Guardrails already provides content filtering natively; a custom Lambda is unnecessary overhead.

---

## Mistake 2: Confusing RAG vs Fine-Tuning vs Continued Pre-Training

### What candidates do wrong
Candidates conflate these three model customization techniques, often choosing fine-tuning as the answer for any scenario requiring domain-specific knowledge. They do not understand the cost and complexity hierarchy, and they especially confuse continued pre-training with fine-tuning.

### Why it's wrong
These techniques exist on a spectrum of cost, complexity, and impact:

| Technique | What It Does | Data Needed | Cost | Time | When to Use |
|-----------|-------------|-------------|------|------|-------------|
| **RAG** | Retrieves relevant context at inference time and injects it into the prompt | A document corpus (no labeling needed) | Low (retrieval + token cost per request) | Minutes to hours (indexing) | Access up-to-date or proprietary information without modifying the model |
| **Fine-tuning** | Updates a subset of model weights on task-specific labeled examples | Hundreds to thousands of labeled examples | Medium ($100s-$1000s for training + custom model hosting) | Hours to days | Change model behavior, tone, or output format consistently; teach domain-specific tasks |
| **Continued pre-training** | Extends the model's foundational knowledge by training on large unlabeled domain corpora | Large unlabeled text (GBs) | High ($1000s+, more than fine-tuning) | Days | Teach the model an entirely new domain vocabulary and knowledge (e.g., legal, medical, financial jargon) |

### What to do instead
Follow this escalation path -- always start with the simplest/cheapest option:
1. **First, try prompt engineering** (zero-shot, few-shot, system prompt). Cost: per-request tokens only.
2. **If the model lacks access to specific data**, use **RAG**. Cost: indexing + retrieval + extra tokens.
3. **If the model's behavior/format needs to change consistently**, use **fine-tuning**. Cost: training + hosting.
4. **If the model does not understand the domain at all** (e.g., a general model applied to radiology), use **continued pre-training** followed by fine-tuning. Cost: highest.

On the exam, if the scenario says "the company has proprietary documents" or "needs up-to-date information," RAG is almost always the answer. Fine-tuning is the answer when the scenario describes needing consistent format/style changes or domain-specific task performance.

### Example question
> A law firm wants their GenAI application to answer questions using the firm's internal case history documents, which are updated weekly. They do not want to retrain the model. Which approach is MOST appropriate?
>
> A. Fine-tune a foundation model on the case history documents
> B. Perform continued pre-training with the legal documents
> C. Implement RAG using Amazon Bedrock Knowledge Bases with the documents stored in S3
> D. Increase the temperature parameter to generate more diverse responses
>
> **Correct Answer: C** -- RAG retrieves relevant documents at query time without modifying the model. The documents update weekly, making RAG ideal since re-indexing is simple and inexpensive. Fine-tuning (A) and continued pre-training (B) require retraining the model every time documents change. D is irrelevant -- temperature controls randomness, not knowledge.

---

## Mistake 3: Mixing Up Supervised vs Unsupervised Learning Use Cases

### What candidates do wrong
Candidates know the definitions (supervised = labeled data, unsupervised = no labels) but fail to apply them in scenario-based questions. Common errors: thinking anomaly detection always requires labeled data, or that customer segmentation is a supervised task because the business has customer data.

### Why it's wrong
The distinction is not about whether data exists but about whether you have labeled outcomes:
- **Supervised learning**: You have input data AND the correct output for each example. The model learns the mapping from inputs to outputs. Types: classification (predict a category) and regression (predict a number).
- **Unsupervised learning**: You have input data but NO labeled outcomes. The model finds patterns, structure, or groupings on its own. Types: clustering (group similar items), anomaly detection (find outliers), dimensionality reduction (compress features), association (find co-occurrence patterns).

Key nuance: Anomaly detection CAN be supervised (if you have labeled normal/anomaly examples) or unsupervised (if you only have normal data and want to flag anything that deviates). On the AIF-C01, anomaly detection is typically presented in an unsupervised context unless the question explicitly states labeled anomaly data exists.

### What to do instead
Ask two questions when reading the scenario:
1. **Does the scenario describe labeled outcomes?** ("historical data with fraud labels," "emails tagged by category," "houses with known sale prices") -- If yes, supervised.
2. **Does the scenario ask the system to discover patterns or group things?** ("segment customers," "find unusual behavior," "identify natural clusters") -- If yes, unsupervised.

### Example question
> An e-commerce company has purchase history data for millions of customers but has not defined customer categories. They want to group customers with similar purchasing behaviors to create targeted marketing campaigns. Which ML approach is MOST appropriate?
>
> A. Supervised learning with classification to assign customers to predefined segments
> B. Unsupervised learning with clustering to discover natural customer groupings
> C. Reinforcement learning to optimize customer segmentation over time
> D. Supervised learning with regression to predict customer lifetime value
>
> **Correct Answer: B** -- There are no predefined categories (the question says "has not defined customer categories"), so this is an unsupervised problem. Clustering discovers natural groupings. A is wrong because there are no predefined labels to train on. C is wrong because reinforcement learning requires an environment with sequential decisions. D predicts a continuous value, which is a different problem.

---

## Mistake 4: Confusing Amazon Comprehend vs Amazon Textract vs Amazon Kendra

### What candidates do wrong
Candidates mix up these three services because they all deal with text. Common errors: picking Textract for sentiment analysis, picking Comprehend for extracting text from scanned PDFs, or thinking Kendra generates answers rather than retrieving documents.

### Why it's wrong
Each service operates on a different stage of the text pipeline:
- **Amazon Textract** solves the problem of getting text OUT of non-text formats. Input: images, scanned documents, PDFs with embedded text. Output: raw text, tables, key-value pairs, form data. It is an OCR-plus service -- it understands document structure, not just raw characters.
- **Amazon Comprehend** solves the problem of understanding text that already exists. Input: plain text or text documents. Output: sentiment (positive/negative/neutral/mixed), named entities (people, places, organizations), key phrases, language detection, PII detection, topic modeling, custom classification. It is an NLP service.
- **Amazon Kendra** solves the problem of finding relevant information across document repositories. Input: a natural language query. Output: ranked list of relevant documents and passages. It is an intelligent enterprise search service, NOT a generative AI service. It retrieves but does not generate.

### What to do instead
Think about what the INPUT is and what RESULT is needed:
- **Input is an image or scanned document, and you need the text** -- Textract
- **Input is already text, and you need to understand it** (sentiment, entities, language, PII) -- Comprehend
- **You need to find relevant documents from a large corpus** -- Kendra
- **You need to answer questions using documents** -- Kendra (retrieval) + a foundation model (generation), or Bedrock Knowledge Bases

A common pipeline: Textract (extract text from documents) --> Comprehend (analyze the extracted text) --> Kendra (make the text searchable).

### Example question
> A healthcare company receives patient intake forms as scanned paper documents. They want to extract patient names, dates of birth, and insurance IDs from these forms, and then detect any personally identifiable information (PII) in the extracted text for redaction. Which combination of services should they use?
>
> A. Amazon Kendra to search the documents, then Amazon Comprehend for PII detection
> B. Amazon Textract to extract text and form data, then Amazon Comprehend for PII detection
> C. Amazon Comprehend to extract text from the scanned forms, then Amazon Textract for PII detection
> D. Amazon Rekognition to read the documents, then Amazon Macie for PII detection
>
> **Correct Answer: B** -- Textract extracts text and structured data (names, DOB, insurance IDs) from scanned documents. Comprehend then detects PII in the extracted text. C reverses the services (Comprehend cannot extract from images; Textract does not do PII detection). A is wrong because Kendra is a search service, not an extraction service. D is wrong because Rekognition is for image/video analysis (faces, objects), not document text extraction, and Macie detects sensitive data in S3, not in real-time text processing.

---

## Mistake 5: Not Understanding When to Use Guardrails vs Agents vs Knowledge Bases in Bedrock

### What candidates do wrong
Candidates know these are all Bedrock features but cannot distinguish their purposes. They pick Guardrails when the question is about accessing external data, or Knowledge Bases when the question is about executing multi-step actions.

### Why it's wrong
Each Bedrock feature solves a distinct problem:
- **Bedrock Knowledge Bases** = **Know things**. Implements managed RAG. Connects foundation models to your data sources so they can answer questions using your proprietary information. Components: data source (S3), chunking strategy, embedding model, vector store (OpenSearch, Aurora, Pinecone). The question is about DATA ACCESS.
- **Bedrock Agents** = **Do things**. Orchestrates multi-step tasks by connecting foundation models to external APIs and services through action groups. An agent can break a user request into steps, call APIs, read databases, and compose a response. The question is about TASK EXECUTION.
- **Bedrock Guardrails** = **Block things**. Applies safety controls to model inputs and outputs. Features: content filters (hate, violence, sexual, misconduct), denied topics, word filters, PII detection/redaction, grounding checks (hallucination detection). The question is about SAFETY AND COMPLIANCE.

### What to do instead
Match the scenario's core need:
- "Answer questions using company documents" or "access proprietary data" -- **Knowledge Bases**
- "Book a flight," "check order status," "call an external API," or "execute a multi-step workflow" -- **Agents**
- "Filter harmful content," "redact PII," "block off-topic requests," or "ensure responses are grounded in facts" -- **Guardrails**

Note: These features can be combined. An Agent can use Knowledge Bases for data retrieval AND Guardrails for safety filtering. On the exam, the question will emphasize one primary need.

### Example question
> A company is building a GenAI-powered travel assistant using Amazon Bedrock. The assistant needs to search available flights, book reservations through the company's booking API, and process payments. Which Bedrock feature is MOST critical for enabling this functionality?
>
> A. Bedrock Knowledge Bases to store flight information
> B. Bedrock Guardrails to validate booking inputs
> C. Bedrock Agents with action groups connected to the booking and payment APIs
> D. Bedrock Model Evaluation to test the assistant's accuracy
>
> **Correct Answer: C** -- The scenario requires multi-step task execution (search, book, pay) through external APIs, which is exactly what Agents with action groups do. Knowledge Bases (A) would help if the question were about answering questions from flight documentation, not executing bookings. Guardrails (B) add safety but do not enable API integration. Model Evaluation (D) is for testing, not production functionality.

---

## Mistake 6: Confusing Inference Types

### What candidates do wrong
Candidates do not know the four SageMaker inference types and pick real-time inference for every scenario, or confuse serverless inference with batch inference.

### Why it's wrong
SageMaker offers four distinct inference options, each optimized for different workloads:

| Inference Type | Latency | Endpoint | Cost Model | Best For |
|---------------|---------|----------|-----------|----------|
| **Real-time** | Low (milliseconds) | Always running (persistent) | Pay per uptime hour | Sustained, low-latency traffic |
| **Serverless** | Medium (cold starts possible) | Scales to zero | Pay per request | Intermittent/unpredictable traffic with tolerance for cold starts |
| **Batch** | High (minutes to hours) | No endpoint; runs as a processing job | Pay per processing time | Large datasets processed offline (e.g., nightly scoring) |
| **Asynchronous** | Medium-high (seconds to minutes) | Always running but queues requests | Pay per uptime hour | Large payloads (up to 1 GB), long processing times (up to 15 min per request) |

For Amazon Bedrock specifically, inference is simpler: on-demand (pay-per-token, no commitment), provisioned throughput (reserved capacity for consistent high-volume traffic), and batch inference (process large sets of prompts asynchronously at a discount).

### What to do instead
Match the scenario's traffic pattern and latency requirement:
- "Low latency, consistent traffic" -- Real-time inference
- "Intermittent traffic, cost-sensitive, cold starts OK" -- Serverless inference
- "Process millions of records overnight" or "nightly scoring" -- Batch inference
- "Large payloads" or "long processing times per request" -- Asynchronous inference
- "GenAI application with variable traffic" on Bedrock -- On-demand inference
- "High-volume GenAI application needing guaranteed throughput" on Bedrock -- Provisioned throughput

### Example question
> A retail company uses a SageMaker model to generate product recommendations. During business hours, the system receives thousands of requests per minute. Overnight, there is zero traffic. The company wants to minimize costs while maintaining low latency during business hours. Which inference approach is MOST appropriate?
>
> A. Real-time inference with a persistent endpoint running 24/7
> B. Batch inference that processes all recommendation requests nightly
> C. Serverless inference that scales to zero during off-hours
> D. Asynchronous inference with request queuing
>
> **Correct Answer: C** -- Serverless inference scales to zero when there is no traffic (overnight), eliminating cost during idle periods, and scales up automatically during business hours. A works but wastes money during zero-traffic hours. B does not provide real-time recommendations. D is for large payloads/long processing times, not standard recommendation requests.

---

## Mistake 7: Misunderstanding Temperature and Top-p Interaction

### What candidates do wrong
Candidates memorize "temperature controls randomness" and "top-p controls focus" but do not understand how they interact or when to adjust one versus the other. Common errors: setting both temperature and top-p to high values and not understanding the combined effect, or thinking temperature=0 means the model will always be accurate.

### Why it's wrong
These parameters work together during token selection:
- **Temperature** modifies the probability distribution of the next token BEFORE sampling. A temperature of 0 makes the highest-probability token have effectively 100% chance of selection (greedy/deterministic). A temperature of 1 keeps the original probability distribution. Values above 1 flatten the distribution, making unlikely tokens more probable.
- **Top-p (nucleus sampling)** AFTER the distribution is adjusted by temperature, truncates the distribution to only the smallest set of tokens whose cumulative probability is >= p. A top-p of 0.1 means only the tokens making up the top 10% of probability mass are considered.
- **The interaction**: If temperature is 0, top-p is irrelevant because the model always selects the single highest-probability token. If temperature is high AND top-p is high, the model considers many tokens with a flattened distribution, producing highly varied (potentially incoherent) output. If temperature is moderate and top-p is low, the model has some creativity but stays within high-probability tokens.

Critical misconception: **Temperature=0 does not make the model accurate. It makes the model deterministic.** A model can deterministically produce a wrong answer. Temperature controls variability of outputs, not factual correctness.

### What to do instead
For the exam, remember these practical settings:
- **Factual/precise tasks** (data extraction, classification, code): temperature close to 0, top-p around 0.1-0.3
- **Balanced tasks** (customer support, summarization): temperature 0.3-0.7, top-p 0.5-0.9
- **Creative tasks** (brainstorming, storytelling, marketing copy): temperature 0.7-1.0, top-p 0.9-1.0
- When the question mentions "consistent" or "reproducible" responses, low temperature is the key parameter

### Example question
> A legal firm is using a foundation model to extract specific contract clauses and categorize them. The firm requires that the same input always produces the same output. Which parameter configuration is MOST appropriate?
>
> A. Temperature set to 1.0 with top-p set to 1.0
> B. Temperature set to 0 with any top-p value
> C. Temperature set to 0.5 with top-p set to 0.5
> D. Top-p set to 0 with temperature set to 1.0
>
> **Correct Answer: B** -- Temperature 0 produces deterministic output (same input = same output every time), and when temperature is 0, top-p is irrelevant because only the highest-probability token is selected. A produces maximum randomness. C produces moderate variation. D is an unusual combination -- setting top-p to 0 is not standard practice and temperature 1.0 maintains the original distribution.

---

## Mistake 8: Confusing SageMaker Clarify vs Model Monitor vs Model Cards

### What candidates do wrong
Candidates know all three are SageMaker features related to "responsible AI" but pick the wrong one. They select Model Monitor when the question asks about bias detection, or Clarify when the question asks about production drift, or Model Cards when the question asks about explainability.

### Why it's wrong
Each service has a specific purpose in the ML lifecycle:
- **SageMaker Clarify** operates at **training and evaluation time**. It detects bias in training data (pre-training bias metrics like Class Imbalance, Difference in Proportions of Labels) and in model predictions (post-training bias metrics like Disparate Impact, Difference in Positive Proportions in Predicted Labels). It also provides feature attribution using SHAP values for explainability. Key word associations: bias, fairness, SHAP, feature importance, protected attributes, pre-training bias, post-training bias.
- **SageMaker Model Monitor** operates at **production/deployment time**. It continuously monitors deployed models for data drift (input data distribution changing), model quality degradation (prediction accuracy declining), bias drift (bias metrics changing over time), and feature attribution drift. It raises alerts when metrics exceed thresholds. Key word associations: drift, production, monitoring, degradation, alerts, continuous.
- **SageMaker Model Cards** operate at **documentation/governance time**. They provide standardized documentation including model description, intended use, training details, evaluation results, ethical considerations, and limitations. They support model governance and compliance requirements. Key word associations: documentation, transparency, governance, compliance, intended use, model registry.

### What to do instead
Ask yourself what phase of the ML lifecycle the question describes:
- **Building/evaluating the model**: "detect bias in training data," "explain model predictions," "understand feature importance" -- **Clarify**
- **Model is in production**: "detect data drift," "monitor model accuracy over time," "alert when performance degrades" -- **Model Monitor**
- **Governance/compliance/documentation**: "document model limitations," "track intended use," "support audit requirements" -- **Model Cards**

### Example question
> A financial company deployed a loan approval model six months ago. They notice that the model's approval rates for certain demographic groups have shifted compared to the rates observed during model evaluation. Which AWS service should they use to detect and alert on this issue?
>
> A. SageMaker Clarify to re-run bias detection on the training data
> B. SageMaker Model Cards to update the model's bias documentation
> C. SageMaker Model Monitor to detect bias drift in the production model
> D. Amazon A2I to add human reviewers for loan decisions
>
> **Correct Answer: C** -- The model is already deployed (production), and the issue is a change (drift) in bias metrics over time. Model Monitor continuously tracks bias metrics in production and alerts on drift. A detects bias at training time but does not monitor production. B documents bias but does not detect it. D adds human oversight but does not detect the drift itself.

---

## Mistake 9: Not Knowing the Difference Between Amazon Q Business vs Amazon Q Developer

### What candidates do wrong
Candidates treat Amazon Q as a single service and do not differentiate between Q Business and Q Developer. When a question asks about generating code, they pick Q Business. When a question asks about searching company documents, they pick Q Developer.

### Why it's wrong
Amazon Q Business and Amazon Q Developer are distinct products built for different users:
- **Amazon Q Business** is an enterprise AI assistant that connects to your company's data sources (S3, SharePoint, Confluence, Salesforce, Jira, databases, and 40+ connectors). It answers employee questions using your organization's proprietary information, respects existing access controls (who can see what), and provides citations. Target users: business users, HR, operations, sales, anyone who needs to find information in company systems.
- **Amazon Q Developer** is an AI coding assistant integrated into IDEs (VS Code, JetBrains, etc.) and the AWS Console. It generates code, explains code, debugs, refactors, writes tests, performs code transformations (e.g., Java 8 to Java 17), scans for vulnerabilities, and helps with AWS CLI commands. Target users: software developers and cloud engineers.

### What to do instead
Match the persona described in the question:
- "Employees need to find information," "search company documents," "answer HR questions," "enterprise knowledge base" -- **Amazon Q Business**
- "Developers need help writing code," "modernize Java application," "debug a function," "code completion in IDE" -- **Amazon Q Developer**
- "Navigate the AWS Console," "get help with AWS services" -- **Amazon Q Developer** (it is embedded in the AWS Console)

### Example question
> A company wants to allow its non-technical employees to ask natural language questions about company policies, benefits, and procedures stored across SharePoint, Confluence, and internal wikis. The solution must respect existing document-level access permissions. Which service should they use?
>
> A. Amazon Q Developer with repository connectors
> B. Amazon Q Business with data source connectors
> C. Amazon Kendra with enterprise search
> D. Amazon Bedrock Knowledge Bases with S3 data sources
>
> **Correct Answer: B** -- Amazon Q Business connects to 40+ enterprise data sources (including SharePoint and Confluence), provides natural language Q&A, and respects existing access control lists. A is for developers writing code, not business Q&A. C provides search results (not conversational answers) and does not inherently respect source-level ACLs in the same integrated way. D requires migrating documents to S3 and does not natively connect to SharePoint/Confluence.

---

## Mistake 10: Confusing Prompt Engineering Techniques

### What candidates do wrong
Candidates cannot distinguish between zero-shot, few-shot, and chain-of-thought prompting on the exam. They think few-shot means "few attempts" rather than "few examples," or they confuse chain-of-thought with prompt chaining (multi-step workflows).

### Why it's wrong
These techniques differ in what information you provide in the prompt:
- **Zero-shot prompting**: You provide only the task instruction and the input. No examples. The model relies entirely on its pre-training knowledge. Example: "Classify this review as positive or negative: 'The product broke after one day.'"
- **Few-shot prompting**: You provide 2-5 examples of input-output pairs before the actual input. The model learns the pattern from the examples. Example: "Review: 'Great quality!' -> Positive. Review: 'Terrible service.' -> Negative. Review: 'The product broke after one day.' -> "
- **Chain-of-thought (CoT)**: You instruct the model to reason step by step before giving the final answer. This can be zero-shot CoT ("Think step by step") or few-shot CoT (examples include the reasoning process). CoT significantly improves performance on math, logic, and multi-step reasoning tasks.
- **Prompt chaining** (different from CoT): The output of one model call is fed as input to the next model call. This is for multi-step workflows, not single-prompt reasoning.

### What to do instead
Match the scenario's needs:
- "Quick classification, simple task, minimize token usage" -- Zero-shot
- "The model needs to follow a specific output format" or "improve accuracy with examples" -- Few-shot
- "Math problem," "logical reasoning," "multi-step analysis" -- Chain-of-thought
- "Pipeline of tasks where each step depends on the previous" -- Prompt chaining

### Example question
> A company's foundation model is producing inconsistent output formats when generating product descriptions. Some descriptions include bullet points, others use paragraphs, and the style varies widely. The company wants every description to follow the same format without fine-tuning the model. Which prompt engineering technique is MOST effective?
>
> A. Zero-shot prompting with detailed instructions
> B. Few-shot prompting with 3-5 examples of correctly formatted descriptions
> C. Chain-of-thought prompting to reason about formatting
> D. Reducing the temperature to 0
>
> **Correct Answer: B** -- Few-shot prompting provides concrete examples of the desired output format, which the model follows. This is the most effective way to enforce consistent formatting without fine-tuning. A may work for simple formats but is less reliable for complex formatting requirements. C is for reasoning tasks, not format consistency. D makes the output deterministic but does not fix the format issue if the model does not know what format to use.

---

## Mistake 11: Mixing Up Evaluation Metrics

### What candidates do wrong
Candidates cannot match the correct evaluation metric to the task. They pick BLEU for summarization, ROUGE for translation, or forget that classification tasks have their own entirely separate set of metrics (accuracy, F1, AUC-ROC).

### Why it's wrong
Each metric was designed for a specific evaluation purpose:

**Text generation metrics:**
- **ROUGE (Recall-Oriented Understudy for Gisting Evaluation)**: Measures recall -- how much of the reference text is captured in the generated text. Variants: ROUGE-1 (unigram overlap), ROUGE-2 (bigram overlap), ROUGE-L (longest common subsequence). Standard for **summarization** because summaries should capture key information from the source.
- **BLEU (Bilingual Evaluation Understudy)**: Measures precision -- how much of the generated text matches the reference. Counts n-gram precision across 1-4 grams with a brevity penalty. Standard for **translation** because translations should contain accurate phrasings from the reference.
- **BERTScore**: Uses pre-trained BERT embeddings to compute semantic similarity between generated and reference text. Captures meaning rather than exact word overlap. Useful when paraphrasing is acceptable, such as **open-ended generation and semantic similarity** tasks.
- **Perplexity**: Measures how well a language model predicts a text sequence. Lower perplexity means the model is less "surprised" by the text. Used for evaluating **language model quality** overall, not specific tasks.

**Classification metrics:**
- **Accuracy**: Correct predictions / total predictions. Misleading on imbalanced datasets.
- **Precision**: True positives / (true positives + false positives). "Of items predicted positive, how many actually are?"
- **Recall**: True positives / (true positives + false negatives). "Of actual positives, how many did we find?"
- **F1 Score**: Harmonic mean of precision and recall. Balanced metric for imbalanced data.
- **AUC-ROC**: Area under the receiver operating characteristic curve. Measures classification threshold tradeoff.

### What to do instead
Memorize these associations:
- **Summarization** -- ROUGE
- **Translation** -- BLEU
- **Semantic similarity / paraphrase quality** -- BERTScore
- **Classification (balanced data)** -- Accuracy
- **Classification (imbalanced data)** -- F1, precision, recall, or AUC-ROC
- **Any text generation with human quality assessment** -- Human evaluation or LLM-as-a-judge

### Example question
> A company fine-tuned a foundation model to summarize customer support tickets. They need to evaluate whether the summaries capture all the key points from the original tickets. Which evaluation metric is MOST appropriate?
>
> A. BLEU score
> B. ROUGE score
> C. AUC-ROC
> D. Perplexity
>
> **Correct Answer: B** -- ROUGE is the standard metric for summarization because it measures recall (how much of the reference content the summary captures). A (BLEU) is for translation. C (AUC-ROC) is for classification. D (Perplexity) measures language model quality, not summarization quality.

---

## Mistake 12: Not Understanding the Shared Responsibility Model for AI on AWS

### What candidates do wrong
Candidates memorize the general AWS shared responsibility model ("AWS manages security OF the cloud, customer manages security IN the cloud") but do not know how it applies specifically to AI/ML services. They think AWS is responsible for model accuracy, or that customers have no responsibility when using fully managed services like Bedrock.

### Why it's wrong
The shared responsibility model for AI/ML on AWS has specific delineations:

**AWS is responsible for:**
- Physical infrastructure security (data centers, hardware, networking)
- Foundation model provider agreements and availability on Bedrock
- Service-level security (Bedrock API security, SageMaker platform security)
- Encrypting data in transit between services (TLS)
- Maintaining the underlying compute infrastructure

**The customer is responsible for:**
- **Data**: Quality, bias, and appropriateness of training data; PII handling; data classification
- **Model behavior**: Outputs generated by the model, including accuracy, fairness, and safety
- **Access control**: IAM policies, who can invoke models, who can access data
- **Encryption configuration**: Choosing to use KMS keys, configuring encryption at rest
- **Compliance**: Ensuring AI use meets regulatory requirements (HIPAA, GDPR, etc.)
- **Responsible AI**: Implementing guardrails, monitoring for bias, documenting model usage
- **Prompt design**: System prompts, user input validation, prompt injection prevention
- **Output validation**: Checking model outputs before they reach end users

### What to do instead
When a question asks about responsibility, ask: "Is this about the platform/infrastructure or about the application/data?" Platform = AWS. Application/data = customer. On the exam, any question about model fairness, data quality, output safety, or regulatory compliance is ALWAYS the customer's responsibility, even on fully managed services like Bedrock.

### Example question
> A company uses Amazon Bedrock to power a customer-facing chatbot. The chatbot occasionally generates factually incorrect responses. Whose responsibility is it to address this issue under the AWS shared responsibility model?
>
> A. AWS, because Bedrock is a fully managed service
> B. The foundation model provider (e.g., Anthropic, Meta), because they trained the model
> C. The customer, because they are responsible for model outputs and application behavior
> D. Shared equally between AWS and the customer
>
> **Correct Answer: C** -- Under the shared responsibility model, the customer is responsible for the behavior of their application, including model outputs. The customer should implement guardrails, RAG for grounding, prompt engineering, and output validation. AWS provides the infrastructure and access to models, but the customer owns the application layer.

---

## Mistake 13: Confusing AWS Security Services

### What candidates do wrong
Candidates treat CloudTrail, Config, Audit Manager, and Artifact as interchangeable "compliance services." When a question asks about proving regulatory compliance, they pick CloudTrail. When a question asks about API logging, they pick Audit Manager.

### Why it's wrong
Each service has a distinct role in the security and compliance ecosystem:

- **AWS CloudTrail**: Records **API activity** -- who called what API, from which IP, at what time. It answers "who did what and when?" Every API call to AWS services (including Bedrock InvokeModel, SageMaker CreateEndpoint, etc.) is logged. Use for: audit trails, security investigation, forensic analysis.
- **AWS Config**: Tracks **resource configuration changes** over time. It answers "what is the current state of my resources, and how has it changed?" Records configuration history for resources (SageMaker endpoints, S3 bucket policies, IAM roles). Config Rules evaluate whether configurations comply with policies. Use for: configuration compliance, drift detection, change management.
- **AWS Audit Manager**: **Automates compliance evidence collection** against frameworks (SOC 2, HIPAA, GDPR, PCI DSS, NIST, custom frameworks). It aggregates evidence from CloudTrail, Config, and other sources into audit-ready reports. Use for: preparing for audits, continuous compliance assessment, generating compliance reports.
- **AWS Artifact**: A **document repository** for AWS compliance reports and agreements. Download SOC reports, PCI DSS attestation, HIPAA BAA (Business Associate Agreement), ISO certifications. It does not generate evidence or monitor compliance -- it provides AWS's compliance documentation. Use for: accessing AWS's own compliance certifications, signing agreements like BAA.

### What to do instead
Match the question's need to the right tool:
- "Who accessed the model?" or "Track API calls" -- **CloudTrail**
- "Is this resource configured correctly?" or "Configuration changed unexpectedly" -- **Config**
- "Prepare for an audit" or "collect compliance evidence" or "assess against SOC 2/HIPAA" -- **Audit Manager**
- "We need AWS's SOC 2 report" or "sign a HIPAA BAA with AWS" -- **Artifact**

### Example question
> A healthcare company using Amazon Bedrock needs to prepare for an upcoming HIPAA compliance audit. They need to collect and organize evidence showing their AI workloads meet HIPAA requirements. Which service should they use?
>
> A. AWS CloudTrail to generate a HIPAA compliance report
> B. AWS Artifact to download the HIPAA compliance evidence
> C. AWS Audit Manager with a HIPAA assessment framework
> D. AWS Config to verify all resources are HIPAA-compliant
>
> **Correct Answer: C** -- Audit Manager automates evidence collection against the HIPAA framework, aggregating data from CloudTrail, Config, and other sources into audit-ready reports. A logs API calls but does not organize them into compliance evidence. B provides AWS's compliance documents (like the BAA), not the customer's compliance evidence. D checks resource configurations but does not produce a comprehensive compliance assessment.

---

## Mistake 14: Misunderstanding Hallucinations vs Nondeterminism vs Toxicity

### What candidates do wrong
Candidates lump hallucinations, nondeterministic outputs, and toxic content into a single category of "bad model behavior" and apply the same solution to all three. They think lowering temperature stops hallucinations, or that Guardrails fix nondeterminism.

### Why it's wrong
These are three distinct problems with different causes and solutions:

- **Hallucinations**: The model generates factually incorrect information presented confidently as truth. The model does not "know" it is wrong. Cause: the model generates text based on statistical patterns, not factual retrieval. It will produce plausible-sounding but fabricated information when it lacks knowledge. Solutions: RAG (ground responses in retrieved facts), Guardrails grounding checks (detect when responses are not supported by source data), prompt engineering (instruct the model to say "I don't know"), human validation.
- **Nondeterminism**: The model produces different outputs for the same input across multiple runs. This is EXPECTED behavior when temperature > 0 because the model samples from a probability distribution. Cause: stochastic (random) sampling during token generation. Solutions: set temperature to 0 for deterministic output, set a random seed if the model supports it. Note: nondeterminism is not inherently a problem -- it is a feature for creative tasks.
- **Toxicity**: The model generates harmful, offensive, biased, or inappropriate content. Cause: the model learned patterns from training data that included toxic content, or adversarial prompts trigger harmful outputs. Solutions: Guardrails content filters (hate, violence, sexual, misconduct), prompt engineering (system prompt with safety instructions), output filtering, human review.

### What to do instead
Identify the specific problem described in the question:
- "Model makes up facts" or "provides incorrect information confidently" -- **Hallucination** -> RAG + Guardrails grounding checks
- "Model gives different answers each time" or "inconsistent responses" -- **Nondeterminism** -> Lower temperature
- "Model generates offensive content" or "produces harmful output" -- **Toxicity** -> Guardrails content filters

### Example question
> A company's GenAI application provides medical information to patients. The model occasionally generates plausible-sounding treatment recommendations that are not supported by any medical literature. What is this problem called, and which mitigation strategy is MOST effective?
>
> A. Nondeterminism; reduce temperature to 0
> B. Toxicity; enable Guardrails content filters
> C. Hallucination; implement RAG with verified medical literature and enable Guardrails grounding checks
> D. Bias; use SageMaker Clarify to detect biased outputs
>
> **Correct Answer: C** -- The model generating unsupported but plausible information is a hallucination. RAG grounds the model in verified medical literature, and Guardrails grounding checks verify that responses are supported by the retrieved source documents. A misidentifies the problem (the issue is not inconsistent outputs but incorrect ones). B misidentifies the problem (the content is not offensive, just wrong). D misidentifies the problem (this is not bias).

---

## Mistake 15: Thinking Fine-Tuning and Pre-Training Are the Same Thing

### What candidates do wrong
Candidates use "fine-tuning" and "pre-training" interchangeably, or think fine-tuning is just a smaller version of pre-training. When asked about continued pre-training, they describe fine-tuning. They do not understand why you would ever do one versus the other.

### Why it's wrong
Pre-training and fine-tuning are fundamentally different processes with different goals, data requirements, and costs:

**Pre-training:**
- Builds a model from scratch (or extends its base knowledge)
- Uses massive amounts of UNLABELED data (terabytes of text from the internet, books, code)
- The model learns language structure, world knowledge, reasoning patterns
- Takes weeks to months on thousands of GPUs
- Costs millions of dollars
- Done by model providers (OpenAI, Anthropic, Meta, Amazon), not by AWS customers
- **Continued pre-training** is a special case: takes an existing pre-trained model and trains it further on domain-specific unlabeled text to expand its knowledge base (e.g., training a general model on millions of medical research papers). Less expensive than pre-training from scratch but still more expensive than fine-tuning.

**Fine-tuning:**
- Takes an already pre-trained model and adjusts its weights for a specific TASK
- Uses a smaller amount of LABELED data (hundreds to thousands of examples)
- The model learns to perform a specific task better (e.g., classify documents, follow a specific output format, adopt a particular tone)
- Takes hours to days on a few GPUs
- Costs hundreds to thousands of dollars
- Commonly done by AWS customers through Bedrock custom model training or SageMaker

**The key distinction**: Pre-training teaches the model KNOWLEDGE (what it knows). Fine-tuning teaches the model BEHAVIOR (how it responds).

### What to do instead
If the scenario says:
- "The model does not understand medical/legal/financial terminology" -- **Continued pre-training** (expand knowledge)
- "The model understands the domain but does not format outputs correctly" or "needs to adopt a specific tone/style" -- **Fine-tuning** (change behavior)
- "The model needs access to current company data" -- **RAG** (neither pre-training nor fine-tuning)

### Example question
> A financial services company wants to use a foundation model to generate regulatory compliance reports. The model understands general English well but does not know specialized financial regulatory terminology (like "Basel III," "Tier 1 capital ratio," or "countercyclical buffer"). What is the MOST appropriate first step?
>
> A. Fine-tune the model with example compliance reports
> B. Perform continued pre-training using a large corpus of financial regulatory documents
> C. Implement RAG with a database of regulatory terms
> D. Increase the context window to include more regulatory text
>
> **Correct Answer: B** -- The model lacks domain KNOWLEDGE (it does not understand the terminology), so continued pre-training on domain-specific text is the right approach. Fine-tuning (A) would help if the model understood the terms but needed to generate reports in a specific format. RAG (C) helps access specific documents but does not teach the model what the terms mean at a fundamental level. D does not help the model understand new terminology.

---

## Knowledge Gaps

These are 5 topics candidates consistently underestimate. They study the headline concepts but do not go deep enough for the exam.

### 1. Amazon Bedrock Pricing Model
Most candidates know Bedrock is "pay-per-use" but do not understand the three pricing modes: on-demand (per-token, no commitment), provisioned throughput (reserved capacity at a lower per-token rate for high-volume applications), and batch inference (discounted rate for non-real-time processing). Exam questions test whether you can choose the right pricing mode for a workload pattern. Know that on-demand is for variable/experimental workloads, provisioned throughput is for production applications with predictable high volume, and batch is for offline processing where latency is not critical.

### 2. Vector Databases and Embedding Dimensions
Candidates know RAG uses vector databases but do not understand how embeddings work. Know that: an embedding model converts text chunks into dense numerical vectors (e.g., Amazon Titan Embeddings produces 1536-dimensional vectors). Similar texts produce vectors that are close together in vector space. Similarity is measured by cosine similarity or Euclidean distance. Vector databases (OpenSearch, Aurora pgvector, Pinecone) are optimized for approximate nearest neighbor (ANN) search. The chunking strategy (fixed-size, semantic, hierarchical) directly impacts retrieval quality.

### 3. The Full RAG Pipeline in Detail
Most candidates know RAG at a high level but cannot sequence the detailed steps or identify which AWS service handles which step. The full pipeline: (1) Documents stored in S3, (2) Documents chunked (Bedrock Knowledge Bases handles this), (3) Chunks embedded using an embedding model (Amazon Titan Embeddings or Cohere Embed on Bedrock), (4) Vectors stored in a vector database (OpenSearch, Aurora, Pinecone), (5) User query embedded using the SAME embedding model, (6) Similarity search retrieves top-k relevant chunks, (7) Retrieved chunks inserted into the prompt context, (8) Foundation model generates a response grounded in the retrieved context. The exam tests each step individually.

### 4. Bedrock Guardrails Feature Details
Candidates know Guardrails exist but do not know the specific filter categories. Guardrails for Amazon Bedrock include: content filters (configurable strength for hate, insults, sexual, violence, misconduct, and prompt attack categories), denied topics (custom topics the model should refuse to discuss), word filters (profanity list and custom word list), sensitive information filters (PII detection with regex or predefined types, with block or mask actions), and contextual grounding checks (verify response faithfulness to source material and relevance to the query). The exam may ask which specific Guardrails feature addresses a given scenario.

### 5. SageMaker Feature Store and Data Wrangler
These services are tested lightly but candidates skip them entirely. SageMaker Feature Store is a centralized repository to store, share, and manage ML features across teams and models, supporting both online (low-latency serving) and offline (batch training) access. SageMaker Data Wrangler provides a visual interface for data preparation, transformation, and analysis specifically for ML workflows, with 300+ built-in data transformations. Know that Feature Store answers questions about "reusable features across teams" and Data Wrangler answers questions about "visual data preparation for ML."

---

## Trap Questions

These are 5 common exam patterns specifically designed to catch candidates with shallow knowledge.

### Trap 1: The "Managed Service" Misdirection

**Pattern**: The question describes a task that can be done with a purpose-built AWS AI service, but one of the options is "build a custom model with SageMaker." The SageMaker option often includes technically accurate details that make it sound sophisticated.

**Example**: "A company needs to detect the sentiment of customer reviews. Which approach should they use?"
- Option A describes building a custom NLP model with SageMaker using transfer learning and deploying to a real-time endpoint
- Option B says "Use Amazon Comprehend"

**The trap**: Option A is technically valid and sounds more impressive, but the correct answer is B. On the AIF-C01 exam, when a purpose-built AWS AI service can handle the task, it is ALWAYS preferred over a custom SageMaker solution. The exam rewards choosing the simplest, most managed approach. Only choose SageMaker custom training when no purpose-built service exists for the task.

### Trap 2: The "Close Synonym" Service Swap

**Pattern**: Two answer options describe services that sound similar but have fundamentally different purposes. The question is designed so that candidates who memorized service names without understanding purposes will pick the wrong one.

**Example**: "A company needs to search across thousands of internal documents to find relevant information for employee questions."
- Option A: Amazon Comprehend
- Option B: Amazon Kendra

**The trap**: Both services "work with text," but Comprehend analyzes text (sentiment, entities) while Kendra searches across documents. Candidates who only know "Comprehend = text service" will pick A. The correct answer is B. To avoid this trap, know each service's specific INPUT and OUTPUT, not just its general category.

### Trap 3: The "Both Are Partially Right" Split

**Pattern**: A multiple-response question (choose 2) includes four options where two are clearly correct, one is clearly wrong, and one is "sort of right" in a different context. The "sort of right" option is the trap.

**Example**: "A company wants to ensure their GenAI application on Bedrock produces safe, accurate outputs. Which TWO steps should they take? (Choose two.)"
- A. Enable Guardrails for content filtering and grounding checks
- B. Implement RAG with verified data sources
- C. Increase the model's context window
- D. Use SageMaker Model Monitor to track output quality

**The trap**: D sounds reasonable (monitoring is good practice), but Model Monitor is for SageMaker-deployed models, not Bedrock applications. C increases capacity but does not address safety or accuracy. The correct answers are A and B. The exam tests whether you know which service works with which platform.

### Trap 4: The "Correct Concept, Wrong Phase" Shuffle

**Pattern**: The question asks about a specific phase of the ML lifecycle, and the answer options include tools or actions that are correct for a different phase. Candidates who know the tools but not when to use them fall for this.

**Example**: "A data science team is preparing their training dataset and wants to check if the data contains biases against certain demographic groups BEFORE training the model. Which tool should they use?"
- A. SageMaker Model Monitor
- B. SageMaker Clarify pre-training bias analysis
- C. SageMaker Clarify post-training bias analysis
- D. Guardrails for Amazon Bedrock

**The trap**: Both B and C use Clarify, but pre-training bias analysis examines the DATA before training, while post-training bias analysis examines the MODEL after training. The question specifies "before training" so the answer is B. Model Monitor (A) is for production. Guardrails (D) is for Bedrock inference. Candidates who just know "Clarify = bias" will not distinguish pre-training from post-training.

### Trap 5: The "Overkill Solution" Escalation

**Pattern**: The question describes a simple requirement, and the answer options range from simple to complex. The most complex option is technically capable of solving the problem but is wildly disproportionate to the need.

**Example**: "A marketing team wants to use a foundation model on Bedrock to generate social media posts in a consistent brand voice. They have 20 examples of ideal posts. What should they do?"
- A. Perform continued pre-training on the foundation model using the company's marketing corpus
- B. Fine-tune the model using the 20 examples
- C. Use few-shot prompting by including 3-5 examples in the prompt
- D. Build a custom model from scratch using SageMaker

**The trap**: All four options could theoretically work, but the question says "20 examples" and "consistent brand voice." Few-shot prompting (C) is the simplest approach and 20 examples is far too few for continued pre-training or reliable fine-tuning. The exam rewards matching the solution's complexity to the problem's scale. If prompt engineering can solve it, do not fine-tune. If fine-tuning can solve it, do not pre-train. Never build from scratch when existing FMs exist.
