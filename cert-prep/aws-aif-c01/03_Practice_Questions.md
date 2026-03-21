# AWS Certified AI Practitioner (AIF-C01) - Practice Questions

> **Exam Format**: 65 questions (50 scored + 15 unscored) | 90 minutes | Passing score: 700/1000
> **Question Types**: Multiple choice, multiple response, ordering, matching, case study
> **Practice Set**: 50 questions weighted by domain

---

## Domain 1: Fundamentals of AI and ML (20%) - Questions 1-10

---

### Question 1 [Domain 1] [Easy]

A company wants to build a system that can automatically sort incoming customer emails into categories such as "billing," "technical support," and "general inquiry" based on the email content. Which type of machine learning approach is MOST appropriate for this task?

A. Unsupervised learning with clustering
B. Supervised learning with classification
C. Reinforcement learning with reward signals
D. Supervised learning with regression

**Correct Answer: B**

**Explanation:**
- **B is correct**: This is a classification problem where the model must assign discrete labels (billing, technical support, general inquiry) to inputs. Classification is a supervised learning technique that requires labeled training data mapping emails to their correct categories.
- **A is wrong**: Clustering (unsupervised) groups data by similarity without predefined labels. The company already has defined categories, so supervised learning is appropriate. Clustering might discover natural groupings that do not align with the desired business categories.
- **C is wrong**: Reinforcement learning uses agents interacting with environments through trial-and-error with reward signals. Email classification does not involve sequential decision-making or an environment to interact with.
- **D is wrong**: Regression predicts continuous numerical values (e.g., predicting email response time in minutes), not discrete categories. Sorting emails into named categories is classification, not regression.

---

### Question 2 [Domain 1] [Medium]

A data science team is exploring a large dataset of customer transactions to discover hidden patterns and groupings without any predefined labels. They want to segment customers into groups based on purchasing behavior. Which combination of ML approach and algorithm is MOST suitable?

A. Supervised learning using decision trees
B. Unsupervised learning using k-means clustering
C. Reinforcement learning using Q-learning
D. Supervised learning using linear regression

**Correct Answer: B**

**Explanation:**
- **B is correct**: K-means clustering is an unsupervised learning algorithm that groups data points into k clusters based on feature similarity. Since there are no predefined labels and the goal is to discover natural customer segments, this is the correct approach.
- **A is wrong**: Decision trees require labeled training data (supervised learning). The scenario explicitly states there are no predefined labels, ruling out any supervised approach.
- **C is wrong**: Q-learning is a reinforcement learning algorithm for sequential decision-making problems. Customer segmentation is a static grouping problem, not an interactive environment problem.
- **D is wrong**: Linear regression is supervised learning that predicts continuous values. It requires labels and outputs a number, not segment assignments.

---

### Question 3 [Domain 1] [Medium]

Which statement BEST describes the relationship between artificial intelligence, machine learning, and deep learning?

A. Deep learning is a subset of artificial intelligence, and machine learning is a separate discipline unrelated to AI
B. Machine learning and deep learning are both subsets of artificial intelligence, and deep learning is a further subset of machine learning that uses neural networks with multiple layers
C. Artificial intelligence is a subset of machine learning, which is itself a subset of deep learning
D. Machine learning, deep learning, and artificial intelligence are interchangeable terms describing the same technology

**Correct Answer: B**

**Explanation:**
- **B is correct**: AI is the broadest field encompassing any system that mimics human intelligence. ML is a subset of AI where systems learn from data. Deep learning is a further subset of ML that specifically uses multi-layered neural networks (deep neural networks) to learn hierarchical representations.
- **A is wrong**: Machine learning is absolutely a subset of AI, not a separate discipline. ML is one of the primary approaches to achieving AI.
- **C is wrong**: This reverses the actual hierarchy. AI is the broadest category, not the narrowest. Deep learning does not encompass AI.
- **D is wrong**: These are distinct concepts with specific scope. AI includes rule-based systems that are not ML. ML includes algorithms like decision trees that are not deep learning.

---

### Question 4 [Domain 1] [Easy]

A company wants to use an AWS service to extract text from scanned invoices and receipts, including structured data such as tables and key-value pairs. Which AWS service should they use?

A. Amazon Comprehend
B. Amazon Textract
C. Amazon Translate
D. Amazon Transcribe

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Textract is specifically designed to extract text, handwriting, tables, and key-value pairs from scanned documents. Its AnalyzeDocument API can identify form fields and table structures in invoices and receipts.
- **A is wrong**: Amazon Comprehend performs natural language processing (NLP) tasks like sentiment analysis, entity recognition, and topic modeling on text that has already been extracted. It does not perform OCR or document extraction.
- **C is wrong**: Amazon Translate provides neural machine translation between languages. It does not extract text from images or scanned documents.
- **D is wrong**: Amazon Transcribe converts speech to text from audio files. It processes audio input, not scanned document images.

---

### Question 5 [Domain 1] [Hard]

A healthcare company has built a machine learning model to predict patient readmission risk. The model achieves 95% accuracy on the test set. However, upon deployment, stakeholders notice the model predicts "no readmission" for nearly all patients, missing most actual readmissions. The dataset contains 95% non-readmission cases and 5% readmission cases. What is the MOST likely explanation?

A. The model is overfitting to the training data and needs more regularization
B. The model has learned to exploit class imbalance by predicting the majority class, and accuracy is a misleading metric for this dataset
C. The test set is too small to provide meaningful accuracy measurements
D. The model needs more training epochs to learn the minority class patterns

**Correct Answer: B**

**Explanation:**
- **B is correct**: With 95% of cases being non-readmission, a model that simply predicts "no readmission" for every patient achieves 95% accuracy while providing zero clinical value. This is the accuracy paradox with imbalanced datasets. Metrics like precision, recall, F1-score, or AUC-ROC would reveal the model's failure to identify readmissions.
- **A is wrong**: Overfitting causes poor performance on unseen data, but the model achieves 95% on the test set. The issue is not generalization failure but rather the model exploiting class distribution to appear accurate without learning meaningful patterns.
- **C is wrong**: The test set size is not indicated as the problem. Even with a large test set, a model that always predicts the majority class would achieve 95% accuracy on any representative sample of this distribution.
- **D is wrong**: More training epochs would not solve class imbalance. The model has already converged on the easiest strategy (predict majority class). Solutions include resampling, class weighting, different loss functions, or using appropriate evaluation metrics.

---

### Question 6 [Domain 1] [Medium]

A retail company wants to predict next month's sales revenue for each store location based on historical sales data, seasonality, and promotional events. Which type of ML problem is this?

A. Classification
B. Clustering
C. Regression
D. Reinforcement learning

**Correct Answer: C**

**Explanation:**
- **C is correct**: Predicting a continuous numerical value (sales revenue in dollars) based on input features is a regression problem. The output is a continuous number, not a discrete category.
- **A is wrong**: Classification predicts discrete categories (e.g., "high sales" vs. "low sales"). The question asks for predicting actual revenue amounts, which is a continuous value.
- **B is wrong**: Clustering is unsupervised learning that groups similar data points. The company wants to predict a specific value, not discover groupings.
- **D is wrong**: Reinforcement learning involves an agent learning through interaction with an environment. Sales prediction from historical data is a supervised prediction task, not a sequential decision-making problem.

---

### Question 7 [Domain 1] [Easy]

A company wants to add real-time language translation to their customer support chat application. Which AWS service provides this capability with the LEAST development effort?

A. Amazon SageMaker with a custom translation model
B. Amazon Translate
C. Amazon Comprehend
D. Amazon Lex

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Translate is a fully managed neural machine translation service that provides real-time language translation via a simple API call. It requires no ML expertise and supports 75+ languages with minimal development effort.
- **A is wrong**: Building a custom translation model on SageMaker requires significant ML expertise, training data, compute resources, and ongoing model management. This is far more effort than using the managed translation service.
- **C is wrong**: Amazon Comprehend provides NLP capabilities like sentiment analysis and entity extraction. It does not provide language translation.
- **D is wrong**: Amazon Lex is a conversational AI service for building chatbots. It handles intent recognition and dialog management, not language translation.

