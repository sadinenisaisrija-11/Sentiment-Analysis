# Sentiment-Analysis
# Sentiment Analysis Using Machine Learning

## 📌 Project Overview

This project implements a Sentiment Analysis system using Machine Learning and Natural Language Processing (NLP). The objective is to classify text into three sentiment categories: **Positive**, **Negative**, and **Neutral**. Text preprocessing techniques and TF-IDF Vectorization are applied to convert textual data into numerical features, and two machine learning models are trained and evaluated.

---

## 🎯 Objectives

- Classify text into Positive, Negative, and Neutral sentiments.
- Preprocess textual data using NLP techniques.
- Convert text into numerical features using TF-IDF Vectorizer.
- Train and compare multiple machine learning models.
- Evaluate model performance using standard classification metrics.
- Visualize sentiment distribution and frequently occurring words.

---

## 📂 Dataset

**Dataset:** Twitter Sentiment Analysis Dataset

The dataset contains tweets with the following sentiment labels:
- Positive
- Negative
- Neutral

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- WordCloud

---

## 📋 Features

- Load and inspect the dataset
- Handle missing and duplicate values
- Text preprocessing
  - Convert text to lowercase
  - Remove punctuation
  - Remove URLs and special characters
  - Remove stopwords
  - Tokenization
  - Lemmatization
- TF-IDF Feature Extraction
- Train-Test Split (80:20)
- Train Naive Bayes classifier
- Train Logistic Regression classifier
- Evaluate models using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix
- Visualize sentiment distribution
- Generate WordClouds for Positive, Negative, and Neutral sentiments
- Perform error analysis using misclassified examples

---

## 🔄 Project Workflow

1. Import required libraries
2. Load the dataset
3. Inspect and clean the dataset
4. Preprocess text using NLP techniques
5. Convert text into TF-IDF vectors
6. Split the dataset into training and testing sets
7. Train Naive Bayes model
8. Train Logistic Regression model
9. Evaluate both models
10. Visualize results
11. Perform error analysis
12. Compare model performance and conclude

---

## 🤖 Machine Learning Models

- Multinomial Naive Bayes
- Logistic Regression

---

## 📊 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📈 Visualizations

- Sentiment Distribution Bar Chart
- Positive WordCloud
- Negative WordCloud
- Neutral WordCloud
- Naive Bayes Confusion Matrix
- Logistic Regression Confusion Matrix

---

## 🔍 TF-IDF Vectorizer

TF-IDF (Term Frequency-Inverse Document Frequency) is a feature extraction technique used in Natural Language Processing. It converts text into numerical vectors by assigning higher weights to important words while reducing the importance of frequently occurring words. This helps machine learning models better understand the significance of words in a document.

---

## 📷 Output Screenshots

### Sentiment Distribution

<img width="871" height="516" alt="image" src="https://github.com/user-attachments/assets/1fce9cf4-0eef-4a39-98ac-c6a8c54ddb54" />


### Positive WordCloud

<img width="847" height="481" alt="image" src="https://github.com/user-attachments/assets/a32891b1-ab26-46fd-8b3d-3d584bec29dd" />


### Negative WordCloud

<img width="860" height="452" alt="image" src="https://github.com/user-attachments/assets/ec948195-a9f4-47fb-8f06-c3f660bb8191" />


### Neutral WordCloud

<img width="873" height="466" alt="image" src="https://github.com/user-attachments/assets/e40a327a-89e6-465b-98fc-2423b2cbc37e" />


### Naive Bayes Confusion Matrix

<img width="696" height="570" alt="image" src="https://github.com/user-attachments/assets/2c833800-74bd-48e7-8505-f7539adb4cc4" />


### Logistic Regression Confusion Matrix

<img width="697" height="575" alt="image" src="https://github.com/user-attachments/assets/45b17772-0e4b-4150-af14-9b211d4aefe7" />

### Model Comparison

<img width="622" height="485" alt="image" src="https://github.com/user-attachments/assets/9619a1c3-d44f-4fb3-9e01-27ddb1f7b53e" />

### Sentiment Distribution

<img width="777" height="508" alt="image" src="https://github.com/user-attachments/assets/44996f35-2bda-4866-b675-584b685fcc14" />


## 📌 Results

- Successfully preprocessed text using NLP techniques.
- Converted text into TF-IDF feature vectors.
- Trained and evaluated Naive Bayes and Logistic Regression models.
- Compared model performance using multiple evaluation metrics.
- Generated WordClouds and sentiment distribution visualizations.
- Identified misclassified examples through error analysis.

---

## 🌍 Real-World Applications

- Customer Feedback Analysis
- Product Review Classification
- Social Media Monitoring
- Brand Reputation Management
- Opinion Mining
- Market Research
- Customer Support Systems

---

## 🚀 Future Enhancements

- Train Support Vector Machine (SVM) model.
- Build a Deep Learning model using LSTM.
- Deploy the project using Flask or Streamlit.
- Perform real-time sentiment prediction.
- Improve accuracy using advanced NLP techniques.

---

## 📁 Repository Structure

```
Sentiment-Analysis-Using-Machine-Learning/
│── Sentiment_Analysis.ipynb
│── README.md
│── requirements.txt
│── twitter_training.csv
│── twitter_validation.csv
│── images/
│   ├── sentiment_distribution.png
│   ├── positive_wordcloud.png
│   ├── negative_wordcloud.png
│   ├── neutral_wordcloud.png
│   ├── confusion_matrix_nb.png
│   └── confusion_matrix_lr.png
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Sentiment-Analysis-Using-Machine-Learning.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook Sentiment_Analysis.ipynb
```

Run all cells sequentially.

---

## 📚 Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- nltk
- wordcloud
- openpyxl

## ✅ Conclusion

This project successfully demonstrates the use of Machine Learning and Natural Language Processing (NLP) techniques for sentiment analysis. Text data was preprocessed using NLP methods such as lowercasing, punctuation removal, stopword removal, tokenization, and lemmatization. TF-IDF Vectorization was used to transform text into numerical features suitable for machine learning models.

Two classifiers, **Multinomial Naive Bayes** and **Logistic Regression**, were trained and evaluated using accuracy, precision, recall, F1-score, and confusion matrices. Based on the evaluation results, the better-performing model was identified for sentiment classification.

This project highlights the practical application of sentiment analysis in areas such as customer feedback analysis, product review classification, social media monitoring, brand reputation management, and opinion mining. It also provides a strong foundation for building more advanced NLP applications using deep learning and real-time sentiment prediction.
