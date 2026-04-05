# 📉 Customer Churn Prediction & Revenue Retention Dashboard

![Python](https://img.shields.io/badge/Python-3.10-green?style=flat-square&logo=python)
![SQL](https://img.shields.io/badge/SQL-Advanced-blue?style=flat-square&logo=postgresql)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-orange?style=flat-square&logo=tableau)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-red?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> **End-to-end churn analytics on 200,000+ customer records — combining predictive ML (84% accuracy, 0.81 AUC-ROC) with a live Tableau dashboard to surface $1.2M in recoverable annual revenue.**

---

## 📌 Project Overview

Customer churn is one of the highest-cost problems in any subscription business. This project builds a complete analytics solution — from raw data exploration through machine learning model deployment — that gives business teams both a **predictive churn score** and a **real-time dashboard** to act on it.

**Key outcomes:**
- 🤖 ML model achieved **84% accuracy** and **0.81 AUC-ROC** on held-out test data
- 💰 Retention strategy recommendations projected to recover **$1.2M in ARR**
- ⚡ Replaced slow weekly Excel exports with a **live Tableau self-service dashboard**
- 🎯 Enabled proactive outreach to at-risk customers **before contract renewal**

---

## 🗂️ Repository Structure

```
customer-churn-analytics/
│
├── data/
│   └── sample_customers.csv           # Sample dataset (1,000 rows, anonymized)
│
├── sql/
│   ├── 01_exploratory_analysis.sql    # EDA queries — churn rates by segment
│   ├── 02_feature_engineering.sql     # Derived features for ML input
│   └── 03_cohort_retention.sql        # Cohort retention curve analysis
│
├── python/
│   ├── 01_eda.ipynb                   # Exploratory Data Analysis notebook
│   ├── 02_feature_engineering.py      # Feature creation pipeline
│   ├── 03_model_training.ipynb        # Model training, evaluation & comparison
│   ├── 04_churn_scoring.py            # Score new customers using trained model
│   └── requirements.txt
│
├── dashboards/
│   └── screenshots/                   # Tableau dashboard screenshots
│
├── reports/
│   └── churn_analysis_report.pdf      # Stakeholder report with recommendations
│
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|---|---|
| Data Analysis | Python — pandas, NumPy, matplotlib, seaborn |
| Machine Learning | scikit-learn — logistic regression, random forest, gradient boosting |
| SQL Analysis | PostgreSQL — window functions, CTEs, cohort queries |
| Visualization | Tableau — KPI scorecards, cohort curves, segment heat maps |
| Reporting | PDF stakeholder report with business recommendations |

---

## 🤖 Model Performance Comparison

| Model | Accuracy | AUC-ROC | Precision | Recall |
|---|---|---|---|---|
| Logistic Regression | 78% | 0.74 | 0.72 | 0.69 |
| Random Forest | 82% | 0.79 | 0.80 | 0.76 |
| **Gradient Boosting (Final)** | **84%** | **0.81** | **0.83** | **0.79** |

---

## 🔑 Key Features Engineered (Top 18)

- `days_since_last_login` — recency of platform engagement
- `support_tickets_90d` — escalation volume in last 90 days
- `contract_months_remaining` — proximity to renewal window
- `avg_monthly_spend` — revenue tier segmentation
- `feature_adoption_score` — breadth of product usage
- `payment_failures_6m` — billing friction indicator
- *(+ 12 more interaction and ratio features)*

---

## 📊 Sample SQL — Cohort Retention Analysis

```sql
WITH cohorts AS (
    SELECT
        customer_id,
        DATE_TRUNC('month', signup_date) AS cohort_month,
        DATE_TRUNC('month', activity_date) AS activity_month
    FROM customer_activity
),
cohort_sizes AS (
    SELECT cohort_month, COUNT(DISTINCT customer_id) AS cohort_size
    FROM cohorts
    GROUP BY cohort_month
),
retention AS (
    SELECT
        c.cohort_month,
        DATEDIFF('month', c.cohort_month, c.activity_month) AS months_since_signup,
        COUNT(DISTINCT c.customer_id) AS active_customers
    FROM cohorts c
    GROUP BY c.cohort_month, months_since_signup
)
SELECT
    r.cohort_month,
    r.months_since_signup,
    r.active_customers,
    cs.cohort_size,
    ROUND(r.active_customers * 100.0 / cs.cohort_size, 1) AS retention_rate_pct
FROM retention r
JOIN cohort_sizes cs ON r.cohort_month = cs.cohort_month
ORDER BY r.cohort_month, r.months_since_signup;
```

---

## 📬 Contact

**Tharun Teja Pole**
📧 poletharunteja@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/tharuntejapole) | [GitHub](https://github.com/tharuntejapole)
