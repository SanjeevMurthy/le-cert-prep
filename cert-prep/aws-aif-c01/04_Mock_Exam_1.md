# AWS Certified AI Practitioner (AIF-C01) - Mock Exam 1

---

## Exam Instructions

| Detail | Value |
|---|---|
| **Exam Code** | AIF-C01 (Version 1.4) |
| **Total Questions** | 65 (50 scored + 15 unscored) |
| **Time Limit** | 90 minutes |
| **Passing Score** | 700 / 1000 |
| **Question Types** | Multiple choice (1 correct from 4), Multiple response (2+ correct from 5+), Ordering (arrange 3-5 steps), Matching (3-7 pairs), Case study (1 scenario, 2-3 questions) |

### How to Take This Mock Exam

1. Set a timer for **90 minutes**.
2. Answer all 65 questions **without** looking at the Answer Key.
3. Mark questions you are unsure about and return to them if time permits.
4. When finished, score yourself using the Answer Key at the bottom.
5. Use the Scoring Guide to interpret your results and identify weak domains.

> **Note:** On the real exam, 15 questions are unscored (used for future exam development). You will not know which questions are unscored. This mock exam treats all 65 questions as scored for practice purposes.

---

## Questions

---

### Q1

A data science team is building a model to predict whether a manufacturing part will fail quality inspection. They have 50,000 labeled records showing pass/fail outcomes along with sensor measurements taken during production. Which machine learning paradigm is BEST suited for this problem?

A. Reinforcement learning where the agent learns from trial-and-error on the production line
B. Unsupervised learning using anomaly detection on unlabeled sensor data
C. Supervised learning using a classification algorithm trained on the labeled dataset
D. Semi-supervised learning using only the sensor measurements without labels

---

### Q2

A retail company uses Amazon Personalize to deliver product recommendations on their e-commerce site. After several months, the recommendation quality has declined. A data engineer discovers that customer purchasing patterns shifted significantly during a recent holiday season. What is the MOST likely cause of the degradation?

A. The Personalize service experienced an internal capacity limitation during peak traffic
B. The model was trained on historical data that no longer reflects current customer behavior
C. Amazon Personalize does not support real-time inference during high-traffic periods
D. The product catalog metadata was corrupted during the holiday period

---

### Q3

An ML engineer is evaluating a binary classification model that predicts whether insurance claims are fraudulent. The dataset contains 98% legitimate claims and 2% fraudulent claims. The model achieves 98% accuracy. Why is accuracy MISLEADING in this scenario?

A. Accuracy cannot be calculated for binary classification problems
B. A model that predicts every claim as legitimate would also achieve 98% accuracy while catching zero fraud
C. Accuracy is only valid when the dataset has more than 10,000 samples
D. The 2% fraudulent claims should be removed before calculating accuracy

---

### Q4

A financial services company wants to extract key information from thousands of scanned loan application forms, including applicant names, addresses, income figures, and signatures. Which AWS service is purpose-built for this task?

A. Amazon Comprehend
B. Amazon Rekognition
C. Amazon Textract
D. Amazon Translate

---

### Q5

A healthcare organization wants to build a voice-enabled virtual assistant that patients can call to schedule appointments, check lab results, and ask billing questions. The assistant must understand natural language spoken over the phone. Which combination of AWS services provides the MOST complete solution?

A. Amazon Polly for speech synthesis and Amazon Comprehend for intent classification
B. Amazon Transcribe for speech-to-text, Amazon Lex for conversational logic, and Amazon Polly for text-to-speech
C. Amazon Rekognition for voice identification and Amazon Translate for language processing
D. Amazon Kendra for search and Amazon Personalize for conversation flow

---

### Q6

A machine learning team notices that their trained model performs exceptionally well on training data but poorly on new, unseen data. Which term BEST describes this behavior?

A. Underfitting
B. Overfitting
C. Regularization
D. Data augmentation

---

### Q7

A logistics company is building a system where autonomous delivery drones learn optimal flight paths by receiving rewards for successful deliveries and penalties for delays or collisions. Which type of machine learning is being used?

A. Supervised learning
B. Unsupervised learning
C. Reinforcement learning
D. Transfer learning

---

### Q8

Which metric is MOST appropriate for evaluating a model that predicts whether patients have a rare disease, where failing to identify a sick patient (false negative) is far more costly than a false alarm (false positive)?

A. Precision
B. Recall (Sensitivity)
C. Specificity
D. F1 Score

---

### Q9

A company has a large collection of unlabeled customer support chat transcripts and wants to discover natural groupings or themes among the conversations without defining categories in advance. Which machine learning approach should they use?

A. Supervised classification with neural networks
B. Unsupervised clustering
C. Supervised regression with decision trees
D. Reinforcement learning with Q-learning

---

### Q10

A media company wants to automatically generate closed captions for their video library in the original spoken language. Which AWS service should they use?

A. Amazon Translate
B. Amazon Polly
C. Amazon Transcribe
D. Amazon Comprehend

---

### Q11

An e-commerce company uses Amazon Fraud Detector to evaluate transactions. During initial deployment they observe that the model flags too many legitimate transactions as fraudulent, frustrating customers. Which action would MOST directly address this problem?

A. Increase the fraud detection threshold score to reduce false positives
B. Remove all fraud examples from the training data
C. Switch from Amazon Fraud Detector to Amazon Rekognition
D. Disable the model and manually review all transactions

---

### Q12

A data scientist is building a regression model to predict house prices. After training, the model produces a mean absolute error (MAE) of $150,000 on training data and $155,000 on validation data. Both values are considered too high for the business requirement. What does this indicate?

A. The model is overfitting the training data
B. The model is underfitting and has high bias
C. The validation dataset is corrupted
D. The model needs fewer training features

---

### Q13

Which stage of the ML pipeline involves converting raw data into a format suitable for model training, including handling missing values, encoding categorical variables, and normalizing numerical features?

A. Model deployment
B. Feature engineering and data preprocessing
C. Hyperparameter tuning
D. Model monitoring

---

### Q14

What is the primary distinction between a foundation model and a task-specific machine learning model?

A. Foundation models can only process text, while task-specific models handle all data types
B. Foundation models are pre-trained on broad datasets and can be adapted to many tasks, while task-specific models are trained for a single purpose
C. Foundation models are always smaller and faster than task-specific models
D. Foundation models do not require any compute resources for inference

---

### Q15

A startup wants to integrate a large language model into their application to generate marketing copy. They have no ML expertise and want the fastest path to production. Which AWS service provides managed access to multiple foundation models through a unified API?

A. Amazon SageMaker Training Jobs
B. Amazon Bedrock
C. Amazon EMR
D. AWS Glue

---

### Q16

A product manager asks the AI team to explain what "tokens" are in the context of large language models. Which explanation is MOST accurate?

A. Tokens are the individual GPU cores used to process the model
B. Tokens are authentication credentials that control API access to the model
C. Tokens are the units of text (words, subwords, or characters) that the model processes as input and generates as output
D. Tokens are the numerical weights stored in the model's neural network layers

---

### Q17

A generative AI application occasionally produces confident-sounding responses that contain factually incorrect information. What is this phenomenon called?

A. Hallucination
B. Overfitting
C. Gradient vanishing
D. Mode collapse

---

### Q18

A developer wants to quickly prototype a generative AI application using foundation models on AWS without writing any code. Which AWS tool allows no-code experimentation with foundation models?

A. Amazon SageMaker Data Wrangler
B. PartyRock (an Amazon Bedrock Playground)
C. AWS CloudFormation
D. Amazon QuickSight

---

### Q19

Which concept in generative AI refers to the mathematical representation of words or text in a high-dimensional numerical space, where semantically similar items are positioned close together?

A. Tokenization
B. Embedding
C. Quantization
D. Serialization

---

### Q20

A company is comparing costs for deploying a generative AI application on Amazon Bedrock. They expect consistent, high-volume traffic 24/7 for their customer service chatbot. Which pricing model would MOST likely reduce their costs compared to on-demand token-based pricing?

A. Provisioned Throughput on Amazon Bedrock
B. Using larger models with higher per-token costs
C. Switching to Amazon Polly for all responses
D. Running inference only during business hours

---

### Q21

A team is building a generative AI solution and needs to understand the difference between transformers and earlier sequence models like RNNs. What is the PRIMARY architectural advantage of the transformer architecture?

A. Transformers use less memory than RNNs
B. Transformers process sequences in parallel using self-attention, rather than sequentially
C. Transformers do not require training data
D. Transformers can only handle sequences shorter than 100 tokens

---

### Q22

A developer is using Amazon Bedrock to build a document summarization feature. They notice that summaries sometimes include information not present in the source document. What is this behavior an example of?

A. Correct abstractive summarization
B. Model hallucination
C. Token overflow
D. Prompt injection

---

### Q23

Which of the following BEST describes the concept of "chunking" in the context of retrieval-augmented generation (RAG)?

A. Dividing the model's neural network into smaller segments for parallel processing
B. Splitting large documents into smaller, semantically meaningful segments for storage in a vector database
C. Compressing the model weights to reduce inference latency
D. Breaking the user's query into individual keywords for search

---

### Q24

A content creation company wants to use generative AI to produce images from text descriptions. Which type of generative model architecture is commonly used for text-to-image generation?

