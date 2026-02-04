Flipkart Sentiment Analysis
Project Description

Flipkart Sentiment Analysis is a Machine Learning–based project that analyzes customer reviews and determines the sentiment behind the text.
The system classifies reviews as Positive, Negative, or Neutral, helping understand customer opinions about products.

Why This Project?

Online shopping platforms receive thousands of reviews every day. Manually analyzing them is difficult.
This project automates the process using Natural Language Processing (NLP) techniques to extract useful insights from customer feedback.

Features

Cleans and preprocesses raw review text

Converts text into numerical form using NLP techniques

Trains machine learning models for sentiment prediction

Predicts sentiment for new user-entered reviews

Simple and easy-to-use interface

Tools & Technologies

Language: Python

Libraries: Pandas, NumPy, Scikit-learn, NLTK

Text Vectorization: Bag of Words (BoW), TF-IDF

Model: Logistic Regression / Naive Bayes / SVM

Deployment: Flask or Streamlit

Workflow

Data collection from Flipkart reviews

Text preprocessing and cleaning

Feature extraction using BoW / TF-IDF

Model training and evaluation

Prediction on new reviews

Project Structure
flipkart_sentimate_analysis/
├── dataset/
├── notebooks/
├── app.py
├── sentiment_model.pkl
├── vectorizer.pkl
├── requirements.txt
└── README.md

How to Run the Project
pip install -r requirements.txt
python app.py

Sample Output

Review:
"Not good, quality is very poor"

Prediction:
Negative

Future Improvements

Use deep learning models like LSTM or BERT

Improve accuracy with better preprocessing

Add graphical dashboard for analysis

Deploy on cloud platforms like AWS

Author

Hruthik Reddy

Note

This project is created for learning and practice purposes in Machine Learning and NLP.
