# 📊 Customer Shopping Behaviour Analysis
### End-to-End Data Analytics Project | Python • PostgreSQL • Power BI

---

## 1. Project Overview

This project presents an end-to-end data analytics solution using retail customer transaction data to uncover meaningful business insights and understand customer shopping behavior.

The analysis covers **3,900 customer transactions**, focusing on purchasing patterns, customer demographics, product preferences, discount dependency, shipping methods, customer loyalty, and subscription behavior.

Using Python for data cleaning and exploratory data analysis (EDA), PostgreSQL for business-oriented SQL analysis, and Power BI for interactive data visualization, this project transforms raw transactional data into actionable insights.

**Project Objectives:**
- Analyze customer purchasing behaviour and spending patterns.
- Identify trends across customer demographics and product categories.
- Evaluate the impact of discounts and subscription programs.
- Understand customer loyalty and repeat purchasing behavior.
- Develop an interactive dashboard to monitor key business metrics.
- Provide data-driven recommendations to support business decisions.

---

## 2. Dataset Description

The project uses a retail customer shopping behavior dataset containing transaction-level information.

| Attribute | Details |
|---|---|
| Dataset Name | Customer Shopping Behaviour Dataset |
| File Name | `customer_shopping_behaviour.csv` |
| Data Source | Retail Transaction Dataset |
| File Format | CSV |
| Total Records | 3,900 |
| Original Columns | 18 |
| Final Columns | 19 before removing redundant fields |
| Data Domain | Retail & Customer Analytics |

### Key Dataset Features

The dataset contains information across the following categories:

**Customer Demographics**
- Customer ID
- Age
- Gender
- Location
- Subscription Status
- Age Group (Engineered Feature)

**Transaction Details**
- Item Purchased
- Category
- Purchase Amount
- Season
- Size
- Color

**Customer Behavior & Fulfillment**
- Discount Applied
- Previous Purchases
- Payment Method
- Frequency of Purchases
- Purchase Frequency Days (Engineered Feature)
- Review Rating
- Shipping Type

### Data Quality Observations

During the initial inspection:
- Identified 37 missing values in the `review_rating` column.
- Examined data types, duplicate records, and inconsistent column names.
- Identified redundant discount-related information.
- Prepared the dataset for further analysis through cleaning and feature engineering.

### Dataset Preparation

Two versions of the dataset are maintained:

- **Raw Dataset:** Original source data preserved without modifications.
- **Cleaned Dataset:** Processed data with missing values handled, column names standardized, additional analytical features created, and redundant columns removed.

---

## 3. Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data processing, cleaning, and feature engineering |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive Python development |
| PostgreSQL | Relational database management and analysis |
| SQLAlchemy | Database connectivity and data ingestion |
| Psycopg2 | PostgreSQL database connection |
| SQL | Business analysis and analytical querying |
| Microsoft Excel | Data validation and supplementary analysis |
| Power BI | Interactive dashboard development |
| Gamma | Presentation development |
| Git & GitHub | Version control and project documentation |

---

## 4. Project Workflow

The project follows a structured analytical workflow, starting with raw data ingestion and ending with business insights and reporting.

### Step 1: Data Loading & Initial Inspection

- Imported the CSV dataset into Python using Pandas.
- Examined dataset dimensions and column information.
- Inspected data types and statistical summaries.
- Identified missing values and potential data quality issues.

**Key Functions Used:**
- `pd.read_csv()`
- `df.head()`
- `df.info()`
- `df.describe()`
- `df.isnull().sum()`

### Step 2: Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the characteristics and distribution of customer shopping data.

- Analyzed customer demographics.
- Examined product category distributions.
- Explored purchase amount distributions.
- Evaluated customer purchasing frequency.
- Analyzed discount usage and subscription patterns.
- Investigated relationships between customer attributes and purchasing behavior.

**Libraries:** Pandas, NumPy, Matplotlib, and Seaborn.

### Step 3: Data Cleaning & Feature Engineering

Applied data preprocessing techniques to improve data quality and prepare the dataset for analysis.

**Data Cleaning:**
- Handled 37 missing values in `review_rating` using category-wise median imputation.
- Standardized column names using `snake_case`.
- Renamed `purchase_amount_(usd)` to `purchase_amount_`.
- Checked for duplicate records.
- Verified the relationship between `discount_applied` and `promo_code_used`.
- Removed the redundant `promo_code_used` column.

**Feature Engineering:**

Created additional features to support deeper analysis:

1. **Age Group:** Categorized customers into Young Adult, Adult, Middle-aged, and Senior groups using quartile-based binning with `pd.qcut()`.

2. **Purchase Frequency Days:** Converted purchase frequency categories into numerical day intervals to support behavioral analysis.