---

### Question 8 [Domain 1] [Medium]

A manufacturing company has sensor data from factory equipment and wants to detect anomalies that might indicate equipment failure. The company has extensive historical data but no labels indicating which readings correspond to failures. Which approach should the ML team take FIRST?

A. Train a supervised classification model using the sensor data as features
B. Use unsupervised anomaly detection algorithms to identify unusual patterns in the sensor data
C. Implement a reinforcement learning agent to learn optimal equipment operating parameters
D. Use supervised regression to predict the exact time of equipment failure

**Correct Answer: B**

**Explanation:**
- **B is correct**: Since no labeled failure data exists, unsupervised anomaly detection (such as Isolation Forest, autoencoders, or statistical methods) is the appropriate first step. These methods identify data points that deviate significantly from normal patterns without requiring labeled examples.
- **A is wrong**: Supervised classification requires labeled data (normal vs. failure readings). The scenario states there are no failure labels, making supervised approaches impossible as a first step.
- **C is wrong**: Reinforcement learning is for sequential decision-making, not anomaly detection. It would not identify unusual sensor patterns.
- **D is wrong**: Supervised regression also requires labels (time-to-failure values). Without any failure labels, supervised approaches cannot be trained.

---

### Question 9 [Domain 1] [Hard]

A company is evaluating AWS AI services for multiple use cases: extracting entities from legal documents, building a conversational IVR system, detecting fraudulent insurance claims, and generating product recommendations. Which mapping of use cases to AWS services is CORRECT?

A. Comprehend for entity extraction, Lex for conversational IVR, Fraud Detector for claims, Personalize for recommendations
B. Textract for entity extraction, Polly for conversational IVR, Rekognition for claims, Kendra for recommendations
C. Kendra for entity extraction, Comprehend for conversational IVR, Personalize for claims, Lex for recommendations
D. Translate for entity extraction, Lex for conversational IVR, SageMaker for claims, Comprehend for recommendations

**Correct Answer: A**

**Explanation:**
- **A is correct**: Amazon Comprehend performs NLP entity extraction from text. Amazon Lex builds conversational interfaces (chatbots, IVR). Amazon Fraud Detector is purpose-built for fraud detection. Amazon Personalize generates real-time personalized recommendations.
- **B is wrong**: Textract extracts text from documents but is not purpose-built for entity recognition. Polly converts text to speech (output) but does not handle conversational input. Rekognition is for image/video analysis, not fraud detection on structured claims data. Kendra is an intelligent search service, not a recommendation engine.
- **C is wrong**: Kendra is an enterprise search service, not an entity extractor. Comprehend does NLP, not conversational interfaces. Personalize makes recommendations, not fraud detection. Lex builds chatbots, not recommendation engines.
- **D is wrong**: Translate handles language translation, not entity extraction. While SageMaker could build a fraud model, Fraud Detector is the purpose-built service. Comprehend does not generate recommendations.

---

### Question 10 [Domain 1] [Medium]

An ML team trains a model that performs exceptionally well on training data (99% accuracy) but poorly on validation data (72% accuracy). What does this indicate, and what is the recommended mitigation?

A. Underfitting; increase model complexity by adding more layers
B. Overfitting; apply regularization techniques and gather more diverse training data
C. Data leakage; remove all features from the training set
D. Concept drift; retrain the model on newer data

**Correct Answer: B**

**Explanation:**
- **B is correct**: A large gap between training accuracy (99%) and validation accuracy (72%) is the classic signature of overfitting. The model has memorized training data patterns including noise. Regularization (L1/L2, dropout), early stopping, data augmentation, and more diverse training data help the model generalize better.
- **A is wrong**: Underfitting produces poor performance on BOTH training and validation data. High training accuracy (99%) rules out underfitting. Increasing complexity would worsen overfitting.
- **C is wrong**: Data leakage would cause artificially high performance on both training AND validation if the leak affects both. Removing all features would make the model unusable. The correct response to leakage is removing only the leaked features.
- **D is wrong**: Concept drift causes performance degradation over time as data distributions shift. The scenario describes a train/validation gap in the same time period, not degradation over time.

---

## Domain 2: Fundamentals of Generative AI (24%) - Questions 11-22

---

### Question 11 [Domain 2] [Easy]

What is a foundation model in the context of generative AI?

A. A small, task-specific model trained from scratch for each individual use case
B. A large model pre-trained on broad data that can be adapted to a wide range of downstream tasks
C. A rule-based system that generates responses using predefined templates
D. A model that can only generate text and cannot process other data modalities

**Correct Answer: B**

**Explanation:**
- **B is correct**: Foundation models are large-scale models (such as GPT, Claude, Llama, Titan) pre-trained on vast amounts of diverse data. They serve as a "foundation" that can be adapted to many downstream tasks through fine-tuning, prompt engineering, or in-context learning.
- **A is wrong**: Foundation models are the opposite of small, task-specific models. Their defining characteristic is broad pre-training that enables generalization across many tasks without training from scratch each time.
- **C is wrong**: Foundation models are neural networks that learn patterns from data, not rule-based template systems. They generate novel outputs rather than selecting from predefined responses.
- **D is wrong**: Many foundation models are multimodal, handling text, images, audio, and video. Models like Claude and GPT-4 can process both text and images.

---

### Question 12 [Domain 2] [Medium]

A developer is working with a large language model and wants to control the randomness of generated responses. Which inference parameter should they adjust?

A. max_tokens
B. temperature
C. stop_sequences
D. top_k (when set to 1)

**Correct Answer: B**

**Explanation:**
- **B is correct**: Temperature controls the randomness/creativity of model outputs. A temperature of 0 makes outputs nearly deterministic (always selecting the highest probability token). Higher temperatures (e.g., 0.8-1.0) increase randomness by flattening the probability distribution.
- **A is wrong**: max_tokens controls the maximum length of the generated response, not randomness. It limits how many tokens the model will produce.
- **C is wrong**: stop_sequences define tokens or strings that cause the model to stop generating. They control when generation ends, not the randomness of selections.
- **D is wrong**: While setting top_k to 1 would make output deterministic (always picking the single most likely token), top_k in general limits the number of tokens considered at each step. The question asks about controlling randomness broadly, which temperature addresses more directly and flexibly.

---

### Question 13 [Domain 2] [Medium]

Which AWS service provides a single API to access multiple foundation models from providers such as Anthropic, Meta, Mistral, and Amazon, along with tools for customization and guardrails?

A. Amazon SageMaker JumpStart
B. Amazon Bedrock
C. Amazon Q
D. Amazon Comprehend

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Bedrock is the fully managed service that provides API access to foundation models from multiple providers (Anthropic Claude, Meta Llama, Mistral, Amazon Titan, Cohere, Stability AI, and others). It includes model customization (fine-tuning), Guardrails for Bedrock, knowledge bases, and agents.
- **A is wrong**: SageMaker JumpStart provides access to pre-trained models and ML solutions within the SageMaker ecosystem, but it requires managing SageMaker infrastructure. It does not offer the same unified API experience or built-in guardrails as Bedrock.
- **C is wrong**: Amazon Q is a generative AI assistant for business and developer use cases (Q Business, Q Developer). It is a consumer of foundation models, not a service that provides direct API access to multiple foundation models.
- **D is wrong**: Amazon Comprehend is an NLP service for specific tasks (sentiment, entities, key phrases). It is not a foundation model access platform.

---

### Question 14 [Domain 2] [Hard]

A company is building a text generation application using Amazon Bedrock. During testing, they notice the model sometimes generates factually incorrect statements presented with high confidence. Which combination of strategies would MOST effectively mitigate this hallucination problem? (Choose TWO)

