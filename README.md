# NLP-Based Question Answering System for Basic Science
## Project Overview

This project focuses on the development of a Natural Language Processing (NLP) Question Answering (Q&A) system for basic science topics. The objective was to build and evaluate multiple deep learning models capable of understanding scientific content and generating accurate responses to different types of questions.

**The system was designed to answer three types of questions:**

- True/False questions

- Multiple-choice questions

- Open-ended (opinion-based) questions

The project involved creating custom datasets from scientific textbooks, fine-tuning transformer-based models, and evaluating their performance across multiple tasks. Among the tested models, T5 (Text-to-Text Transfer Transformer) demonstrated the strongest overall performance for structured question answering tasks such as True/False and multiple-choice questions, making it the core focus of this implementation. 

## Tools & Technologies

**Programming Language**

- Python

**Libraries and Frameworks**

- Hugging Face Transformers

- PyTorch

- Tokenizers

- Scikit-learn

- Pandas

- NumPy

## Dataset Creation

To train the models, a custom dataset was created using content from three scientific textbooks:

- *Descriptive Analysis in Sensory Evaluation* – Sarah E. Kemp

- *Handbook of Biological Statistics (3rd ed.)* – John H. McDonald

- *Data Analysis in Medicine and Health using R* – Xue-Han Zhu & R. Cliquet

From these books, a structured dataset of 750 questions per book was developed:

|Question Type	|Number of Questions|
| --------|--------------|
|True/False	|250
|Multiple Choice	|250
|Open-ended / Opinion-based	|250

Each question included:

- the question text

- the correct answer

- contextual explanation supporting the answer

This dataset allowed the models to learn both factual knowledge and conceptual explanations. 

## Models Evaluated

Several transformer-based NLP models were tested to evaluate their effectiveness for different types of questions.

|Model	|Architecture	|Main Strength
| --------|--------------|---------|
|BERT	|Bidirectional transformer encoder	|Strong contextual understanding
|RoBERTa	|Optimized BERT architecture	|Improved training stability
|BART Large	|Encoder–decoder transformer	|Strong text generation
|T5	|Text-to-text transformer	|Highly versatile across NLP tasks

Each model was fine-tuned and evaluated across the three question categories. 


## Focus Model: T5 (Text-To-Text Transfer Transformer)

The T5 model, implemented in this project, treats every NLP task as a text-to-text problem, meaning both inputs and outputs are processed as natural language strings.

For example:

**Input:** "question: What is the purpose of descriptive analysis?"

**Output:** "To objectively measure sensory characteristics of products"

This architecture allows T5 to handle a wide range of tasks including:

- classification

- question answering

- summarization

- translation

Because of this flexibility, T5 performed particularly well in structured question answering tasks, especially:

- True/False questions

- Multiple-choice questions

## T5 Model Implementation

Three T5-based models were trained for different question types:

|Task	|Notebook
|------|-------|
|True/False Questions	|T5_True_False_MatheusRombenso.ipynb
|Multiple Choice Questions	|T5_Multiple_Choice_MatheusRombenso.ipynb
|Open Questions	|T5_Open_Question_MatheusRombenso.ipynb

**The training process included:**

- tokenization using the T5 tokenizer

- fine-tuning the T5 transformer architecture

- early stopping to prevent overfitting

- hyperparameter tuning

**Training parameters included:**

|Parameter	|Value
|------|-------|
|Learning Rate	|3e-5
|Batch Size	|8
|Epochs	|3–5
|Tokenizer	|T5 tokenizer

These configurations allowed the model to effectively learn patterns within the dataset while maintaining generalization ability. 


## Evaluation Metrics

Model performance was evaluated using several metrics:

|Metric	|Purpose
|------|-------|
|Accuracy	|Correct predictions
|F1 Score	|Balance between precision and recall
|BLEU Score	|Quality of generated text answers

These metrics allowed us to evaluate both classification tasks and text generation tasks.

### Results
**True/False Questions (T5)**
|Dataset	|Accuracy	|F1 Score
|------|-------|------|
|Matheus Dataset	|0.92	|0.93
|Sarvin Dataset	|0.92	|0.94
|Blessed Dataset	|0.88	|0.90

These results show that T5 achieved very high accuracy and F1 scores, demonstrating strong performance in binary classification tasks. 

**Multiple-Choice Questions (T5)**
|Dataset	|Accuracy	|F1 Score
|------|-------|------|
|Matheus Dataset	|0.58	|0.59
|Sarvin Dataset	|0.86	|0.86
|Blessed Dataset	|0.98	|0.98

T5 achieved excellent performance across multiple datasets, demonstrating strong ability to identify the correct option among distractors. 


**Open Questions (T5)**
|Dataset	|BLEU Score
|------|-------
|Matheus Dataset	|0.088
|Sarvin Dataset	|0.119
|Blessed Dataset	|0.592

Although open-ended question generation is more challenging, the model still produced coherent responses across datasets. 


## Comparison with Other Models

The experiments showed that different architectures perform better for different tasks.

|Task	|Best Model
|------|-------
|True/False	|T5
|Multiple Choice	|T5
|Open Questions	BART |Large

While BART performed better for open-ended generation tasks, T5 proved to be the most versatile model overall, especially for structured question answering.

## Key Insights

Several insights emerged from the experiments:

- Fine-tuning significantly improves model performance.

- Structured Q&A tasks benefit from flexible text-to-text architectures.

- T5 performs particularly well for classification-based QA tasks.

- Generative Q&A tasks require models optimized for text generation, such as BART.

Overall, T5 demonstrated strong generalization across datasets and tasks, making it a highly effective architecture for automated Q&A systems.