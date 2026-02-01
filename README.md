# Fake News Detection Using Machine Learning & NLP

## 📌 Project Overview

This project focuses on **detecting fake news articles** using **Natural Language Processing (NLP)** and **Machine Learning techniques**.
The goal is to classify news articles as **Real** or **Fake** based on textual content by applying text preprocessing, feature extraction, and classification models.

---

## 📂 Dataset Description

The project uses two datasets:

* **True.csv** → Contains real news articles
* **Fake.csv** → Contains fake news articles

Each dataset typically includes:

* `title` – News headline
* `text` – Full news content
* `subject` – News category
* `date` – Publication date

### 🎯 Target Labels

* `1` → Real News
* `0` → Fake News

---

## ⚙️ Technologies & Libraries Used

* **Python**
* **Pandas**
* **NumPy**
* **NLTK**
* **Scikit-learn**
* **Matplotlib / Seaborn**

---

## 🧠 Methodology

### 1️⃣ Data Loading

* Loaded `True.csv` and `Fake.csv`
* Handled parsing issues in large text-based CSV files

### 2️⃣ Data Preprocessing

* Text cleaning (lowercasing, punctuation removal, etc.)
* Tokenization using NLTK
* Stopword removal
* Merging title and content for better text representation

### 3️⃣ Exploratory Data Analysis

* Word frequency analysis
* Word cloud visualization
* Document length analysis

### 4️⃣ Feature Extraction

* Converted text into numerical features using NLP techniques such as:

  * Bag of Words (BoW)
  * TF-IDF Vectorization

### 5️⃣ Model Building

* Trained machine learning classifiers for fake news detection
* Evaluated model performance using standard metrics

---

## 📊 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

These metrics help assess both **classification performance** and **model reliability**.

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Install required dependencies:

   ```bash
   pip install pandas numpy nltk scikit-learn matplotlib seaborn
   ```
3. Download NLTK resources:

   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   nltk.download('punkt_tab')
   ```
4. Open the notebook:

   ```bash
   jupyter notebook FAKE_NEWS_DETECTIONipynb.ipynb
   ```
5. Run all cells sequentially.

---

## 📈 Results

* The model successfully distinguishes between real and fake news articles
* Text preprocessing significantly improves classification accuracy
* Feature extraction plays a critical role in NLP-based classification tasks

---

## 🔮 Future Enhancements

* Use deep learning models such as LSTM / BiLSTM
* Apply word embeddings (Word2Vec, GloVe)
* Improve text cleaning and lemmatization
* Deploy the model as a web application

---

## 📜 Conclusion

This project demonstrates the effective use of **NLP and Machine Learning** to address the growing challenge of **fake news detection**, highlighting the importance of data preprocessing and feature engineering in text classification tasks.

---

## 👩‍💻 Author

**Aishlee Joshi**

