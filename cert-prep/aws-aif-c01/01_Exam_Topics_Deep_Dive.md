# AIF-C01 Exam Topics — Deep Dive

A thorough breakdown of every domain and all 13 task statements, including key concepts, AWS service mappings, hands-on focus areas, tricky subtleties, and sample questions.

---

## Domain 1: Fundamentals of AI and ML (20%)

This domain tests your understanding of core AI and ML concepts, practical use cases, and the ML development lifecycle. It is the foundation everything else builds on. If you already work in tech, much of this will be review — but pay attention to how AWS frames these concepts.

---

### Task Statement 1.1: Explain Basic AI Concepts

#### Key Concepts

**Types of AI:**
- **Narrow AI (Weak AI)**: Designed for a specific task (e.g., image classification, spam filtering). All current AI systems are narrow AI.
- **General AI (Strong AI)**: Hypothetical AI with human-level reasoning across any domain. Does not exist yet.
- **Artificial Superintelligence**: AI that surpasses human intelligence. Theoretical concept only.

**Machine Learning vs Traditional Programming:**
- Traditional programming: Human writes explicit rules (if X then Y)
- Machine learning: System learns rules from data (given X and Y, learn the function)
- Key insight: Use ML when rules are too complex, numerous, or impossible to articulate explicitly

**Types of Machine Learning:**

| Type | Definition | Input | Use Case Examples |
|------|-----------|-------|-------------------|
| **Supervised Learning** | Learns from labeled data (input-output pairs) | Features + labels | Classification, regression, forecasting |
| **Unsupervised Learning** | Finds patterns in unlabeled data | Features only (no labels) | Clustering, anomaly detection, dimensionality reduction |
| **Semi-Supervised Learning** | Uses a small amount of labeled data with a large amount of unlabeled data | Mixed | When labeling is expensive (medical images, etc.) |
| **Reinforcement Learning** | Agent learns through trial and error, receiving rewards/penalties | Environment + reward signal | Game playing, robotics, recommendation optimization |

**Supervised Learning — Classification vs Regression:**
- **Classification**: Predicts a category (spam/not spam, cat/dog, fraud/legitimate). Output is discrete.
- **Regression**: Predicts a continuous value (house price, temperature, stock price). Output is numerical.
- **Binary classification**: Two categories. **Multi-class classification**: Three or more categories.

**Common ML Algorithms (know what they do, not how they work mathematically):**
- **Linear Regression**: Predicts continuous values using a linear relationship
- **Logistic Regression**: Binary classification despite the name containing "regression"
- **Decision Trees / Random Forest**: Tree-based models for classification and regression; Random Forest = ensemble of many decision trees
- **K-Nearest Neighbors (KNN)**: Classifies based on the closest training examples in feature space
- **K-Means Clustering**: Unsupervised; groups data into K clusters based on similarity
- **Principal Component Analysis (PCA)**: Dimensionality reduction; reduces features while preserving variance
- **Support Vector Machines (SVM)**: Finds the optimal boundary between classes
- **XGBoost**: Gradient-boosted decision trees; dominant in structured/tabular data competitions

**Deep Learning:**
- Subset of ML using neural networks with multiple layers
- **Neural network basics**: Input layer, hidden layers, output layer, weights, biases, activation functions
- **CNNs (Convolutional Neural Networks)**: Best for image data — image classification, object detection
- **RNNs (Recurrent Neural Networks)**: Sequential data — time series, text (largely replaced by Transformers)
- **Transformers**: Attention-based architecture that processes all tokens in parallel; powers modern LLMs (GPT, Claude, Llama)

**Key ML Vocabulary:**
- **Features**: Input variables used for prediction
- **Labels**: Target variable in supervised learning (what you are predicting)
- **Training data**: Data used to train the model
- **Inference**: Using a trained model to make predictions on new data
- **Overfitting**: Model memorizes training data, performs poorly on new data
- **Underfitting**: Model is too simple to capture patterns in the data
- **Bias-Variance Tradeoff**: High bias = underfitting; high variance = overfitting
- **Epoch**: One complete pass through the training dataset
- **Batch size**: Number of training samples processed before updating model weights
- **Hyperparameters**: Settings configured before training (learning rate, batch size, number of layers) — not learned from data

#### AWS Services Mapping
- **Amazon SageMaker**: Full ML platform — build, train, deploy models
- **Amazon SageMaker JumpStart**: Pre-built models and solution templates
- **Amazon SageMaker Autopilot**: Automated ML (AutoML) — automatically builds, trains, and tunes models
- **Amazon Comprehend**: Pre-built NLP (supervised learning under the hood)
- **Amazon Rekognition**: Pre-built computer vision (CNNs under the hood)

---

### Task Statement 1.2: Identify Practical Use Cases for AI

#### Key Concepts

**When to Use AI/ML vs Traditional Approaches:**
- Use AI when: Patterns are complex, data is abundant, rules are hard to define, the task requires perception (vision, language)
- Use traditional: Rules are simple and well-defined, data is scarce, explainability is critical, real-time latency is extremely tight

**Use Case to AWS Service Mapping:**

| Use Case | AWS Service | ML Type |
|----------|-------------|---------|
| Sentiment analysis of customer reviews | Amazon Comprehend | NLP / Supervised |
| Image and video content moderation | Amazon Rekognition | Computer Vision / Supervised |
| Extracting text from scanned documents | Amazon Textract | OCR / Computer Vision |
| Building a conversational chatbot | Amazon Lex | NLP / Conversational AI |
| Text-to-speech for accessibility | Amazon Polly | Speech Synthesis |
| Transcribing call center recordings | Amazon Transcribe | Speech-to-Text |
| Translating product descriptions | Amazon Translate | NLP / Neural Machine Translation |
| Product recommendations | Amazon Personalize | Recommendation / RL |
| Enterprise document search | Amazon Kendra | Intelligent Search / NLP |
| Detecting fraudulent transactions | Amazon Fraud Detector | Anomaly Detection / Supervised |
| Human review of low-confidence predictions | Amazon A2I | Human-in-the-loop |
| Forecasting demand or sales | Amazon Forecast (legacy) / SageMaker | Time Series / Regression |
| Code generation and assistance | Amazon Q Developer | Generative AI |
| Business intelligence with natural language | Amazon QuickSight Q | NLP / BI |

**Industry Use Cases:**
- **Healthcare**: Medical image analysis (Rekognition), clinical note extraction (Comprehend Medical, Textract), drug discovery
- **Finance**: Fraud detection (Fraud Detector), risk assessment, algorithmic trading, document processing (Textract)
- **Retail**: Personalized recommendations (Personalize), demand forecasting, visual search (Rekognition), chatbots (Lex)
- **Manufacturing**: Predictive maintenance, quality inspection (Rekognition/Lookout for Vision), supply chain optimization
- **Media**: Content moderation (Rekognition), subtitle generation (Transcribe), translation (Translate)

#### Hands-On Focus Areas
- Know which AWS service maps to which use case — this is heavily tested
- Understand the difference between pre-built AI services (Comprehend, Rekognition) and custom ML (SageMaker)
- Know when to use a pre-built service vs training a custom model

---

### Task Statement 1.3: Describe the ML Development Lifecycle

#### Key Concepts

**ML Lifecycle Stages:**

```mermaid
flowchart LR
    A["1. Business\nProblem"] --> B["2. Data\nCollection"]
    B --> C["3. Data\nPreparation"]
    C --> D["4. Feature\nEngineering"]
    D --> E["5. Model\nTraining"]
    E --> F["6. Model\nEvaluation"]
    F --> G["7. Model\nDeployment"]
    G --> H["8. Model\nMonitoring"]
    H -->|"retrain"| C

    style A fill:#9b59b6,color:#fff
    style E fill:#3498db,color:#fff
    style G fill:#2ecc71,color:#fff
    style H fill:#e74c3c,color:#fff
```

**Stage 1 — Business Problem Definition:**
- Define the business objective clearly
- Determine if ML is the right approach
- Define success metrics (accuracy, latency, cost, business KPI)

**Stage 2 — Data Collection:**
- Identify data sources (databases, APIs, logs, third-party)
- **AWS services**: S3 (storage), AWS Data Exchange (third-party datasets), AWS Glue (cataloging), Lake Formation (data lake)
- Data quality matters more than quantity

