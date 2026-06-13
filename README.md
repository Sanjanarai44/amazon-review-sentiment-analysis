# Amazon Product Review Sentiment Analysis

## Overview

This project uses Machine Learning and Natural Language Processing (NLP) to classify customer reviews as Positive or Negative.

The model was trained using customer review data and text preprocessing techniques. Reviews are converted into numerical representations using TF-IDF vectorization and classified using Logistic Regression.

## Features

* Text preprocessing
* TF-IDF feature extraction
* Sentiment classification
* Logistic Regression model
* Model evaluation and testing
* Saved trained model for future predictions

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Jupyter Notebook

## Machine Learning Pipeline

1. Data Cleaning
2. Label Creation
3. TF-IDF Vectorization
4. Train-Test Split
5. Logistic Regression Training
6. Model Evaluation
7. Model Serialization

## Results

* Model Accuracy: 87%
* Successfully classified positive and negative customer reviews.

## Sample Predictions

Input:
"This dress is amazing and fits perfectly"

Output:
Positive

Input:
"Terrible quality and waste of money"

Output:
Negative

## Future Improvements

* Deep Learning models
* BERT-based sentiment analysis
* Web deployment using Flask or Streamlit
* Real-time review classification
