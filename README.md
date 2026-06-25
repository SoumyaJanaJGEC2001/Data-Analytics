# E-Commerce Sales Analytics & Decision Support

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)
![Focus](https://img.shields.io/badge/Focus-Business%20Analytics-blueviolet)

A business-first analytics project that converts transaction-level e-commerce data into **management-ready insights, product priorities, risk signals, and revenue scenarios**.

The notebook goes beyond exploratory charts. It validates the source data, builds executive KPIs, identifies sales drivers, evaluates product concentration, creates an actionable merchandising matrix, flags unusually high-value orders, and exports analysis-ready tables for dashboards or further reporting.

> **Dataset note:** This is an educational portfolio project based on a Flipkart-style sales dataset. It is not affiliated with, endorsed by, or based on internal data from Flipkart.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Executive Snapshot](#executive-snapshot)
- [Key Findings](#key-findings)
- [Analysis Workflow](#analysis-workflow)
- [Notebook Features](#notebook-features)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Generated Outputs](#generated-outputs)
- [Business Recommendations](#business-recommendations)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

---

## Project Overview

E-commerce teams often have transaction data but still struggle to answer practical questions such as:

- Which categories and products deserve inventory protection?
- Which high-selling products are creating customer-experience risk?
- When does demand peak?
- How concentrated is revenue across the product portfolio?
- Which payment methods contribute the most revenue?
- Which products should be scaled, promoted, improved, or rationalized?
- What would simple improvements in units sold or selling price mean for revenue?

This project answers those questions through a reproducible Jupyter Notebook:

**[`flipkart_sales_business_analytics.ipynb`](flipkart_sales_business_analytics.ipynb)**

The analysis is designed for use by:

- Business analysts
- Category and merchandising managers
- Sales and revenue teams
- E-commerce operations teams
- Customer-experience teams
- BI and reporting teams
- Data analytics portfolio reviewers

---

## Business Questions

The notebook addresses the following decision areas:

1. **Business performance**  
   What are revenue, order volume, units sold, average order value, average selling price, and average rating?

2. **Time performance**  
   Which months and weekdays generate the strongest results?

3. **Category mix**  
   Which product categories lead revenue, units, order volume, and customer ratings?

4. **Product concentration**  
   Is revenue dependent on a small set of products?

5. **Merchandising priorities**  
   Which products should the company protect, promote, improve, or monitor?

6. **Payment behavior**  
   How is revenue distributed across UPI, cards, wallets, COD, and net banking?

7. **Customer experience**  
   Which categories and products show weak rating signals despite meaningful revenue?

8. **Order review**  
   Which unusually high-value orders should be reviewed by operations or risk teams?

9. **Scenario planning**  
   What is the arithmetic revenue impact of increasing units sold, average selling price, or both?

---

## Executive Snapshot

| KPI | Result |
|---|---:|
| Total revenue | **₹75.21 million** |
| Unique orders | **1,000** |
| Units sold | **3,097** |
| Average order value | **₹75,213** |
| Average customer rating | **3.01 / 5** |
| Date coverage | **12 Feb 2024 – 9 Feb 2025** |
| Product categories | **5** |
| Products | **25** |
| Payment methods | **6** |
| Data-quality issues found | **0 critical issues** |

### Data-quality checks completed

- No missing values
- No duplicate rows
- No duplicate order IDs
- No invalid dates
- No non-positive prices or quantities
- No ratings outside the 1–5 range
- No mismatches between recorded sales and `Price × Quantity`

---

## Key Findings

### 1. Electronics leads the category portfolio

**Electronics generated ₹17.31 million**, representing approximately **23.0% of total revenue**.

| Category | Revenue | Revenue Share | Average Rating |
|---|---:|---:|---:|
| Electronics | ₹17.31M | 23.01% | 2.99 |
| Clothing | ₹15.11M | 20.10% | 2.97 |
| Books | ₹14.79M | 19.66% | 3.08 |
| Beauty | ₹14.68M | 19.52% | 2.87 |
| Home & Kitchen | ₹13.33M | 17.72% | 3.14 |

**Business interpretation:** Electronics is the largest revenue contributor, while Home & Kitchen has the strongest average rating. Beauty combines substantial revenue with the weakest category-level rating, making it an important customer-experience review area.

---

### 2. Educational Book is the top-revenue product

The highest-revenue products include:

| Rank | Product | Category | Revenue |
|---:|---|---|---:|
| 1 | Educational Book | Books | ₹4.52M |
| 2 | Laptop | Electronics | ₹4.13M |
| 3 | Table Lamp | Home & Kitchen | ₹3.99M |
| 4 | Headphones | Electronics | ₹3.72M |
| 5 | Jeans | Clothing | ₹3.69M |

---

### 3. Revenue is concentrated

ABC analysis shows:

- **19 Class-A products generate 82.04% of revenue**
- 5 Class-B products generate 15.45%
- 1 Class-C product generates 2.50%

**Business interpretation:** Availability, quality, fulfillment, and service levels for Class-A products should receive the highest protection because performance is concentrated in these products.

---

### 4. July 2024 is the strongest complete month

Among complete calendar months, **July 2024 generated the highest revenue at ₹7.64 million**.

The notebook flags February 2024 and February 2025 as partial months, preventing misleading direct comparisons with full months.

---

### 5. Saturday is the strongest weekday

Saturday generated approximately **₹12.11 million**, or **16.1% of revenue**, making it the highest-revenue weekday in the dataset.

**Business use:** This may inform campaign timing, inventory readiness, staffing, and fulfillment planning. It is an observed pattern, not proof that Saturday itself causes higher sales.

---

### 6. Payment revenue is broadly distributed

Wallet is the largest payment method by revenue, contributing **17.88%**, followed closely by Net Banking and UPI.

No payment method dominates the portfolio, which suggests a relatively balanced observed payment mix.

> Revenue share alone is not enough to determine the best payment method. A production decision should also include gateway fees, payment failures, refunds, settlement delays, fraud, and promotion costs.

---

### 7. Customer-experience risk is material

- Overall rating: **3.01 / 5**
- Orders rated below 3: **46.9%**
- Beauty has the lowest category average rating
- Several high-revenue products have below-median ratings

Products such as **Laptop, Table Lamp, Headphones, Jeans, Jacket, and Sneakers** fall into the notebook's **Fix Experience Urgently** segment.

That segment represents approximately **₹21.57 million**, or **28.68% of total revenue**.

---

### 8. Nine unusually high-value orders were flagged

An IQR-based review rule identified:

- **9 high-value orders**
- **0.9% of all orders**
- Review threshold: approximately **₹233,674**

These records are a review queue, not proof of fraud, error, or abuse.

---

### 9. Transparent revenue scenarios

The notebook includes arithmetic sensitivity scenarios rather than claiming to forecast future performance.

| Scenario | Assumed Uplift | Incremental Revenue | Scenario Revenue |
|---|---:|---:|---:|
| Increase units sold | 5.00% | ₹3.76M | ₹78.97M |
| Increase average selling price | 3.00% | ₹2.26M | ₹77.47M |
| Increase both | 8.15% combined | ₹6.13M | ₹81.34M |

---

## Analysis Workflow

```mermaid
flowchart LR
    A[Raw Sales CSV] --> B[Schema & Quality Validation]
    B --> C[Cleaning & Feature Engineering]
    C --> D[Executive KPI Dashboard]
    D --> E[Time & Weekday Analysis]
    D --> F[Category & Product Analysis]
    D --> G[Payment & Rating Analysis]
    F --> H[Pareto and ABC Classification]
    F --> I[Product Action Matrix]
    G --> J[Experience Risk Signals]
    C --> K[High-Value Order Review]
    H --> L[Business Recommendations]
    I --> L
    J --> L
    K --> L
    L --> M[Dashboard-Ready CSV Exports]
```

---

## Notebook Features

### Data preparation and governance

- Explicit schema validation
- Data-type conversion
- Sales-formula reconciliation
- Duplicate and missing-value checks
- Date-coverage analysis
- Partial-month identification
- Reusable feature engineering

### Executive analytics

- Revenue
- Orders
- Units sold
- Average order value
- Average selling price
- Average customer rating
- Revenue and unit mix

### Time-series analysis

- Monthly sales performance
- Month-over-month change
- Full-month versus partial-month coverage
- Weekday revenue and order patterns

### Portfolio analytics

- Category performance
- Product ranking
- Revenue share
- Pareto concentration
- ABC classification

### Decision-support framework

Products are assigned to one of four business actions:

| Action | Meaning |
|---|---|
| **Protect & Scale** | High revenue and stronger rating; protect stock and service levels |
| **Fix Experience Urgently** | High revenue but weaker rating; prioritize root-cause investigation |
| **Promote / Improve Visibility** | Lower revenue but stronger rating; test placement, bundles, and campaigns |
| **Monitor / Rationalize** | Lower revenue and weaker rating; review assortment and economics |

### Risk and scenario analysis

- IQR-based high-value-order review
- Revenue sensitivity scenarios
- Clear distinction between observed associations and causal conclusions

### Reporting and exports

- Automatically generated executive takeaways
- Management action priorities
- Seven reusable CSV outputs for dashboards and downstream analysis

---

## Dataset

The input file is:

**[`flipkart_sales.csv`](flipkart_sales.csv)**

It contains 1,000 transaction-level order records.

### Data Dictionary

| Column | Type | Description |
|---|---|---|
| `Order ID` | String | Unique identifier for each order |
| `Product Name` | String | Name of the purchased product |
| `Category` | String | Product category |
| `Price (INR)` | Float | Price per unit in Indian Rupees |
| `Quantity Sold` | Integer | Number of units sold |
| `Total Sales (INR)` | Float | Order revenue calculated as price × quantity |
| `Order Date` | Date | Order date in `YYYY-MM-DD` format |
| `Payment Method` | String | Payment method used for the transaction |
| `Customer Rating` | Float | Customer rating from 1.0 to 5.0 |

---

## Repository Structure

```text
.
├── README.md
├── flipkart_sales.csv
├── flipkart_sales_business_analytics.ipynb
└── analytics_outputs/
    ├── category_performance.csv
    ├── cleaned_transactions.csv
    ├── high_value_order_review.csv
    ├── monthly_performance.csv
    ├── payment_performance.csv
    ├── product_performance_actions.csv
    └── scenario_analysis.csv
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

Replace the placeholders with your GitHub repository URL and local folder name.

### 2. Create a virtual environment

#### Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
```

#### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter ipython
```

### 4. Launch Jupyter

```bash
jupyter lab
```

Open:

```text
flipkart_sales_business_analytics.ipynb
```

Then select **Run All Cells**.

### Optional: Execute from the command line

```bash
jupyter nbconvert \
  --to notebook \
  --execute flipkart_sales_business_analytics.ipynb \
  --output flipkart_sales_business_analytics_executed.ipynb
```

The CSV should remain in the same directory as the notebook. The notebook also supports the original `/mnt/data/flipkart_sales.csv` path used during development.

---

## Generated Outputs

Running the notebook creates an `analytics_outputs` directory containing:

| File | Purpose |
|---|---|
| `cleaned_transactions.csv` | Validated and feature-engineered transaction data |
| `monthly_performance.csv` | Monthly KPIs and coverage indicators |
| `category_performance.csv` | Category revenue, units, orders, ratings, and shares |
| `product_performance_actions.csv` | Product KPIs, ABC class, and recommended action |
| `payment_performance.csv` | Payment-method revenue, order mix, AOV, and ratings |
| `high_value_order_review.csv` | Orders exceeding the IQR-based review threshold |
| `scenario_analysis.csv` | Revenue sensitivity scenarios |

These files can be connected to Power BI, Tableau, Looker Studio, Excel, or another reporting layer.

---

## Business Recommendations

### Priority 1 — Fix high-revenue experience risks

Investigate products in **Fix Experience Urgently**, especially those with high revenue and low ratings.

Recommended diagnostic fields:

- Return and refund reasons
- Delivery delays
- Product defects
- Seller performance
- Customer complaints
- Review text
- Warranty claims

### Priority 2 — Protect Class-A availability

Because Class-A products account for approximately 82% of revenue:

- Set stronger replenishment thresholds
- Track stock-out rates
- Prioritize service-level agreements
- Monitor cancellation and return rates
- Protect fulfillment capacity during high-demand periods

### Priority 3 — Promote high-rated underexposed products

For products in **Promote / Improve Visibility**:

- Test homepage and search placement
- Build category bundles
- Run targeted campaigns
- Test cross-sell recommendations
- Compare promotional conversion and contribution margin

### Priority 4 — Review payment economics

Do not select incentives using revenue share alone. Add:

- Gateway cost
- Success and failure rates
- Refund rate
- Fraud and chargeback rate
- Settlement period
- Promotion cost
- Net contribution per method

### Priority 5 — Expand the data model

Add customer, discount, cost, geography, fulfillment, and returns data to move from descriptive sales reporting to profitability, retention, and operational analytics.

---

## Limitations

This project provides strong descriptive and diagnostic signals, but the dataset does not contain every field needed for production decision-making.

### Important limitations

- No customer identifier, so retention, cohorts, and customer lifetime value cannot be measured
- No cost or margin fields, so revenue cannot be converted into profit
- No discount or promotion fields, so campaign effectiveness cannot be isolated
- No geography, seller, or channel information
- No returns, refunds, cancellations, delivery times, or inventory data
- No review text for root-cause sentiment analysis
- Product price varies across records, but the data is observational rather than experimental
- Correlations and group differences do not prove causation
- Scenario analysis is arithmetic sensitivity analysis, not a statistical forecast
- The first and last months are partial calendar months

---

## Future Improvements

Possible next phases include:

- Customer segmentation using RFM analysis
- Cohort retention and repeat-purchase analysis
- Customer lifetime value modelling
- Profit and contribution-margin analysis
- Discount and promotion effectiveness
- Product affinity and market-basket analysis
- Return and refund prediction
- Rating-driver analysis using review text
- Demand forecasting by product and category
- Inventory and stock-out optimization
- Geographic sales analysis
- Interactive Power BI or Tableau dashboard
- Automated notebook execution and scheduled reporting
- Unit tests for data validation and KPI calculations

---

## Skills Demonstrated

- Python
- Pandas and NumPy
- Jupyter Notebook
- Data cleaning and validation
- Exploratory data analysis
- KPI design
- Time-series aggregation
- Business storytelling
- Product and category analytics
- Pareto and ABC analysis
- Segmentation and decision matrices
- Outlier detection using IQR
- Scenario modelling
- Data visualization with Matplotlib and Seaborn
- Exporting dashboard-ready datasets
- Translating analysis into business recommendations

---

## Author

**Soumya Kanti Jana**

This project was created as a practical business analytics portfolio case study.

If this repository is useful, consider giving it a ⭐.

---

## Disclaimer

“Flipkart” is a trademark of its respective owner. This repository is an independent educational project and is not affiliated with or endorsed by Flipkart. The dataset and conclusions should not be interpreted as official company information.