**Stage 3 — Data Preparation (most time-consuming step — 60-80% of ML projects):**
- Data cleaning: Handle missing values, remove duplicates, fix errors
- Data transformation: Normalization, standardization, encoding categorical variables
- Data splitting: Training set (70-80%), validation set (10-15%), test set (10-15%)
- **AWS services**: SageMaker Data Wrangler (visual data prep), AWS Glue DataBrew (data transformation), SageMaker Processing

**Stage 4 — Feature Engineering:**
- Select relevant features, create new features, transform features
- **Feature Store**: SageMaker Feature Store — centralized repository for features, supports real-time and batch retrieval
- Feature importance analysis and selection

**Stage 5 — Model Training:**
- Choose algorithm based on problem type (classification, regression, clustering)
- Train model on training data, tune hyperparameters using validation data
- **AWS services**: SageMaker Training Jobs, SageMaker Autopilot (automated), SageMaker JumpStart (pre-trained)

**Stage 6 — Model Evaluation:**
- Evaluate on the held-out test set (never seen during training)
- Classification metrics: Accuracy, precision, recall, F1 score, AUC-ROC
- Regression metrics: MAE, MSE, RMSE, R-squared
- Confusion matrix: True positives, true negatives, false positives, false negatives
- **AWS services**: SageMaker Model Monitor, SageMaker Clarify (bias detection)

**Stage 7 — Model Deployment:**
- Real-time inference: Endpoint (low latency, one prediction at a time)
- Batch inference: Process large datasets offline
- Edge deployment: Run on edge devices (IoT, mobile)
- **AWS services**: SageMaker Endpoints, SageMaker Batch Transform, Lambda (serverless inference)

**Stage 8 — Model Monitoring:**
- **Data drift**: Input data distribution changes over time
- **Model drift (concept drift)**: Relationship between inputs and outputs changes
- **Model degradation**: Performance drops, requiring retraining
- **AWS services**: SageMaker Model Monitor (detects drift), CloudWatch (operational metrics)

**Key Evaluation Metrics Deep Dive:**

| Metric | Formula Concept | When to Use |
|--------|----------------|-------------|
| **Accuracy** | Correct predictions / total predictions | Balanced datasets |
| **Precision** | True positives / (true positives + false positives) | When false positives are costly (spam filtering) |
| **Recall (Sensitivity)** | True positives / (true positives + false negatives) | When false negatives are costly (disease detection, fraud) |
| **F1 Score** | Harmonic mean of precision and recall | Imbalanced datasets, when you need balance between precision and recall |
| **AUC-ROC** | Area under the ROC curve | Binary classification, comparing models |
| **RMSE** | Root mean squared error | Regression, penalizes large errors |

#### AWS Services Mapping
- **SageMaker Data Wrangler**: Visual data preparation and transformation
- **SageMaker Feature Store**: Feature storage and serving
- **SageMaker Autopilot**: Automated model building and tuning
- **SageMaker Model Monitor**: Drift detection and monitoring in production
- **SageMaker Clarify**: Bias detection and feature importance
- **SageMaker Model Cards**: Documentation for model metadata, intended use, performance

#### Tricky Areas for Domain 1
- **Logistic regression** is a classification algorithm, not regression (despite the name)
- **Unsupervised learning** has no labels — you cannot measure accuracy in the traditional sense; use metrics like silhouette score for clustering
- **Overfitting vs Underfitting**: Overfitting = high training accuracy, low test accuracy. Underfitting = low on both. Solutions for overfitting: more data, regularization, dropout, simpler model. Solutions for underfitting: more complex model, more features, less regularization.
- **Data leakage**: When information from the test set leaks into training, inflating performance metrics
- **Feature Store** is for reusable features across multiple models, not just storage

#### Sample Questions — Domain 1

**Question 1.1:** A healthcare company wants to classify X-ray images as normal or abnormal. They have 50,000 labeled X-ray images. Which type of machine learning approach is MOST appropriate?

A) Unsupervised learning with K-means clustering
B) Supervised learning with a convolutional neural network
C) Reinforcement learning with a reward function
D) Unsupervised learning with principal component analysis

**Answer: B** — This is a binary classification problem with labeled data (supervised) and image data (CNN is the standard architecture for images).

---

**Question 1.2:** A data scientist notices that their model achieves 98% accuracy on training data but only 62% on the test set. What is this problem called, and which approach would MOST likely help?

A) Underfitting; use a more complex model
B) Overfitting; collect more training data or apply regularization
C) Data drift; retrain the model with recent data
D) Bias; use Amazon SageMaker Clarify to detect bias

**Answer: B** — Large gap between training and test performance is overfitting. More data and regularization are standard remedies.

---

**Question 1.3:** A company wants to monitor its deployed ML model for changes in input data distribution over time. Which AWS service should they use?

A) Amazon SageMaker Clarify
B) Amazon SageMaker Model Monitor
C) Amazon CloudWatch
D) AWS Config

**Answer: B** — SageMaker Model Monitor is specifically designed to detect data drift, model drift, and bias drift in production. Clarify focuses on pre-deployment bias detection and feature importance. CloudWatch handles operational metrics, not ML-specific monitoring.

---

## Domain 2: Fundamentals of Generative AI (24%)

This domain tests your understanding of generative AI concepts, what foundation models can and cannot do, and the AWS infrastructure that supports GenAI workloads. This is the second-largest domain and has the most novel content for candidates coming from traditional ML backgrounds.

---

### Task Statement 2.1: Explain Basic Generative AI Concepts

#### Key Concepts

**What is Generative AI?**
- AI that creates new content (text, images, code, audio, video) rather than classifying or predicting
- Powered by foundation models trained on massive datasets
- Differs from discriminative AI: discriminative models classify/predict; generative models create

**Foundation Models (FMs):**
- Large pre-trained models that serve as a base for many downstream tasks
- Trained on broad, diverse datasets (internet text, images, code)
- Can be used as-is, fine-tuned, or adapted through prompting
- Examples: Claude (Anthropic), Titan (Amazon), Llama (Meta), Stable Diffusion (Stability AI), Mistral, Command (Cohere)

**Large Language Models (LLMs):**
- A specific type of foundation model focused on text
- Trained to predict the next token in a sequence
- Capabilities: text generation, summarization, translation, question answering, code generation, reasoning
- Key insight: LLMs are probabilistic — they generate the most likely next token, not the "correct" answer

**Transformer Architecture (conceptual understanding, not mathematical):**
- The architecture behind modern LLMs and many foundation models
- **Self-attention mechanism**: Allows the model to weigh the importance of different parts of the input when generating each token
- **Encoder-Decoder**: Original Transformer design (used in translation). Encoder processes input, decoder generates output
- **Decoder-only**: GPT-style models, used for text generation
- **Encoder-only**: BERT-style models, used for classification and embedding
- Processes all tokens in parallel (unlike RNNs which process sequentially) — this is why Transformers are faster to train

**Tokens and Tokenization:**
- Text is broken into tokens (words, subwords, or characters)
- Token limits (context window): Maximum number of tokens a model can process in a single request
- Larger context windows = can handle longer documents but cost more
- 1 token is roughly 3/4 of a word in English

**Embeddings:**
- Dense vector representations of text, images, or other data
- Capture semantic meaning — similar concepts have similar embeddings (close in vector space)
- Used for: semantic search, RAG, clustering, recommendation systems
- Amazon Titan Embeddings: AWS's embedding model available in Bedrock

**Key GenAI Model Types:**

| Model Type | What It Generates | Examples |
|------------|-------------------|---------|
| **LLMs** | Text, code | Claude, Titan Text, Llama, Mistral |
| **Image generation** | Images from text prompts | Stable Diffusion, Titan Image Generator, DALL-E |
| **Multi-modal** | Text + images + other modalities | Claude (text + vision), GPT-4V |
| **Code generation** | Source code | Amazon Q Developer, CodeWhisperer |
| **Speech/Audio** | Speech, music | Amazon Polly (TTS), custom models |

**Key Terminology:**
- **Pre-training**: Initial training on massive datasets (very expensive, done by model providers)
- **Fine-tuning**: Additional training on a specific dataset to specialize the model
- **Inference**: Using the model to generate outputs from inputs
- **Temperature**: Controls randomness of output (0 = deterministic, 1 = creative/random)
- **Top-p (nucleus sampling)**: Controls diversity by sampling from the top cumulative probability mass
- **Top-k**: Limits sampling to the k most likely next tokens
- **Context window**: Maximum input+output tokens the model can handle
- **Hallucination**: Model generates plausible-sounding but factually incorrect information
- **Grounding**: Connecting model outputs to verified data sources (e.g., RAG)