A. Increase the temperature parameter to 1.0 to explore more diverse responses
B. Implement Retrieval-Augmented Generation (RAG) using Amazon Bedrock Knowledge Bases to ground responses in verified data sources
C. Increase the max_tokens parameter to allow longer responses
D. Use Guardrails for Amazon Bedrock to filter responses and implement grounding checks
E. Switch from a large foundation model to a smaller model with fewer parameters

**Correct Answer: B, D**

**Explanation:**
- **B is correct**: RAG retrieves relevant information from a verified knowledge base and includes it in the model's context, grounding responses in factual data. Amazon Bedrock Knowledge Bases provides managed RAG with automatic chunking, embedding, and retrieval from data sources.
- **D is correct**: Guardrails for Amazon Bedrock can implement grounding checks that evaluate whether responses are supported by provided reference material. This adds a verification layer that catches hallucinated content before it reaches users.
- **A is wrong**: Increasing temperature increases randomness, which typically increases hallucination risk. Lower temperature values produce more focused, deterministic outputs that are less likely to hallucinate.
- **C is wrong**: Increasing max_tokens only allows longer responses. Longer responses may actually contain more hallucinations since the model has more opportunity to generate unsupported claims.
- **E is wrong**: Smaller models generally hallucinate more because they have less knowledge encoded in their parameters. Model size alone does not solve hallucination; grounding and guardrails are more effective strategies.

---

### Question 15 [Domain 2] [Easy]

What is the purpose of tokenization in large language models?

A. To encrypt the input text for security purposes
B. To break input text into smaller units (tokens) that the model can process numerically
C. To translate input text into a different language before processing
D. To compress the input text to reduce storage requirements

**Correct Answer: B**

**Explanation:**
- **B is correct**: Tokenization converts input text into tokens (subwords, words, or characters) that are then mapped to numerical IDs the model can process. LLMs operate on numerical representations, so text must be tokenized before the model can work with it. Token count also determines API pricing and context window usage.
- **A is wrong**: Tokenization is not an encryption or security mechanism. Tokens are a processing representation, not a security feature.
- **C is wrong**: Tokenization breaks text into processable units in the same language. Translation is a separate capability performed by the model itself, not the tokenizer.
- **D is wrong**: Tokenization is not compression. Some tokenization schemes may be more or less efficient in terms of tokens per character, but the purpose is to create processable units, not to compress data.

---

### Question 16 [Domain 2] [Medium]

A developer needs to convert product descriptions into numerical representations for semantic search. They want to store these representations in a database to find similar products. What are these numerical representations called, and which AWS service can store them?

A. Tokens; stored in Amazon DynamoDB
B. Embeddings; stored in Amazon OpenSearch Service with vector search
C. Features; stored in Amazon S3
D. Encodings; stored in Amazon ElastiCache

**Correct Answer: B**

**Explanation:**
- **B is correct**: Embeddings are dense numerical vector representations of text (or other data) that capture semantic meaning. Amazon OpenSearch Service supports k-NN (vector) search, enabling similarity searches across embedding vectors. This is the standard architecture for semantic search on AWS.
- **A is wrong**: Tokens are the discrete units text is broken into before processing, not the dense numerical representations used for similarity search. DynamoDB is a key-value/document database not optimized for vector similarity search.
- **C is wrong**: While "features" is a general ML term, the specific term for dense numerical representations from models is "embeddings." S3 is object storage and does not support vector similarity queries.
- **D is wrong**: "Encodings" is not the standard ML terminology for these representations. ElastiCache is an in-memory caching service, not a vector database (though MemoryDB for Redis does support vector search).

---

### Question 17 [Domain 2] [Medium]

What is the key difference between fine-tuning a foundation model and using in-context learning (prompt engineering)?

A. Fine-tuning is free while in-context learning incurs per-token costs
B. Fine-tuning modifies the model's weights using additional training data, while in-context learning provides examples and instructions within the prompt without changing the model
C. In-context learning permanently changes the model, while fine-tuning is temporary
D. Fine-tuning can only be done on open-source models, while in-context learning works on any model

**Correct Answer: B**

**Explanation:**
- **B is correct**: Fine-tuning updates the model's internal parameters/weights through additional training on task-specific data, creating a specialized version of the model. In-context learning (zero-shot, few-shot, chain-of-thought prompting) provides instructions and examples in the prompt without modifying the model's weights.
- **A is wrong**: Fine-tuning incurs significant compute costs for training. In-context learning incurs inference costs per token. Both have costs; fine-tuning often has higher upfront costs while in-context learning has ongoing per-request costs.
- **C is wrong**: This is backwards. Fine-tuning creates a persistent modified version of the model. In-context learning is temporary, lasting only for the duration of that specific prompt/conversation.
- **D is wrong**: Fine-tuning is available for both open-source and proprietary models. Amazon Bedrock offers fine-tuning for several models including Amazon Titan and select partner models.

---

### Question 18 [Domain 2] [Hard]

A company is selecting a foundation model on Amazon Bedrock for a customer-facing chatbot. They need low latency, strong reasoning ability, and want to minimize per-request costs. The chatbot handles straightforward FAQ-style questions. Which approach represents the BEST cost-performance tradeoff?

A. Use the largest available model (e.g., Claude 3.5 Opus) to ensure highest quality for every request
B. Use a smaller, faster model (e.g., Claude Haiku or Mistral) for the FAQ use case, reserving larger models for complex queries through model routing
C. Pre-train a custom foundation model from scratch on the company's FAQ data
D. Use Amazon Comprehend to handle all chatbot interactions

**Correct Answer: B**

**Explanation:**
- **B is correct**: For straightforward FAQ queries, smaller models provide adequate quality at significantly lower latency and cost. Model routing (using a smaller model for simple queries and a larger model for complex ones) optimizes the cost-performance tradeoff. This is a well-established pattern for production GenAI applications.
- **A is wrong**: Using the largest model for every request wastes compute and budget on simple queries that smaller models handle well. Larger models also have higher latency, degrading user experience for simple FAQ responses.
- **C is wrong**: Pre-training a foundation model from scratch requires enormous compute resources (millions of dollars), massive datasets, and deep ML expertise. This is completely disproportionate for a FAQ chatbot and is not what customers typically do.
- **D is wrong**: Amazon Comprehend performs NLP analysis (sentiment, entities) but cannot generate conversational responses. It is not a chatbot framework or generative AI service.

---

### Question 19 [Domain 2] [Easy]

Which of the following BEST describes the concept of a "context window" in a large language model?

A. The graphical user interface where users enter prompts
B. The maximum number of tokens (input + output combined) that the model can process in a single request
C. The time window during which the model retains conversation history on the server
D. The physical memory allocated to the model during deployment

**Correct Answer: B**

**Explanation:**
- **B is correct**: The context window (or context length) is the maximum number of tokens the model can handle in a single request, including both the input prompt and generated output. For example, a 200K context window can process roughly 200,000 tokens of combined input and output.
- **A is wrong**: The context window is a model capability parameter, not a UI element. The user interface is separate from the model's architectural constraints.
- **C is wrong**: The context window is a per-request token limit, not a time-based retention period. Models process each request independently; conversation history must be explicitly included in the prompt.
- **D is wrong**: While larger context windows require more memory during inference, the context window refers to the token limit, not the physical memory allocation.

---

### Question 20 [Domain 2] [Medium]

A company wants to build an internal AI assistant that can answer questions about company policies using their existing document repository. They do NOT want to fine-tune a model. Which architecture on AWS is MOST appropriate?

