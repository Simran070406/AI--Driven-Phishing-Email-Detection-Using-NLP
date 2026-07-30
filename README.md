# AI-Driven Phishing Email Detection Using NLP

A machine-learning system that automatically classifies emails as **Phishing** or **Safe** using natural language processing (TF-IDF) and structural/metadata features (URL counts, urgency-word frequency, text length, etc.), with four classifiers trained and compared.

Developed as part of the project brief from **Indian Institute of Computing and Technology (IICT)**, affiliated with I-STEM, Office of the Principal Scientific Adviser to the Government of India.

---

## 1. Project Overview

| | |
|---|---|
| **Objective** | Detect phishing emails automatically using text analysis and metadata features |
| **Dataset** | `Phishing_Email.csv` — 18,650 emails (11,322 Safe / 7,328 Phishing) |
| **Models Compared** | Logistic Regression, Random Forest, Naive Bayes, Neural Network (MLP) |
| **Best Model** | Neural Network (MLP) — F1-Score: **0.956** |

---

## 2. Folder Structure

```
project/
├── phishing_detection_project.ipynb   # Main notebook (run this)
├── Phishing_Email.csv                 # Dataset (must be placed here — see setup)
├── best_phishing_model.pkl            # Saved best model (generated after running)
├── tfidf_vectorizer.pkl               # Saved TF-IDF vectorizer (generated after running)
└── README.md
```

---

## 3. Setup Instructions

### Requirements
- Python 3.9+
- Jupyter Notebook / JupyterLab, or Google Colab

### Install dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn nltk joblib scipy
```

### Steps
1. Place `Phishing_Email.csv` in the **same folder** as the notebook.
2. Open the notebook:
   ```bash
   jupyter notebook phishing_detection_project.ipynb
   ```
   (or upload both files to Google Colab)
3. Run all cells in order (**Cell → Run All**, or `Shift + Enter` cell-by-cell).
4. The first run downloads the NLTK `stopwords` corpus automatically.

---

## 4. Methodology

1. **Data Cleaning** — dropped missing rows, encoded labels (Safe = 0, Phishing = 1)
2. **Structural Feature Extraction** — URL count, presence of URL, text length, digit count, special-character count, ALL-CAPS word count, urgency-word count (e.g. "urgent", "verify", "click here")
3. **Text Preprocessing (NLP)** — lowercasing, punctuation/number removal, stopword removal
4. **Feature Engineering** — TF-IDF vectorization (top 5,000 terms) combined with scaled structural features
5. **Model Training** — Logistic Regression, Random Forest, Naive Bayes, MLP Neural Network
6. **Evaluation** — Accuracy, Precision, Recall, F1-Score, confusion matrices
7. **Feature Importance** — Random Forest importances + Logistic Regression coefficients
8. **Hyperparameter Tuning** — `GridSearchCV` on Logistic Regression's `C` parameter
9. **Model Persistence** — best model and vectorizer saved via `joblib`

---

## 5. Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Neural Network (MLP)** | 0.9651 | 0.9405 | 0.9726 | **0.9563** |
| Logistic Regression (Tuned) | — | — | — | 0.9558 |
| Logistic Regression | 0.9624 | 0.9442 | 0.9610 | 0.9525 |
| Random Forest | 0.9600 | 0.9328 | 0.9679 | 0.9500 |
| Naive Bayes | 0.9437 | 0.9596 | 0.8940 | 0.9256 |

**Most important structural features** (Random Forest): `num_special_chars`, `num_urls`, `num_digits`, `has_url`, `text_length`, `urgency_word_count`, `num_caps_words`.

---

## 6. Live Prediction

```python
predict_email("Dear user, your account has been suspended. Click here immediately to verify: http://fake-bank-login.com")
# → "⚠️ Phishing Email"
```

---

## 7. Known Notes

- A `ConvergenceWarning` may appear for Logistic Regression on some machines/scikit-learn versions if structural features aren't scaled — this does not affect the other three models and is suppressed by default in the notebook (`warnings.filterwarnings("ignore")`).
- `MultinomialNB` requires non-negative input — if scaling structural features manually, use `MinMaxScaler`, not `StandardScaler`.

---

## 8. Tools & Libraries

`scikit-learn`, `pandas`, `numpy`, `NLTK`, `matplotlib`, `seaborn`, `scipy`, `joblib`

---

## 9. Team / Submission Deliverables

- [x] Python notebook with complete code and documentation
- [x] Dataset (raw and cleaned within notebook)
- [x] Comparative analysis report (see IEEE report / `results_df`)
- [ ] Presentation slides summarizing findings and recommendations