The cleaned dataset was exported for database ingestion and further analysis.

### Step 4: PostgreSQL Database Integration & SQL Analysis

Integrated the cleaned dataset into PostgreSQL using SQLAlchemy and Psycopg2.

- Created and configured the PostgreSQL database.
- Established a Python-to-PostgreSQL connection.
- Loaded the processed dataset into the `customer` table.
- Executed SQL queries to answer business questions.
- Applied aggregation, filtering, joins, CTEs, and window functions.

**Business Questions Explored:**

1. What is the revenue contribution by gender?
2. How many discounted transactions generated purchases above or equal to the average purchase amount?
3. Which products received the highest customer ratings?
4. How does average spending differ across shipping methods?
5. How do subscription and non-subscription customers compare in revenue and average spending?
6. Which product categories have the highest discount dependency?
7. How can customers be classified based on their purchasing history?
8. What are the top three highest-rated products within each category?
9. What is the relationship between repeat purchases and subscription status?
10. Which age groups contribute the most revenue?

**SQL Concepts Applied:**
- Aggregate Functions
- GROUP BY and HAVING
- CASE Statements
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Ranking Functions
- Conditional Filtering

### Step 5: Microsoft Excel Analysis

Used Excel as a supporting tool for data validation and additional analytical review.

- Reviewed processed data.
- Performed spot checks against SQL results.
- Used filtering and sorting for exploratory analysis.
- Validated selected analytical calculations.

### Step 6: Power BI Dashboard Development

Developed an interactive Power BI dashboard to present key customer shopping metrics and business insights.

**Dashboard Components:**

- KPI Cards:
  - Total Customers
  - Average Purchase Amount
  - Average Review Rating

- Customer Subscription Analysis:
  - Subscription vs. Non-Subscription distribution.

- Category Analysis:
  - Revenue and sales distribution by product category.

- Demographic Analysis:
  - Revenue contribution by age group.

- Interactive Slicers:
  - Subscription Status
  - Gender
  - Category
  - Shipping Type

The dashboard enables users to explore customer behavior through interactive filters and visual comparisons.

### Step 7: Analytical Report

Prepared a structured PDF report documenting the complete analytical process.

The report includes:
- Project overview and objectives.
- Dataset description.
- Data quality assessment.
- Data cleaning and feature engineering methodology.
- Exploratory data analysis.
- SQL business analysis.
- Dashboard findings.
- Key insights and recommendations.
- Final conclusion.

### Step 8: Presentation Development Using Gamma

Created a professional presentation using Gamma to communicate the project findings effectively.

The presentation highlights:
- Business problem and project objectives.
- Dataset overview.
- Tools and technologies.
- Analytical methodology.
- SQL analysis and findings.
- Power BI dashboard.
- Key business insights.
- Recommendations and conclusion.

---

## 5. Power BI Dashboard

The interactive Power BI dashboard provides a consolidated view of customer shopping behavior and retail performance.

### Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customer Transactions | 3,900 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |
| Subscription Rate | 27% |
| Non-Subscription Rate | 73% |

### Dashboard Highlights

- Clothing represents the leading product category in both revenue and transaction volume.
- Non-subscribers account for the majority of transactions.
- Customer purchasing patterns can be explored through demographic and fulfillment filters.
- Interactive slicers allow users to analyze specific customer segments and product categories.

### Dashboard Preview

![Customer Shopping Behavior Dashboard](Dashboard/Images/dashboard.png)

**Power BI File:** `Dashboard/customer_behavior_dashboard.pbix`

---

## 6. Key Results & Business Insights

The SQL analysis and Power BI dashboard revealed several important findings.

### 1. Revenue Contribution by Gender

| Gender | Revenue |
|---|---:|
| Male | $157,890 |
| Female | $75,191 |

Male customers contributed a higher share of total revenue in the analyzed dataset.

### 2. Discount Effectiveness

- Identified **839 discounted transactions** with purchase amounts equal to or above the overall average.
- This indicates that discount usage and higher-value purchases can coexist.

### 3. Highest-Rated Products

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

Gloves received the highest average customer rating among the listed products.

### 4. Shipping Method Analysis

| Shipping Type | Average Purchase Amount |
|---|---:|
| Express | $60.48 |
| Standard | $58.46 |

Express shipping customers recorded a slightly higher average purchase amount.

### 5. Subscription Analysis

| Customer Type | Customers | Revenue | Average Purchase |
|---|---:|---:|---:|
| Non-Subscribers | 2,847 | $170,436 | $59.87 |
| Subscribers | 1,053 | $62,645 | $59.49 |

Non-subscribers contributed the majority of revenue and customer transactions.