A. Recurrent Neural Network (RNN)
B. Convolutional Neural Network (CNN) for classification
C. Diffusion model
D. Decision tree ensemble

---

### Q25

Amazon Q Business is designed to help enterprise users with which PRIMARY capability?

A. Training custom foundation models from scratch
B. Answering questions and completing tasks using an organization's internal data and knowledge
C. Managing AWS infrastructure provisioning and scaling
D. Performing real-time video stream analysis

---

### Q26

A company is evaluating whether to use a smaller, domain-specific model or a large general-purpose foundation model for their customer support chatbot. The chatbot only needs to answer questions about their specific product line. Which factor MOST favors using a smaller, fine-tuned model?

A. The company wants the model to write poetry and creative fiction
B. Lower inference cost and faster response times for a narrowly scoped use case
C. The company needs the model to handle any topic a customer might raise
D. The company has no domain-specific training data available

---

### Q27

A developer notices that every time they send the exact same prompt to a large language model, they get slightly different responses. What property of LLMs explains this behavior?

A. Determinism
B. Nondeterminism (stochastic sampling during generation)
C. Gradient descent convergence
D. Lossless compression

---

### Q28

A company runs a customer-facing chatbot on Amazon Bedrock with steady traffic during business hours and minimal traffic overnight. They want to optimize costs without impacting daytime performance. Which approach is MOST cost-effective?

A. Use Provisioned Throughput for 24 hours per day
B. Use On-Demand pricing, which automatically scales with traffic patterns
C. Deploy a separate model for nighttime traffic
D. Cache all possible responses in Amazon ElastiCache and never call the model

---

### Q29

Which of the following is a key limitation of large language models that organizations should consider before deployment? (Select TWO.)

A. LLMs cannot process text input
B. LLMs may generate plausible-sounding but factually incorrect information
C. LLMs have a knowledge cutoff date and may lack awareness of recent events
D. LLMs can only generate responses in English
E. LLMs require quantum computing hardware to run

---

### Q30

A solutions architect needs to select a foundation model on Amazon Bedrock for a multilingual customer support application. The application must handle queries in 15 different languages. Which criterion should be given the HIGHEST priority during model selection?

A. The model's ability to generate images
B. The model's training data coverage and performance across the required languages
C. The model's parameter count being the highest available
D. The model's ability to process audio input directly

---

### Q31

A developer is using a foundation model to generate SQL queries from natural language. They want the model to produce more predictable, deterministic outputs rather than creative variations. Which inference parameter adjustment achieves this?

A. Increase the temperature to its maximum value
B. Decrease the temperature close to 0
C. Increase the maximum token length to 4096
D. Set top-p to 1.0

---

### Q32

A legal firm wants to build a system where attorneys can ask natural language questions about their internal case law database and receive answers grounded in their own documents. Which architecture pattern is MOST appropriate?

A. Train a foundation model from scratch on the legal documents
B. Retrieval-Augmented Generation (RAG) using a vector database of their documents with a foundation model
C. Use Amazon Rekognition to scan the legal documents
D. Deploy a standalone keyword search engine with no AI component

---

### Q33

In a RAG architecture, which AWS services can serve as the vector database to store document embeddings? (Select TWO.)

A. Amazon S3
B. Amazon OpenSearch Service (with vector engine)
C. Amazon CloudFront
D. Amazon Aurora PostgreSQL (with pgvector extension)
E. AWS CloudTrail

---

### Q34

A prompt engineer is trying to get a foundation model to perform sentiment analysis on product reviews. They include three example review-sentiment pairs in the prompt before providing the review to be analyzed. Which prompt engineering technique is this?

A. Zero-shot prompting
B. Few-shot prompting
C. Chain-of-thought prompting
D. Prompt injection

---

### Q35

A company wants their foundation model to solve complex multi-step math word problems more accurately. Which prompt engineering technique encourages the model to show intermediate reasoning steps before arriving at the final answer?

A. Zero-shot prompting
B. Few-shot prompting
C. Chain-of-thought prompting
D. System prompt configuration

---

### Q36

An ML team has a foundation model that performs well on general tasks but needs it to excel at generating medical discharge summaries using hospital-specific terminology and formatting. They have 10,000 examples of high-quality discharge summaries. What is the MOST appropriate model customization approach?

A. Prompt engineering with zero-shot techniques
B. Fine-tuning the foundation model on the domain-specific dataset
C. Pre-training a new foundation model from scratch on the 10,000 examples
D. Using Amazon Rekognition to process the summaries

---

### Q37

What is the PRIMARY difference between fine-tuning a foundation model and using in-context learning (prompt engineering)?

A. Fine-tuning is free, while in-context learning has per-token costs
B. Fine-tuning updates the model's weights using additional training data, while in-context learning provides examples within the prompt without changing model weights
C. In-context learning permanently modifies the model, while fine-tuning is temporary
D. Fine-tuning can only be performed on models smaller than 1 billion parameters

---

### Q38

A product team wants to use Amazon Bedrock Agents to automate a workflow where the AI assistant looks up customer order status from a database, checks shipping carrier APIs, and sends notification emails. What capability of Agents for Amazon Bedrock makes this possible?

A. Agents can directly modify the foundation model's weights during the workflow
B. Agents can orchestrate multi-step tasks by defining action groups that invoke Lambda functions and API calls
C. Agents replace the need for any foundation model by using rule-based logic
D. Agents can only respond to questions and cannot take actions

---

### Q39

A company fine-tuned a model using Reinforcement Learning from Human Feedback (RLHF). What is the PRIMARY goal of RLHF?

A. To reduce the size of the model's parameter count
B. To align the model's outputs with human preferences and values
C. To eliminate the need for pre-training the model
D. To convert the model from text generation to image generation

---

### Q40

Which metrics are commonly used to evaluate the quality of text generated by a foundation model, particularly for tasks like summarization and translation? (Select TWO.)

A. Mean Squared Error (MSE)
B. ROUGE (Recall-Oriented Understudy for Gisting Evaluation)
C. Area Under the ROC Curve (AUC-ROC)
D. BLEU (Bilingual Evaluation Understudy)
E. R-squared

---

### Q41

A developer is building a chatbot that must access a company knowledge base. They configure RAG with Amazon Bedrock Knowledge Bases and notice the responses sometimes lack relevant context. Which adjustment is MOST likely to improve retrieval quality?

A. Increase the temperature parameter to 1.0
B. Adjust the chunking strategy and chunk size to better align with the document structure
C. Switch the foundation model to one that generates images
D. Disable the vector database and rely solely on the foundation model's training data

---

### Q42

A company is deciding between using a pre-trained foundation model as-is, fine-tuning it, or pre-training a new model from scratch for their use case. Arrange the following approaches in order from LEAST to MOST expensive and time-consuming.

1. Prompt engineering with a pre-trained model (no model modification)
2. Fine-tuning a pre-trained foundation model on domain data
3. Pre-training a new foundation model from scratch on a massive dataset
4. Continued pre-training on domain-specific corpus followed by task-specific fine-tuning

Order the items from least to most expensive:

A. 1, 2, 4, 3
B. 1, 2, 3, 4
C. 2, 1, 3, 4
D. 3, 4, 2, 1

---

### Q43

An enterprise uses Amazon Bedrock to power an internal knowledge assistant. They want to evaluate how well the model's responses align with reference answers provided by subject matter experts. Which evaluation approach on Amazon Bedrock supports this?

A. Amazon Bedrock Model Evaluation using automatic evaluation with built-in metrics
B. Amazon CloudWatch Logs analysis
C. Amazon S3 object versioning comparison
D. AWS Config rule evaluation

---

### Q44

A developer wants the foundation model to generate a product description that is creative and varied. Which combination of inference parameters achieves this?

A. Temperature = 0.0, Top-p = 0.1
B. Temperature = 0.9, Top-p = 0.95
C. Temperature = 0.0, Max tokens = 10
D. Temperature = 0.1, Top-p = 0.01

---

### Q45

A solutions architect is designing a RAG pipeline for a financial services company. The pipeline must: (1) ingest PDF reports, (2) split them into chunks, (3) generate embeddings, and (4) store embeddings for retrieval. Arrange these steps in the CORRECT order.

1. Store embedding vectors in a vector database
2. Generate embeddings for each chunk using an embedding model
3. Split documents into appropriately sized chunks
4. Ingest and parse the source PDF documents

A. 4, 3, 2, 1
B. 4, 2, 3, 1
C. 3, 4, 1, 2
D. 1, 2, 3, 4

---

### Q46

A company has deployed a customer-facing generative AI chatbot using Amazon Bedrock. The CISO is concerned about the model generating responses that include toxic language, personally identifiable information (PII), or content that violates company policies. Which AWS feature is specifically designed to address these concerns?

A. Amazon Bedrock Guardrails
B. Amazon CloudFront WAF rules
C. Amazon VPC Network ACLs
D. AWS Shield Advanced

---

### Q47

A data science team discovers that their hiring recommendation model consistently scores male candidates higher than equally qualified female candidates. This is an example of what type of AI issue?

A. Model overfitting
B. Algorithmic bias
C. Gradient vanishing
D. Feature scaling error

---

### Q48

Which AWS service helps detect and measure bias in datasets and model predictions, providing metrics like Class Imbalance (CI) and Difference in Proportions of Labels (DPL)?

