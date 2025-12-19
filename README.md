# YouTube Comment Sentiment Analysis

## Project Overview
This project performs sentiment analysis on YouTube comments using classical machine learning techniques.  
The goal is to automatically classify user comments into sentiment categories (Positive, Neutral, Negative) and compare the performance of different ML models on real-world social media text.

## Problem Statement
YouTube comments contain valuable user opinions but are noisy, informal, and unstructured.  
The objective is to build a robust sentiment classification pipeline that can preprocess text, extract meaningful features, and accurately predict sentiment.

## Dataset
- Source: Kaggle – YouTube Comments Dataset
- Data collected using the YouTube Data API
- Features:
  - Comment text
  - Sentiment label (Positive / Neutral / Negative)

## Approach
The project follows a structured NLP pipeline:
1. Text preprocessing (cleaning and normalization)
2. Feature extraction using TF-IDF
3. Training and comparison of multiple ML classifiers
4. Model evaluation using accuracy and classification metrics

## Text Preprocessing
- Convert text to lowercase
- Remove special characters, URLs, and stopwords
- Clean noisy and irrelevant tokens
- Prepare text for vectorization

## Feature Extraction
- TF-IDF (Term Frequency–Inverse Document Frequency)
- Converts cleaned text into numerical feature vectors suitable for ML models

## Models Used
- Logistic Regression
- Naive Bayes
- K-Nearest Neighbors (KNN)

## Results
- Logistic Regression achieved the best performance
- Overall accuracy achieved was approximately 75%
- The model performs well on general sentiment but struggles with sarcasm and context-heavy comments

## Tech Stack
- Python
- NumPy, Pandas
- NLTK
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook
