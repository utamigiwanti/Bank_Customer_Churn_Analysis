# 🏛️ **Bank Customer Churn Analysis & Prediction**

<img width="853" height="479" alt="dashboard-2" src="https://github.com/user-attachments/assets/df017097-cddf-472a-88ef-5f0f79c9460e" />


## 📌 Project Overview

Customer retention is one of the most important challenges in the banking industry. Losing existing customers is significantly more expensive than acquiring new ones, making churn analysis a critical business objective.

This project performs an end-to-end data analysis and machine learning workflow to identify the factors influencing customer churn and to build a predictive model that can help banks proactively retain customers.

The project includes:

- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Feature Engineering
- Machine Learning Classification
- Model Evaluation
- Business Insights & Recommendations

---

## 🎯 Business Questions

This project aims to answer the following business questions:

1. Which customer characteristics are most strongly associated with churn?

2. How do customer demographics, financial status, and banking behavior influence customer retention?

3. Can machine learning accurately predict customers who are likely to leave the bank?

---

## 📊 Dataset

Source: Kaggle Bank Customer Churn Dataset
https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers/data

The dataset contains information about bank customers, including:

- Customer demographics
- Credit score
- Geography
- Gender
- Age
- Tenure
- Account balance
- Number of products
- Credit card ownership
- Active membership
- Estimated salary
- Churn status (Exited)

---

## 🛠 Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SQL
- Google Colab / Kaggle Notebook
- Google Looker Studio

---

## 📂 Project Workflow

1. Data Understanding

- Load dataset
- Inspect data structure
- Check data types
- Explore missing values
- Remove unnecessary columns

2. Exploratory Data Analysis

Performed univariate, bivariate, and multivariate analyses to understand customer behavior.

Examples include:

- Churn distribution
- Age distribution
- Credit score analysis
- Balance analysis
- Geography comparison
- Gender comparison
- Active member analysis
- Number of products
- Correlation heatmap

---

3. Data Preprocessing

- Label Encoding
- Train-Test Split
- Feature Scaling

---

4. Machine Learning

Models evaluated:

- Logistic Regression
- Random Forest

Evaluation metrics:

- Accuracy
- Precision
- ROC-AUC Score

Random Forest achieved the best overall performance and was selected as the final model due to its strong predictive capability and balanced performance across evaluation metrics. Random Forest is widely recognized as an effective algorithm for structured tabular data because it captures non-linear relationships while reducing overfitting through ensemble learning.

---

## 📈 Key Insights

Some important findings include:

- Older customers tend to have a higher churn rate.
- Active members are significantly less likely to leave the bank.
- Geography influences customer churn patterns.
- Customers with fewer banking products are generally more likely to churn.
- Account balance alone is not always a reliable indicator of customer retention.

---

## 💼 Business Recommendations

Based on the analysis, the bank should consider:

- Developing retention programs for high-risk customer segments.
- Increasing customer engagement through personalized offers.
- Encouraging inactive customers to become active users.
- Promoting additional banking products to improve customer loyalty.
- Deploying the predictive model as an early warning system to identify customers with high churn risk before they leave.

---
## 📊 Interactive Dashboard
While Python and SQLite provide powerful analytical capabilities, business stakeholders often require insights in a more intuitive and interactive format.

To bridge this gap, the results of this analysis were transformed into an interactive dashboard using Google Looker Studio.

https://datastudio.google.com/reporting/263c4e0d-1a11-47e2-ad45-31b48da50aec

The dashboard enables users to monitor customer churn, identify high-risk customer segments, and explore key performance indicators through dynamic filters and visualizations.

### 📷 Dashboard Preview
<img width="854" height="480" alt="dashboard" src="https://github.com/user-attachments/assets/b36e091b-0d7d-4155-80a2-9e2dbb9e8a20" />


---

## 📁 Repository Structure
```text
Bank-Customer-Churn-Analysis/
│
├── data/
│   └── Churn.csv
│   └── Churn_engineered.csv
│
├── notebook/
│   ├──  01_data_cleaning.ipynb
│   ├──  02_EDA_SQL.ipynb
│   ├──  03_featute_engineering.ipynb
│   ├──  04_modeling.ipynb
│   └──  05_data_visualisation.ipynb
│
├── images/
│   ├── dashboard.jpg/
│   └── dashboard-2.jpg/
│
├── README.md
│
└── LICENSE
```
---

## 🚀 Project Outcomes

This project demonstrates practical skills in:

- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Feature Engineering
- Machine Learning Classification
- Model Evaluation
- Business Interpretation
- Data Storytelling

---

## 📚 Learning Objectives

Through this project, I strengthened my understanding of:

- End-to-end machine learning workflows
- Customer churn analysis
- Banking analytics
- Predictive modeling
- Translating analytical results into actionable business recommendations

---

## 👤 Author

Giwanti Utami

Aspiring Healthcare & Data Analyst passionate about solving business problems through data analytics, machine learning, and data visualization.

- Kaggle: https://www.kaggle.com/giwantiutami
- GitHub: https://github.com/utamigiwanti