**Diffusion Models:**
- Used for image generation (Stable Diffusion, Titan Image Generator)
- Process: Start with random noise, iteratively remove noise to form an image guided by a text prompt
- Not based on Transformer architecture

**GANs (Generative Adversarial Networks):**
- Two neural networks: Generator (creates fake data) and Discriminator (tries to distinguish real from fake)
- Trained adversarially — generator improves by fooling the discriminator
- Used for image generation, data augmentation, style transfer
- Largely being replaced by diffusion models for image generation

**VAEs (Variational Autoencoders):**
- Encoder compresses input to a latent space; decoder reconstructs from latent space
- Used for image generation, anomaly detection, data compression
- Less common in current GenAI landscape than Transformers and diffusion models

#### AWS Services Mapping
- **Amazon Bedrock**: Primary service for accessing foundation models
- **Amazon Titan**: Amazon's family of foundation models (Text, Embeddings, Image Generator)
- **Amazon Q**: AI assistant powered by foundation models

---

### Task Statement 2.2: Understand the Capabilities and Limitations of Generative AI

#### Key Concepts

**What GenAI Can Do Well:**
- Natural language generation, summarization, translation
- Code generation and debugging assistance
- Content creation (marketing copy, emails, reports)
- Question answering over provided context
- Data extraction and transformation
- Conversational interfaces and chatbots
- Image generation and editing
- Text classification when given instructions (zero-shot or few-shot)

**What GenAI Cannot Do (Limitations):**

| Limitation | Description | Mitigation |
|------------|-------------|------------|
| **Hallucination** | Generates confident but incorrect or fabricated information | RAG (grounding with real data), human review, guardrails |
| **Knowledge cutoff** | Training data has a fixed end date; model does not know recent events | RAG with up-to-date data sources |
| **No real-time data** | Cannot access the internet or live databases (unless given tools) | Agents with tool use, RAG with live data |
| **Math/reasoning errors** | Can make logical or arithmetic mistakes, especially with complex multi-step reasoning | Chain-of-thought prompting, external tools (calculators) |
| **Bias** | Reflects biases present in training data | Bias detection (Clarify), guardrails, diverse training data |
| **Context window limits** | Cannot process documents beyond the context window | Chunking, summarization, RAG |
| **Non-deterministic** | Same prompt can yield different outputs (unless temperature=0) | Low temperature, seed parameters |
| **No true understanding** | Pattern matching and statistical correlation, not causal reasoning | Human oversight, validation |
| **Cost at scale** | Inference costs can be significant for high-volume applications | Model selection, caching, smaller models for simple tasks |

**Hallucination — Deep Dive:**
- Models generate text based on probability, not truth
- Hallucinations are more likely with: obscure topics, specific numbers/dates, instructions to be creative
- Mitigation strategies: RAG, temperature reduction, asking the model to cite sources, validation layers, guardrails
- Amazon Bedrock Guardrails can filter hallucinated content and block harmful outputs

**Responsible Use Considerations:**
- GenAI should augment humans, not replace them for high-stakes decisions
- Always disclose AI-generated content when appropriate
- Implement human-in-the-loop for critical applications
- Monitor for misuse (generating harmful content, deepfakes, misinformation)

#### Tricky Areas
- **Hallucination vs bias**: Hallucination is generating false information; bias is systematic unfairness in outputs. Different problems, different solutions.
- **Temperature = 0 does not guarantee identical outputs** across different API calls on all models, but it makes outputs maximally deterministic
- **Larger models are not always better**: Smaller models can outperform larger ones on specific tasks when fine-tuned, and they are cheaper and faster

---

### Task Statement 2.3: Describe AWS Infrastructure for Generative AI

#### Key Concepts

**Amazon Bedrock — The Core GenAI Service:**

```mermaid
flowchart TD
    User["Application"] --> Bedrock["Amazon Bedrock"]

    subgraph Bedrock_Features ["Bedrock Capabilities"]
        FM["Foundation Models\n(Claude, Titan, Llama,\nMistral, Cohere, AI21)"]
        KB["Knowledge Bases\n(RAG)"]
        Agents["Agents\n(multi-step tasks)"]
        Guard["Guardrails\n(safety filters)"]
        FT["Fine-Tuning\n(custom training)"]
        Eval["Model Evaluation"]
    end

    Bedrock --> FM
    Bedrock --> KB
    Bedrock --> Agents
    Bedrock --> Guard
    Bedrock --> FT
    Bedrock --> Eval

    KB --> S3["Amazon S3\n(data sources)"]
    KB --> OS["Amazon OpenSearch\n(vector store)"]

    style Bedrock fill:#ff9900,color:#fff
    style FM fill:#3498db,color:#fff
    style KB fill:#2ecc71,color:#fff
    style Agents fill:#9b59b6,color:#fff
    style Guard fill:#e74c3c,color:#fff
```

- **Serverless**: No infrastructure to manage; pay per token or per request
- **Multi-model access**: Single API to access models from Anthropic (Claude), Amazon (Titan), Meta (Llama), Mistral, Cohere, Stability AI, AI21 Labs
- **Bedrock Knowledge Bases**: Managed RAG — connect to S3 data sources, automatic chunking, embedding, vector store (OpenSearch Serverless or other)
- **Bedrock Agents**: Build agents that can break down tasks, call APIs, query knowledge bases, and take actions
- **Bedrock Guardrails**: Content filtering, topic denial, PII redaction, grounding checks, contextual grounding
- **Bedrock Fine-Tuning**: Custom model training with your data (continued pre-training or instruction tuning)
- **Bedrock Model Evaluation**: Compare model outputs for quality, safety, and accuracy
- **Provisioned Throughput**: Reserve model capacity for predictable performance and cost

**Amazon Titan Models:**
- **Titan Text**: Text generation, summarization, classification
- **Titan Text Embeddings**: Convert text to vector embeddings for search and RAG
- **Titan Image Generator**: Text-to-image generation with built-in watermarking
- **Titan Multimodal Embeddings**: Embeddings for text and images

**Amazon Q:**
- **Amazon Q Business**: AI assistant for employees — answers questions from enterprise data (connects to 40+ data sources: S3, SharePoint, Confluence, Slack, etc.)
- **Amazon Q Developer**: AI coding assistant (in IDE) — code generation, debugging, transformation, security scanning
- **Amazon Q in QuickSight**: Natural language queries for BI dashboards
- **Amazon Q in Connect**: AI assistance for contact center agents

**PartyRock:**
- Free playground for building GenAI apps without code
- Built on Amazon Bedrock
- Good for experimenting with prompts and foundation models
- No AWS account required

**SageMaker JumpStart:**
- Deploy pre-trained foundation models (Llama, Falcon, Stable Diffusion, etc.) on SageMaker infrastructure
- Difference from Bedrock: JumpStart deploys on your own SageMaker endpoints (you manage infrastructure); Bedrock is fully serverless
- Use JumpStart when you need more control over the infrastructure or want to use models not available in Bedrock

**Infrastructure for GenAI Training (conceptual only):**
- **GPU instances**: P4, P5, G5 (EC2 instances with NVIDIA GPUs for training and inference)
- **AWS Trainium**: Custom AWS chips designed for ML training (Trn1 instances)
- **AWS Inferentia**: Custom AWS chips optimized for ML inference (Inf2 instances)
- **Amazon ECS/EKS**: Container orchestration for deploying ML workloads
- These are context for understanding AWS's infrastructure stack — you will not be asked to configure them

**RAG (Retrieval-Augmented Generation) — Critical Concept:**

```mermaid
flowchart LR
    Q["User Query"] --> Embed["Embed Query\n(Titan Embeddings)"]
    Embed --> Search["Vector Search\n(OpenSearch)"]
    Search --> Context["Retrieve Relevant\nDocuments"]
    Context --> Prompt["Augmented Prompt\n= Query + Context"]
    Prompt --> LLM["Foundation Model\n(Claude, Titan)"]
    LLM --> Response["Grounded\nResponse"]

    style Q fill:#9b59b6,color:#fff
    style LLM fill:#3498db,color:#fff
    style Response fill:#2ecc71,color:#fff
```

- RAG combines retrieval (searching a knowledge base) with generation (LLM response)
- Solves: Hallucination, knowledge cutoff, domain-specific knowledge
- **Bedrock Knowledge Bases** provide managed RAG: you upload documents to S3, Bedrock handles chunking, embedding, vector storage, and retrieval
- Vector databases for RAG: Amazon OpenSearch Serverless, Amazon Aurora (pgvector), Amazon Neptune, Amazon MemoryDB, Amazon DocumentDB

#### AWS Services Mapping
- **Amazon Bedrock**: Foundation model access, Knowledge Bases, Agents, Guardrails, Fine-tuning
- **Amazon Q**: AI assistants for business and development
- **SageMaker JumpStart**: Self-managed foundation model deployment
- **PartyRock**: Free GenAI playground
- **Amazon OpenSearch Serverless**: Vector store for RAG
- **Amazon S3**: Data source for Knowledge Bases and training data

#### Tricky Areas for Domain 2
- **Bedrock vs SageMaker JumpStart**: Bedrock = serverless, managed, pay-per-use. JumpStart = you manage endpoints, more customization. Exam often tests when to use which.
- **RAG vs Fine-tuning**: RAG adds external knowledge at inference time (dynamic, no retraining). Fine-tuning modifies the model itself (requires training, static until retrained). RAG is cheaper and faster for adding domain knowledge. Fine-tuning is better for changing model behavior/style.
- **Amazon Q Business vs Amazon Q Developer**: Business = enterprise assistant for knowledge workers. Developer = coding assistant for developers. Different services, different use cases.
- **Guardrails scope**: Guardrails can filter inputs AND outputs. They work across models in Bedrock, not just Titan.
- **Temperature and Top-p**: Both control randomness but differently. Temperature scales the probability distribution; Top-p truncates it. Low temperature = more deterministic. Low Top-p = fewer candidate tokens.

#### Sample Questions — Domain 2

**Question 2.1:** A company wants to build an internal chatbot that answers employee questions using their company wiki and HR documents stored in Amazon S3. The chatbot should provide accurate answers based on company-specific information. Which approach is MOST appropriate?

A) Fine-tune an Amazon Titan model on the company documents
B) Use Amazon Bedrock Knowledge Bases to implement RAG with the S3 documents
C) Train a custom model on SageMaker using the company documents
D) Use Amazon Lex to build a rule-based chatbot

**Answer: B** — RAG (via Bedrock Knowledge Bases) is the right approach for grounding responses in specific document collections. Fine-tuning would be overkill and less effective for factual Q&A. Lex is for conversational interfaces, not knowledge retrieval. Custom training is unnecessary.

---

**Question 2.2:** A developer is getting inconsistent and overly creative responses from a foundation model in Amazon Bedrock. The application requires factual, consistent responses. Which inference parameter should the developer adjust?

A) Increase the temperature to 1.0
B) Decrease the temperature closer to 0
C) Increase the maximum token length
D) Change the stop sequence

**Answer: B** — Lower temperature produces more deterministic, consistent outputs. Higher temperature increases randomness and creativity.

---

**Question 2.3:** Which statement BEST describes the difference between Amazon Bedrock and Amazon SageMaker JumpStart for deploying foundation models?

A) Bedrock supports only Amazon Titan models, while JumpStart supports third-party models
B) Bedrock is serverless with pay-per-use pricing, while JumpStart requires managing SageMaker endpoints
C) JumpStart provides guardrails and content filtering, while Bedrock does not
D) JumpStart is designed for generative AI only, while Bedrock supports all ML model types

**Answer: B** — Bedrock is fully serverless (no infrastructure management, pay per API call). JumpStart deploys models on SageMaker endpoints that you manage. Both support third-party models. Guardrails is a Bedrock feature.

---

## Domain 3: Applications of Foundation Models (28%)

This is the **largest domain** — over a quarter of the exam. It covers practical application of foundation models: how to design solutions, engineer prompts, fine-tune models, and evaluate outputs. This domain tests applied knowledge more than theory.

---

### Task Statement 3.1: Describe Design Considerations for Foundation Model Applications

#### Key Concepts

**Choosing the Right Model:**

| Consideration | Trade-off |
|---------------|-----------|
| **Model size** | Larger = more capable but slower and more expensive |
| **Latency requirements** | Real-time apps need smaller/faster models; batch is more flexible |
| **Cost** | Per-token pricing varies significantly between models; smaller models are cheaper |
| **Task complexity** | Simple tasks (classification) can use smaller models; complex reasoning needs larger ones |
| **Domain specificity** | General models work for most tasks; fine-tuned models excel in specialized domains |
| **Multimodal needs** | Some models handle text only; others handle text + images + code |
| **Context window** | Longer context windows handle bigger documents but cost more per request |

**Pre-built vs Custom:**
- **Pre-built AI services** (Comprehend, Rekognition, Textract): Fastest to deploy, no ML knowledge needed, limited customization
- **Foundation models via Bedrock**: Flexible, prompt engineering for customization, moderate effort
- **Fine-tuned foundation models**: Best for specialized behavior or domain, requires training data and compute
- **Custom-built models (SageMaker)**: Maximum control, most effort, needed only for unique problems

**When to Use Pre-built AI Services vs Foundation Models:**
- Use **Comprehend** for standard NLP tasks (sentiment, entities, key phrases) — simpler, cheaper, purpose-built
- Use **Bedrock foundation models** for complex, nuanced, or multi-step language tasks — more flexible, handles custom instructions
- Use **Rekognition** for standard computer vision — purpose-built, no prompt engineering needed
- Use **Bedrock image models** for image generation or novel vision tasks

**RAG Architecture Design:**
- **Data ingestion**: Documents from S3, Confluence, SharePoint, web crawlers
- **Chunking strategies**: Fixed-size chunks, semantic chunks, hierarchical chunks. Chunk size affects retrieval quality.
- **Embedding model**: Amazon Titan Embeddings, Cohere Embed. Must use the same embedding model for indexing and querying.
- **Vector store selection**: OpenSearch Serverless (fully managed), Aurora pgvector (SQL-compatible), Pinecone (third-party)
- **Retrieval strategy**: Semantic similarity search, hybrid search (semantic + keyword), metadata filtering
- **Prompt construction**: System prompt + retrieved context + user query

**Agent Design:**
- Bedrock Agents break down complex tasks into steps
- Define action groups (APIs the agent can call)
- Agents can query Knowledge Bases, invoke Lambda functions, and chain multiple steps
- Use cases: booking systems, research assistants, data analysis pipelines

**Cost Optimization:**
- Use smaller models for simpler tasks (e.g., Titan Lite for classification, Claude for complex reasoning)
- Implement caching for repeated queries
- Use batch inference for non-real-time workloads
- Monitor token usage with CloudWatch
- Use Provisioned Throughput for predictable high-volume workloads

#### AWS Services Mapping
- **Amazon Bedrock**: Model selection, Knowledge Bases, Agents
- **Amazon OpenSearch Serverless**: Vector store for RAG
- **AWS Lambda**: Serverless compute for agent actions
- **Amazon S3**: Document storage for RAG pipelines
- **Amazon CloudWatch**: Monitor model usage and costs

---

### Task Statement 3.2: Describe Prompt Engineering Concepts

#### Key Concepts

**What is Prompt Engineering?**
- The practice of crafting inputs (prompts) to get desired outputs from foundation models
- No model retraining required — it is the cheapest and fastest way to customize model behavior
- A skill, not a science — requires iteration and experimentation

**Prompt Components:**

| Component | Description | Example |
|-----------|-------------|---------|
| **System prompt** | Sets the model's role, behavior, and constraints | "You are a helpful customer service agent for an airline. Be concise and professional." |
| **User prompt** | The actual user input/question | "How do I change my flight?" |
| **Context** | Background information provided to the model | Retrieved documents from RAG, conversation history |
| **Examples** | Input-output pairs demonstrating desired behavior | "Input: 'I love this product' -> Sentiment: Positive" |
| **Constraints** | Rules the model must follow | "Respond in JSON format. Do not mention competitor products." |

**Prompting Techniques:**