A. Train a custom model on Amazon SageMaker using the document repository as training data
B. Use Amazon Bedrock Knowledge Bases to implement RAG, connecting a foundation model to the document repository
C. Copy all documents into the system prompt of each API call to the foundation model
D. Use Amazon Kendra as the sole solution without any foundation model

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Bedrock Knowledge Bases provides managed RAG. Documents are ingested, chunked, embedded, and stored in a vector database. At query time, relevant chunks are retrieved and provided to the foundation model as context, enabling accurate answers grounded in company documents without fine-tuning.
- **A is wrong**: Training a custom model on SageMaker is fine-tuning (which the company explicitly wants to avoid). It also requires ML expertise and ongoing model management.
- **C is wrong**: System prompts have token limits dictated by the context window. Entire document repositories far exceed any model's context window. This approach is not scalable and would be extremely expensive per request.
- **D is wrong**: Amazon Kendra is an intelligent search service that retrieves relevant documents, but it does not generate natural language answers synthesized from multiple sources. Combining Kendra with a foundation model (or using Bedrock Knowledge Bases) provides the complete question-answering capability.

---

### Question 21 [Domain 2] [Medium]

What is the primary purpose of the top-p (nucleus sampling) parameter when generating text with a foundation model?

A. To limit the total number of tokens in the generated output
B. To control the cumulative probability threshold for token selection, where only tokens whose cumulative probability exceeds p are considered
C. To set the number of previous tokens the model considers when generating the next token
D. To determine the batch size for parallel inference requests

**Correct Answer: B**

**Explanation:**
- **B is correct**: Top-p (nucleus sampling) selects from the smallest set of tokens whose cumulative probability meets or exceeds the threshold p. For example, top-p = 0.9 means the model considers only the tokens that together make up 90% of the probability mass, dynamically adjusting the number of candidates based on the distribution.
- **A is wrong**: max_tokens controls the output length limit, not top-p. Top-p affects which tokens are candidates for selection at each generation step.
- **C is wrong**: The model's attention mechanism and context window determine how many previous tokens are considered. Top-p is a sampling parameter, not an attention parameter.
- **D is wrong**: Batch size is an infrastructure configuration, not a generation parameter. Top-p has nothing to do with parallel processing.

---

### Question 22 [Domain 2] [Hard]

A company wants to use Amazon Bedrock to build a generative AI application. They are comparing the costs of different approaches. Rank the following from LEAST expensive to MOST expensive for ongoing per-request costs, assuming moderate query volume:

1. Using a large foundation model with a lengthy system prompt
2. Using RAG with a small foundation model and Amazon Bedrock Knowledge Bases
3. Fine-tuning a small foundation model and using it without RAG
4. Using a small foundation model with a concise prompt

A. 4, 3, 2, 1
B. 3, 4, 2, 1
C. 4, 2, 1, 3
D. 1, 2, 3, 4

**Correct Answer: A**

**Explanation:**
- **A is correct**: (4) Small model + concise prompt has the lowest per-token cost and fewest tokens. (3) Fine-tuned small model has slightly higher per-request cost than base small model inference (custom model hosting) but no retrieval overhead and no extra context. (2) RAG adds retrieval costs plus additional input tokens (retrieved chunks), but uses a small model. (1) Large model with lengthy system prompt has the highest per-token rate and high token count per request.
- **B is wrong**: Fine-tuned model inference (3) is not cheaper than a base small model with a concise prompt (4). Custom model inference typically costs more than on-demand base model inference.
- **C is wrong**: This places the large model with a lengthy prompt (1) as cheaper than the fine-tuned small model (3), which is incorrect. Large models charge significantly more per token.
- **D is wrong**: This reverses the entire order. The large model approach (1) is the most expensive, not the least.

---

## Domain 3: Applications of Foundation Models (28%) - Questions 23-36

---

### Question 23 [Domain 3] [Easy]

A developer wants a foundation model to perform a task it has never been explicitly shown. They provide only the task description and instructions in the prompt without any examples. What is this prompting technique called?

A. Few-shot prompting
B. Zero-shot prompting
C. Chain-of-thought prompting
D. Fine-tuning

**Correct Answer: B**

**Explanation:**
- **B is correct**: Zero-shot prompting provides only the task description/instructions without any examples. The model relies entirely on its pre-training knowledge to perform the task.
- **A is wrong**: Few-shot prompting includes one or more examples of the desired input-output pairs in the prompt. The scenario explicitly states no examples are provided.
- **C is wrong**: Chain-of-thought prompting instructs the model to show its reasoning step-by-step. While it can be combined with zero-shot, the distinguishing characteristic in this question is the absence of examples, which defines zero-shot.
- **D is wrong**: Fine-tuning modifies model weights with additional training data. It is not a prompting technique; it is a model customization method.

---

### Question 24 [Domain 3] [Medium]

A company implements RAG for their customer support chatbot. The system retrieves relevant documents but the chatbot still provides poor answers. Upon investigation, they find the retrieved chunks are too small and lack sufficient context. What should they adjust?

A. Increase the temperature parameter of the foundation model
B. Increase the chunk size and add chunk overlap in the knowledge base configuration
C. Switch to a larger foundation model
D. Add more documents to the knowledge base

**Correct Answer: B**

**Explanation:**
- **B is correct**: Chunk size determines how much text each retrieval unit contains. If chunks are too small, they may lack the context needed for coherent answers. Increasing chunk size provides more context per chunk, and adding overlap ensures information at chunk boundaries is not lost.
- **A is wrong**: Temperature affects output randomness, not the quality of retrieved context. If the retrieved information is insufficient, changing temperature will not provide better source material.
- **C is wrong**: A larger model may generate better text, but if the retrieved context is insufficient, the model still lacks the information needed. The bottleneck is retrieval quality, not generation capability.
- **D is wrong**: Adding more documents expands coverage but does not fix the chunking problem. If existing relevant documents are chunked too finely, the retrieval will still return context-poor fragments regardless of document volume.

---

### Question 25 [Domain 3] [Medium]

A developer is writing a prompt for a foundation model to classify customer reviews as positive, negative, or neutral. They include three example reviews with correct labels in the prompt before the actual review to classify. What prompting technique is this?

A. Zero-shot prompting
B. Few-shot prompting
C. Prompt chaining
D. Self-consistency prompting

**Correct Answer: B**

**Explanation:**
- **B is correct**: Few-shot prompting provides a small number of examples (shots) of input-output pairs in the prompt to demonstrate the desired behavior. Three labeled examples is classic few-shot prompting.
- **A is wrong**: Zero-shot provides no examples. The developer explicitly includes three examples, making this few-shot.
- **C is wrong**: Prompt chaining breaks a complex task into sequential sub-tasks, where the output of one prompt feeds into the next. This scenario is a single classification prompt with examples.
- **D is wrong**: Self-consistency generates multiple responses and selects the most common answer. The scenario describes including examples, not multiple generation passes.

---

### Question 26 [Domain 3] [Hard]

A financial services company is building a document processing pipeline using Amazon Bedrock. They need to extract specific data points from quarterly earnings reports (PDF), generate a standardized summary, and then create a risk assessment. Which approach BEST implements this multi-step workflow?

A. Use a single large prompt that includes all instructions for extraction, summarization, and risk assessment
B. Use Amazon Bedrock Agents with an action group that chains multiple model invocations, using the output of each step as input to the next
C. Fine-tune three separate models, one for each task, and deploy them on SageMaker
D. Use Amazon Textract for extraction and Amazon Comprehend for the remaining steps

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Bedrock Agents can orchestrate multi-step workflows by chaining model invocations. An agent with action groups can extract data, pass results to a summarization step, and then generate a risk assessment, handling the pipeline logic automatically. This provides reliable orchestration without manual prompt engineering for complex multi-step tasks.
- **A is wrong**: A single monolithic prompt for three distinct tasks often produces lower quality results. The model may confuse instructions, skip steps, or produce inconsistent formatting. Breaking complex tasks into steps (prompt chaining) produces better results.
- **C is wrong**: Fine-tuning three separate models is excessive engineering overhead for this use case. It requires training data for each model, ongoing maintenance, and SageMaker infrastructure management. Foundation models with proper orchestration can handle these tasks without fine-tuning.
- **D is wrong**: Textract can extract text from PDFs, but Comprehend performs NLP analysis (sentiment, entities), not document summarization or risk assessment generation. Neither service generates the narrative summaries or assessments needed.

---

