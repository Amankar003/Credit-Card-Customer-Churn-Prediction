# 📊 Credit Card Customer Churn Prediction

Predict whether a credit card customer will **churn (leave)** or **stay** using Machine Learning classification models.

---

## 🔍 Project Overview

Banks and financial institutions lose revenue when customers stop using their services — especially credit cards. This project predicts customer churn using historical customer data.

✔ Binary classification problem  
✔ Helps reduce churn by proactive retention strategies  
✔ Uses real customer attributes such as age, balance, transaction behavior, etc.

---

## 📁 Repository Structure

📦 Credit-Card-Customer-Churn-Prediction
┣ 📜 Churn_Modelling.csv # Dataset (customer information + churn label)
┣ 📜 Untitled.ipynb # Jupyter notebook with EDA, modeling & evaluation
┗ 📜 README.md # This file


---

## 🧠 Business Problem

**What is churn?**

Customer churn is when a customer **leaves a service** — in this case, a credit card provider. Predicting churn allows banks to:

✔ Improve customer retention  
✔ Reduce acquisition cost (keeping old customers is cheaper than gaining new ones)  
✔ Identify high-risk customers early

👉 Churn prediction is a classic binary classification ML problem. :contentReference[oaicite:1]{index=1}

---

## 📊 Dataset Description

The dataset (`Churn_Modelling.csv`) contains customer details such as:

| Feature | Description |
|---------|-------------|
| CreditScore | Customer credit score |
| Geography | Country of customer |
| Gender | Male/Female |
| Age | Customer’s age |
| Tenure | How long the customer has stayed |
| Balance | Account balance |
| NumOfProducts | Number of products customer holds |
| HasCrCard | Does customer have a credit card |
| IsActiveMember | Is customer active |
| EstimatedSalary | Estimated annual salary |
| Exited | Target variable (1 = churned, 0 = retained) |

> These are common credit card customer features used in churn datasets on Kaggle and similar ML repositories. :contentReference[oaicite:2]{index=2}

---

## 🛠️ Machine Learning Workflow

### 1. 📌 Exploratory Data Analysis (EDA)

- Understand class balance (churn vs retained customers)
- Visualize relationships among features
- Detect missing values

### 2. 🧹 Data Preprocessing

- Convert categorical variables to numeric (Label Encoding / One-Hot Encoding)
- Handle outliers if needed
- Scale numeric features for some models
- Train/test split

> Proper preprocessing is crucial to feed clean data into ML models. :contentReference[oaicite:3]{index=3}

### 3. 🤖 Modeling

Train one or multiple classification models, e.g.:

✔ Logistic Regression  
✔ Random Forest  
✔ Gradient Boosting  
✔ XGBoost (if added)  

The goal is to predict if a customer **will churn** (Exited = 1) or **stay** (Exited = 0).

---

## 📈 Evaluation

Model performance can be measured using:

| Metric | Meaning |
|--------|---------|
| Accuracy | Correct predictions fraction |
| Precision | Correctly predicted churners among all predicted churners |
| Recall | Ability to find all actual churners |
| F1-Score | Balance between precision & recall |
| ROC-AUC | Model’s distinguishing ability |

> Precision & recall especially matter for imbalanced datasets like churn prediction. :contentReference[oaicite:4]{index=4}

---

## 🚀 How to Run

1. **Clone the repo**

```bash
git clone https://github.com/Amankar003/Credit-Card-Customer-Churn-Prediction.git

cd Credit-Card-Customer-Churn-Prediction
jupyter notebook Untitled.ipynb
```

## Make sure you have:

Python 3.x
numpy, pandas, scikit-learn
matplotlib / seaborn (for visuals)
