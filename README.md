# AI-Driven Phishing Email Detection Using NLP

A machine-learning system that classifies emails as **Phishing** or **Safe** using text analysis (TF-IDF) and structural features like URL count and urgency words. Four models were trained and compared.

**Author:** Simran — Indira Gandhi Delhi Technical University for Women (Enrollment No. 196049)

---
## Dataset

Download the dataset from Kaggle:

https://www.kaggle.com/datasets/subhajournal/phishingemails/data

## How to Run

1. Install requirements:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn nltk joblib scipy
   ```
2. Place `Phishing_Email.csv` in the same folder as the notebook.
3. Open and run all cells:
   ```bash
   jupyter notebook phishing_detection_project.ipynb
   ```

---

## What It Does

1. Cleans and preprocesses email text (removes punctuation, stopwords)
2. Extracts structural features (URL count, text length, urgency words, etc.)
3. Converts text to TF-IDF vectors
4. Trains 4 models: Logistic Regression, Random Forest, Naive Bayes, Neural Network (MLP)
5. Compares models using Accuracy, Precision, Recall, F1-Score
6. Shows feature importance and confusion matrices
7. Saves the best model for reuse

---

## Results

| Model | Accuracy | F1-Score |
|---|---|---|
| **Neural Network (MLP)** | **96.51%** | **0.956** (best) |
| Logistic Regression | 96.24% | 0.952 |
| Random Forest | 96.00% | 0.950 |
| Naive Bayes | 94.37% | 0.926 |

**Dataset:** 18,634 emails (11,322 Safe / 7,328 Phishing)

---

## Files

- `phishing_detection_project.ipynb` — main notebook
- `Phishing_Email.csv` — dataset (add this yourself)
- `best_phishing_model.pkl`, `tfidf_vectorizer.pkl` — saved model (created after running)