| Technique | Description | When to Use |
|-----------|-------------|-------------|
| **Zero-shot** | No examples provided; relies on model's training | Simple, common tasks the model already knows |
| **Few-shot** | 2-5 examples of input-output pairs provided | When you need a specific format or style; uncommon tasks |
| **Chain-of-thought (CoT)** | Ask the model to reason step by step | Math, logic, complex reasoning tasks |
| **Role-based** | Assign a persona to the model | "You are an expert tax accountant..." |
| **Structured output** | Request specific format (JSON, XML, table) | API integrations, data extraction |
| **Negative prompting** | Tell the model what NOT to do | Avoiding specific behaviors or content |

**Zero-shot Example:**
```
Classify the sentiment of this review: "The product arrived damaged and customer support was unhelpful."
```

**Few-shot Example:**
```
Classify the sentiment of each review:

Review: "Absolutely love this product, works perfectly!" -> Positive
Review: "It's okay, nothing special but does the job." -> Neutral
Review: "Terrible quality, broke after one day." -> Negative
Review: "The shipping was fast and the product exceeded my expectations." ->
```

**Chain-of-Thought Example:**
```
A store has 45 apples. They sell 12 in the morning and receive a shipment of 30 in the afternoon. Then they sell 18 more. How many apples remain?

Let's think step by step.
```

**Prompt Engineering Best Practices:**
- Be specific and unambiguous — vague prompts get vague responses
- Provide context and constraints upfront
- Use delimiters to separate sections (e.g., triple backticks, XML tags)
- Iterate: Start simple, add complexity based on results
- Test with edge cases and adversarial inputs
- For classification tasks, specify all possible categories explicitly
- For extraction tasks, define the output schema

**Prompt Templates and Variables:**
- Use templates with placeholders for dynamic content
- Example: "Summarize the following {document_type} in {num_sentences} sentences: {content}"
- Bedrock APIs support system prompts and message-based conversations

**Common Prompt Engineering Mistakes:**
- Being too vague ("Write something about AI")
- Not specifying output format
- Overloading the prompt with conflicting instructions
- Not testing with diverse inputs
- Ignoring the system prompt — it is the most powerful tool for controlling behavior

#### Hands-On Focus Areas
- Know the difference between zero-shot, few-shot, and chain-of-thought
- Understand when to use each technique
- Know that prompt engineering is cheaper and faster than fine-tuning
- Understand the role of system prompts in controlling model behavior

---

### Task Statement 3.3: Describe the Training and Fine-Tuning Process for Foundation Models

#### Key Concepts

**Types of Model Customization (from least to most effort):**

```mermaid
flowchart LR
    A["Prompt\nEngineering"] --> B["RAG"]
    B --> C["Fine-Tuning"]
    C --> D["Continued\nPre-Training"]
    D --> E["Training\nfrom Scratch"]

    A -.- A1["No training\nCheapest, fastest"]
    B -.- B1["No training\nAdds external knowledge"]
    C -.- C1["Some training\nSpecializes behavior"]
    D -.- D1["Significant training\nAdds domain knowledge"]
    E -.- E1["Massive training\nBuilds new model"]

    style A fill:#2ecc71,color:#fff
    style B fill:#27ae60,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#e67e22,color:#fff
    style E fill:#e74c3c,color:#fff
```

**Prompt Engineering (no training):**
- Customize through instructions in the prompt
- Zero cost for model modification
- Limited by model's existing knowledge and behavior

**RAG (no training):**
- Add external knowledge at inference time via retrieval
- No model modification needed
- Dynamic — knowledge base can be updated without retraining
- Best for: adding domain-specific factual knowledge, keeping information current

**Fine-Tuning:**
- Additional training on a smaller, task-specific dataset
- Changes the model's weights to specialize its behavior
- **Instruction tuning**: Train on input-output pairs (e.g., "Question: X, Answer: Y" format)
- **Amazon Bedrock Custom Models**: Fine-tune supported models (Titan, Llama, etc.) with your data in S3
- Requires: Labeled training data (hundreds to thousands of examples), compute time, evaluation
- Use when: Prompt engineering alone does not achieve the desired quality, you need a specific style/tone/format, the task is highly specialized

**Continued Pre-Training:**
- Additional training on unlabeled domain-specific text (not input-output pairs)
- Teaches the model domain vocabulary and knowledge
- Example: Pre-train on medical literature to create a healthcare-specialized model
- More expensive than fine-tuning, requires more data

**RLHF (Reinforcement Learning from Human Feedback):**
- Technique used to align models with human preferences
- Process: Generate outputs -> humans rank them -> train a reward model -> use RL to optimize the base model
- Used by model providers (Anthropic, OpenAI) during model development
- You will not implement RLHF yourself, but you need to know what it is and why it matters

**Transfer Learning:**
- Using a pre-trained model as a starting point and adapting it to a new task
- Foundation models are the ultimate transfer learning — trained on broad data, adapted via fine-tuning or prompting
- Dramatically reduces the data and compute needed vs training from scratch

**Training Data Considerations:**
- **Quality over quantity**: Clean, representative, well-labeled data matters more than volume
- **Data format**: Bedrock fine-tuning requires JSONL format with prompt-completion pairs
- **Bias in training data**: Biased data produces biased models. Review data for demographic and representation bias.
- **Data privacy**: Ensure training data does not contain PII unless necessary and properly handled
- **Data versioning**: Track which data was used to train which model version

**Fine-Tuning vs RAG — Decision Framework:**

| Factor | RAG | Fine-Tuning |
|--------|-----|-------------|
| **Adding factual knowledge** | Best choice | Possible but less effective |
| **Changing output style/tone** | Limited | Best choice |
| **Keeping information current** | Easy (update knowledge base) | Requires retraining |
| **Cost** | Lower (no training) | Higher (training compute) |
| **Time to implement** | Hours | Days to weeks |
| **Data needed** | Documents in S3 | Hundreds-thousands of labeled examples |
| **Domain-specific behavior** | Moderate | Strong |

#### AWS Services Mapping
- **Amazon Bedrock Custom Models**: Fine-tuning and continued pre-training
- **Amazon Bedrock Knowledge Bases**: RAG implementation
- **Amazon S3**: Training data storage
- **Amazon SageMaker**: Full custom training workflows
- **SageMaker JumpStart**: Fine-tune open-source models on your infrastructure

---

### Task Statement 3.4: Describe Methods to Evaluate Foundation Model Performance

#### Key Concepts

**Why Evaluation Matters:**
- Foundation models are probabilistic — outputs vary and quality must be measured
- Different tasks require different metrics
- Evaluation guides model selection, prompt optimization, and fine-tuning decisions

**Automated Evaluation Metrics:**

| Metric | What It Measures | Used For |
|--------|------------------|----------|
| **BLEU** | N-gram overlap between generated and reference text | Machine translation |
| **ROUGE** | Recall of n-grams from reference text in generated text | Summarization |
| **BERTScore** | Semantic similarity using embeddings | General text quality |
| **Perplexity** | How well the model predicts the next token (lower is better) | Language model quality |
| **Accuracy / F1** | Standard classification metrics applied to model outputs | Classification tasks |
| **Exact Match** | Whether generated output exactly matches expected output | Question answering, extraction |
| **Toxicity scores** | Proportion of harmful/toxic content in outputs | Safety evaluation |

**ROUGE Variants:**
- **ROUGE-1**: Unigram (single word) overlap
- **ROUGE-2**: Bigram (two-word) overlap
- **ROUGE-L**: Longest common subsequence
- ROUGE measures recall — how much of the reference summary is captured in the generated summary

**BLEU vs ROUGE:**
- BLEU focuses on precision (how much of the generated text matches the reference)
- ROUGE focuses on recall (how much of the reference text is captured in the generated text)
- BLEU is standard for translation; ROUGE is standard for summarization

**Human Evaluation:**
- Still the gold standard for many GenAI tasks
- Evaluators rate outputs on: relevance, coherence, fluency, accuracy, helpfulness, harmlessness
- More expensive and slower than automated metrics
- **Amazon A2I (Augmented AI)**: Managed human review workflows; route low-confidence predictions to human reviewers
- Bedrock Model Evaluation supports human evaluation workflows

**Amazon Bedrock Model Evaluation:**
- **Automatic evaluation**: Compare model outputs against ground truth using built-in metrics
- **Human evaluation**: Route outputs to human evaluators via the Bedrock console
- **Model comparison**: Evaluate multiple models side-by-side on the same prompts
- Use to select the best model for your use case before deployment

