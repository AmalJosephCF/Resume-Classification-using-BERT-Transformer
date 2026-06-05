🧠 Overview

This project is an AI-powered Resume Classification System built using a fine-tuned BERT (Bidirectional Encoder Representations from Transformers) model.

It automatically classifies resumes into multiple job roles using deep learning and Natural Language Processing (NLP), helping to improve the efficiency and accuracy of recruitment workflows.

🎯 Objective
Automate resume screening using AI
Understand semantic meaning of resume text using BERT
Classify resumes into predefined job categories
Reduce manual effort in recruitment processes


📊 Dataset
Source: Kaggle Resume Dataset
Total Samples: ~2484 resumes
Classes: 21 job categories
Input: Raw resume text
Output: Job role label


⚙️ Methodology
🔹 Data Preprocessing
Lowercasing text
Removing URLs, emails, numbers, and special characters
Cleaning and normalizing resume content
🔹 Tokenization
Used BERT Tokenizer (bert-base-uncased)
Converted text into:
Token IDs
Attention masks
Applied padding and truncation for uniform input length
🔹 Model Architecture
Pretrained BERT base model
Added custom classification head
Fine-tuned on resume dataset for multi-class classification
🔹 Training Setup
Optimizer: AdamW
Loss Function: CrossEntropyLoss
Batch Sizes: 8 & 16
Learning Rates: 2e-5 & 3e-5
Epochs: 3–4 (based on experiment)


📈 Performance
Achieved up to ~86–87% accuracy
Strong performance across majority of job categories
Effective handling of semantic and contextual text patterns


📉 Evaluation Metrics
Accuracy
Precision
Recall
F1-score
Confusion Matrix


📌 Key Features

✨ Fine-tuned transformer model
✨ Context-aware text classification
✨ Handles unstructured resume data
✨ Multiple training experiments for optimization
✨ High performance on real-world-like data

🧩 Challenges
Class imbalance across job categories
Similar job roles causing misclassification
Limited dataset size for deep learning training


🚀 Future Improvements
Upgrade to RoBERTa / DistilBERT
Improve dataset balance
Deploy as a web-based AI recruitment system
Add explainability (XAI) for predictions



🛠️ Tech Stack
Python 🐍
PyTorch / TensorFlow ⚙️
Hugging Face Transformers 🤗
Scikit-learn 📊
Pandas & NumPy 📦
Matplotlib & Seaborn 📈