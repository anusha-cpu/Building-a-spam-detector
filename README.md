# 🛡️ Building a Spam Detector

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Text%20Classification-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An end-to-end **Natural Language Processing (NLP)** and **Machine Learning** pipeline built in Python to automatically classify SMS/email messages as **Spam** or **Ham** (legitimate).

---

## 📌 Problem Statement

Spam messages are not just a nuisance—they frequently carry phishing links and malware. Traditional keyword-based filters fail when spammers slightly alter phrasing. This project uses statistical NLP and supervised learning to detect subtle patterns in spam text with high precision, minimizing false positives on legitimate messages.

---

## ⚙️ Machine Learning Pipeline

1. **Exploratory Data Analysis (EDA):** Analyzed class distribution (Spam vs. Ham), message length patterns, and most frequent spam keywords.
2. **Text Preprocessing:**
   * Lowercasing and punctuation/special character removal
   * Tokenization and stopword removal (`NLTK`)
   * Stemming / Lemmatization to normalize word variations
3. **Feature Engineering:** Transformed cleaned text into numerical vectors using **TF-IDF Vectorization** (and/or CountVectorizer) to weigh distinctive spam terms.
4. **Model Training & Evaluation:** Trained and compared supervised classifiers (such as **Multinomial Naive Bayes**, **Logistic Regression**, and **Support Vector Machines**) using Precision, Recall, F1-Score, and Confusion Matrices.

---

## 📊 Model Performance

> *Replace the placeholder metrics below with the exact outputs from your notebook:*

| Metric | Score | Notes |
| :--- | :--- | :--- |
| **Algorithm** | `[e.g., Multinomial Naive Bayes]` | Best trade-off between speed and accuracy |
| **Accuracy** | `[e.g., 97.8%]` | Overall correct predictions on test split |
| **Precision** | `[e.g., 99.1%]` | Ensures legitimate (Ham) messages aren't blocked |
| **Recall** | `[e.g., 92.4%]` | Captures true Spam messages effectively |

---

## 🧪 Example Predictions

```python
# Sample inference inside Building_a_spam_detector.ipynb
predict_message("Congratulations! You've won a $1,000 Walmart gift card. Click here to claim now!")
# Output: 🚨 SPAM

predict_message("Hey, are we still meeting at the library at 4 PM for project review?")
# Output: ✅ HAM
🛠️ Tech Stack
Language: Python 3

Data Manipulation: Pandas, NumPy

NLP & Machine Learning: Scikit-learn, NLTK

Visualization: Matplotlib, Seaborn

Environment: Jupyter Notebook
📂 Repository Structure
Building-a-spam-detector/
├── Building_a_spam_detector.ipynb   # Complete EDA, preprocessing, model training & inference
└── README.md                        # Project documentation
🔮 Future Enhancements
Web Interface: Build an interactive UI using Streamlit or Flask so users can paste any message and test it live.

Model Serialization: Save the trained vectorizer and classifier using joblib / pickle for instant API inference.

Deep Learning Upgrade: Benchmark transformer models (like DistilBERT) against Naive Bayes for detecting sophisticated phishing attempts.
