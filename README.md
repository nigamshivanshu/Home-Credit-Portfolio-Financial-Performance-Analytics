# Home Credit Portfolio & Financial Performance Analytics
### Python | SQL | SQLite | Pandas | NumPy | Power BI

An end-to-end business and financial analytics project examining **307K+ loan applicants** to evaluate portfolio exposure, identify default-risk patterns, investigate underwriting inefficiencies, and translate analytical findings into actionable business recommendations.

The project combines Python-based data preparation, advanced SQL analytics, financial KPI development, interactive Power BI reporting, and executive-level business storytelling.

---

## 1. Business Problem

Financial institutions need reliable reporting to understand portfolio performance, monitor credit exposure, identify emerging risk patterns, and improve operational decision-making.

This project investigates five key business questions:

1. What is the overall financial exposure and baseline default risk of the loan portfolio?
2. Which borrower demographics and occupational segments contribute most to defaulted loan exposure?
3. How does historical loan rejection behavior relate to subsequent default risk?
4. Which underwriting rejection categories account for the largest share of unsuccessful applications?
5. What actionable changes could improve portfolio monitoring and underwriting efficiency?

**Objective:** Transform raw applicant and historical lending data into meaningful financial performance indicators, management insights, and strategic recommendations.

---

## 2. Project Highlights

| Business Metric | Analytical Finding |
|---|---:|
| Loan applicants analyzed | 307K+ |
| Total portfolio disbursed | 184.1B |
| Defaulted loan exposure | 13.8B |
| Exposure concentration in Secondary Education segment | 10.58B |
| Share of defaulted exposure in that segment | 76% |
| Share of historical refusals attributed to HC and LIMIT | 79.4% |

*Financial amounts are expressed in the dataset's monetary units. Defaulted loan exposure represents the loan amount associated with defaulted applications, not independently verified realized losses.*

### Key Business Insights

**1. Portfolio Exposure Concentration**

Identified that applicants classified under Secondary / Secondary Special education accounted for approximately 76% of defaulted loan exposure, representing 10.58B in exposure.

**Business implication:** Consider differentiated underwriting reviews, appropriate lending limits, and additional affordability checks for high-exposure segments.

**2. Underwriting Process Inefficiencies**

Identified that two rejection categories, HC and LIMIT, accounted for 79.4% of historical loan refusals.

**Business implication:** Investigate pre-application eligibility checks and clearer pre-approved credit limits to reduce avoidable processing effort.

**3. Historical Rejection and Default Trends**

Applicants with a previous loan rejection within the last 12 months exhibited an 11.88% default rate, compared with 8.79% among applicants whose previous rejection was older.

**Business implication:** Incorporate rejection recency into risk-monitoring and underwriting review strategies.

**4. Occupational Risk Analysis**

- Low-skill Laborers exhibited a 17.18% default rate and approximately 3.11B in aggregate defaulted exposure.
- Managers exhibited an average defaulted loan exposure of approximately 704K per defaulter.

**Business implication:** Distinguish between high-volume portfolio exposure and high-severity individual exposures when designing monitoring controls.

---

## 3. Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Database | SQLite |
| Querying | SQL, CTEs, Joins, Window Functions, CASE WHEN |
| Data Visualization | Matplotlib, Seaborn |
| Business Intelligence | Microsoft Power BI |
| Documentation | Git, GitHub, Markdown |
| Development Environment | Jupyter Notebook / Kaggle |

---

## 4. Data Preparation & Analytical Workflow

### A. Data Cleaning and Transformation

Used Python (Pandas and NumPy) to prepare the raw datasets for reliable financial analysis.

Key activities included:

- Identifying and handling missing values and extreme income outliers.
- Correcting structural anomalies, including the 365243 employment-day placeholder.
- Addressing logically invalid negative down-payment values.
- Converting negative date offsets into interpretable features such as age and employment duration.
- Consolidating fragmented categorical values into meaningful analytical groups.
- Selecting relevant features from the original 122-column dataset.

### B. Advanced SQL Analytics

Loaded the prepared datasets into SQLite to perform relational analysis across current loan applications and historical application records.

SQL techniques included:

- **CTEs:** Modularizing complex analytical queries.
- **Window Functions:** Using ROW_NUMBER() to identify relevant historical records and manage one-to-many relationships.
- **Joins:** Combining current and historical application information.
- **CASE WHEN:** Building borrower segments and conditional business classifications.
- **Aggregations:** Calculating default rates, applicant volumes, financial exposure, and segment-level KPIs.
- **Subqueries:** Evaluating rejection distributions and portfolio-level metrics.

### C. Business Analysis

Developed analytical queries to investigate:

- Overall portfolio exposure and default rates.
- Asset ownership and borrower characteristics.
- Education and occupational risk segments.
- Credit-to-income and EMI affordability indicators.
- Historical rejection patterns.
- New versus repeat customer risk.
- Aggregate exposure versus average exposure per defaulter.