### Question 27 [Domain 3] [Easy]

What is the primary purpose of a system prompt (system message) when using a foundation model?

A. To encrypt the conversation between the user and the model
B. To set the model's behavior, persona, constraints, and instructions that persist across the conversation
C. To define the model's architecture and number of parameters
D. To specify the cloud region where the model will run

**Correct Answer: B**

**Explanation:**
- **B is correct**: The system prompt establishes the model's role, behavior, constraints, and persistent instructions. For example, "You are a helpful customer service agent. Only answer questions about our products. Be concise." This shapes all subsequent responses.
- **A is wrong**: The system prompt is not an encryption mechanism. Transport encryption (TLS) handles communication security separately.
- **C is wrong**: Model architecture is determined during model training and cannot be changed via prompts. The system prompt affects behavior, not architecture.
- **D is wrong**: Cloud region is configured in the AWS SDK/console, not through the system prompt.

---

### Question 28 [Domain 3] [Medium]

A company is using Amazon Bedrock to build a legal document analysis tool. They want the model to explain its reasoning step by step when analyzing contract clauses. Which prompting technique should they use?

A. Zero-shot prompting with a brief instruction
B. Chain-of-thought prompting that instructs the model to reason through each clause systematically
C. Reducing the temperature to 0 to ensure deterministic output
D. Increasing max_tokens to allow longer responses

**Correct Answer: B**

**Explanation:**
- **B is correct**: Chain-of-thought (CoT) prompting instructs the model to break down its reasoning into explicit steps. For legal analysis, this means the model would analyze each clause sequentially, explain its interpretation, identify issues, and build to a conclusion. This improves both accuracy and explainability.
- **A is wrong**: A brief zero-shot instruction would produce a direct answer without the step-by-step reasoning the company wants. Zero-shot can work but does not inherently produce detailed reasoning chains.
- **C is wrong**: Temperature controls randomness, not reasoning depth. Setting temperature to 0 makes output deterministic but does not cause the model to explain its reasoning steps.
- **D is wrong**: Increasing max_tokens allows longer output but does not instruct the model to reason step by step. The model might simply produce a longer direct answer without showing reasoning.

---

### Question 29 [Domain 3] [Medium]

An e-commerce company uses Amazon Personalize for product recommendations. They now want to add a natural language explanation for each recommendation ("We recommend this because..."). How should they architect this?

A. Replace Amazon Personalize entirely with a foundation model on Amazon Bedrock
B. Use Amazon Personalize for recommendations and pass the recommendation context to a foundation model on Amazon Bedrock to generate natural language explanations
C. Use Amazon Comprehend to generate recommendation explanations
D. Add explanation generation to Amazon Personalize by enabling a built-in explanation feature that generates natural language

**Correct Answer: B**

**Explanation:**
- **B is correct**: This is a complementary architecture: Personalize provides high-quality, ML-driven recommendations with metadata (recommendation scores, item attributes). A foundation model on Bedrock then takes this context and generates natural language explanations. This leverages the strengths of both services.
- **A is wrong**: Foundation models are not recommendation engines. They lack the collaborative filtering and real-time user behavior tracking that Personalize provides. Replacing Personalize would degrade recommendation quality.
- **C is wrong**: Amazon Comprehend performs NLP analysis (sentiment, entities). It does not generate natural language text or explanations.
- **D is wrong**: Amazon Personalize does not have a built-in feature for generating natural language explanations. It provides recommendation metadata and scores, but not prose explanations.

---

### Question 30 [Domain 3] [Hard]

A healthcare company is implementing a RAG system on AWS. Their medical documents contain complex terminology, and initial testing shows poor retrieval relevance. Which combination of optimizations would MOST improve retrieval quality? (Choose TWO)

A. Use a domain-specific embedding model fine-tuned on medical text instead of a general-purpose embedding model
B. Increase the temperature of the generation model
C. Implement hybrid search combining semantic (vector) search with keyword search in Amazon OpenSearch
D. Reduce the number of documents in the knowledge base to only the most important ones
E. Use a larger generation model with more parameters

**Correct Answer: A, C**

**Explanation:**
- **A is correct**: General-purpose embedding models may not capture domain-specific semantic relationships in medical terminology. A domain-specific embedding model (fine-tuned on medical text) produces more accurate vector representations, improving retrieval relevance for medical queries.
- **C is correct**: Hybrid search combines semantic (vector) similarity with keyword (BM25) matching. Medical text often contains precise terms (drug names, procedure codes) where exact keyword matching is important alongside semantic understanding. Amazon OpenSearch supports both vector and keyword search.
- **B is wrong**: Temperature affects generation randomness, not retrieval quality. The problem is poor retrieval, not poor generation.
- **D is wrong**: Reducing document volume decreases coverage and may remove relevant information. The issue is retrieval relevance, not document quantity.
- **E is wrong**: A larger generation model may produce better text from retrieved context, but the identified problem is poor retrieval relevance. The generation model does not affect which documents are retrieved.

---

### Question 31 [Domain 3] [Easy]

A developer wants to use Amazon Q Developer in their IDE. What is the PRIMARY capability Amazon Q Developer provides?

A. Infrastructure provisioning and CloudFormation template generation only
B. Code suggestions, code generation, code explanation, vulnerability scanning, and chat-based development assistance
C. Database query optimization only
D. Only natural language to SQL translation

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Q Developer (formerly CodeWhisperer) provides inline code suggestions, full function generation, code explanation, security vulnerability scanning, chat-based assistance for development tasks, and code transformation capabilities across multiple languages and IDEs.
- **A is wrong**: While Q Developer can help with infrastructure-as-code, it is not limited to CloudFormation. It covers the entire software development lifecycle.
- **C is wrong**: Database query optimization is one narrow capability. Q Developer's scope is much broader, covering code generation, debugging, security, and more.
- **D is wrong**: Natural language to SQL is one feature, but Q Developer's capabilities span all programming languages and tasks, not just SQL.

---

### Question 32 [Domain 3] [Medium]

A company is evaluating the quality of their text summarization model. Which metric BEST measures how well the generated summaries capture the content of the source documents?

A. BLEU score
B. ROUGE score
C. Perplexity
D. AUC-ROC

**Correct Answer: B**

**Explanation:**
- **B is correct**: ROUGE (Recall-Oriented Understudy for Gisting Evaluation) measures overlap between generated text and reference summaries, focusing on recall (how much of the reference content is captured). ROUGE-1, ROUGE-2, and ROUGE-L are standard metrics for summarization evaluation.
- **A is wrong**: BLEU (Bilingual Evaluation Understudy) is designed primarily for machine translation evaluation. It focuses on precision (how much of the generated text matches the reference), not recall. While sometimes used for summarization, ROUGE is the standard and better choice.
- **C is wrong**: Perplexity measures how well a language model predicts a sample of text. It evaluates model quality in general, not the quality of a specific summary against a reference.
- **D is wrong**: AUC-ROC is a classification metric measuring the tradeoff between true positive and false positive rates. It is not applicable to text summarization evaluation.

---

### Question 33 [Domain 3] [Medium]

A company deploys a foundation model-powered chatbot and wants to evaluate its performance. They set up automated evaluation using Amazon Bedrock's model evaluation feature. Which evaluation approach uses another foundation model to judge the quality of responses?

A. Human evaluation
B. Automatic evaluation with built-in metrics
C. Model-based evaluation (LLM-as-a-judge)
D. A/B testing

**Correct Answer: C**

**Explanation:**
- **C is correct**: Model-based evaluation (LLM-as-a-judge) uses a separate foundation model to evaluate the quality of another model's responses against criteria such as helpfulness, accuracy, and harmlessness. Amazon Bedrock model evaluation supports this approach.
- **A is wrong**: Human evaluation uses human reviewers, not another model. While often the gold standard, it is not automated and does not match the "another foundation model" description.
- **B is wrong**: Built-in automatic metrics (ROUGE, BLEU, BERTScore) are computed algorithmically without using another foundation model as a judge.
- **D is wrong**: A/B testing compares two model versions by routing traffic between them and measuring business metrics. It does not involve one model judging another's output quality.

