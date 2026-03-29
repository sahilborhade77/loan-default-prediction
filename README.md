# 💰 Loan Default Prediction System

A machine learning system that predicts whether a loan applicant will repay or default, using a Random Forest classifier on financial attributes.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange?style=flat&logo=scikit-learn)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red?style=flat&logo=streamlit)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat)

---

## 📌 Overview

This project builds a **loan default prediction model** to help financial institutions assess credit risk. Given an applicant's financial profile, the system predicts the likelihood of default with an instant risk score and classification.

---

## ✨ Features

- **Financial data preprocessing** — Handles missing values, encoding, and feature scaling
- **Random Forest classifier** — Robust ensemble model for credit risk prediction
- **Feature importance analysis** — Shows which factors most influence default risk
- **Instant risk prediction** — Real-time prediction for new applicants
- **Model evaluation** — Accuracy, precision, recall, F1, and ROC-AUC metrics
- **Interactive UI** — Streamlit interface for inputting applicant data

---

## 🛠 Tech Stack

| Component | Technology |
|---|---|
| ML Model | Random Forest (Scikit-learn) |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| UI | Streamlit |
| Language | Python 3.10 |

---

## 🧠 How It Works

```
Applicant Financial Data
    │
    ▼
[Preprocessing] Handle missing values, encode categories, scale features
    │
    ▼
[EDA] Exploratory data analysis & correlation analysis
    │
    ▼
[Model Training] Random Forest Classifier
    │
    ▼
[Evaluation] Accuracy, F1, ROC-AUC
    │
    ▼
[Prediction] Repay / Default + Risk Score
```

---

## 📁 Project Structure

```
loan-default-prediction/
├── data/
│   └── loan_data.csv            # Dataset
├── notebooks/
│   └── EDA.ipynb                # Exploratory data analysis
├── modules/
│   ├── preprocessor.py          # Data cleaning & feature engineering
│   ├── model.py                 # Random Forest training & evaluation
│   └── predictor.py             # Prediction on new input
├── app.py                       # Streamlit dashboard
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Installation

```bash
git clone https://github.com/sahilborhade77/loan-default-prediction.git
cd loan-default-prediction
pip install -r requirements.txt
streamlit run app.py
```

---

## 📊 Features Used

| Feature | Description |
|---|---|
| Annual Income | Applicant's yearly income |
| Loan Amount | Requested loan amount |
| Credit History | Past repayment track record |
| Employment Status | Employed / Self-employed / Unemployed |
| Debt-to-Income Ratio | Existing debt vs income |
| Number of Dependents | Family size |

---

## 📈 Model Performance

| Metric | Score |
|---|---|
| Accuracy | ~87% |
| Precision | ~85% |
| Recall | ~83% |
| ROC-AUC | ~0.91 |

---


## 👤 Author

**Sahil Borhade** — [LinkedIn](https://www.linkedin.com/in/sahil-borhade-ai/) • [GitHub](https://github.com/sahilborhade77)