A. Amazon Rekognition
B. Amazon SageMaker Clarify
C. Amazon Personalize
D. Amazon Transcribe

---

### Q49

A company is deploying a generative AI model for automated content moderation. They want to ensure a human reviewer is involved when the model's confidence is below a certain threshold. Which AWS service enables this human-in-the-loop workflow?

A. Amazon Mechanical Turk alone
B. Amazon Augmented AI (A2I)
C. Amazon SageMaker Autopilot
D. Amazon Comprehend Medical

---

### Q50

An ML team is documenting their model's intended use cases, performance benchmarks, ethical considerations, and known limitations for internal governance review. Which AWS feature provides a standardized framework for this documentation?

A. Amazon SageMaker Model Cards
B. Amazon CloudWatch Dashboards
C. AWS CloudFormation Templates
D. Amazon S3 Object Tags

---

### Q51

A company discovers that their sentiment analysis model performs well on English-language reviews but poorly on reviews written in other languages, despite being advertised as multilingual. This discrepancy is MOST likely caused by which issue?

A. The model has too many parameters
B. Training data bias, with the dataset being predominantly English-language examples
C. The model's inference endpoint is in a US-based AWS region
D. The sentiment labels are incorrectly formatted

---

### Q52

A team is building a responsible AI framework and wants to understand the environmental impact of their model training. Which AWS instance type is designed to be more energy-efficient for ML training workloads?

A. Amazon EC2 M5 general-purpose instances
B. Amazon EC2 Trn1 instances powered by AWS Trainium chips
C. Amazon EC2 T3 burstable instances
D. Amazon EC2 R6g memory-optimized instances

---

### Q53

A machine learning model exhibits high variance. Which of the following is MOST likely true about this model?

A. It performs equally poorly on both training and test data
B. It performs well on training data but poorly on unseen test data
C. It has too few features to capture patterns
D. It uses too simple of an algorithm for the problem complexity

---

### Q54

A product manager wants to provide end users with explanations for why a model made a particular prediction, such as which input features most influenced the output. Which concept does this represent?

A. Model compression
B. Model explainability and interpretability
C. Model serialization
D. Model quantization

---

### Q55

Which AWS service should a security team use to automatically discover and classify sensitive data, including PII, across S3 buckets that are used as training data for ML models?

A. Amazon Inspector
B. Amazon GuardDuty
C. Amazon Macie
D. AWS Config

---

### Q56

A company uses Amazon Bedrock to process customer inquiries. They want to ensure that all API calls to Bedrock, including which models were invoked and by whom, are logged for audit purposes. Which AWS service provides this capability?

A. Amazon CloudWatch Metrics
B. AWS CloudTrail
C. Amazon S3 Access Logs
D. AWS Trusted Advisor

---

### Q57

A security architect needs to ensure that data sent from their VPC to Amazon Bedrock never traverses the public internet. Which AWS networking feature achieves this?

A. Amazon CloudFront distribution
B. AWS PrivateLink (VPC endpoint)
C. AWS Direct Connect to an on-premises data center
D. Internet Gateway with a NAT Gateway

---

### Q58

In the AWS Shared Responsibility Model as it applies to Amazon Bedrock, which of the following is the CUSTOMER'S responsibility?

A. Patching the underlying infrastructure that hosts foundation models
B. Ensuring physical security of AWS data centers
C. Managing IAM policies that control which users can invoke specific models
D. Maintaining the availability of the Bedrock API endpoints

---

### Q59

A compliance officer needs to obtain AWS SOC 2 and ISO 27001 audit reports to satisfy their organization's regulatory requirements. Which AWS service provides on-demand access to these compliance reports?

A. AWS Audit Manager
B. AWS Artifact
C. AWS Config
D. Amazon Inspector

---

### Q60

A development team is using Amazon Bedrock and wants to implement the principle of least privilege. They need to ensure that only the ML team can invoke specific foundation models while preventing other teams from accessing them. Which approach is CORRECT?

A. Create IAM policies that allow bedrock:InvokeModel only for specific model ARNs and attach them to the ML team's IAM role
B. Use Amazon S3 bucket policies to restrict model access
C. Configure VPC security groups to filter Bedrock API calls by team
D. Use Amazon Route 53 to route different teams to different Bedrock endpoints

---

### Q61

A company stores sensitive customer data in Amazon S3 that is used for model training. They need to encrypt this data at rest and manage the encryption keys with automatic rotation. Which AWS service should they use for key management?

A. AWS Secrets Manager
B. AWS Key Management Service (KMS)
C. AWS Certificate Manager
D. Amazon Cognito

---

### Q62

A security team is concerned about prompt injection attacks where malicious users craft inputs designed to override the AI system's instructions and extract sensitive information. Which combination of defenses provides the MOST comprehensive protection? (Select TWO.)

A. Implement input validation and sanitization to filter potentially malicious prompt patterns
B. Increase the model's temperature to maximum
C. Configure Amazon Bedrock Guardrails with content filtering policies and denied topics
D. Store all prompts in Amazon S3 Glacier for archival
E. Disable all logging to prevent attackers from seeing model behavior

---

### Q63

A company needs to maintain a complete audit trail of all configuration changes to their AI/ML resources for compliance purposes. Which AWS service continuously monitors and records AWS resource configurations?

A. AWS CloudTrail
B. AWS Config
C. Amazon CloudWatch Logs
D. AWS Trusted Advisor

---

### Q64

Match each AWS service with its PRIMARY function related to AI governance and compliance.

| Service | Function |
|---|---|
| 1. AWS Audit Manager | A. Provides on-demand access to AWS compliance reports and agreements |
| 2. AWS Artifact | B. Records API calls for security analysis and auditing |
| 3. AWS CloudTrail | C. Continuously assesses and automates evidence collection for audits |

A. 1-C, 2-A, 3-B
B. 1-A, 2-B, 3-C
C. 1-B, 2-C, 3-A
D. 1-C, 2-B, 3-A

---

### Q65 — Case Study

**Scenario:**

GreenLeaf Financial is a mid-size financial services company that wants to build an AI-powered document processing and customer interaction platform. They have the following requirements:

- **Requirement 1:** Automatically extract structured data (account numbers, transaction amounts, dates, signatures) from thousands of scanned paper bank statements uploaded as PDFs.
- **Requirement 2:** Build a customer-facing chatbot that answers questions about GreenLeaf's financial products by referencing their internal product documentation, regulatory filings, and FAQ database. The chatbot must not hallucinate or provide information not grounded in their documents.
- **Requirement 3:** All data must be encrypted at rest and in transit. API access must be logged. Only the AI platform team should be able to invoke foundation models. The company must comply with SOC 2 requirements.

**Q65a.** Which AWS service is BEST suited to address Requirement 1 (extracting structured data from scanned bank statements)?

A. Amazon Comprehend
B. Amazon Textract
C. Amazon Rekognition
D. Amazon Translate

**Q65b.** Which architecture pattern and AWS services should GreenLeaf use to address Requirement 2 (a grounded, document-aware chatbot)?

A. Fine-tune a foundation model on all of GreenLeaf's documents and deploy it as a standalone chatbot
B. Use Amazon Bedrock with Knowledge Bases (RAG) backed by a vector database, combined with Guardrails for Bedrock to prevent hallucinated or off-topic responses
C. Use Amazon Lex with keyword matching rules against the FAQ database only
D. Deploy Amazon Kendra as a standalone search engine without any generative AI component

**Q65c.** Which combination of AWS services addresses Requirement 3 (security, access control, and compliance)?

A. AWS KMS for encryption, AWS CloudTrail for API logging, IAM policies for access control, and AWS Artifact for SOC 2 reports
B. Amazon S3 versioning for encryption, Amazon CloudWatch for access control, and AWS Trusted Advisor for SOC 2 compliance
C. Amazon Macie for encryption, Amazon Inspector for API logging, and AWS Config for SOC 2 reports
D. AWS Shield for encryption, Amazon GuardDuty for access control, and AWS Audit Manager as the sole SOC 2 solution

---

## Answer Key

---

### Q1 — Answer: C

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **C is correct:** This is a classic supervised classification problem. The company has 50,000 labeled records (pass/fail outcomes) paired with input features (sensor measurements). A classification algorithm learns the mapping from sensor readings to pass/fail labels.
- **A is wrong:** Reinforcement learning involves an agent learning through interaction with an environment using rewards and penalties. Quality inspection prediction from historical data is not an interactive environment problem.
- **B is wrong:** Anomaly detection is an unsupervised technique that identifies unusual patterns. While it could detect some failures, the company already has labeled data, making supervised learning the superior choice since it directly learns the pass/fail boundary.
- **D is wrong:** Semi-supervised learning is useful when labeled data is scarce. With 50,000 labeled records, there is ample labeled data for fully supervised learning.

---

### Q2 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** This describes data drift (or concept drift), where the statistical properties of the target variable change over time. The model was trained on pre-holiday purchasing patterns that no longer represent current behavior. This is a common MLOps challenge requiring model retraining with fresh data.
- **A is wrong:** Amazon Personalize is a managed service that auto-scales. Capacity limitations would cause errors or latency, not degraded recommendation quality.
- **C is wrong:** Amazon Personalize supports real-time inference regardless of traffic volume, as it is a fully managed service with auto-scaling capabilities.
- **D is wrong:** While data corruption is possible, the question specifically states that purchasing patterns shifted, pointing to data drift rather than data corruption.

