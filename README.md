📰 Fake News Detector

This project is a machine learning–based fake news detection system. It uses Natural Language Processing (NLP) techniques to process text data and multiple classification models to distinguish between fake and real news articles.

The system supports manual testing, allowing you to input a news headline or article and instantly get predictions from different ML models.

📂 Dataset

Files used:

Fake.csv → dataset containing fake news articles

True.csv → dataset containing real news articles

Columns:

title → headline of the news article

text → body/content of the news

subject → category/subject of the article

date → publishing date

The class column is added during preprocessing:

0 → Fake News

1 → Real News

A small portion of the dataset is also separated and stored in manual_testing.csv for validation.

⚙️ Project Workflow

Importing Libraries

Uses pandas, numpy, scikit-learn, matplotlib, seaborn

Data Loading & Preprocessing

Loads Fake.csv and True.csv

Assigns labels (fake = 0, true = 1)

Cleans text (lowercasing, removing punctuation, links, numbers, stopwords)

Feature Extraction

Uses TF-IDF Vectorization to convert text into numerical vectors

Model Training
Trains multiple classifiers for comparison:

Logistic Regression

Decision Tree Classifier

Gradient Boosting Classifier

Random Forest Classifier

Evaluation

Accuracy scores

Classification reports (precision, recall, F1-score)

Manual Testing

Users can enter custom text input

The system predicts whether it is Fake News or Not Fake News using all four models