**Evaluation Best Practices:**
- Use a held-out evaluation dataset the model has never seen
- Combine automated metrics with human evaluation
- Test with diverse inputs including edge cases and adversarial prompts
- Evaluate safety and bias, not just task performance
- Establish baselines — compare against current solutions and simpler models
- Re-evaluate regularly after deployment (models may degrade over time)

**Red Teaming:**
- Deliberately trying to make the model produce harmful, incorrect, or undesirable outputs
- Test for: prompt injection, jailbreaking, bias amplification, data leakage, harmful content generation
- Essential before deploying any customer-facing GenAI application
- Amazon Bedrock Guardrails help automate some red teaming protections

#### AWS Services Mapping
- **Amazon Bedrock Model Evaluation**: Automated and human evaluation of foundation models
- **Amazon A2I**: Human review workflows for ML predictions
- **Amazon SageMaker Clarify**: Bias detection and model explainability
- **Amazon SageMaker Model Monitor**: Post-deployment performance monitoring

#### Tricky Areas for Domain 3
- **BLEU vs ROUGE**: BLEU = precision-focused (translation). ROUGE = recall-focused (summarization). Do not mix them up.
- **RAG does not modify the model**: It provides context at inference time. The model weights remain unchanged.
- **Fine-tuning is not always the answer**: For most use cases, prompt engineering + RAG is sufficient and cheaper. Fine-tuning should be a last resort.
- **Evaluation is not one-and-done**: Models need continuous evaluation in production, not just before deployment.
- **Human evaluation is needed for subjective tasks**: Automated metrics cannot fully capture quality for creative writing, helpfulness, or nuanced correctness.
- **Prompt engineering order of techniques**: Try zero-shot first, then few-shot, then chain-of-thought, then RAG, then fine-tuning. Escalate complexity only when simpler approaches fail.

#### Sample Questions — Domain 3

**Question 3.1:** A company has fine-tuned a foundation model for summarizing medical research papers. They want to measure how well the generated summaries capture the key information from reference summaries. Which evaluation metric is MOST appropriate?

A) BLEU score
B) ROUGE score
C) Perplexity
D) AUC-ROC

**Answer: B** — ROUGE is the standard metric for summarization. It measures recall — how much of the reference summary content appears in the generated summary. BLEU is better for translation. Perplexity measures general language model quality, not summarization quality.

---

**Question 3.2:** A startup needs their customer support chatbot to respond in a specific brand tone that is casual, uses their company slang, and always ends with a specific sign-off phrase. Prompt engineering has improved the outputs but not consistently enough. What should they do next?

A) Implement RAG with their brand guidelines document
B) Fine-tune the foundation model on examples of desired conversations
C) Increase the model's temperature setting
D) Switch to a larger foundation model

**Answer: B** — Fine-tuning is the best approach for changing model behavior and style. RAG adds knowledge but is less effective at changing tone/style. Higher temperature increases randomness, which would make consistency worse.

---

**Question 3.3:** A company wants to reduce hallucinations in their document Q&A application built on Amazon Bedrock. The application answers questions about their product documentation. Which approach would be MOST effective?

A) Increase the temperature parameter to generate more diverse responses
B) Fine-tune the model on the product documentation
C) Implement RAG using Bedrock Knowledge Bases connected to the product documentation in S3
D) Switch to a larger foundation model with a bigger context window

**Answer: C** — RAG grounds the model's responses in actual documents, directly reducing hallucinations for factual Q&A. Fine-tuning is less effective for factual grounding than RAG. Higher temperature increases hallucination risk. A larger model alone does not reduce hallucinations.

---

## Domain 4: Guidelines for Responsible AI (14%)

This domain covers ethical AI development, bias detection and mitigation, fairness, transparency, and explainability. While only 14% of the exam, the questions are relatively straightforward if you understand the frameworks and AWS tools.

---

### Task Statement 4.1: Explain the Development of AI Systems That Are Responsible

#### Key Concepts

**Core Principles of Responsible AI:**
- **Fairness**: AI systems should treat all groups equitably; no demographic group should be systematically disadvantaged
- **Transparency**: Stakeholders should understand how AI decisions are made
- **Accountability**: Clear ownership of AI system outcomes; humans are ultimately responsible
- **Privacy**: Protect personal data used in training and inference
- **Safety**: AI systems should not cause harm; include safeguards against misuse
- **Inclusivity**: Design for diverse users and use cases; consider accessibility
- **Robustness**: AI systems should perform reliably across conditions, including edge cases

**Bias in AI — Types and Sources:**

| Bias Type | Description | Example |
|-----------|-------------|---------|
| **Training data bias** | Data does not represent the target population | Facial recognition trained mostly on one ethnicity |
| **Selection bias** | Non-random data sampling | Training on customer reviews only from one platform |
| **Measurement bias** | Inconsistent data collection across groups | Different diagnostic criteria applied to different demographic groups |
| **Algorithmic bias** | Model architecture or optimization introduces bias | Optimizing for overall accuracy may sacrifice minority group performance |
| **Confirmation bias** | Data reflects historical prejudices | Hiring model trained on biased historical decisions |
| **Label bias** | Human labelers apply inconsistent or biased labels | Subjective labeling of "aggressive" language differs across cultures |

**Bias Detection and Mitigation:**
- **Pre-training**: Audit training data for representation balance, remove biased samples, augment underrepresented groups
- **During training**: Use fairness-aware algorithms, apply regularization for equitable performance across groups
- **Post-training**: Evaluate model outputs across demographic slices, test with diverse scenarios
- **In production**: Monitor for disparate impact, collect feedback from diverse users

**AWS Tools for Responsible AI:**

| Tool | Function |
|------|----------|
| **Amazon SageMaker Clarify** | Detect bias in training data and model predictions; explain model predictions (feature importance/attribution) |
| **Amazon SageMaker Model Cards** | Document model metadata, intended use, performance metrics, ethical considerations, limitations |
| **Amazon Bedrock Guardrails** | Filter harmful content, deny restricted topics, redact PII, enforce responsible outputs |
| **Amazon A2I** | Human review workflows for low-confidence or sensitive predictions |
| **Amazon Bedrock Model Evaluation** | Evaluate model outputs for toxicity, bias, and quality |

**Amazon SageMaker Clarify — Deep Dive:**
- **Pre-training bias detection**: Analyze training data for imbalance (Class Imbalance, Difference in Positive Proportions, etc.)
- **Post-training bias detection**: Measure disparate impact, demographic parity, equalized odds on model predictions
- **Feature attribution (SHAP values)**: Explain which features most influenced each prediction — critical for explainability
- Integrates with SageMaker Pipelines and Model Monitor for continuous bias monitoring

**Amazon Bedrock Guardrails — Deep Dive:**
- **Content filters**: Block harmful content categories (hate speech, violence, sexual content, insults) with configurable thresholds
- **Denied topics**: Define custom topics the model should refuse to discuss (e.g., competitor products, investment advice)
- **Word/phrase filters**: Block specific words or phrases in inputs and outputs
- **PII filters**: Detect and redact PII (names, emails, phone numbers, SSNs) in model inputs and outputs
- **Contextual grounding**: Check if model responses are grounded in the provided context (reduces hallucination)
- **ApplyGuardrail API**: Apply guardrails independently of model invocation

**Responsible AI Governance:**
- Establish an AI ethics review board
- Document all models with Model Cards (intended use, limitations, ethical considerations)
- Implement human-in-the-loop for high-stakes decisions (hiring, lending, healthcare)
- Regular bias audits and fairness assessments
- Feedback mechanisms for users to report issues
- Incident response plans for AI failures

#### Hands-On Focus Areas
- Know which SageMaker Clarify metric to use for which type of bias
- Understand how Bedrock Guardrails work (what they filter, how to configure)
- Know when human-in-the-loop (A2I) is necessary vs optional
- Understand Model Cards and what information they should contain

---

### Task Statement 4.2: Describe Methods for Transparent and Explainable Models

#### Key Concepts

**Explainability vs Interpretability:**
- **Interpretability**: Understanding the model's internal logic (e.g., decision tree rules are inherently interpretable)
- **Explainability**: Providing post-hoc explanations of model predictions (e.g., SHAP values for a neural network)
- Simple models (linear regression, decision trees) are inherently interpretable
- Complex models (deep neural networks, LLMs) require explainability techniques

**Explainability Techniques:**