---

### Q3 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** With a 98/2 class imbalance, a naive model that always predicts "legitimate" achieves 98% accuracy while detecting zero fraud. This illustrates why accuracy is misleading for imbalanced datasets. Metrics like precision, recall, F1 score, or AUC-ROC are far more informative for this use case.
- **A is wrong:** Accuracy is a valid metric for binary classification; it is simply not the best metric when classes are severely imbalanced.
- **C is wrong:** Accuracy has no minimum sample size requirement. The issue is class imbalance, not dataset size.
- **D is wrong:** Removing the minority class would eliminate the very thing the model is trying to detect. The fraudulent claims are the target class.

---

### Q4 — Answer: C

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **C is correct:** Amazon Textract is purpose-built for extracting text, forms, and tables from scanned documents and images. It can identify key-value pairs (name: John Smith), tables, and even detect signatures, making it ideal for processing loan applications.
- **A is wrong:** Amazon Comprehend performs natural language processing (NLP) tasks like sentiment analysis, entity recognition, and topic modeling on already-extracted text. It does not perform OCR or document extraction from scanned images.
- **B is wrong:** Amazon Rekognition is an image and video analysis service for tasks like object detection, facial recognition, and content moderation. It is not designed for structured document data extraction.
- **D is wrong:** Amazon Translate converts text between languages. It has no document extraction or OCR capability.

---

### Q5 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** This combination covers the entire voice assistant pipeline: Amazon Transcribe converts spoken language to text (speech-to-text), Amazon Lex handles conversational AI with intent recognition and dialog management, and Amazon Polly converts the bot's text responses back to natural-sounding speech (text-to-speech).
- **A is wrong:** While Polly provides speech synthesis, Amazon Comprehend performs NLP analysis (sentiment, entities) but does not manage conversational dialog flows with intents, slots, and session management like Lex does.
- **C is wrong:** Rekognition analyzes images and video, not voice. Translate converts text between languages, not into conversational logic.
- **D is wrong:** Kendra is an enterprise search service. Personalize provides recommendations. Neither handles conversational dialog management or speech processing.

---

### Q6 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** Overfitting occurs when a model memorizes the training data (including noise and outliers) rather than learning generalizable patterns. The hallmark symptom is high training performance but poor performance on unseen data.
- **A is wrong:** Underfitting is the opposite — the model performs poorly on both training and test data because it is too simple to capture the underlying patterns.
- **C is wrong:** Regularization is a technique used to prevent overfitting (e.g., L1, L2 regularization, dropout). It is a solution, not a description of the problem.
- **D is wrong:** Data augmentation is a technique for expanding training data to improve model generalization. It is a remediation strategy, not the name of the problem.

---

### Q7 — Answer: C

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **C is correct:** Reinforcement learning (RL) involves an agent (the drone) learning to make decisions by interacting with an environment (flight space) and receiving rewards (successful delivery) or penalties (delays, collisions). This trial-and-error optimization of sequential decisions is the defining characteristic of RL.
- **A is wrong:** Supervised learning requires labeled input-output pairs. While you could train a model on labeled flight path data, the scenario describes learning through rewards and penalties, which is the RL paradigm.
- **B is wrong:** Unsupervised learning discovers hidden patterns in unlabeled data. The drone scenario involves explicit reward signals, not pattern discovery from unlabeled data.
- **D is wrong:** Transfer learning involves taking a model trained on one task and adapting it to another. The scenario describes learning from scratch through environmental interaction.

---

### Q8 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** Recall (sensitivity) measures the proportion of actual positive cases that the model correctly identifies: TP / (TP + FN). When false negatives are extremely costly (missing a sick patient), maximizing recall ensures the model catches as many true positive cases as possible.
- **A is wrong:** Precision measures TP / (TP + FP). High precision minimizes false positives but may miss true positives. In this scenario, false negatives are more costly than false positives.
- **C is wrong:** Specificity measures TN / (TN + FP), which focuses on correctly identifying negative cases (healthy patients). The priority here is catching sick patients, not confirming healthy ones.
- **D is wrong:** F1 Score is the harmonic mean of precision and recall, balancing both. When false negatives are specifically more costly, recall alone is more directly aligned with the priority.

---

### Q9 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** Unsupervised clustering algorithms (e.g., k-means, hierarchical clustering) discover natural groupings in data without predefined labels. This matches the requirement to find themes in unlabeled chat transcripts.
- **A is wrong:** Supervised classification requires labeled data (predefined categories). The company explicitly wants to discover categories without defining them in advance.
- **C is wrong:** Regression predicts continuous numerical values, not groupings or categories. It also requires labeled data.
- **D is wrong:** Reinforcement learning with Q-learning involves sequential decision-making with rewards. Discovering topics in text data is not a decision-making or optimization problem.

---

### Q10 — Answer: C

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **C is correct:** Amazon Transcribe is an automatic speech recognition (ASR) service that converts speech to text. It directly produces transcriptions that can be used as closed captions in the original spoken language.
- **A is wrong:** Amazon Translate converts text from one language to another. The requirement is to generate captions in the original language, not translate them.
- **B is wrong:** Amazon Polly converts text to speech (TTS). The company needs the opposite — speech to text.
- **D is wrong:** Amazon Comprehend analyzes text for sentiment, entities, and topics. It does not convert speech to text.

---

### Q11 — Answer: A

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **A is correct:** Amazon Fraud Detector assigns a score to each transaction. By increasing the threshold score required to flag a transaction as fraudulent, the model becomes more conservative in its fraud predictions, reducing false positives (legitimate transactions flagged as fraud) at the cost of potentially missing some true fraud.
- **B is wrong:** Removing all fraud examples would prevent the model from learning what fraud looks like, making it completely ineffective at detecting any fraud.
- **C is wrong:** Amazon Rekognition is an image and video analysis service. It has no fraud detection capability for financial transactions.
- **D is wrong:** Manual review of all transactions is not scalable and defeats the purpose of deploying an automated fraud detection system.

---

### Q12 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** When both training error and validation error are high and similar, the model is underfitting (high bias). The model is too simple to capture the complexity of the relationship between features and house prices. Solutions include adding more features, using a more complex model, or reducing regularization.
- **A is wrong:** Overfitting would show low training error and significantly higher validation error (a large gap). Here, both errors are similarly high.
- **C is wrong:** There is no evidence the validation data is corrupted. The errors being close on both sets suggests a consistent model limitation.
- **D is wrong:** Removing features would likely make underfitting worse, not better. The model may actually need more features.

---

### Q13 — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML

**Explanation:**
- **B is correct:** Feature engineering and data preprocessing encompass the steps that transform raw data into model-ready format: handling missing values (imputation or removal), encoding categorical variables (one-hot encoding, label encoding), normalizing/scaling numerical features, and engineering new features from existing data.
- **A is wrong:** Model deployment is the stage where a trained model is made available to serve predictions in a production environment.
- **C is wrong:** Hyperparameter tuning involves optimizing the model's configuration parameters (learning rate, number of layers, etc.) to improve performance. It happens after data preparation.
- **D is wrong:** Model monitoring occurs after deployment and involves tracking model performance, data drift, and degradation over time in production.

---

### Q14 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** Foundation models (e.g., GPT, Claude, Llama) are pre-trained on massive, diverse datasets using self-supervised learning, giving them broad capabilities. They can then be adapted to specific downstream tasks through fine-tuning or prompt engineering. Task-specific models are trained for a single purpose from the start.
- **A is wrong:** Foundation models are multimodal — many can process text, images, code, and other data types. They are not limited to text.
- **C is wrong:** Foundation models are typically much larger than task-specific models, often with billions of parameters.
- **D is wrong:** All models require compute resources for inference. Foundation models often require significant GPU/accelerator resources due to their size.

---

### Q15 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** Amazon Bedrock provides a fully managed, serverless API that gives access to a choice of foundation models from Amazon (Titan), Anthropic (Claude), Meta (Llama), Cohere, AI21 Labs, Stability AI, and others through a single unified API. It requires no ML expertise and is the fastest path to integrating FMs into applications.
- **A is wrong:** SageMaker Training Jobs is for training custom models, which requires significant ML expertise and is not the fastest path to production for using existing foundation models.
- **C is wrong:** Amazon EMR is a big data processing service for running Apache Spark, Hadoop, etc. It is not designed for serving foundation models.
- **D is wrong:** AWS Glue is an ETL (extract, transform, load) service for data preparation and integration. It does not provide access to foundation models.

---

### Q16 — Answer: C

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **C is correct:** In the context of LLMs, tokens are the fundamental units of text that the model reads and generates. Tokenization breaks text into subword pieces (e.g., "unhappiness" might become "un", "happi", "ness"). Models process token sequences, and pricing is often based on input/output token counts.
- **A is wrong:** GPU cores are hardware components. While GPUs process tokens, the tokens themselves are text units, not hardware.
- **B is wrong:** API authentication tokens (like API keys) are a completely different concept from LLM text tokens. The question specifically asks about tokens in the LLM context.
- **D is wrong:** Model weights are the learned numerical parameters stored in the neural network. Tokens are the text units that are processed by those weights.

---

