# BERT News Classifier

A Natural Language Processing (NLP) project for multiclass news classification using a fine-tuned BERT model and PyTorch.

## Project Overview

The goal of this project is to automatically classify news articles into five categories:

- Business
- Entertainment
- Politics
- Sport
- Technology

## Dataset

- **Source:** BBC News Dataset
- **Total samples:** 2,225
- **Training set:** 80%
- **Validation set:** 10%
- **Test set:** 10%

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn

## Model Architecture

- Pre-trained BERT (bert-base-cased)
- BERT Tokenizer (maximum sequence length: 512)
- Pooled output (768 features)
- Dropout layer (0.5)
- Linear layer (5 output classes)
- ReLU activation

## Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss function | CrossEntropyLoss |
| Learning rate | 1e-6 |
| Batch size | 4 |
| Epochs | 5 |

## Model Performance

| Metric | Score |
|---|---:|
| Training Accuracy | 98.0% |
| Validation Accuracy | 98.6% |
| Test Accuracy | 99.1% |
| Macro Precision | 0.99 |
| Macro Recall | 0.99 |
| Macro F1-score | 0.99 |

## Project Workflow

1. Data loading and exploration
2. Text tokenization and preprocessing
3. Dataset preparation
4. BERT model architecture
5. Model training and validation
6. Performance evaluation
7. Classification report and confusion matrix
8. Model saving and inference

## Installation

```bash
git clone https://github.com/serhiipeka/bert_news_classifier.git
cd bert_news_classifier
pip install -r requirements.txt
```

Open the Jupyter Notebook and follow the project workflow. GPU acceleration is recommended for training.

## Future Improvements

- Hyperparameter optimization
- Full cross-validation
- Model deployment using FastAPI
- Interactive prediction interface

## Author

Serhii Peka — Software QA Engineer | AI & Machine Learning
