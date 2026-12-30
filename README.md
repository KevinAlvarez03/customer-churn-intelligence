# Customer Churn Intelligence

### Customer Retention, Subscription Performance and Business Analytics

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

**Author:** Kevin Álvarez  
**Project type:** Personal Data Analytics Portfolio  
**Industry:** Subscription-based services  
**Completed:** December 2026

---

## Executive Summary

Customer Churn Intelligence is an end-to-end data analytics
project investigating customer cancellation behaviour,
subscription performance, customer lifetime value and
customer experience.

The project combines Python, SQL and data visualisation
to transform raw customer information into actionable
business insights.

The analysis identified higher observed cancellation
percentages among Basic and Monthly subscriptions,
financial concentration within Premium subscriptions
and differences in satisfaction associated with customer
support escalation.

The dataset contains 21 customers. Findings are exploratory
and intended to demonstrate a reproducible analytical
workflow and business decision-making approach.

![Subscription Plan Performance](reports/figures/48_subscription_plan_dashboard.png)

---

## 1. Business Problem

Subscription-based businesses face ongoing challenges
related to customer retention, recurring revenue and
service quality.

Understanding which customers cancel, how customer value
is distributed and where service difficulties occur can
help organisations prioritise retention initiatives.

This project investigates five business questions:

- Which customer segments exhibit higher cancellation percentages?
- How does cancellation behaviour vary across subscription plans?
- Which subscriptions contribute the greatest customer lifetime value?
- How does customer support activity relate to cancellation?
- What business actions could improve retention and customer experience?

---

## 2. Key Performance Indicators

| Performance indicator | Result |
|---|---:|
| Total customers | 21 |
| Recorded cancellations | 6 |
| Overall cancellation percentage | 28.57% |
| Total monthly charges | 395.79 |
| Average monthly charge | 18.85 |
| Total recorded customer lifetime value | 17,294.00 |
| Average customer lifetime value | 823.52 |
| Support interactions | 9 |
| Customers contacting support | 7 |
| Average interaction-level CSAT | 40.56 |
| Support escalation rate | 55.56% |

Financial values are expressed in monetary units because
the original currency was unspecified.

---

## 3. Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and analytical workflows |
| SQL | Relational data extraction and validation |
| SQLite | Database management |
| Pandas | Data cleaning, transformation and aggregation |
| NumPy | Numerical calculations and statistical validation |
| Matplotlib | Business visualisations |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Reproducible analytical documentation |
| uv | Python environment and dependency management |
| VS Code | Development environment |

---

## 4. Data Architecture

The original dataset comprises three related tables.

| Table | Records | Description |
|---|---:|---|
| db_customer | 21 | Customer demographics and geographical information |
| db_subscription | 21 | Subscription details, pricing and cancellation information |
| db_support | 9 | Customer support interactions and satisfaction scores |

The tables are connected through a common customer identifier.

```mermaid
erDiagram
    CUSTOMER ||--|| SUBSCRIPTION : holds
    CUSTOMER ||--o{ SUPPORT : generates

    CUSTOMER {
        string customer_id PK
        string country
        string gender
        date date_of_birth
    }

    SUBSCRIPTION {
        string customer_id FK
        string plan_type
        string contract_type
        float monthly_charges
        float customer_lifetime_value
        date cancellation_date
    }

    SUPPORT {
        string customer_id FK
        date complaint_date
        string escalations
        int csat_score
        string comment
    }
```

---

## 5. Analytical Workflow

```mermaid
flowchart TD
    A[Raw Excel Dataset] --> B[SQLite Database]
    B --> C[Data Quality Assessment]
    C --> D[Data Cleaning and Transformation]
    D --> E[Feature Engineering]
    E --> F[Exploratory Data Analysis]
    F --> G[Customer Segmentation]
    F --> H[Financial Analysis]
    F --> I[Customer Experience Analysis]
    G --> J[Business Insights]
    H --> J
    I --> J
    J --> K[Strategic Recommendations]
```

### Data preparation

- Imported Excel worksheets into a SQLite database.
- Standardised column names and categorical values.
- Investigated missing values and inconsistent records.
- Converted date fields into appropriate analytical formats.
- Validated customer relationships across tables.
- Aggregated repeated support interactions before customer-level integration.
- Created cancellation, tenure and customer experience indicators.

### Analytical techniques

- Descriptive statistics.
- Customer segmentation.
- Cancellation percentage analysis.
- Financial contribution analysis.
- Customer lifetime value analysis.
- Outlier detection using the interquartile range.
- Sensitivity analysis.
- Cross-tabulation and weighted averages.
- Qualitative feedback classification.
- Independent numerical validation.

---

## 6. Key Business Findings

### 6.1 Subscription Plans and Customer Retention

Basic subscriptions recorded the highest observed cancellation
percentage, while Premium subscriptions recorded the lowest.

| Subscription plan | Customers | Cancellations | Cancellation percentage |
|---|---:|---:|---:|
| Basic | 5 | 3 | 60.00% |
| Standard | 9 | 2 | 22.22% |
| Premium | 7 | 1 | 14.29% |

Monthly contracts recorded a cancellation percentage of
55.56%, compared with 8.33% for Annual contracts.

The observed difference was 47.22 percentage points.

These findings identify Basic and Monthly customers as
potential priorities for further retention investigation.

---

### 6.2 Financial Contribution and Customer Lifetime Value

Premium subscriptions represented one-third of the customer
population while contributing most of the recorded customer
lifetime value.

| Subscription plan | Customer share | Monthly charge share | CLTV share |
|---|---:|---:|---:|
| Basic | 23.81% | 13.38% | 5.65% |
| Standard | 42.86% | 31.31% | 30.66% |
| Premium | 33.33% | 55.31% | 63.69% |