### Q17 — Answer: A

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **A is correct:** Hallucination refers to when a generative AI model produces content that sounds plausible and confident but is factually incorrect, fabricated, or unsupported by the training data. This is one of the most significant challenges with deploying LLMs in production.
- **B is wrong:** Overfitting is when a model memorizes training data and fails to generalize. It does not specifically refer to generating false information in outputs.
- **C is wrong:** Gradient vanishing is a training problem where gradients become too small during backpropagation, preventing effective learning. It is a model training issue, not an output quality issue.
- **D is wrong:** Mode collapse is a problem specific to GANs (Generative Adversarial Networks) where the generator produces only a limited variety of outputs. It does not describe factually incorrect outputs from LLMs.

---

### Q18 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** PartyRock is an Amazon Bedrock Playground that allows users to experiment with foundation models through a no-code, drag-and-drop interface. Users can build generative AI applications by combining widgets without writing any code, making it ideal for rapid prototyping.
- **A is wrong:** SageMaker Data Wrangler is a data preparation tool for cleaning and transforming data for ML, not for prototyping generative AI applications.
- **C is wrong:** AWS CloudFormation is an infrastructure-as-code service for provisioning AWS resources using templates. It requires technical expertise and is not designed for AI experimentation.
- **D is wrong:** Amazon QuickSight is a business intelligence and visualization service. It does not provide access to foundation models for generative AI experimentation.

---

### Q19 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** Embeddings are dense numerical vector representations of text (or other data types) in a high-dimensional space. They capture semantic meaning such that semantically similar items (e.g., "king" and "monarch") have similar vector representations (close in the vector space). Embeddings are fundamental to RAG, semantic search, and recommendation systems.
- **A is wrong:** Tokenization is the process of splitting text into tokens (subwords or words). It produces discrete units, not continuous numerical vectors representing semantic meaning.
- **C is wrong:** Quantization is a model compression technique that reduces the precision of model weights (e.g., from 32-bit to 8-bit) to decrease model size and inference cost.
- **D is wrong:** Serialization is the process of converting an object into a format that can be stored or transmitted (e.g., saving a model to disk). It is a software engineering concept, not a semantic representation concept.

---

### Q20 — Answer: A

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **A is correct:** Provisioned Throughput on Amazon Bedrock reserves a fixed amount of model processing capacity for a committed term. For applications with consistent, high-volume, 24/7 traffic, provisioned throughput provides a predictable cost that is typically lower than on-demand per-token pricing at high usage levels.
- **B is wrong:** Using larger models with higher per-token costs would increase costs, not reduce them.
- **C is wrong:** Amazon Polly is a text-to-speech service, not a replacement for a generative AI chatbot powered by an LLM.
- **D is wrong:** Restricting inference to business hours only would degrade the 24/7 customer service requirement and does not address the cost optimization goal.

---

### Q21 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** The self-attention mechanism is the transformer's key innovation. Unlike RNNs, which process tokens sequentially (one after another), transformers use self-attention to process all tokens in a sequence simultaneously in parallel. This allows them to capture long-range dependencies more effectively and enables much faster training on modern hardware.
- **A is wrong:** Transformers often use more memory than RNNs because they compute attention scores between all pairs of tokens, resulting in quadratic memory complexity with sequence length.
- **C is wrong:** Transformers absolutely require training data — typically massive amounts of it. They are not trained without data.
- **D is wrong:** Modern transformers can handle very long sequences (thousands to millions of tokens), far exceeding 100 tokens. Context window sizes have grown dramatically.

---

### Q22 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** When a summarization model includes information not present in the source document, this is hallucination. The model is generating plausible-sounding content that is not grounded in the provided text, which is a well-known limitation of generative AI models.
- **A is wrong:** Abstractive summarization rephrases content using different words, but the information should still be derived from the source. Adding fabricated information goes beyond abstractive summarization into hallucination.
- **C is wrong:** Token overflow refers to exceeding the model's context window limit, which would cause truncation or an error, not fabricated content.
- **D is wrong:** Prompt injection is a security attack where malicious input manipulates the model's behavior. The scenario describes unintentional fabrication, not a deliberate attack.

---

### Q23 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** In RAG, chunking refers to dividing large source documents into smaller, semantically meaningful segments (chunks) before generating embeddings and storing them in a vector database. Proper chunking ensures that retrieved passages are relevant and appropriately sized for the model's context window.
- **A is wrong:** Dividing neural networks into segments describes model parallelism, a distributed training technique, not chunking in the RAG context.
- **C is wrong:** Compressing model weights describes quantization or pruning, not document chunking.
- **D is wrong:** Breaking a query into keywords describes keyword extraction or query parsing, not the document-side chunking process in RAG.

---

### Q24 — Answer: C

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **C is correct:** Diffusion models (e.g., Stable Diffusion, DALL-E) are the predominant architecture for modern text-to-image generation. They work by learning to gradually denoise random noise into coherent images, guided by text embeddings from the prompt.
- **A is wrong:** RNNs are designed for sequential data processing (text, time series) and are not used for image generation.
- **B is wrong:** CNNs for classification are discriminative models that categorize images into classes. They do not generate new images from text descriptions.
- **D is wrong:** Decision tree ensembles (Random Forests, XGBoost) are tabular data models for classification and regression. They cannot generate images.

---

### Q25 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** Amazon Q Business is an AI-powered assistant that connects to an organization's internal data sources (documents, wikis, databases, ticketing systems) and allows employees to ask natural language questions, get answers, and complete tasks based on the company's own information.
- **A is wrong:** Amazon Q Business does not train custom foundation models. It uses existing foundation models connected to enterprise data.
- **C is wrong:** Infrastructure management is handled by services like AWS CloudFormation, CDK, and the AWS Management Console, not Amazon Q Business.
- **D is wrong:** Real-time video analysis is the domain of Amazon Rekognition and Amazon Kinesis Video Streams, not Amazon Q Business.

---

### Q26 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** For a narrowly scoped use case (only answering questions about specific products), a smaller fine-tuned model offers lower inference costs (fewer parameters to process), faster response times, and can be highly accurate within its domain. The cost-performance tradeoff favors smaller models when the scope is limited.
- **A is wrong:** Poetry and creative fiction require broad general knowledge and creativity, which favors larger general-purpose models, not smaller domain-specific ones.
- **C is wrong:** Handling any topic favors larger general-purpose models with broad training data, not smaller specialized models.
- **D is wrong:** Without domain-specific training data, fine-tuning a smaller model is not feasible. Fine-tuning requires labeled domain data.

---

### Q27 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** LLMs use stochastic (probabilistic) sampling during text generation. At each step, the model selects the next token from a probability distribution rather than always choosing the most probable token. This sampling process introduces randomness, causing different outputs from the same input — a property called nondeterminism.
- **A is wrong:** Determinism means producing the same output for the same input every time. The scenario describes the opposite behavior.
- **C is wrong:** Gradient descent convergence is a training concept where the loss function reaches a minimum. It does not relate to inference-time output variability.
- **D is wrong:** Lossless compression preserves all original data. It is a data storage concept unrelated to inference behavior.

---

### Q28 — Answer: B

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** On-Demand pricing on Amazon Bedrock charges only for the tokens processed. During low-traffic nighttime periods, the cost naturally drops because fewer tokens are processed. This is more cost-effective than paying for provisioned throughput that would sit mostly idle overnight.
- **A is wrong:** Provisioned Throughput charges a flat rate regardless of usage. Paying for 24-hour provisioned capacity when nighttime traffic is minimal wastes money.
- **C is wrong:** Deploying a separate model adds operational complexity without addressing the core cost optimization. On-Demand pricing inherently handles variable traffic.
- **D is wrong:** Caching all possible responses is impractical for a chatbot that handles diverse customer queries. The combinatorial space of possible questions makes full caching infeasible.

---

### Q29 — Answer: B, C

**Domain:** Domain 2 — Fundamentals of Generative AI

**Explanation:**
- **B is correct:** Hallucination is a well-documented limitation of LLMs. They can generate confident, well-structured responses that contain fabricated facts, incorrect citations, or misleading information.
- **C is correct:** LLMs are trained on data up to a certain date and do not have awareness of events that occurred after their training cutoff. This means they may provide outdated information on recent topics.
- **A is wrong:** LLMs are fundamentally designed to process text input. Text processing is their core capability.
- **D is wrong:** Many modern LLMs are multilingual and can generate responses in dozens of languages.
- **E is wrong:** LLMs run on GPUs and specialized accelerators (like AWS Trainium and Inferentia). Quantum computing is not required.

---

### Q30 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** For a multilingual application supporting 15 languages, the most critical selection criterion is the model's training data coverage and demonstrated performance across those specific languages. A model trained predominantly on English will perform poorly on underrepresented languages regardless of its other capabilities.
- **A is wrong:** Image generation capability is irrelevant for a text-based customer support application.
- **C is wrong:** A higher parameter count does not guarantee better multilingual performance. A smaller model with strong multilingual training data may outperform a larger English-centric model.
- **D is wrong:** Processing audio directly is not required for a text-based customer support application. Audio can be handled by a separate speech-to-text service if needed.

---

### Q31 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Temperature controls the randomness of the model's output distribution. A temperature near 0 makes the model nearly deterministic, heavily favoring the most probable tokens. For SQL generation, where correctness and consistency are critical, low temperature produces more reliable, predictable outputs.
- **A is wrong:** Maximum temperature increases randomness, producing highly varied and potentially incorrect SQL queries. This is the opposite of what is needed.
- **C is wrong:** Max token length controls the maximum output length, not the determinism of the output. It does not affect how the model selects tokens.
- **D is wrong:** Top-p = 1.0 means the model considers the entire vocabulary probability distribution, which maximizes rather than reduces variability.

