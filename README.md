

# 💳 LoanLens Analytics – Credit Risk Modelling.

### 🔍 Smarter Lending. Safer Banking.

Financial institutions face a growing challenge — identifying which borrowers are truly trustworthy. **LoanLens Analytics** leverages **machine learning and data-driven intelligence** to evaluate credit risk, predict loan defaults, and help banks make confident lending decisions.

This project transforms raw loan data into meaningful risk insights, providing an **AI-powered scorecard** that predicts **how likely a borrower is to default** and **how much loss** a bank might face if that happens.

---

## 🚀 Project Objective

To build a **complete Credit Risk Prediction System** that can:

* Predict the **Probability of Default (PD)** for each borrower
* Estimate **Loss Given Default (LGD)** and **Exposure at Default (EAD)**
* Calculate **Expected Loss (EL = PD × LGD × EAD)**
* Generate a **scorecard** for real-world loan decision-making


## 📊 Data Summary

The dataset comes from **Lending Club**, a major U.S. peer-to-peer lending company.
It includes over **800,000 consumer loans (2007–2015)** with features like income, loan amount, payment history, interest rate, and credit grade.

We divide the data into:

* **Training Data (2007–2014)** → Used to build initial models.
* **Testing Data (2015)** → Used to validate model stability and performance.

---

## 🧠 AI Models & Approach

### **1. Data Preprocessing**

* Cleaned, transformed, and encoded categorical data
* Handled missing values and outliers
* Feature scaling and binning for better model accuracy

### **2. Probability of Default (PD)**

* **Model:** Logistic Regression
* **Goal:** Predict how likely a borrower is to default on their loan

### **3. Loss Given Default (LGD)**

* **Model:** Logistic + Linear Regression
* **Goal:** Estimate what fraction of the loan will be lost if default occurs

### **4. Exposure at Default (EAD)**

* **Model:** Linear Regression
* **Goal:** Predict how much money is exposed to risk at the time of default

### **5. Expected Loss (EL)**

* Combines the results of PD, LGD, and EAD
* Helps the bank calculate potential overall financial loss

---

## 🧩 Project Workflow

1. **Preprocessing & Feature Engineering**
2. **Model Building (PD, LGD, EAD)**
3. **Scorecard Generation for Decision Making**
4. **Expected Loss Calculation**
5. **Population Stability Index (PSI) Check** to ensure long-term model reliability

---

## 📈 Results 

| Model                        | Algorithm                    | Key Metric | Performance |
| ---------------------------- | ---------------------------- | ---------- | ----------- |
| **PD (Default Probability)** | Logistic Regression          | AUC        | 0.684       |
| **LGD (Loss Ratio)**         | Logistic + Linear Regression | Accuracy   | 0.777       |
| **EAD (Exposure Risk)**      | Linear Regression            | Accuracy   | 0.658       |

> These models serve as the baseline version of ,LoanLens Analytics. With further optimization, performance can be significantly improved.

---

## 🧰 Tech Stack

* **Python 3.8+**
* **Jupyter Notebook / Google Colab**
* **Pandas, NumPy, Matplotlib, Seaborn**
* **Scikit-learn, Statsmodels**
* **Pickle (for model saving)**
* **VS Code / Colab (for running notebooks)**


## 📂 Project Structure

```
FinSight-AI/
│
├── data/                 → Dataset (or linked from Kaggle)
├── notebooks/            → Main project notebooks (L01–L04)
├── src/                  → Helper scripts and functions
├── models/               → Saved ML models
├── requirements.txt      → Dependencies list
└── README.md             → Documentation
```

---

## 🌱 Future Enhancements

* Add **XGBoost / CatBoost** models for better accuracy
* Build a **web dashboard** to visualize borrower scores
* Automate the **model monitoring system** for real-time risk updates
* Integrate **API endpoints** for banking software

---

## 💡 Key Takeaway

It empowers financial institutions to make **data-driven, fair, and scalable** lending decisions.
It’s not just about predicting who might default — it’s about **understanding risk, reducing losses, and promoting responsible lending**.

