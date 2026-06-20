# SMS Spam Detector

## Project Overview

SMS Spam Detector is a Machine Learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)**. The project uses Natural Language Processing (NLP) techniques and Machine Learning algorithms to analyze text messages and predict whether a message is spam or not.

---

## Objective

The objective of this project is to build a classification model that can automatically distinguish between spam and non-spam SMS messages using textual data.

---

## Dataset

This project uses the **SMS Spam Collection Dataset** from the **UCI Machine Learning Repository**.

### Dataset Information

* **Total Messages:** 5,572
* **Ham Messages:** 4,825
* **Spam Messages:** 747

Each message in the dataset is labeled as:

* **Ham** – Legitimate message
* **Spam** – Unwanted or promotional message

**Dataset Source:** UCI Machine Learning Repository – SMS Spam Collection Dataset

---

## Technologies Used

* Python
* Pandas
* NLTK
* Scikit-learn

---

## Project Workflow

### 1. Data Loading

The SMS Spam Collection dataset was loaded using Pandas.

### 2. Text Preprocessing

The following preprocessing techniques were applied:

* Converted text to lowercase
* Removed punctuation and numbers
* Tokenized the text
* Removed stopwords

### 3. Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert text messages into numerical features.

### 4. Train-Test Split

The dataset was divided into:

* **80%** Training Data
* **20%** Testing Data

### 5. Model Training

Two machine learning algorithms were used:

* Multinomial Naive Bayes
* Logistic Regression

### 6. Model Evaluation

The models were evaluated using the following metrics:

* Accuracy
* Precision
* F1 Score

---

## Results

| Model               | Accuracy | Precision | F1 Score |
| ------------------- | -------: | --------: | -------: |
| Naive Bayes         |   96.95% |   100.00% |   87.12% |
| Logistic Regression |   95.70% |    97.20% |   81.25% |

---

## Model Comparison

The performance of both models was compared using Accuracy, Precision and F1 Score.

Naive Bayes achieved better performance than Logistic Regression on this dataset because it produced:

* Higher Accuracy
* Higher Precision
* Higher F1 Score

Therefore, **Naive Bayes** was selected as the better model for SMS spam classification.

---

## Project Structure

```text
SMS-Spam-Detector/
│── Spam_Mail_Detector.ipynb
│── SMSSpamCollection
│── README.md
```

---

## Conclusion

In this project, SMS messages were preprocessed and transformed into numerical features using TF-IDF. Two machine learning models, **Multinomial Naive Bayes** and **Logistic Regression**, were trained and evaluated.

Based on the evaluation metrics, **Naive Bayes** achieved the best performance with:

* Accuracy: **96.95%**
* Precision: **100.00%**
* F1 Score: **87.12%**

This makes Naive Bayes the most suitable model for this SMS spam detection task.

---

## Project developed by

**Rupali Rathore**

B.Tech – Information Technology