---

### Q32 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** RAG is the ideal architecture for this use case. The firm's documents are chunked, embedded, and stored in a vector database. When an attorney asks a question, the system retrieves relevant document passages and provides them as context to the foundation model, ensuring answers are grounded in the firm's actual case law.
- **A is wrong:** Training a foundation model from scratch requires enormous amounts of data, compute, and expertise. It is impractical for a single firm's document corpus and is vastly more expensive than RAG.
- **C is wrong:** Rekognition is for image and video analysis, not legal document question-answering.
- **D is wrong:** A keyword search engine can find relevant documents but cannot generate natural language answers that synthesize information across multiple sources, which is a key benefit of RAG.

---

### Q33 — Answer: B, D

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Amazon OpenSearch Service supports a vector engine (k-NN plugin) that can store and search embedding vectors, making it a valid vector database option for RAG architectures on AWS.
- **D is correct:** Amazon Aurora PostgreSQL with the pgvector extension supports vector storage and similarity search, making it another valid vector database option within the AWS ecosystem.
- **A is wrong:** Amazon S3 is an object storage service. It stores files but does not provide vector similarity search capabilities.
- **C is wrong:** Amazon CloudFront is a content delivery network (CDN) for caching and distributing web content. It has no vector storage or search capabilities.
- **E is wrong:** AWS CloudTrail is an auditing service that logs API calls. It has no relevance to vector storage or search.

---

### Q34 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Few-shot prompting provides the model with a small number of example input-output pairs (in this case, three review-sentiment examples) before the actual task. The model uses these examples to understand the expected format and behavior without any weight updates.
- **A is wrong:** Zero-shot prompting provides no examples — only the task instruction. The model is expected to perform the task based on its pre-trained knowledge alone.
- **C is wrong:** Chain-of-thought prompting encourages the model to show its step-by-step reasoning process. It is not about providing input-output examples.
- **D is wrong:** Prompt injection is a security attack technique, not a legitimate prompt engineering method.

---

### Q35 — Answer: C

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **C is correct:** Chain-of-thought (CoT) prompting instructs or demonstrates for the model to break down complex problems into intermediate reasoning steps before producing the final answer. This has been shown to significantly improve accuracy on math, logic, and multi-step reasoning tasks.
- **A is wrong:** Zero-shot prompting does not provide examples or explicit reasoning guidance. It relies on the model's pre-trained capabilities alone.
- **B is wrong:** Few-shot prompting provides examples but does not specifically encourage the model to show step-by-step reasoning.
- **D is wrong:** System prompt configuration sets the model's role and behavior guidelines but does not specifically target step-by-step reasoning for complex problems.

---

### Q36 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Fine-tuning adapts a pre-trained foundation model to a specific domain by further training it on domain-specific data (the 10,000 discharge summaries). This teaches the model the specialized terminology, formatting, and patterns of medical discharge summaries while retaining its general language capabilities.
- **A is wrong:** Zero-shot prompt engineering does not leverage the 10,000 examples and will not teach the model hospital-specific terminology and formatting conventions.
- **C is wrong:** Pre-training a foundation model from scratch requires millions to billions of training examples and enormous compute resources. 10,000 examples is vastly insufficient for pre-training and fine-tuning is far more efficient.
- **D is wrong:** Rekognition is an image/video analysis service. It cannot process or generate medical text documents.

---

### Q37 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Fine-tuning involves additional training that updates the model's internal weights using new data, permanently modifying the model for the target task. In-context learning (prompt engineering) provides examples or instructions within the prompt at inference time, guiding the model's behavior without changing any weights.
- **A is wrong:** Fine-tuning has associated compute costs for training. In-context learning has per-token inference costs. Neither is free.
- **C is wrong:** This is reversed. Fine-tuning permanently modifies the model weights. In-context learning is temporary (per-request) and leaves the model unchanged.
- **D is wrong:** Fine-tuning can be performed on models of any size, including those with billions of parameters. There is no such size restriction.

---

### Q38 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Agents for Amazon Bedrock enable multi-step task orchestration by defining action groups that map to Lambda functions, API calls, and other integrations. The agent breaks down a user request into steps, determines which actions to take, invokes the appropriate functions, and synthesizes the results — exactly what is needed for the order status, shipping, and notification workflow.
- **A is wrong:** Agents do not modify foundation model weights. They use the model for reasoning and orchestration while keeping the model unchanged.
- **C is wrong:** Agents rely on foundation models for natural language understanding and reasoning. They are not rule-based systems.
- **D is wrong:** Agents are specifically designed to take actions (invoke APIs, query databases, send emails) in addition to answering questions.

---

### Q39 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** RLHF uses human feedback to train a reward model that guides the language model to produce outputs better aligned with human preferences, values, and expectations. It helps make models more helpful, harmless, and honest.
- **A is wrong:** RLHF does not reduce parameter count. Model compression techniques like pruning and quantization address model size.
- **C is wrong:** RLHF is applied after pre-training. It is a post-training alignment technique, not a replacement for pre-training.
- **D is wrong:** RLHF refines the model's behavior within its existing modality. It does not convert a text model into an image generation model.

---

### Q40 — Answer: B, D

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** ROUGE measures the overlap between generated text and reference text, focusing on recall of n-grams. It is the standard metric for evaluating summarization quality.
- **D is correct:** BLEU measures the precision of n-gram overlap between generated text and reference translations. It is the standard metric for evaluating machine translation quality.
- **A is wrong:** MSE is a regression metric that measures average squared differences between predicted and actual numerical values. It is not designed for text quality evaluation.
- **C is wrong:** AUC-ROC is a classification metric that measures the model's ability to distinguish between positive and negative classes. It is not applicable to text generation evaluation.
- **E is wrong:** R-squared is a regression metric measuring the proportion of variance explained by the model. It is not relevant to text quality assessment.

---

### Q41 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Chunking strategy and chunk size significantly impact RAG retrieval quality. If chunks are too large, they may contain irrelevant information that dilutes the relevance. If too small, they may lack sufficient context. Aligning chunk boundaries with document structure (paragraphs, sections, headers) improves the semantic coherence of retrieved passages.
- **A is wrong:** Temperature controls output randomness, not retrieval quality. Even with optimal temperature, poor retrieval returns irrelevant context.
- **C is wrong:** An image generation model cannot answer text-based questions from a knowledge base.
- **D is wrong:** Disabling the vector database eliminates RAG entirely, forcing the model to rely solely on its training data, which would make grounding worse, not better.

---

### Q42 — Answer: A

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **A is correct:** The correct order from least to most expensive is: (1) Prompt engineering — no model training, only inference costs; (2) Fine-tuning — moderate compute for additional training on a pre-trained model; (4) Continued pre-training + fine-tuning — more extensive training on domain data followed by task-specific fine-tuning; (3) Pre-training from scratch — requires massive compute, data, and time (millions of dollars).
- **B is wrong:** This places pre-training from scratch before continued pre-training + fine-tuning. Pre-training from scratch is the most expensive option.
- **C is wrong:** This incorrectly places fine-tuning before prompt engineering. Prompt engineering has no training cost.
- **D is wrong:** This reverses the correct order entirely, placing the most expensive option first.

---

### Q43 — Answer: A

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **A is correct:** Amazon Bedrock Model Evaluation supports automatic evaluation using built-in metrics (including BERTScore, ROUGE, accuracy) that compare model outputs against reference answers. It also supports human evaluation workflows. This directly addresses the requirement to assess response quality against expert-provided reference answers.
- **B is wrong:** CloudWatch Logs captures operational logs and metrics, not semantic evaluation of model response quality against reference answers.
- **C is wrong:** S3 object versioning tracks file versions, not model output quality.
- **D is wrong:** AWS Config evaluates AWS resource configurations against compliance rules, not foundation model response quality.

---

### Q44 — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** High temperature (0.9) increases randomness in token selection, producing more diverse and creative outputs. High top-p (0.95) considers a broad range of the probability distribution, allowing more varied word choices. This combination maximizes creativity.
- **A is wrong:** Temperature = 0.0 and top-p = 0.1 produce highly deterministic, repetitive outputs — the opposite of creative.
- **C is wrong:** Temperature = 0.0 produces deterministic output, and max tokens = 10 severely limits output length. Neither promotes creativity.
- **D is wrong:** Temperature = 0.1 and top-p = 0.01 are both very low, producing extremely deterministic and constrained outputs.

---

### Q45 — Answer: A

**Domain:** Domain 3 — Applications of Foundation Models

**Explanation:**
- **A is correct:** The correct order is: (4) Ingest and parse the source PDFs to extract text, then (3) split the extracted text into appropriately sized chunks, then (2) generate embeddings for each chunk using an embedding model, then (1) store the embedding vectors in a vector database for retrieval.
- **B is wrong:** You cannot generate embeddings (step 2) before chunking (step 3). The embedding model operates on individual chunks, not entire documents.
- **C is wrong:** Starting with chunking before ingestion is incorrect — you must first parse the PDFs to extract text before you can chunk it.
- **D is wrong:** You cannot store embeddings before they are generated, and generating embeddings before chunking and ingestion is out of order.