| Technique | How It Works | AWS Implementation |
|-----------|-------------|-------------------|
| **SHAP (SHapley Additive exPlanations)** | Assigns importance scores to each feature for each prediction | SageMaker Clarify |
| **Feature importance** | Ranks features by overall contribution to model decisions | SageMaker Clarify, built-in model metrics |
| **Attention visualization** | Shows which input tokens the model focused on | Available in Transformer-based models |
| **Partial Dependence Plots** | Shows how a feature affects predictions while holding others constant | SageMaker Clarify |
| **Counterfactual explanations** | "What would need to change for a different outcome?" | Conceptual approach |
| **Model Cards** | Documentation of model behavior, intended use, limitations | SageMaker Model Cards |

**SHAP Values — What You Need to Know:**
- Based on game theory (Shapley values)
- Assigns each feature a contribution value for each individual prediction
- Positive SHAP value = feature pushed prediction higher; Negative = pushed lower
- SageMaker Clarify uses SHAP for feature attribution
- Example: In a loan approval model, SHAP might show that income contributed +0.3, debt-to-income ratio contributed -0.2 to a specific prediction

**Transparency in Practice:**
- **Model documentation**: Model Cards should include purpose, training data description, performance metrics by demographic group, known limitations, intended use cases, out-of-scope use cases
- **Decision rationale**: For high-stakes decisions, provide users with the factors that influenced the AI's recommendation
- **Confidence scores**: Provide prediction confidence so users know when to trust or question the AI
- **Audit trails**: Log all model inputs, outputs, and versions for accountability (CloudTrail, CloudWatch)

**Challenges of Explainability in GenAI:**
- LLMs are inherently opaque — billions of parameters make internal reasoning difficult to trace
- Attention weights provide some insight but are not full explanations
- Chain-of-thought prompting can make the model's reasoning process visible (but this is the model's stated reasoning, not necessarily its actual internal process)
- Guardrails and content filters add a layer of auditable safety controls

#### Tricky Areas for Domain 4
- **Clarify vs Guardrails**: Clarify detects bias in data and model predictions; Guardrails filters harmful content in GenAI inputs/outputs. Different tools, different purposes.
- **Model Cards are not optional best practices** in production environments — they are a key part of responsible AI governance
- **SHAP explains individual predictions**, not overall model behavior. Feature importance explains overall behavior.
- **Fairness is multi-dimensional**: A model can be fair by one metric and unfair by another. There is no single "fairness score."
- **Human-in-the-loop does not mean human approval for every prediction** — it means routing edge cases and low-confidence predictions to humans

#### Sample Questions — Domain 4

**Question 4.1:** A financial services company deployed a loan approval ML model. They need to explain to a specific applicant why their loan was denied, showing which factors contributed most to the decision. Which AWS service and technique should they use?

A) Amazon SageMaker Model Monitor to track prediction drift
B) Amazon SageMaker Clarify with SHAP values for feature attribution
C) Amazon Bedrock Guardrails to filter the model output
D) Amazon CloudWatch to view model inference logs

**Answer: B** — SageMaker Clarify with SHAP values provides per-prediction feature attribution, showing exactly which factors (income, credit score, etc.) drove a specific decision. This is the correct tool for individual prediction explainability.

---

**Question 4.2:** A company building a customer-facing GenAI chatbot wants to prevent the chatbot from discussing investment advice, generating offensive content, and exposing customer PII in its responses. Which AWS service provides ALL of these capabilities?

A) Amazon SageMaker Clarify
B) Amazon Bedrock Guardrails
C) Amazon Comprehend
D) AWS Macie

**Answer: B** — Bedrock Guardrails provides content filtering (offensive content), denied topics (investment advice), and PII redaction — all three capabilities in one service. Clarify handles bias, not content filtering. Comprehend detects PII but does not filter GenAI outputs. Macie discovers sensitive data in S3, not in model responses.

---

**Question 4.3:** An ML team has trained a classification model and wants to document its intended use, limitations, performance metrics across demographic groups, and ethical considerations. Which AWS feature should they use?

A) SageMaker Model Monitor
B) SageMaker Model Cards
C) SageMaker Experiments
D) AWS CloudTrail

**Answer: B** — SageMaker Model Cards are specifically designed to document model metadata, intended use, limitations, performance metrics (including by demographic groups), and ethical considerations. Model Monitor tracks production metrics. Experiments tracks training experiments. CloudTrail logs API calls.

---

## Domain 5: Security, Compliance, and Governance for AI (14%)

This domain tests your understanding of securing AI systems, protecting data, and meeting compliance and governance requirements. It overlaps with general AWS security knowledge but focuses on AI-specific concerns.

---

### Task Statement 5.1: Describe Methods to Secure AI Systems

#### Key Concepts

**Data Security for AI:**

| Security Concern | AWS Solution |
|------------------|-------------|
| **Encryption at rest** | AWS KMS (customer-managed or AWS-managed keys), S3 server-side encryption, SageMaker encryption |
| **Encryption in transit** | TLS/HTTPS for all API calls (enforced by default on AWS services) |
| **Access control** | IAM policies, resource-based policies, VPC endpoints |
| **Data classification** | Amazon Macie (discovers and classifies sensitive data in S3) |
| **Secret management** | AWS Secrets Manager (API keys, credentials) |
| **Network isolation** | VPC, VPC endpoints, private subnets for SageMaker |
| **Vulnerability scanning** | Amazon Inspector (scans for vulnerabilities in compute resources) |

**IAM for AI Services:**
- **Least privilege**: Grant only the permissions needed for the specific AI service actions
- **Service-linked roles**: Pre-defined roles for services like SageMaker, Bedrock
- **Resource policies**: Control access to specific models, endpoints, or knowledge bases
- **Bedrock model access**: Must explicitly enable access to each foundation model provider in Bedrock — models are not accessible by default
- **Cross-account access**: Use IAM roles for cross-account access to AI resources

**Data Privacy in AI:**
- **Training data privacy**: Ensure training data does not contain unauthorized PII
- **Inference data privacy**: Customer data sent to models should be encrypted and not stored unnecessarily
- **Amazon Bedrock data privacy**: By default, your data is NOT used to train or improve base models. Your prompts and completions are not shared with model providers.
- **Amazon Macie**: Automatically discovers sensitive data (PII, financial data, credentials) in S3 buckets used for training data
- **PII redaction**: Comprehend can detect PII in text; Bedrock Guardrails can redact PII in model inputs/outputs

**Model Security:**
- **Model access control**: IAM policies control who can invoke models, create endpoints, or access model artifacts
- **Model artifact encryption**: SageMaker encrypts model artifacts in S3 using KMS
- **Endpoint security**: SageMaker endpoints can be deployed in VPCs for network isolation
- **Bedrock model invocation logging**: CloudTrail logs all Bedrock API calls; enable model invocation logging for full prompt/response audit

**Prompt Injection and Adversarial Attacks:**
- **Prompt injection**: User crafts inputs to override system instructions or extract sensitive information
- **Jailbreaking**: Attempts to bypass model safety guardrails
- **Data extraction**: Attempts to extract training data or sensitive information from the model
- **Mitigations**: Input validation, Bedrock Guardrails (denied topics, content filters), output validation, system prompt hardening

**Logging and Auditing:**
- **AWS CloudTrail**: Logs all API calls to AWS services (who called what, when, from where)
- **Amazon CloudWatch**: Operational metrics and logs (latency, errors, token usage)
- **Bedrock model invocation logging**: Captures full input prompts and output responses (opt-in feature, requires S3 or CloudWatch Logs destination)
- **SageMaker Model Monitor**: Tracks prediction quality, data drift, bias drift over time
- **AWS Config**: Tracks resource configuration changes (e.g., who modified a SageMaker endpoint configuration)

**VPC Security for AI Workloads:**
- SageMaker notebooks, training jobs, and endpoints can run inside a VPC
- Use VPC endpoints (AWS PrivateLink) to access Bedrock and SageMaker without going over the public internet
- Security groups and NACLs control traffic
- NAT gateways for outbound internet access from private subnets (if needed for model downloads)

#### AWS Services Mapping
- **AWS IAM**: Access control for all AI services
- **AWS KMS**: Encryption key management
- **Amazon Macie**: Sensitive data discovery in S3
- **AWS Secrets Manager**: API key and credential storage
- **Amazon Inspector**: Vulnerability scanning
- **AWS CloudTrail**: API call logging and auditing
- **Amazon CloudWatch**: Metrics and operational logging
- **AWS Config**: Configuration change tracking
- **Amazon VPC**: Network isolation

