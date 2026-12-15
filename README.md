# indian_vehicle_loan_credit-risk
End-to-end Indian vehicle loan credit risk analytics using SQL, Python, statistical evaluation, rule-based risk scoring and Power BI.

# Indian Vehicle Loan Credit Risk Analytics

## Project Overview

An end-to-end credit risk analytics project focused on understanding borrower characteristics, evaluating vehicle loan default risk, and developing a rule-based credit risk scoring framework using historical Indian lending data.

The project combines data quality assessment, exploratory data analysis, statistical evaluation, SQL-based analytics, and interactive business intelligence reporting.

## Business Objectives

- Analyse the characteristics of the vehicle loan portfolio.
- Identify borrower characteristics associated with higher default rates.
- Evaluate the relationship between loan-to-value ratio and default risk.
- Analyse credit bureau scores and credit history.
- Develop a rule-based credit risk scoring framework.
- Evaluate classification performance using observed default outcomes.
- Generate actionable insights to support lending risk assessment.

## Dataset

- Source: L&T Financial Services Vehicle Loan Default Prediction
- Geography: India
- Industry: Non-Banking Financial Company (NBFC)
- Expected records: 233,154
- Expected original columns: 41
- Target variable: loan_default
- Target outcome: First-EMI default
- Currency: INR

[Dataset Source - Kaggle](https://www.kaggle.com/datasets/mamtadhaker/lt-vehicle-loan-default-prediction)

Dataset dimensions will be verified during initial inspection.

## Technology Stack

| Technology | Application |
|---|---|
| MySQL | Database management and analytical queries |
| Python | Data processing and statistical evaluation |
| Pandas | Data cleaning and feature engineering |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Power BI | Interactive dashboards |
| DAX | Business intelligence calculations |
| PyCharm | Python development environment |
| Jupyter Notebook | Interactive data analysis within PyCharm |
| GitHub | Version control and documentation |

## Analytical Methodology

1. Data understanding and business context
2. Data quality assessment and cleaning
3. Exploratory data analysis
4. Credit risk feature engineering
5. Rule-based risk scoring
6. Statistical performance evaluation
7. Business intelligence reporting
8. Documentation and business recommendations

## Proposed Credit Risk Indicators

- High loan-to-value ratio
- Low credit bureau score
- Existing overdue credit accounts
- Recent credit delinquency
- Short credit history
- Excessive credit enquiries

Indicator thresholds and weights will be determined using the development dataset.

## Statistical Evaluation

- Confusion matrix
- Accuracy
- Precision
- Recall
- F1 score
- Specificity
- ROC-AUC
- Threshold sensitivity
- Class imbalance analysis

## Power BI Dashboards

### Loan Portfolio Overview

Portfolio composition, loan disbursement, borrower segmentation and observed default trends.

### Credit Risk Analytics

Risk indicators, credit bureau analysis, risk classification and scoring framework performance.

## Repository Structure

```text
indian_vehicle_loan_credit-risk/
├── data/
│   ├── raw/
│   └── processed/
├── sql/
├── python/
├── powerbi/
├── docs/
├── images/
├── .gitignore
└── README.md
```

## Analytical Limitations

- First-EMI default is not equivalent to lifetime loan default or NPA classification.
- Historical lending data may not represent current lending conditions.
- Identified risk relationships do not establish causation.
- Rule-based risk scores are not calibrated default probabilities.
- The framework is intended for analytical and educational purposes, not production lending decisions.

## Data Availability

The original dataset is available through the linked Kaggle source. Raw and processed datasets are excluded from this repository pending verification of redistribution permissions.

## Project Status

Under development.