---

### Question 34 [Domain 3] [Hard]

A company has deployed a customer support chatbot using Amazon Bedrock. After three months, they notice response quality has degraded. Customer satisfaction scores are dropping, and the chatbot is referencing outdated product information. What is the MOST likely cause and recommended solution?

A. The foundation model's weights have degraded over time; retrain the model from scratch
B. The model is experiencing concept drift; fine-tune the model with recent customer interactions
C. The knowledge base used for RAG contains outdated documents; update the data sources and re-sync the knowledge base
D. The model's context window has shrunk due to heavy usage; request a larger instance from AWS

**Correct Answer: C**

**Explanation:**
- **C is correct**: If the chatbot references outdated product information, the most likely cause is stale data in the RAG knowledge base. Foundation model weights do not change during inference, so the model itself has not degraded. Updating the knowledge base documents and re-syncing (re-ingesting, re-embedding) resolves outdated information issues.
- **A is wrong**: Foundation model weights are frozen during inference and do not degrade over time. The model produces the same quality outputs for the same inputs. The issue is the data it is grounded on, not the model itself.
- **B is wrong**: While concept drift is a real ML concern, the symptoms (outdated product information) point specifically to stale knowledge base content, not a need to fine-tune. Fine-tuning would not address outdated retrieval data.
- **D is wrong**: Context windows are fixed architectural properties of models. They do not shrink due to usage. This is not a real phenomenon.

---

### Question 35 [Domain 3] [Medium]

A developer is building a RAG application and needs to choose a chunking strategy for their documents. The documents contain a mix of short FAQ entries and long technical manuals. Which chunking approach is MOST appropriate?

A. Use a fixed chunk size of 100 tokens for all documents
B. Use a fixed chunk size of 10,000 tokens for all documents
C. Use hierarchical or semantic chunking that adapts to document structure, with different strategies for different document types
D. Do not chunk documents; use entire documents as retrieval units

**Correct Answer: C**

**Explanation:**
- **C is correct**: Different document types benefit from different chunking strategies. FAQs are naturally chunked by question-answer pairs. Technical manuals benefit from section-based or hierarchical chunking that respects heading structure. Semantic chunking adapts to content rather than imposing arbitrary fixed sizes.
- **A is wrong**: 100 tokens is very small (roughly 2-3 sentences). This would fragment technical manual content to the point where individual chunks lack sufficient context for meaningful retrieval and answering.
- **B is wrong**: 10,000 tokens is very large and would encompass entire FAQ documents plus unrelated entries. Large chunks reduce retrieval precision because irrelevant content is included with relevant content.
- **D is wrong**: Using entire documents as retrieval units means a long technical manual would be retrieved as one unit, consuming most of the context window and including mostly irrelevant content. This severely reduces both retrieval precision and generation quality.

---

### Question 36 [Domain 3] [Medium]

A company wants their Amazon Bedrock-powered chatbot to perform actions like looking up order status, processing refunds, and scheduling appointments by integrating with their backend APIs. Which Amazon Bedrock feature enables this?

A. Amazon Bedrock Guardrails
B. Amazon Bedrock Agents with action groups
C. Amazon Bedrock Knowledge Bases
D. Amazon Bedrock Model Evaluation

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon Bedrock Agents can be configured with action groups that define API operations the agent can invoke. The agent uses the foundation model to understand user intent, determine which API to call, extract parameters, execute the action, and return results conversationally.
- **A is wrong**: Guardrails filter and control model inputs/outputs for safety and compliance. They do not provide API integration or action execution capabilities.
- **C is wrong**: Knowledge Bases provide RAG capability for retrieving information from documents. They do not execute transactional operations like processing refunds or scheduling appointments.
- **D is wrong**: Model Evaluation assesses model performance. It is an evaluation tool, not an integration framework for backend APIs.

---

## Domain 4: Guidelines for Responsible AI (14%) - Questions 37-43

---

### Question 37 [Domain 4] [Easy]

A company is concerned about their AI-powered hiring tool showing bias against certain demographic groups. Which AWS service can help detect and measure bias in their ML model and training data?

A. Amazon Macie
B. Amazon SageMaker Clarify
C. Amazon Inspector
D. AWS CloudTrail

**Correct Answer: B**

**Explanation:**
- **B is correct**: Amazon SageMaker Clarify detects bias in training data (pre-training bias) and model predictions (post-training bias). It provides multiple bias metrics and generates explainability reports showing which features contribute most to predictions.
- **A is wrong**: Amazon Macie discovers and protects sensitive data in S3 (PII, credentials). It is a data security service, not a bias detection tool.
- **C is wrong**: Amazon Inspector scans workloads for software vulnerabilities and network exposure. It is a security scanning service unrelated to ML bias.
- **D is wrong**: CloudTrail logs API calls for audit purposes. It tracks who did what, not whether ML models exhibit bias.

---

### Question 38 [Domain 4] [Medium]

A company deploying a generative AI chatbot wants to prevent the model from generating harmful content, including hate speech, personally identifiable information (PII), and content about prohibited topics. Which AWS feature should they implement?

A. AWS WAF rules on the API endpoint
B. Guardrails for Amazon Bedrock
C. Amazon Comprehend sentiment analysis on all outputs
D. IAM policies restricting model access

**Correct Answer: B**

**Explanation:**
- **B is correct**: Guardrails for Amazon Bedrock provides configurable content filters for hate speech, violence, sexual content, and other harmful categories. It also provides PII detection/redaction, denied topic filters, and word/phrase filters. Guardrails evaluate both inputs and outputs.
- **A is wrong**: AWS WAF protects web applications from HTTP-level attacks (SQL injection, XSS). It cannot inspect or filter AI-generated content for harmful material.
- **C is wrong**: Comprehend can detect sentiment but cannot filter or block specific content types like PII, hate speech, or prohibited topics. It also only analyzes; it does not prevent output delivery.
- **D is wrong**: IAM policies control who can access AWS services and resources. They cannot inspect or filter the content of model responses.

---

### Question 39 [Domain 4] [Medium]

A machine learning team discovers that their fraud detection model has a significantly higher false positive rate for transactions from certain geographic regions. What type of bias does this MOST likely represent?

A. Selection bias in the training data where those regions are overrepresented in the fraud-labeled examples
B. Confirmation bias in the model evaluation process
C. Survivorship bias because only successful frauds are included
D. Automation bias because humans over-trust the model

**Correct Answer: A**

**Explanation:**
- **A is correct**: Selection bias (or sampling bias) occurs when the training data does not accurately represent the real-world distribution. If certain regions are disproportionately labeled as fraudulent in training data (due to historical biases in fraud investigation, reporting patterns, or data collection), the model learns to associate those regions with fraud, producing higher false positive rates.
- **B is wrong**: Confirmation bias is a human cognitive bias where evaluators interpret results to confirm pre-existing beliefs. It describes evaluator behavior, not a measurable discrepancy in model predictions across regions.
- **C is wrong**: Survivorship bias means only "survivors" are in the data (e.g., only approved loans, missing denied applications). The scenario describes differential false positive rates, not missing failure cases.
- **D is wrong**: Automation bias describes humans over-relying on automated systems. It is a human behavior issue during deployment, not a model prediction pattern. The question describes a measurable model output disparity.

---

### Question 40 [Domain 4] [Hard]

A healthcare organization is deploying an AI system for preliminary medical image analysis. They want to ensure responsible AI practices. Which combination of measures addresses transparency, fairness, and human oversight? (Choose TWO)

A. Use Amazon SageMaker Model Cards to document model limitations, intended use cases, evaluation results, and known biases
B. Set the model's temperature to 0 to ensure consistent outputs
C. Implement Amazon A2I (Augmented AI) to route low-confidence predictions to human medical professionals for review
D. Encrypt all model predictions using AWS KMS
E. Deploy the model using the largest available instance type for maximum accuracy