This suggests an opportunity to investigate subscription conversion strategies and understand what additional benefits could encourage customers to subscribe.

### 6. Discount Dependency by Product

Products with the highest discount application rates:

| Product | Discount Rate |
|---|---:|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

These categories may require further investigation to understand their reliance on promotional pricing.

### 7. Customer Segmentation

| Customer Segment | Customers |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

The majority of customers fall into the Loyal segment, highlighting the importance of customer retention strategies.

### 8. Revenue Contribution by Age Group

| Age Group | Revenue |
|---|---:|
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Young Adult customers generated the highest revenue among the analyzed age groups.

### Business Recommendations

Based on the findings, the following opportunities can be explored:

- Develop targeted subscription campaigns to improve subscription adoption.
- Evaluate discount strategies for products with high promotional dependency.
- Maintain customer loyalty through personalized retention programs.
- Explore opportunities to increase average purchase value across customer segments.
- Investigate product preferences across different age groups.
- Evaluate premium shipping options and their relationship with purchasing behavior.

---

## 7. Project Folder Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
│   ├── raw/
│   │   └── customer_shopping_behaviour.csv
│   │
│   └── cleaned/
│       └── cleaned_customer_shopping_behaviour.csv
│
├── Python/
│   └── customer_shopping_behaviour.ipynb
│
├── SQL/
│   └── Customer_behaviour.sql
│
├── Dashboard/
│   ├── customer_behavior_dashboard.pbix
│   │
│   └── Images/
│       └── dashboard.png
│
├── Reports/
│   └── customer_shopping_behavior_report.pdf
│
├── Presentation/
│   └── customer_shopping_behavior_presentation.pdf
│
├── README.md
│
└── requirements.txt
```

---

## 8. How to Run the Project

Follow the steps below to reproduce the analysis.

### Prerequisites

Ensure the following tools are installed:

- Python 3.x
- Jupyter Notebook
- PostgreSQL
- pgAdmin (optional)
- Microsoft Power BI Desktop
- Microsoft Excel

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Customer-Shopping-Behavior-Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Customer-Shopping-Behavior-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Load the Dataset

Place the original CSV file inside:

```text
Dataset/raw/customer_shopping_behaviour.csv
```

### Step 5: Execute the Python Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook:

```text
Python/customer_shopping_behaviour.ipynb
```

Execute the cells to perform:
- Data loading.
- Exploratory data analysis.
- Data cleaning.
- Feature engineering.
- PostgreSQL data ingestion.

### Step 6: Configure PostgreSQL

- Create a PostgreSQL database named `customer_behaviour`.
- Update the database connection credentials in the Python notebook.
- Execute the notebook's database loading section.
- Verify the imported `customer` table.

### Step 7: Execute SQL Analysis

Open the SQL script:

```text
SQL/Customer_behaviour.sql
```

Execute the queries using pgAdmin or PostgreSQL Query Tool to reproduce the business analysis.

### Step 8: Open the Power BI Dashboard

Open:

```text
Dashboard/customer_behavior_dashboard.pbix
```

Refresh the data connection if required to explore the interactive dashboard.

### Step 9: Review Project Deliverables

Explore the following directories:

- `Dashboard/` – Power BI dashboard.
- `Reports/` – Final analytical report.
- `Presentation/` – Project presentation.

---

## 9. Project Deliverables

| Deliverable | Description |
|---|---|
| Raw Dataset | Original retail transaction data |
| Cleaned Dataset | Processed and analysis-ready data |
| Python Notebook | EDA, data cleaning, and feature engineering |
| SQL Script | PostgreSQL business analysis queries |
| Excel Workbook | Supporting validation and analysis |
| Power BI Dashboard | Interactive analytical dashboard |
| PDF Report | Detailed project documentation |
| Gamma Presentation | Executive-style project presentation |

---

## 10. Conclusion

The Customer Shopping Behavior Analysis project demonstrates a practical end-to-end data analytics workflow, covering data ingestion, exploratory analysis, data cleaning, feature engineering, SQL-based business analysis, and interactive dashboard development.

By combining Python, PostgreSQL, and Power BI, the project converts raw retail transaction data into meaningful business insights.

The findings provide a better understanding of customer purchasing behavior, product performance, discount utilization, shipping preferences, and subscription patterns.

This project highlights the practical application of data analytics tools and techniques to solve business problems, identify trends, and support data-driven decision-making.

---

## 11. Author

**Mathan Prabhu K**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

- **GitHub:** https://github.com/Mathanprabhu
- **LinkedIn:**https://www.linkedin.com/in/mathanprabhu1/

---

⭐ If you find this project useful, consider giving this repository a star!
