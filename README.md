# Investment Portfolio Dashboard
### Financial Analytics & Portfolio Performance Monitoring

> **Role:** Data & Compliance Specialist · CCI Puesto de Bolsa  
> **Tools:** Looker Studio · Power BI · Python · Financial Analytics

---

## 📌 Overview

A financial analytics dashboard for tracking and managing investment portfolios at a Dominican securities broker. Designed to provide executives and advisors with a clear, real-time view of portfolio performance, product distribution, and investment trends — enabling faster, data-driven decision-making.

> ⚠️ *All financial data shown is anonymized. Client codes, amounts, and identifying information have been masked.*

---

## 🖥️ Dashboard Preview

### Portfolio Performance View
![Investment Portfolio Dashboard](images/portfolio_dashboard.png)

*Portfolio performance overview showing average invested amount, annual and rolling 24-month averages, product distribution, automatic comparison alerts, and portfolio value variation.*

---

## 📊 Key Metrics & Visualizations

| Module | What It Shows |
|--------|--------------|
| **Global Average** | Average portfolio value across all clients |
| **Portfolio Return** | Overall portfolio performance rate |
| **Product Distribution** | Donut chart: Structured Loans, Fixed Income, Variable Income, Simple Loans, Cash |
| **Average Invested Amount** | Time series with annual average and 24-month moving average (2011–2026) |
| **Automatic Comparison** | Flags transactions significantly above or above the 24-month typical range |
| **Portfolio Variation** | Monthly value trend in DOP (Dominican Pesos) |
| **Transaction Table** | Full transaction history: date, operation type, product, classification, amount |

---

## ⚙️ Technical Architecture

```
Data Sources (Google Sheets / Internal DB)
        │
        ▼
Python (Data Cleaning · Feature Engineering · Aggregation)
        │
        ▼
Looker Studio / Power BI (Visualization Layer)
        │
        ├── KPI Cards: Global Average · Portfolio Return
        ├── Donut Chart: Product mix
        ├── Time Series: Investment trends (2011–2026)
        ├── Alert Table: Automatic comparison flags
        ├── Line Chart: Portfolio variation
        └── Transaction Detail Table
```

### Key Features
- **Period selector** for flexible time-range analysis
- **Client code filter** for individual portfolio drill-down
- **Automatic comparison flags** — highlights transactions that deviate significantly from the 24-month rolling average
- **Moving average overlay** (annual + 24-month) for trend identification
- Structured for **SSOT** compliance with consistent data definitions

---

## 🎯 Business Impact

- Enables real-time monitoring of portfolio composition and performance trends
- Automated anomaly detection reduces manual review of unusual investment patterns
- Supports investment advisors in product comparison and client portfolio review
- Provides executives with a clear, data-driven view of overall portfolio health

---

## 🛠️ Tech Stack

`Looker Studio` · `Power BI` · `Python` · `Google Sheets` · `DAX` · `Financial Analytics`

---

*Built for internal use. All data shown in previews is anonymized per regulatory and data privacy requirements.*