---

### Q46 — Answer: A

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **A is correct:** Amazon Bedrock Guardrails allows you to configure content filtering policies, denied topics, PII detection and redaction, and word/phrase filters. It is purpose-built to prevent foundation models from generating harmful, inappropriate, or policy-violating content.
- **B is wrong:** CloudFront WAF rules protect web applications from common web exploits (SQL injection, XSS). They do not filter AI-generated content for toxicity or PII.
- **C is wrong:** VPC Network ACLs control network traffic at the subnet level (IP addresses and ports). They have no ability to inspect or filter AI-generated content.
- **D is wrong:** AWS Shield protects against DDoS attacks. It does not filter or moderate AI-generated content.

---

### Q47 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Algorithmic bias occurs when a model systematically produces unfair outcomes that favor or disadvantage particular groups. Consistently scoring male candidates higher than equally qualified female candidates is a textbook example of gender bias in an AI system, likely caused by biased training data reflecting historical hiring patterns.
- **A is wrong:** Overfitting means the model memorizes training data and performs poorly on new data. While the biased model may also overfit, the core issue described is systematic discrimination, not generalization failure.
- **C is wrong:** Gradient vanishing is a neural network training problem where gradients become too small for effective weight updates. It is unrelated to discriminatory outcomes.
- **D is wrong:** Feature scaling error refers to improperly normalized input features. While this can cause model issues, it would not systematically discriminate against one gender.

---

### Q48 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Amazon SageMaker Clarify provides pre-training bias detection (analyzing datasets for imbalances) and post-training bias detection (analyzing model predictions for disparities). It computes metrics like Class Imbalance (CI), Difference in Proportions of Labels (DPL), Disparate Impact (DI), and others to quantify bias in data and models.
- **A is wrong:** Amazon Rekognition is for image and video analysis. While it has faced bias scrutiny, it does not provide bias measurement tools for general ML models and datasets.
- **C is wrong:** Amazon Personalize is a recommendation engine. It does not provide bias detection or measurement capabilities.
- **D is wrong:** Amazon Transcribe converts speech to text. It has no bias measurement functionality.

---

### Q49 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Amazon Augmented AI (A2I) is purpose-built for human-in-the-loop workflows. It integrates with ML services to route low-confidence predictions to human reviewers. For content moderation, A2I can send items below the confidence threshold to a human review workforce for verification before taking action.
- **A is wrong:** While Mechanical Turk can be used as a workforce provider within A2I, Mechanical Turk alone does not provide the automated confidence-based routing, workflow management, or ML integration that A2I offers.
- **C is wrong:** SageMaker Autopilot automatically builds and trains ML models. It does not provide human-in-the-loop review workflows.
- **D is wrong:** Comprehend Medical extracts medical information from clinical text. It is not a human review workflow service.

---

### Q50 — Answer: A

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **A is correct:** Amazon SageMaker Model Cards provide a standardized framework for documenting a model's intended use cases, training details, performance metrics, ethical considerations, limitations, and evaluation results. They are specifically designed for AI/ML model governance documentation.
- **B is wrong:** CloudWatch Dashboards display operational metrics and monitoring data. They do not provide a structured framework for documenting model governance information.
- **C is wrong:** CloudFormation Templates define infrastructure as code. They are not designed for model documentation or governance.
- **D is wrong:** S3 Object Tags are metadata key-value pairs attached to S3 objects. They provide basic labeling, not a comprehensive model documentation framework.

---

### Q51 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Training data bias is the most likely cause. If the training dataset was predominantly English-language reviews, the model learned English sentiment patterns well but lacks sufficient examples from other languages to perform effectively. This is a data representativeness issue — a core responsible AI concern.
- **A is wrong:** Having too many parameters could cause overfitting, but it would not selectively cause poor performance only on non-English inputs unless the training data itself was imbalanced.
- **C is wrong:** The AWS region of the inference endpoint does not affect the model's multilingual capabilities. Model performance is determined by training, not by the physical location of the compute resources.
- **D is wrong:** Incorrectly formatted labels would affect performance across all languages, not selectively for non-English reviews.

---

### Q52 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Amazon EC2 Trn1 instances are powered by AWS Trainium chips, purpose-built for high-performance, energy-efficient ML training. AWS positions Trainium as delivering better performance per watt compared to general-purpose GPU instances, addressing the environmental sustainability concern of AI training.
- **A is wrong:** M5 instances are general-purpose compute instances, not optimized for ML training or energy efficiency for AI workloads.
- **C is wrong:** T3 burstable instances are designed for workloads with variable CPU usage. They are not suitable for or optimized for ML training.
- **D is wrong:** R6g instances are memory-optimized and Graviton-based, suitable for memory-intensive applications but not specifically designed for energy-efficient ML training.

---

### Q53 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** High variance means the model is very sensitive to the specific training data it was exposed to. It performs well on training data (memorizing patterns, including noise) but poorly on unseen test data because it failed to learn generalizable patterns. This is the definition of overfitting.
- **A is wrong:** Performing equally poorly on both datasets indicates high bias (underfitting), not high variance.
- **C is wrong:** Having too few features describes a potential cause of underfitting (high bias), not high variance.
- **D is wrong:** Using too simple an algorithm also describes a cause of underfitting (high bias), not high variance.

---

### Q54 — Answer: B

**Domain:** Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Model explainability and interpretability refer to the ability to understand and communicate why a model made a specific prediction. Feature attribution (showing which inputs most influenced the output) is a key explainability technique that builds trust and enables debugging.
- **A is wrong:** Model compression reduces model size for deployment efficiency. It does not explain predictions.
- **C is wrong:** Model serialization is saving a model to a file format for storage or transfer. It is unrelated to explaining predictions.
- **D is wrong:** Model quantization reduces the numerical precision of model weights to decrease size and speed up inference. It does not provide prediction explanations.

---

### Q55 — Answer: C

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **C is correct:** Amazon Macie uses machine learning and pattern matching to automatically discover, classify, and protect sensitive data in Amazon S3. It can identify PII (names, addresses, social security numbers, credit card numbers), financial data, and other sensitive information in training datasets.
- **A is wrong:** Amazon Inspector assesses the security of EC2 instances and container images for vulnerabilities. It does not scan S3 data for sensitive content.
- **B is wrong:** Amazon GuardDuty is a threat detection service that monitors for malicious activity and unauthorized behavior. It does not classify data sensitivity in S3.
- **D is wrong:** AWS Config monitors resource configurations for compliance. It does not scan the content of S3 objects for sensitive data.

---

### Q56 — Answer: B

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **B is correct:** AWS CloudTrail records all API calls made across AWS services, including Amazon Bedrock. It captures details like who made the call, from what IP address, which model was invoked, and when. This provides the comprehensive audit trail needed for compliance and security review.
- **A is wrong:** CloudWatch Metrics provides performance and operational metrics (latency, error rates, etc.) but does not provide a detailed audit trail of who invoked which models.
- **C is wrong:** S3 Access Logs track access to S3 objects, not API calls to Amazon Bedrock.
- **D is wrong:** Trusted Advisor provides recommendations for cost optimization, security, and performance. It does not log API calls.

---

### Q57 — Answer: B

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **B is correct:** AWS PrivateLink creates a private connection between your VPC and supported AWS services (including Amazon Bedrock) through VPC endpoints. Traffic between the VPC and Bedrock stays entirely within the AWS network and never traverses the public internet.
- **A is wrong:** CloudFront is a CDN that distributes content to edge locations over the internet. It does not create private network paths between a VPC and AWS services.
- **C is wrong:** Direct Connect provides a dedicated network connection between on-premises infrastructure and AWS. While it keeps traffic off the public internet for that segment, it does not address VPC-to-Bedrock traffic within AWS.
- **D is wrong:** A NAT Gateway allows private subnet resources to access the internet. Traffic through a NAT Gateway traverses the public internet, which is exactly what the architect wants to avoid.

---

### Q58 — Answer: C

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **C is correct:** Under the AWS Shared Responsibility Model, AWS manages the security of the cloud (infrastructure, hardware, managed service availability), while the customer manages security in the cloud. IAM policies that control which users and roles can invoke specific Bedrock models are the customer's responsibility.
- **A is wrong:** Patching the underlying infrastructure is AWS's responsibility as part of managing the cloud.
- **B is wrong:** Physical data center security is AWS's responsibility.
- **D is wrong:** Maintaining the availability of Bedrock API endpoints is AWS's responsibility as the managed service provider.

---

### Q59 — Answer: B

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **B is correct:** AWS Artifact is a self-service portal that provides on-demand access to AWS security and compliance reports, including SOC 1/2/3, ISO 27001, PCI DSS, and other third-party audit reports. It also allows customers to review and accept AWS agreements.
- **A is wrong:** AWS Audit Manager helps customers continuously assess their own AWS usage against compliance standards and collect evidence. It does not provide AWS's compliance reports — that is Artifact's role.
- **C is wrong:** AWS Config monitors and records resource configurations for compliance checking. It does not provide AWS audit reports.
- **D is wrong:** Amazon Inspector assesses security vulnerabilities in EC2 instances and containers. It does not provide compliance audit reports.

---

