# 📊 Customer Churn Analysis using Exploratory Data Analysis (EDA)

## 📌 Project Overview

Customer churn is one of the major challenges faced by subscription-based businesses, especially in the telecommunications industry. This project performs Exploratory Data Analysis (EDA) on the Telco Customer Churn dataset to identify the key factors influencing customer churn and generate actionable business insights.

The project follows a complete data analysis workflow, including data cleaning, preprocessing, statistical analysis, visualization, and business recommendations.

---

## 🎯 Objectives

- Clean and preprocess the customer churn dataset.
- Perform descriptive statistical analysis.
- Explore customer behavior using visualizations.
- Identify the major factors contributing to customer churn.
- Generate actionable business insights.
- Provide business recommendations to improve customer retention.

---

## 📂 Dataset Information

- **Dataset:** Telco Customer Churn Dataset
- **Records:** 7,032 (after data cleaning)
- **Features:** 21
- **Target Variable:** Churn

The dataset contains information related to customer demographics, subscription details, internet services, billing information, contract type, payment methods, tenure, and churn status.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

---

## 📁 Project Structure

```text
Customer-Churn-Analysis-EDA/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── images/
│   ├── churn_distribution.png
│   ├── contract_vs_churn.png
│   ├── tenure_vs_churn.png
│   ├── monthly_charges_vs_churn.png
│   ├── internet_service_vs_churn.png
│   ├── tech_support_vs_churn.png
│   ├── online_security_vs_churn.png
│   ├── payment_method_vs_churn.png
│   └── correlation_heatmap.png
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🔄 Project Workflow

```
Business Problem
        │
        ▼
Data Collection
        │
        ▼
Data Cleaning & Preprocessing
        │
        ▼
Descriptive Statistics
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Business Insights
        │
        ▼
Business Recommendations
        │
        ▼
Conclusion
```

---

## 📊 Exploratory Data Analysis Performed

- Customer Churn Distribution
- Contract Type vs Customer Churn
- Customer Tenure vs Customer Churn
- Monthly Charges vs Customer Churn
- Internet Service vs Customer Churn
- Technical Support vs Customer Churn
- Online Security vs Customer Churn
- Payment Method vs Customer Churn
- Correlation Analysis

---

## 📈 Key Findings

- Approximately **26.58%** of customers have churned.
- Customers with **Month-to-Month contracts** have the highest churn rate.
- Customers with **shorter tenure** are more likely to leave the company.
- Customers paying **higher monthly charges** tend to churn more frequently.
- **Fiber Optic** customers experience the highest churn.
- Customers using **Technical Support** and **Online Security** services have significantly lower churn rates.
- Customers using **Electronic Check** have the highest churn among all payment methods.
- Customer **Tenure** and **Total Charges** show a strong positive correlation.

---

## 💡 Business Recommendations

Based on the analysis, the following recommendations are proposed:

- Encourage customers to switch to long-term contracts.
- Improve customer onboarding during the early months of subscription.
- Review pricing strategies for high-paying customers.
- Improve Fiber Optic service quality and customer support.
- Promote Technical Support and Online Security services.
- Encourage customers to adopt automatic payment methods.

---

## 📷 Sample Visualizations

### Customer Churn Distribution

![Customer Churn Distribution](images/churn_distribution.png)

### Contract Type vs Customer Churn

![Contract Type](images/contract_vs_churn.png)

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

---

## 🚀 Future Improvements

- Build a Customer Churn Prediction Machine Learning model.
- Deploy an interactive dashboard using Streamlit.
- Create a Power BI dashboard for business stakeholders.

---

## 👩‍💻 Author

**Ramya**

Artificial Intelligence & Data Science Student

Passionate about Data Analytics, Machine Learning, and solving real-world business problems through data.