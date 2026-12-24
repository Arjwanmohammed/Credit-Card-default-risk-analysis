 # Credit Card Default Risk Analysis
### An End-to-End Data Analytics & Machine Learning Project
An individual academic project integrating Data Analytics, Machine Learning, and Business Intelligence to analyze credit card default risk and identify patterns associated with customer repayment behavior.

---

## Project Overview
Credit card default is a significant financial risk for banking institutions. Understanding customer repayment behavior and identifying potential defaulters can support better risk assessment and data-driven decision-making.
This project analyzes 30,000 customer records to investigate default patterns, explore relationships between customer characteristics and repayment behavior, and develop machine learning classification models to predict potential credit card defaults.
The project was independently developed as an integrated academic project combining two courses: **Data Analysis & Visualization** and **Applied Machine Learning** at the University of Jeddah.

## Project Objectives
- Analyze customer repayment behavior and identify default patterns.
- Explore relationships between demographic characteristics, credit limits, and repayment history.
- Perform data preprocessing and feature engineering.
- Develop and compare machine learning classification models.
- Evaluate model performance using multiple classification metrics.
- Build an interactive Power BI dashboard to communicate analytical findings.

## Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset:** Default of Credit Card Clients
- **Records:** 30,000
- **Features:** 23 original explanatory variables, in addition to the target variable.

The dataset includes demographic information, credit limits, repayment status, bill statements, and previous payment amounts.

## Project Workflow
### 1. Data Analysis & Preparation

- Data inspection and quality assessment.
- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Statistical analysis and feature relationships.
- Feature engineering and data transformation.

### 2. Machine Learning
Three classification algorithms were developed and compared:

- Logistic Regression
- Decision Tree
- Random Forest

Model development included:
- Stratified Train-Test Split.
- Data preprocessing and feature encoding.
- Cross-validation.
- Hyperparameter optimization using GridSearchCV.
- Model evaluation and comparison.

### 3. Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

**Key Result:**
The Decision Tree model achieved **67.29% Recall** for the default class on the held-out test set, making it the selected model when prioritizing the detection of potential defaulters.

## Power BI Dashboard
An interactive two-page Power BI dashboard was developed to visualize customer risk patterns, repayment behavior, and key analytical findings.
The dashboard supports interactive exploration of the dataset and helps communicate insights for data-driven decision-making.

## Tools & Technologies
| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Business Intelligence | Power BI |
| Development | Jupyter Notebook |
| Data Storage | Excel |

## Repository Structure
```text
Credit-Card-default-risk-analysis/
│
├── data/
│   ├── Original Dataset
│   ├── Cleaned Dataset
│   └── README.md
│
├── notebooks/
│   ├── Jupyter Notebook
│   └── README.md
│
├── reports/
│   ├── Data Analysis Report
│   ├── Machine Learning Report
│   └── README.md
│
├── dashboard/
│   ├── Power BI Dashboard
│   └── README.md
│
├── requirements.txt
└── README.md
```

## Project Reports
Detailed documentation is available in the following directories:
- [Data Analysis & Machine Learning Reports](reports/)
- [Jupyter Notebook](notebooks/)
- [Power BI Dashboard](dashboard/)
- [Datasets](data/)

## Key Takeaways
This project provided practical experience in executing an end-to-end data analytics and machine learning workflow, from raw data preparation and exploratory analysis to predictive modeling, performance evaluation, and interactive business intelligence reporting.
It also strengthened the understanding of classification metrics and the importance of selecting models based on the business objective rather than relying solely on overall accuracy.

---

**Project Type:** Individual Academic Project  
**Institution:** University of Jeddah  
**Academic Courses:** Data Analysis & Visualization | Applied Machine Learning