### Q60 — Answer: A

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **A is correct:** IAM policies with specific resource ARNs implement least-privilege access. By allowing bedrock:InvokeModel only for specific model ARNs and attaching the policy to the ML team's IAM role, only members of that team can invoke those specific models. Other teams are implicitly denied access.
- **B is wrong:** S3 bucket policies control access to S3 objects, not Amazon Bedrock model invocations. Bedrock API access is controlled through IAM, not S3.
- **C is wrong:** VPC security groups control network traffic based on ports and IP addresses. They cannot filter API calls by IAM identity or team membership.
- **D is wrong:** Route 53 is a DNS service. It routes domain names to endpoints and cannot enforce IAM-based access control on Bedrock.

---

### Q61 — Answer: B

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **B is correct:** AWS Key Management Service (KMS) is the purpose-built service for creating, managing, and rotating encryption keys. It integrates natively with S3 for server-side encryption (SSE-KMS) and supports automatic annual key rotation, meeting both the encryption and key management requirements.
- **A is wrong:** AWS Secrets Manager stores and rotates secrets like database credentials and API keys. It is not designed for managing encryption keys for data at rest in S3.
- **C is wrong:** AWS Certificate Manager manages SSL/TLS certificates for securing network communications. It does not manage encryption keys for data at rest.
- **D is wrong:** Amazon Cognito provides user authentication and authorization for applications. It is not an encryption key management service.

---

### Q62 — Answer: A, C

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **A is correct:** Input validation and sanitization is a critical first line of defense against prompt injection. By filtering or rejecting inputs that contain suspicious patterns (e.g., "ignore previous instructions", "system prompt override"), the system can block many prompt injection attempts before they reach the model.
- **C is correct:** Amazon Bedrock Guardrails provides content filtering policies and denied topics that can prevent the model from responding to injected prompts that attempt to extract sensitive information or override instructions. This adds a defense layer on the output side.
- **B is wrong:** Increasing temperature increases randomness and would make the model more susceptible to generating unexpected outputs, potentially worsening the impact of prompt injections.
- **D is wrong:** Archiving prompts in Glacier provides cold storage but does nothing to prevent or detect prompt injection attacks in real time.
- **E is wrong:** Disabling logging eliminates the ability to detect, investigate, and respond to prompt injection attempts. This would reduce security posture, not improve it.

---

### Q63 — Answer: B

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **B is correct:** AWS Config continuously monitors and records the configuration state of AWS resources. It provides a configuration history, enables compliance checking against desired configurations, and can trigger alerts when configurations change. This provides the complete audit trail of resource configuration changes needed for compliance.
- **A is wrong:** CloudTrail records API calls (who did what and when), but AWS Config specifically tracks the resulting resource configuration states over time. For a configuration change audit trail, Config is more directly suited.
- **C is wrong:** CloudWatch Logs captures log data from applications and services. While useful for operational troubleshooting, it does not provide a structured record of resource configuration states.
- **D is wrong:** Trusted Advisor provides best practice recommendations for cost, security, and performance. It does not maintain a historical record of configuration changes.

---

### Q64 — Answer: A

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **A is correct:** (1) AWS Audit Manager → (C) Continuously assesses and automates evidence collection for audits. (2) AWS Artifact → (A) Provides on-demand access to AWS compliance reports and agreements. (3) AWS CloudTrail → (B) Records API calls for security analysis and auditing.
- **B is wrong:** This incorrectly maps Audit Manager to Artifact's function and vice versa.
- **C is wrong:** This incorrectly maps Audit Manager to CloudTrail's function.
- **D is wrong:** This incorrectly maps Artifact to CloudTrail's function.

---

### Q65a — Answer: B

**Domain:** Domain 1 — Fundamentals of AI and ML / Domain 3 — Applications of Foundation Models

**Explanation:**
- **B is correct:** Amazon Textract is purpose-built for extracting structured data from scanned documents. It can identify and extract form fields (account numbers, transaction amounts, dates) and even detect signatures from scanned PDFs. It goes beyond simple OCR by understanding document structure.
- **A is wrong:** Comprehend performs NLP on already-extracted text. It cannot process scanned images or PDFs to extract structured data.
- **C is wrong:** Rekognition analyzes images for objects, faces, and scenes. It is not designed for structured document data extraction from financial forms.
- **D is wrong:** Translate converts text between languages and has no document extraction capabilities.

---

### Q65b — Answer: B

**Domain:** Domain 3 — Applications of Foundation Models / Domain 4 — Guidelines for Responsible AI

**Explanation:**
- **B is correct:** Amazon Bedrock Knowledge Bases implement RAG architecture, connecting a foundation model to GreenLeaf's internal documents stored as embeddings in a vector database. This grounds the chatbot's responses in actual company documents. Adding Guardrails for Bedrock ensures the model does not hallucinate, generate off-topic content, or produce responses not supported by the retrieved documents.
- **A is wrong:** Fine-tuning alone does not guarantee grounded responses. The model could still hallucinate information not in the documents. Fine-tuning also does not dynamically incorporate new documents without retraining.
- **C is wrong:** Lex with keyword matching lacks the natural language understanding and generation capabilities needed for a sophisticated financial product chatbot. It cannot synthesize answers across multiple documents.
- **D is wrong:** Kendra alone provides search results but not generated conversational answers. The requirement calls for a chatbot, not a search engine.

---

### Q65c — Answer: A

**Domain:** Domain 5 — Security, Compliance, and Governance

**Explanation:**
- **A is correct:** This is the correct combination: AWS KMS provides encryption key management for data at rest (and integrates with S3 and Bedrock for encryption), AWS CloudTrail logs all API calls for audit purposes, IAM policies enforce least-privilege access control for foundation model invocation, and AWS Artifact provides on-demand access to SOC 2 compliance reports.
- **B is wrong:** S3 versioning tracks object versions but is not an encryption service. CloudWatch provides monitoring but not access control. Trusted Advisor provides recommendations but does not provide SOC 2 compliance reports.
- **C is wrong:** Macie discovers sensitive data but is not an encryption service. Inspector assesses infrastructure vulnerabilities but does not log API calls. Config monitors resource configurations but does not provide SOC 2 audit reports.
- **D is wrong:** Shield protects against DDoS but is not an encryption service. GuardDuty detects threats but does not enforce access control. Audit Manager helps automate audit evidence collection but is not the source of SOC 2 reports (that is Artifact).

---

## Scoring Guide

### How to Calculate Your Score

1. **Count your correct answers** out of 65 total questions. For the case study (Q65), count each sub-question (Q65a, Q65b, Q65c) as a separate question within Q65.
   - Total scored items: Q1-Q64 + Q65a + Q65b + Q65c = 67 items, but the exam treats Q65 as one question block. For simplicity, give Q65 equal weight as 1 question (score 1 point if all three sub-parts are correct, 0.67 if two are correct, 0.33 if one is correct).
2. **Calculate your scaled score**: (Number correct / 65) x 1000
3. **Round to the nearest whole number**.

| Raw Score (out of 65) | Scaled Score | Result |
|---|---|---|
| 46+ | 708+ | **PASS** |
| 39-45 | 600-699 | **Close — focus on weak domains** |
| Below 39 | Below 600 | **More study needed** |

### Score Interpretation

- **700+ (PASS):** You demonstrate sufficient knowledge across all domains. Review any questions you missed to strengthen remaining gaps before the real exam.
- **600-699 (Close):** You have a solid foundation but need targeted improvement. Identify which domains contain most of your incorrect answers and focus study there.
- **Below 600 (More study needed):** Revisit the study guide and deep-dive materials. Focus on understanding core concepts before attempting another mock exam.

### Domain-Level Analysis Template

Use this template to identify your weakest domains and prioritize your study time.

| Domain | Questions | Your Correct | Your Total | Your % | Target |
|---|---|---|---|---|---|
| 1: Fundamentals of AI and ML | Q1-Q13 | ___ | 13 | ___% | 70%+ |
| 2: Fundamentals of Generative AI | Q14-Q29 | ___ | 16 | ___% | 70%+ |
| 3: Applications of Foundation Models | Q30-Q45 | ___ | 16 | ___% | 70%+ |
| 4: Guidelines for Responsible AI | Q46-Q54 | ___ | 9 | ___% | 70%+ |
| 5: Security, Compliance, and Governance | Q55-Q65 | ___ | 11 | ___% | 70%+ |

### Question Type Breakdown

| Type | Count | Questions |
|---|---|---|
| Multiple Choice (1 correct from 4) | 45 | Q1-Q28, Q30-Q32, Q34-Q39, Q41, Q43-Q44, Q46-Q61, Q63, Q65a-Q65c |
| Multiple Response (2 correct from 5) | 10 | Q29, Q33, Q40, Q62 |
| Ordering (arrange steps) | 5 | Q42, Q45 |
| Matching | 3 | Q64 |
| Case Study | 1 | Q65 (with 3 sub-questions) |

### Next Steps Based on Your Score

1. **Review every incorrect answer** — read the full explanation and understand why each wrong option is wrong.
2. **Identify patterns** — are your mistakes concentrated in specific domains or question types?
3. **Revisit study materials** for your weakest domains (see 01_Exam_Topics_Deep_Dive.md and 02_Study_Resources.md).
4. **Re-take this exam** in 3-5 days to measure improvement.
5. **Target 80%+ on mock exams** before scheduling the real exam, to provide a comfortable margin above the 700 passing threshold.