---

### Task Statement 5.2: Recognize Governance and Compliance Regulations for AI Systems

#### Key Concepts

**AI Governance Framework:**
- **Policies**: Define acceptable use of AI, data handling requirements, approval processes for model deployment
- **Processes**: Model risk assessment, bias auditing, performance review cadence
- **People**: AI ethics board, model owners, data stewards, compliance officers
- **Technology**: AWS tools for monitoring, auditing, and enforcing policies

**Key Compliance Frameworks and Regulations:**

| Framework | Scope | Relevance to AI |
|-----------|-------|-----------------|
| **GDPR** (EU) | Personal data protection | Right to explanation for automated decisions, data minimization, consent for data processing |
| **CCPA/CPRA** (California) | Consumer privacy | Right to know what data is collected, right to delete, opt-out of data sales |
| **HIPAA** (US Healthcare) | Protected health information (PHI) | Applies to AI processing healthcare data; requires BAA with AWS |
| **SOC 2** | Security controls | Third-party audit of security practices; applies to AI infrastructure |
| **ISO 27001** | Information security management | Certification for security processes; applies to AI systems |
| **EU AI Act** | Risk-based AI regulation | Categorizes AI systems by risk level; requires transparency for high-risk applications |
| **NIST AI RMF** | AI risk management | Framework for managing AI risks throughout the lifecycle |
| **PCI DSS** | Payment card data | Applies to AI processing payment information |

**AWS Compliance Tools:**

| Tool | Function |
|------|----------|
| **AWS Audit Manager** | Automates evidence collection for audits; pre-built frameworks for SOC 2, HIPAA, GDPR, etc. |
| **AWS Artifact** | Access AWS compliance reports and agreements (SOC reports, ISO certifications, BAAs) |
| **AWS Config** | Continuous monitoring of resource configurations against compliance rules |
| **AWS CloudTrail** | Complete audit trail of all API activity |
| **AWS Trusted Advisor** | Best practice recommendations for security, performance, cost |
| **AWS Well-Architected Tool** | Review workloads against AWS best practices (including ML lens) |

**Shared Responsibility Model for AI:**
- **AWS is responsible for**: Security of the cloud (physical infrastructure, foundational services, managed service security)
- **Customer is responsible for**: Security in the cloud (data, access control, model security, compliance, ethical use)
- For **Amazon Bedrock**: AWS secures the infrastructure and base models; you secure your data, prompts, fine-tuned models, access policies, and compliance
- For **SageMaker**: AWS secures the platform; you secure your code, data, model artifacts, endpoints, VPC configuration, and IAM policies

**Data Governance for AI:**
- **Data lineage**: Track where training data came from, how it was transformed, which models were trained on it
- **Data cataloging**: AWS Glue Data Catalog, AWS Lake Formation — know what data exists and who can access it
- **Data retention**: Define how long training data, model artifacts, and inference logs are retained
- **Data access controls**: Lake Formation fine-grained access control, S3 bucket policies, IAM policies
- **Data quality**: Monitor data quality to prevent garbage-in-garbage-out scenarios

**Model Governance:**
- **Model registry**: SageMaker Model Registry — versioned catalog of models with approval workflows
- **Model Cards**: Document every production model (purpose, performance, limitations, ethical considerations)
- **Model approval workflows**: Require human approval before deploying models to production
- **Model versioning**: Track all versions and the data/code used to train each version
- **A/B testing**: Compare model versions in production before full rollout

**AI-Specific Compliance Concerns:**
- **Right to explanation**: Some regulations (GDPR) require explanations of automated decisions affecting individuals
- **Consent**: May need consent to use personal data for model training
- **Data minimization**: Collect and process only the data needed for the AI task
- **Automated decision-making**: Some jurisdictions require human oversight for consequential automated decisions
- **Third-party models**: When using foundation models (Bedrock), understand the provider's data practices (Bedrock does not share your data with model providers)

#### Tricky Areas for Domain 5
- **Bedrock data privacy**: Your data is NOT used to train base models and is NOT shared with model providers. This is a frequently tested fact.
- **Shared responsibility**: You are always responsible for your data and access controls, even when using fully managed services like Bedrock
- **Macie vs Comprehend for PII**: Macie discovers PII in S3 (data at rest). Comprehend detects PII in text (data in transit/processing). Guardrails redacts PII in Bedrock inputs/outputs. Different services for different stages.
- **AWS Artifact**: Provides AWS's compliance documents, NOT your compliance. It lets you download AWS SOC reports, ISO certs, etc.
- **CloudTrail vs CloudWatch**: CloudTrail logs API calls (who did what). CloudWatch monitors operational metrics (how is it performing). Both are needed for comprehensive governance.
- **Model invocation logging in Bedrock**: Must be explicitly enabled. Without it, you have CloudTrail API call logs but not the actual prompts and responses.

#### Sample Questions — Domain 5

**Question 5.1:** A company is using Amazon Bedrock to build a customer-facing application. Their compliance team is concerned that customer data sent to the foundation models might be used to train the base models. What should the team know?

A) Customer data is used to improve base models unless the customer opts out
B) Customer data is automatically anonymized before being used for model improvement
C) Customer data is NOT used to train or improve base foundation models in Amazon Bedrock
D) Customer data is shared with the model provider for quality improvement

**Answer: C** — Amazon Bedrock does not use customer inputs or outputs to train base models, and data is not shared with model providers. This is a core data privacy feature of Bedrock.

---

**Question 5.2:** A healthcare company must ensure their AI system complies with HIPAA when processing patient data. They need to sign a Business Associate Agreement (BAA) with AWS and access AWS compliance documentation. Which AWS service provides these compliance documents?

A) AWS Audit Manager
B) AWS Artifact
C) AWS Config
D) AWS Trusted Advisor

**Answer: B** — AWS Artifact provides access to AWS compliance reports (SOC, ISO) and agreements like the HIPAA BAA. Audit Manager helps automate evidence collection for your own audits. Config monitors resource configurations. Trusted Advisor provides best practice recommendations.

---

**Question 5.3:** A company wants to ensure that only specific IAM roles can invoke foundation models in Amazon Bedrock and that all model invocations (including full prompts and responses) are logged for audit purposes. Which combination of services should they use?

A) IAM policies for access control and Amazon CloudWatch for invocation logging
B) IAM policies for access control and AWS CloudTrail model invocation logging with an S3 destination
C) AWS Config for access control and Amazon CloudWatch for invocation logging
D) Amazon Macie for access control and AWS CloudTrail for invocation logging

**Answer: B** — IAM policies control who can invoke Bedrock models. CloudTrail with model invocation logging enabled captures full prompts and responses (stored in S3 or CloudWatch Logs). Standard CloudTrail logs API calls but not the content of prompts/responses — you must enable Bedrock model invocation logging separately.

---

## Cross-Domain Tips

1. **Service mapping is king**: At least 40% of questions test whether you know which AWS service to use for a given scenario. Create flashcards mapping use cases to services.

2. **RAG vs Fine-tuning**: This distinction appears across domains 2, 3, and 4. Know it cold. RAG = add knowledge at inference time. Fine-tuning = change model behavior. RAG first, fine-tune only if needed.

3. **Bedrock is the center of the GenAI universe**: Most GenAI questions will involve Bedrock. Know its features: model access, Knowledge Bases, Agents, Guardrails, Fine-tuning, Model Evaluation.

4. **Pre-built services vs foundation models**: When a standard NLP/CV task is described (sentiment analysis, entity extraction, image labeling), the answer is usually a pre-built service (Comprehend, Rekognition). When the task is complex, nuanced, or generative, the answer is Bedrock.

5. **Security questions follow a pattern**: Data at rest = KMS. Data in transit = TLS. Access control = IAM. Sensitive data discovery = Macie. Audit = CloudTrail. Monitoring = CloudWatch. Compliance docs = Artifact.

6. **"Most cost-effective" questions**: The answer is usually the simplest approach. Prompt engineering < RAG < Fine-tuning < Custom training. Managed services < Self-managed.

7. **Responsible AI appears everywhere**: Bias detection (Clarify), content safety (Guardrails), documentation (Model Cards), and human review (A2I) can appear in questions across any domain.