---

## 5. SQL Analysis: Business Questions

The SQL analysis was designed around practical business questions rather than isolated technical exercises.

| Analysis | Business Question |
|---|---|
| Portfolio Overview | What is the overall financial exposure and default rate? |
| Asset Ownership | How does car and real-estate ownership relate to default risk? |
| Borrower Demographics | How do family size and education segments differ in default exposure? |
| Rejection Analysis | Which rejection categories account for the largest share of refusals? |
| Affordability Analysis | How do credit-to-income and EMI burden relate to default risk? |
| Customer History | How do previous lending relationships relate to current default patterns? |
| Rejection Recency | Does the timing of a previous rejection relate to current default risk? |
| Occupational Analysis | Which occupations contribute most to aggregate and per-defaulter exposure? |

---

## 6. Power BI Executive Dashboard

Developed an interactive Power BI dashboard to consolidate financial indicators and borrower risk insights into an accessible reporting interface.

### Dashboard objectives

- Monitor overall portfolio performance.
- Track total disbursed amounts and defaulted loan exposure.
- Identify high-exposure borrower segments.
- Compare default rates across occupational and demographic categories.
- Investigate risk patterns through interactive filtering.
- Present key findings in a decision-oriented format.

### Core KPIs

- Total Applicants
- Total Credit Disbursed
- Defaulted Loan Exposure
- Default Rate
- Segment-Level Exposure
- Occupational Default Rates

### Interactive Features

- Dynamic slicers and cross-filtering.
- Demographic and asset ownership segmentation.
- Occupational risk comparisons.
- Exposure concentration analysis.
- Portfolio-level KPI monitoring.

**Dashboard preview:** Add your Power BI dashboard screenshot here.

`![Portfolio Analytics Dashboard](images/home_credit_default_risk_dashboard.png)`

---

## 7. Strategic Business Recommendations

The analytical findings were translated into practical recommendations for portfolio monitoring and underwriting improvement.

| Identified Opportunity | Recommended Action |
|---|---|
| High exposure concentration | Introduce differentiated underwriting reviews and appropriate lending controls for high-exposure segments. |
| Concentrated rejection categories | Investigate HC and LIMIT rules and explore pre-approved credit-limit guidance. |
| Elevated risk following recent rejection | Incorporate rejection recency into risk-monitoring and underwriting reviews. |
| Occupational exposure differences | Differentiate controls for high-volume exposure and high-severity individual exposures. |
| EMI affordability concerns | Strengthen cash-flow and repayment-affordability assessments rather than relying exclusively on principal amounts. |

These recommendations are analytical proposals, not implemented changes or independently measured improvements in actual bank performance.

---

## 8. Repository Structure

```text
Home-Credit-Portfolio-Analytics/
│
├── home-credit-risk-portfolio-strategy-python-sql.ipynb
│
├── Queries.sql
│
├── Home_Credit_Analytics_Report.pptx
│
├── images/
│   └── home_credit_default_risk_dashboard.png
│
└── README.md
```

*Add the dashboard image and Power BI file to the repository if you intend to distribute them.*

---

## 9. How to Explore the Project

**Step 1 – Python Analysis**

Open the Jupyter Notebook to review data preparation, cleaning, feature engineering, and analytical workflows.

**Step 2 – SQL Analysis**

Open `Queries.sql` to explore the business questions, SQL aggregations, CTEs, joins, and window functions.

**Step 3 – Power BI Dashboard**

Open the Power BI report to investigate portfolio KPIs, borrower segments, and default exposure patterns.

**Step 4 – Executive Presentation**

Review `Home_Credit_Analytics_Report.pptx` for the analytical findings and strategic recommendations.

---

## 10. Business Value & Key Takeaways

This project demonstrates how financial and customer datasets can be transformed into actionable business intelligence.

Key capabilities demonstrated:

- Financial and business performance analysis.
- SQL-based data extraction and validation.
- Python-based data preparation and analysis.
- Large-dataset analytical processing.
- KPI development and portfolio monitoring.
- Interactive dashboard development.
- Identification of business inefficiencies.
- Strategic recommendations backed by quantitative findings.
- Executive-level presentation of analytical insights.

The project reflects the analytical, reporting, and business problem-solving capabilities relevant to Business Management, Financial Analytics, and Business Intelligence roles.

---

## 11. Data & Methodology Disclaimer

This is a retrospective analysis of a historical Home Credit loan dataset.

- The findings describe patterns within the analyzed sample and should not be interpreted as causal relationships.
- Defaulted loan exposure is not equivalent to confirmed realized financial loss.
- Proposed underwriting recommendations have not been tested through live implementation.
- Historical patterns do not guarantee future portfolio performance.



---