**Correct Answer: A, C**

**Explanation:**
- **A is correct**: SageMaker Model Cards provide documentation of a model's intended uses, limitations, training details, evaluation metrics, and ethical considerations. This addresses transparency by making model information accessible to stakeholders, regulators, and users.
- **C is correct**: Amazon A2I creates human review workflows for ML predictions. For medical image analysis, routing uncertain predictions to qualified medical professionals ensures human oversight and prevents autonomous decisions in high-stakes healthcare scenarios.
- **B is wrong**: Temperature affects output randomness but does not address transparency, fairness, or human oversight. Consistent output does not mean unbiased or safe output.
- **D is wrong**: Encryption protects data confidentiality (security), not transparency or fairness. While important for HIPAA compliance, it does not address responsible AI principles of bias detection or human oversight.
- **E is wrong**: Instance type affects inference speed and throughput, not model accuracy or responsible AI practices. A larger instance does not make a model fairer or more transparent.

---

### Question 41 [Domain 4] [Medium]

Which of the following is an example of the responsible AI principle of "explainability"?

A. Ensuring the model processes data within a specific AWS Region
B. Using SageMaker Clarify to generate feature attribution reports that show which input factors most influenced a model's prediction
C. Encrypting model artifacts at rest using AWS KMS
D. Setting up CloudWatch alarms for model endpoint latency

**Correct Answer: B**

**Explanation:**
- **B is correct**: Explainability (or interpretability) means understanding why a model made a specific prediction. SageMaker Clarify uses SHAP (SHapley Additive exPlanations) values to compute feature attributions, showing how much each input feature contributed to a prediction. This makes the model's decision-making process transparent.
- **A is wrong**: Data residency is a compliance/governance concern, not explainability. Knowing where data is processed does not explain why the model made a particular prediction.
- **C is wrong**: Encryption is a security measure protecting confidentiality, not a mechanism for explaining model decisions.
- **D is wrong**: Monitoring latency is an operational concern about performance, not explainability of model predictions.

---

### Question 42 [Domain 4] [Easy]

A company's AI chatbot occasionally generates made-up legal citations that appear authentic but do not exist. What is this phenomenon called?

A. Bias
B. Hallucination
C. Overfitting
D. Concept drift

**Correct Answer: B**

**Explanation:**
- **B is correct**: Hallucination occurs when a generative AI model produces content that is factually incorrect, fabricated, or unsupported by its training data or provided context, but presents it with apparent confidence. Generating fake but realistic-looking legal citations is a classic example of hallucination.
- **A is wrong**: Bias refers to systematic favoritism or discrimination toward certain groups or outcomes. Generating fake citations is not a bias issue; it is a factual accuracy issue.
- **C is wrong**: Overfitting is when a model performs well on training data but poorly on new data. Hallucination can occur regardless of overfitting and is not caused by memorizing training data.
- **D is wrong**: Concept drift occurs when the statistical properties of data change over time, degrading model performance. Hallucination is an inherent tendency of generative models, not a temporal data distribution issue.

---

### Question 43 [Domain 4] [Hard]

A financial institution uses an AI model for loan approval decisions and must comply with regulatory requirements for fair lending. They discover the model has disparate impact on a protected group. Which sequence of actions BEST addresses this responsibly?

A. Immediately remove the protected group attribute from the model features and redeploy
B. Use SageMaker Clarify to analyze bias metrics, identify proxy features contributing to disparate impact, apply bias mitigation techniques, re-evaluate, and document findings in Model Cards
C. Switch to a rule-based system that does not use machine learning
D. Increase the training data volume for the underperforming group and retrain without further analysis

**Correct Answer: B**

**Explanation:**
- **B is correct**: This follows a rigorous responsible AI workflow: (1) Analyze with Clarify to understand which bias metrics are affected and which features are proxies. (2) Apply mitigation (resampling, reweighting, adversarial debiasing). (3) Re-evaluate to confirm improvement. (4) Document in Model Cards for transparency and audit compliance. This is systematic and auditable.
- **A is wrong**: Simply removing the protected attribute does not fix bias because proxy features (zip code, education level) that correlate with the protected attribute still drive disparate impact. This is a common misconception; fairness through unawareness does not work.
- **C is wrong**: Abandoning ML entirely is excessive and does not guarantee fair outcomes. Rule-based systems can also exhibit disparate impact, and this approach loses the benefits of ML-driven risk assessment.
- **D is wrong**: Increasing data for one group without systematic bias analysis may not resolve the issue. The bias could stem from proxy features, label bias, or other systemic issues that more data alone does not fix.

---

## Domain 5: Security, Compliance, and Governance (14%) - Questions 44-50

---

### Question 44 [Domain 5] [Easy]

A company wants to encrypt their foundation model's training data at rest and the data passed to the model during inference. Which AWS service provides encryption key management for this purpose?

A. AWS Secrets Manager
B. AWS Key Management Service (KMS)
C. Amazon Macie
D. AWS Certificate Manager

**Correct Answer: B**

**Explanation:**
- **B is correct**: AWS KMS manages encryption keys used to encrypt data at rest (S3, EBS, databases) and can be integrated with AWS services for encryption in transit. Amazon Bedrock and SageMaker both support KMS customer managed keys for encrypting training data and model artifacts.
- **A is wrong**: Secrets Manager stores and rotates secrets like database credentials and API keys. It manages secrets, not encryption keys for data at rest.
- **C is wrong**: Amazon Macie discovers sensitive data in S3 but does not perform encryption or manage encryption keys.
- **D is wrong**: AWS Certificate Manager manages SSL/TLS certificates for encryption in transit. It does not manage encryption keys for data at rest.

---

### Question 45 [Domain 5] [Medium]

A company needs to maintain an audit trail of all API calls made to Amazon Bedrock, including which users invoked which foundation models and when. Which AWS service provides this capability?

A. Amazon CloudWatch Metrics
B. AWS CloudTrail
C. AWS Config
D. Amazon Inspector

**Correct Answer: B**

**Explanation:**
- **B is correct**: AWS CloudTrail records API calls made to AWS services, including Amazon Bedrock. It captures who made the call, when, from which IP, and with what parameters. This provides the complete audit trail required for compliance and security investigations.
- **A is wrong**: CloudWatch Metrics tracks operational metrics (latency, error rates, invocation counts) but does not provide detailed API call audit trails with user identity, timestamps, and parameters.
- **C is wrong**: AWS Config tracks resource configuration changes over time (e.g., security group rules changed). It does not log individual API invocations to services like Bedrock.
- **D is wrong**: Amazon Inspector scans for software vulnerabilities in EC2 instances, container images, and Lambda functions. It does not audit API usage.

---

### Question 46 [Domain 5] [Medium]

A company uses Amazon Bedrock and wants to ensure that no prompts or model responses contain sensitive customer data such as credit card numbers, social security numbers, or email addresses. Which approach provides the MOST automated protection?

A. Train all employees not to include sensitive data in prompts
B. Use Guardrails for Amazon Bedrock with PII detection and redaction enabled, combined with Amazon Macie for monitoring data in S3
C. Implement a VPC endpoint for Bedrock to prevent data exfiltration
D. Use AWS WAF to filter sensitive data patterns in API requests

**Correct Answer: B**

**Explanation:**
- **B is correct**: Guardrails for Amazon Bedrock can detect and redact PII in both inputs (prompts) and outputs (responses). Amazon Macie complements this by discovering sensitive data in S3 buckets that might be used as knowledge base sources. Together, they provide automated, layered protection.
- **A is wrong**: Employee training is important but not automated. It relies on human compliance and cannot prevent accidental inclusion of sensitive data. The question asks for the most automated protection.
- **C is wrong**: VPC endpoints provide private network connectivity to Bedrock, avoiding public internet. They do not inspect or filter content for sensitive data.
- **D is wrong**: AWS WAF can match patterns in HTTP requests, but it is designed for web application security (SQL injection, XSS), not nuanced PII detection in natural language prompts. It lacks the AI-powered PII detection capability of Guardrails.