![Customer Volume and Financial Contribution](reports/figures/45_customer_volume_charges_cltv_by_plan.png)

A sensitivity analysis investigated the influence of an
individual monthly charge of 92.99 associated with a
recorded customer lifetime value of 2,185.00.

Temporarily excluding this customer reduced Premium's
share of recorded CLTV from 63.69% to 58.44%.

Premium retained its position as the largest contributor
to recorded customer lifetime value.

![CLTV Sensitivity Analysis](reports/figures/47_cltv_contribution_sensitivity.png)

---

### 6.3 Customer Support and Satisfaction

Seven customers generated nine recorded support interactions.

Five interactions were escalated, representing 55.56%
of total support activity.

| Satisfaction indicator | Non-escalated | Escalated |
|---|---:|---:|
| Support interactions | 4 | 5 |
| Average CSAT | 67.50 | 19.00 |
| Median CSAT | 75.00 | 20.00 |

Escalated interactions recorded an average satisfaction
score 48.50 points lower than non-escalated interactions.

![Customer Satisfaction and Escalation](reports/figures/60_csat_distribution_by_escalation_status.png)

The analysis also examined customer-level averages and
within-customer differences to evaluate the influence of
repeated support interactions.

---

### 6.4 Written Feedback and Potential Selection Bias

Written feedback was available for four of the nine
support interactions.

| Indicator | Comment available | No comment available |
|---|---:|---:|
| Average CSAT | 62.50 | 23.00 |
| Median CSAT | 75.00 | 25.00 |
| Escalation rate | 25.00% | 80.00% |

Restricting satisfaction analysis to interactions containing
written comments would increase the observed average CSAT
from 40.56 to 62.50.

This illustrates how incomplete feedback coverage can
influence business reporting.

![Written Feedback Analysis](reports/figures/68_written_feedback_csat_escalation.png)

---

### 6.5 Customer Experience and Cancellation Behaviour

Six of the seven customers who contacted support recorded
a cancellation.

All five customers who experienced at least one escalation
also recorded a cancellation.

| Customer category | Recorded cancellations |
|---|---:|
| No recorded support contact | 0/14 |
| Recorded support contact | 6/7 |
| Contact without escalation | 1/2 |
| At least one escalation | 5/5 |

![Customer Experience and Cancellation](reports/figures/69_customer_experience_cancellation_behaviour.png)

These associations warrant further investigation.

Support interactions may form part of the cancellation
process itself. The available observations cannot establish
causal relationships or predictive performance.

---

## 7. Strategic Business Recommendations

The following initiatives were identified for further
business evaluation.

| Priority | Recommendation | Business objective |
|---|---|---|
| High | Improve Basic customer retention | Investigate preventable cancellations |
| High | Protect Premium customer relationships | Monitor high-value customer experiences |
| High | Strengthen pricing governance | Investigate unusual subscription charges |
| High | Improve escalation management | Strengthen service resolution processes |
| Medium | Evaluate annual subscription incentives | Assess longer-term retention opportunities |
| Medium | Expand feedback collection | Improve customer experience visibility |

An initial strategic assessment considered potential
business impact and estimated implementation effort.

![Strategic Business Priority Matrix](reports/figures/49_strategic_business_priority_matrix.png)

The priority matrix covers the five subscription strategy
initiatives assessed before the customer support analysis.
Subsequent findings informed additional recommendations.

---

## 8. Project Structure

```text
customer-churn-intelligence/
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   └── 02_business_analysis.ipynb
│
├── reports/
│   └── figures/
│       └── Selected analytical visualisations
│
├── src/
│   └── customer_churn_intelligence/
│       └── __init__.py
│
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

### Data Availability

The public repository contains the analytical notebooks,
selected visualisations and project configuration.

Raw customer data, processed datasets and the SQLite database
are excluded from this repository to minimise the disclosure
of potentially sensitive customer information.

Notebook outputs have been cleared for publication.
Selected analytical results are presented in the README
and the reports directory.

The original analysis produced 69 figures, of which seven
have been selected to communicate the principal business
findings.

---

## 9. Reproducibility

The project was developed using Python 3.13 and uv.

### Install project dependencies

```bash
uv sync
```

### Run the analysis

Open the project in VS Code and select the project's
Python virtual environment as the Jupyter kernel.

Execute the notebooks in the following order:

1. `01_data_preparation.ipynb`
2. `02_business_analysis.ipynb`

The preparation notebook requires the original Excel
workbook in the `data/raw/` directory.

The business analysis notebook uses the prepared analytical
dataset and SQLite database.

Full reproduction requires access to the source data.

---

## 10. Limitations

- The dataset contains 21 customers and six recorded cancellations.
- Several customer segments have limited observations.
- Customer satisfaction information is available for seven customers.
- Only four written feedback comments are available.
- Customer observation periods differ.
- The original currency and CLTV calculation methodology are unspecified.
- The original satisfaction scoring methodology is unverified.
- Recorded financial values do not establish confirmed revenue losses.

All findings should be interpreted as exploratory evidence.

---

## 11. Future Development

Potential extensions include:

- Customer cohort and retention analysis.
- Interactive Power BI dashboards.
- Customer acquisition cost and profitability analysis.
- Survival analysis using longitudinal subscription data.
- Predictive churn modelling using a larger dataset.

---

## 12. Author

**Kevin Álvarez**

MSc Data Science Student  
University of the West of England, Bristol

BA (Hons) International Marketing  
University of Westminster, London

IBM Data Analyst Professional Certificate

**Areas of interest**

- Data Analytics
- Business Intelligence
- Customer Analytics
- Marketing Analytics
- Data Science

London, United Kingdom

---

*This project was developed as a personal data analytics
portfolio case study for educational and professional
development purposes.*
