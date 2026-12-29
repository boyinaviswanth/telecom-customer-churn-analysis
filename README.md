# Telco Customer Churn & Retention Analysis

An exploratory data analysis project using Python to understand customer churn patterns, identify high-risk customer segments, and uncover factors associated with customer retention.

The analysis covers **7,043 customers** and identifies an overall churn rate of **26.54%**. Month-to-month customers have a substantially higher churn rate of **42.71%**, making contract type an important area for retention analysis. The project combines data cleaning, exploratory analysis, statistical testing, customer segmentation, and business recommendations to translate findings into actionable insights.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [How to Run](#how-to-run)
- [Repository Structure](#repository-structure)
- [Limitations](#limitations)
- [Next Steps](#next-steps)
- [Business Insights and Recommendations](#business-insights-and-recommendations)
- [Author](#author)

---

## Business Problem

Customer churn directly affects a telecommunications company's recurring revenue and customer base. Understanding which customers are more likely to leave, and what characteristics are associated with churn, can help businesses prioritise retention initiatives.

The objective of this project is to explore customer-level data, understand differences between churned and retained customers, identify important churn patterns, and provide evidence-based recommendations to support customer retention strategies.

This project focuses on **descriptive and diagnostic analysis**. It does not develop or deploy a predictive churn model.

## Business Questions

The analysis explores the following business questions:

1. What is the overall customer churn and retention rate?
2. How does churn vary across contract types and payment methods?
3. Which internet service categories show higher churn?
4. How is customer tenure associated with churn?
5. Are demographic characteristics associated with customer churn?
6. How does the adoption of additional services relate to retention?
7. Which customer segments combine high monthly charges with high churn?
8. How much monthly recurring revenue is associated with churned customers?
9. Which customer groups should be prioritised for retention initiatives?

## Dataset

The project uses the Telco Customer Churn dataset.

| Attribute | Description |
|---|---|
| Total records | 7,043 customers |
| Original columns | 21 attributes |
| Target variable | Churn |
| Data type | Customer-level tabular data |
| Analysis level | Descriptive and diagnostic EDA |

The dataset includes customer demographics, account information, subscribed services, contract details, payment methods, tenure, monthly charges, total charges, and churn status.

Data preparation also introduced derived features, including churn flags, new-customer indicators, and additional analytical features used for segmentation.

**Dataset file:** `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`

**Dataset source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The original dataset source and its usage or redistribution terms should be checked before publishing or reusing the raw dataset.

## Methodology

The project follows five main analytical steps:

### 1. Data Cleaning and Validation

- Inspected the dataset structure, data types, missing values, and duplicate records.
- Converted `TotalCharges` into a numeric data type.
- Handled 11 blank `TotalCharges` values by replacing them with zero after validation against zero-tenure customers.
- Standardised selected categorical values and validated customer identifiers.
- Exported the cleaned dataset for further analysis.

### 2. KPI Development

- Calculated total customers, churned customers, retained customers, churn rate, and retention rate.
- Analysed aggregate monthly charges (used as an MRR measure in this analysis) and churned-customer monthly charges.
- Examined average monthly charges across churned and retained customers.

### 3. Exploratory Data Analysis

- Performed univariate, bivariate, and multivariate analysis.
- Compared churn across contract types, payment methods, internet services, demographics, tenure groups, and additional services.
- Examined customer value segments and revenue distribution.

### 4. Statistical Analysis

- Applied chi-square tests to examine associations between categorical variables and churn.
- Used Cramér's V to assess association strength.
- Applied numerical comparison tests, including Welch's t-test and the Mann–Whitney U test.
- Used Spearman correlation to examine the relationship between tenure and churn.

### 5. Customer Segmentation and Profiling

- Grouped customers by tenure and monthly charges.
- Identified high-spend and low-spend customer segments across new and established customers.
- Analysed segment-level churn rates and revenue contribution.
- Developed business insights and prioritised retention recommendations.

## Key Findings

### 1. Overall Customer Churn

- Total customers: **7,043**
- Churned customers: **1,869**
- Retained customers: **5,174**
- Overall churn rate: **26.54%**
- Retention rate: **73.46%**

![Customer Churn Distribution](visuals/V1_customer_churn_distribution.png)

### 2. Contract Type and Churn

Month-to-month customers recorded a churn rate of **42.71%**, compared with **11.27%** for one-year contracts and **2.83%** for two-year contracts.

Month-to-month customers accounted for approximately **88.6% of all churned customers**.

![Churn Rate by Contract Type](visuals/V5_churn_rate_by_contract.png)

### 3. Payment Method and Churn

Customers using electronic checks recorded the highest churn rate at **45.29%**. The churn rate was notably lower among customers using automatic bank transfers (**16.71%**) and automatic credit card payments (**15.24%**).

Electronic-check customers accounted for approximately **57.3% of all churned customers**.

![Churn Rate by Payment Method](visuals/V6_churn_rate_by_payment_method.png)

### 4. Customer Value Segments

The high-spend, new-customer segment recorded a churn rate of **58.44%**. This segment accounted for approximately **45.2% of all churned customers**, highlighting the importance of early retention among higher-value customers.

![Churn Rate by Customer Value Segment](visuals/V16_churn_rate_by_value_segment.png)

*Note: These findings indicate observed associations within the dataset. They should not be interpreted as proof of causation.*

## How to Run

### Prerequisites

- Python 3.x
- JupyterLab
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/boyinaviswanth/telecom-customer-churn-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd telecom-customer-churn-analysis
```

### 3. Create and Activate a Virtual Environment

```bash
python -m venv venv
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch JupyterLab

Navigate to the notebook directory:

```bash
cd Notebook
```

Launch JupyterLab:

```bash
jupyter lab
```

### 6. Open and Run the Notebook

Open `01_Business_Understanding_and_Dataset_Validation.ipynb` and execute the cells in their existing order, starting with data loading and preparation.

The notebook uses the raw dataset from the main `data` folder and exports the cleaned dataset to `data/processed/`.

**Path configuration:** The notebook's visualisation output path should point to the repository's `visuals` folder. Update any machine-specific absolute paths before running the notebook on another computer.

## Repository Structure

```text
telecom-customer-churn-analysis/
│
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── processed/
│       └── telco_churn_clean.csv
│
├── Notebook/
│   └── 01_Business_Understanding_and_Dataset_Validation.ipynb
│
├── visuals/
│   ├── V1_customer_churn_distribution.png
│   ├── V2_categorical_distributions.png
│   ├── V3_numeric_distributions.png
│   ├── ...
│   └── V18_pairplot_customer_churn.png
│
├── reports/
│   └── Business_Insights_and_Recommendations.docx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Limitations

The findings should be interpreted within the limitations of the available dataset:

- **No time-based information:** Signup and churn dates are unavailable, preventing calendar trend, seasonality, and true acquisition cohort analysis.
- **Limited customer context:** Churn reasons, complaints, support tickets, customer satisfaction, service usage, network quality, and competitor information are not provided.
- **Revenue is not profit:** Cost and margin information is unavailable. Monthly charges represent revenue-related values, not profit.
- **Observational data:** The analysis identifies associations and patterns, not causal relationships.
- **Potential reverse causation:** Some service attributes may reflect a customer's status at data extraction or departure, so their relationship with churn must be interpreted carefully.
- **Unspecified currency and units:** The dataset does not clearly identify the currency or exact measurement units for charge-related fields.
- **Overlapping analytical groups:** Customer segments and analytical breakdowns may overlap. Their customer counts, revenue values, and scenario estimates should not be added together.
- **No predictive modelling:** This is a descriptive and diagnostic analysis, not a validated model for predicting which individual customer will churn.

## Next Steps

Potential extensions to this analysis include:

- Obtain time-stamped customer records to support cohort and retention-period analysis.
- Incorporate churn reasons, customer feedback, support interactions, and service usage information.
- Add cost and margin data to assess customer profitability rather than revenue alone.
- Validate proposed retention initiatives through controlled experiments or measurable business outcomes.
- Explore predictive churn modelling as a separate future project when suitable historical and time-based data is available.

## Business Insights and Recommendations

The project includes a separate business insights and recommendations report containing:

- Evidence levels for the identified findings.
- Explanation of what each finding indicates.
- Business significance of the findings.
- Recommended business actions.
- Expected business outcomes.
- Prioritised retention initiatives and analytical limitations.

**Report:** `reports/Business_Insights_and_Recommendations.docx`

---

## Author

**Viswanth Boyina**

- GitHub: [boyinaviswanth](https://github.com/boyinaviswanth)
- LinkedIn: [Viswanth Boyina](https://www.linkedin.com/in/boyinaviswanth)