---

### Question 47 [Domain 5] [Hard]

A company is building a generative AI application using Amazon Bedrock and must comply with SOC 2 and HIPAA requirements. Which combination of AWS services and practices ensures compliance governance? (Choose TWO)

A. Use AWS Artifact to access AWS compliance reports and verify that Amazon Bedrock is included in AWS's SOC 2 and HIPAA compliance scope
B. Use Amazon Personalize instead of Amazon Bedrock because it is inherently more compliant
C. Implement AWS Audit Manager to automate evidence collection for SOC 2 and HIPAA controls related to the AI application
D. Disable CloudTrail logging to reduce data storage for compliance
E. Use only on-premises infrastructure to avoid cloud compliance requirements

**Correct Answer: A, C**

**Explanation:**
- **A is correct**: AWS Artifact provides on-demand access to AWS compliance reports (SOC 2, HIPAA BAA, ISO certifications). Verifying that Bedrock is in scope for these certifications is a critical first step. You must sign a BAA with AWS for HIPAA workloads.
- **C is correct**: AWS Audit Manager provides pre-built frameworks for SOC 2 and HIPAA that automate evidence collection from AWS services (CloudTrail logs, Config rules, Security Hub findings). This streamlines ongoing compliance demonstration.
- **B is wrong**: Compliance is not determined by which AI service you use but by how you configure and govern the environment. Personalize is not inherently "more compliant" than Bedrock.
- **D is wrong**: Disabling CloudTrail would eliminate audit trails, violating both SOC 2 and HIPAA requirements for access logging and monitoring. This would harm compliance, not help it.
- **E is wrong**: On-premises infrastructure does not eliminate compliance requirements. Cloud services with proper governance can meet compliance standards, and AWS provides compliance tools specifically for this purpose.

---

### Question 48 [Domain 5] [Medium]

A security engineer discovers that users are attempting prompt injection attacks on their Bedrock-powered application, trying to override system instructions and extract training data. Which defense strategy is MOST effective?

A. Increase the model's temperature to make outputs less predictable
B. Implement Guardrails for Amazon Bedrock with input validation, denied topics, and content filters, combined with application-layer input sanitization
C. Switch to a smaller model that is less susceptible to prompt injection
D. Encrypt all prompts before sending them to the model

**Correct Answer: B**

**Explanation:**
- **B is correct**: A layered defense is most effective against prompt injection: Guardrails for Bedrock filters malicious inputs and outputs at the service level (denied topics block attempts to discuss system prompts, content filters catch harmful requests). Application-layer input sanitization adds another defense layer (pattern matching, input length limits, prompt structure enforcement).
- **A is wrong**: Increasing temperature increases randomness but does not defend against prompt injection. Attackers can still override instructions regardless of temperature settings.
- **C is wrong**: Model size does not determine susceptibility to prompt injection. All LLMs are potentially vulnerable. Smaller models may actually be easier to manipulate due to less robust instruction following.
- **D is wrong**: Models cannot process encrypted prompts. Prompts must be in plaintext for the model to understand them. TLS encrypts data in transit, but the model needs unencrypted text for inference.

---

### Question 49 [Domain 5] [Easy]

Which AWS service should be used to control which IAM users and roles can invoke specific foundation models on Amazon Bedrock?

A. AWS KMS
B. AWS IAM policies
C. Amazon GuardDuty
D. AWS Secrets Manager

**Correct Answer: B**

**Explanation:**
- **B is correct**: IAM policies control access to AWS services and resources. For Bedrock, IAM policies can specify which principals (users, roles) can invoke which models using resource ARNs and action conditions (e.g., `bedrock:InvokeModel` with resource constraints on specific model IDs).
- **A is wrong**: KMS manages encryption keys. While KMS key policies control who can encrypt/decrypt data, they do not control model invocation access.
- **C is wrong**: Amazon GuardDuty is a threat detection service that monitors for malicious activity. It does not control access; it detects threats.
- **D is wrong**: Secrets Manager stores secrets like passwords and API keys. It does not provide access control for invoking foundation models.

---

### Question 50 [Domain 5] [Hard]

A company needs to implement comprehensive governance for their AI/ML workloads on AWS. They need to track resource configuration changes, ensure compliance with security policies, maintain audit logs, and monitor for configuration drift. Which combination of services provides this governance framework?

A. CloudTrail for API audit logs, AWS Config for resource configuration tracking and compliance rules, CloudWatch for operational monitoring, and AWS Audit Manager for compliance evidence collection
B. Amazon Inspector for all governance, compliance, and monitoring needs
C. CloudWatch for everything including audit logs, compliance tracking, and configuration management
D. AWS Trusted Advisor for comprehensive governance and compliance management

**Correct Answer: A**

**Explanation:**
- **A is correct**: This is the standard AWS governance stack. CloudTrail provides API-level audit trails (who did what, when). AWS Config tracks resource configurations and evaluates them against compliance rules (detecting drift). CloudWatch monitors operational metrics, logs, and alarms. Audit Manager automates compliance evidence collection across all these sources. Together they provide comprehensive governance.
- **B is wrong**: Inspector is specifically a vulnerability scanning service. It does not provide audit logging, configuration tracking, compliance rule evaluation, or operational monitoring.
- **C is wrong**: CloudWatch excels at operational monitoring (metrics, logs, alarms) but does not track resource configuration history, evaluate compliance rules, or provide API-level audit trails. It is one component of governance, not the complete solution.
- **D is wrong**: Trusted Advisor provides recommendations across cost optimization, performance, security, fault tolerance, and service limits. It does not provide detailed audit logging, configuration tracking, or compliance evidence collection.

---

## Answer Key Summary

| # | Answer | Domain | Difficulty | # | Answer | Domain | Difficulty |
|---|--------|--------|------------|---|--------|--------|------------|
| 1 | B | 1 | Easy | 26 | B | 3 | Hard |
| 2 | B | 1 | Medium | 27 | B | 3 | Easy |
| 3 | B | 1 | Medium | 28 | B | 3 | Medium |
| 4 | B | 1 | Easy | 29 | B | 3 | Medium |
| 5 | B | 1 | Hard | 30 | A, C | 3 | Hard |
| 6 | C | 1 | Medium | 31 | B | 3 | Easy |
| 7 | B | 1 | Easy | 32 | B | 3 | Medium |
| 8 | B | 1 | Medium | 33 | C | 3 | Medium |
| 9 | A | 1 | Hard | 34 | C | 3 | Hard |
| 10 | B | 1 | Medium | 35 | C | 3 | Medium |
| 11 | B | 2 | Easy | 36 | B | 3 | Medium |
| 12 | B | 2 | Medium | 37 | B | 4 | Easy |
| 13 | B | 2 | Medium | 38 | B | 4 | Medium |
| 14 | B, D | 2 | Hard | 39 | A | 4 | Medium |
| 15 | B | 2 | Easy | 40 | A, C | 4 | Hard |
| 16 | B | 2 | Medium | 41 | B | 4 | Medium |
| 17 | B | 2 | Medium | 42 | B | 4 | Easy |
| 18 | B | 2 | Hard | 43 | B | 4 | Hard |
| 19 | B | 2 | Easy | 44 | B | 5 | Easy |
| 20 | B | 2 | Medium | 45 | B | 5 | Medium |
| 21 | B | 2 | Medium | 46 | B | 5 | Medium |
| 22 | A | 2 | Hard | 47 | A, C | 5 | Hard |
| 23 | B | 3 | Easy | 48 | B | 5 | Medium |
| 24 | B | 3 | Medium | 49 | B | 5 | Easy |
| 25 | B | 3 | Medium | 50 | A | 5 | Hard |

**Difficulty Distribution**: Easy: 15 (30%) | Medium: 25 (50%) | Hard: 10 (20%)
