# AG News Text Classification: Simple RNN vs. Naive Bayes

This project compares a traditional machine learning model, Multinomial Naive Bayes, with a neural network model, Simple RNN, for multi-class newspaper topic classification using the AG News dataset.

## Dataset

The dataset used is the AG News Classification Dataset from Kaggle. It contains news article titles and descriptions labeled into four categories:

- World
- Sports
- Business
- Science/Technology

Dataset link: https://www.kaggle.com/datasets/amananandrai/ag-news-classification-dataset

## Methods

The project includes:

- Text cleaning using regex
- Tokenization
- Stopword removal
- CountVectorizer feature extraction for Naive Bayes
- Keras tokenization and sequence padding for the RNN
- Model training and evaluation
- Accuracy, precision, recall, F1-score, and confusion matrix comparison

## Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Simple RNN | 86.54% | 0.87 |
| Multinomial Naive Bayes | 88.50% | 0.88 |

## Key Takeaway

Naive Bayes slightly outperformed the Simple RNN on this task while being less computationally expensive. Both models struggled most with distinguishing Business and Science/Technology articles, suggesting overlap in vocabulary between those categories.
