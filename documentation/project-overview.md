# Project Overview

## 1. Project Summary

The Sales Performance Dashboard is an interactive business intelligence report developed in Google Looker Studio. It uses a structured sales dataset to present sales performance across time, products, categories, regions, sales channels, and sales representatives.

The repository includes the source CSV dataset, a PDF export of the dashboard, and documentation of the date-parsing calculated field used in the report.

## 2. Project Objective

The project aims to turn order-level sales records into an interactive reporting view that makes it easier to:
- Monitor overall sales performance.
- Compare revenue across products and categories.
- Examine regional and channel-level performance.
- Review sales representative contributions.
- Explore sales over time using date filters.

## 3. Dataset Description

**File:** [`dataset/sales_data_last_3_months.csv`](../dataset/sales_data_last_3_months.csv)

The dataset contains 300 order records covering **1 September to 30 November 2026**.

| Dataset characteristic | Value |
|---|---:|
| Order records | 300 |
| Distinct products | 12 |
| Categories | 5 |
| Regions | 5 |
| Sales channels | 4 |
| Sales representatives | 8 |
| Total quantity sold | 2,907 |
| Total sales amount | 28,948,368.05 |
| Average sales amount per order | 96,494.56 |

### Fields

| Field | Description |
|---|---|
| Order ID | Unique order identifier |
| Date | Order date |
| Product Name | Product associated with the order |
| Category | Product category |
| Quantity Sold | Number of units sold |
| Unit Price | Unit price recorded for the product |
| Discount% | Discount percentage applied |
| Sales Amount | Recorded net sales amount |
| Region | Sales region |
| Sales Channel | Channel through which the sale was made |
| Sales Person | Representative associated with the order |

The CSV does not specify a currency, so monetary values in this documentation are reported as numeric sales amounts without a currency symbol.

## 4. Business Insights

These observations are calculated from the repository's CSV dataset:

### 4.1 Monthly Sales Performance

October was the strongest month in the period, generating **12,759,195.09** across 111 orders (44.08% of total sales). September generated **9,634,590.90** across 96 orders, while November generated **6,554,582.06** across 93 orders.

| Month | Orders | Sales amount | Share of total |
|---|---:|---:|---:|
| September 2026 | 96 | 9,634,590.90 | 33.28% |
| October 2026 | 111 | 12,759,195.09 | 44.08% |
| November 2026 | 93 | 6,554,582.06 | 22.64% |

### 4.2 Category Contribution

Electronics generated **22,846,779.95**, or **78.92%** of total sales. Furniture was the next-largest category, contributing 13.46%.

| Category | Sales amount | Share |
|---|---:|---:|
| Electronics | 22,846,779.95 | 78.92% |
| Furniture | 3,897,265.92 | 13.46% |
| Accessories | 1,190,583.40 | 4.11% |
| Lifestyle | 947,091.79 | 3.27% |
| Stationery | 66,646.99 | 0.23% |

### 4.3 Sales Channel Contribution

Online and Distributor sales were close in value. Online contributed **9,047,348.67 (31.25%)**, while Distributor contributed **8,895,950.72 (30.73%)**. Together, the two channels accounted for 61.98% of total sales.

| Sales channel | Sales amount | Share |
|---|---:|---:|
| Online | 9,047,348.67 | 31.25% |
| Distributor | 8,895,950.72 | 30.73% |
| Retail Store | 6,105,543.59 | 21.09% |
| Corporate Sales | 4,899,525.07 | 16.93% |

### 4.4 Top Product

Laptops were the largest individual product by sales amount, generating **9,105,000.88**, equivalent to **31.45%** of total sales. Smartphones followed at 22.84%.

## 5. Dashboard Capabilities

The report is designed to support:
- Overall sales and KPI monitoring.
- Monthly sales comparison.
- Product and category revenue analysis.
- Regional performance comparison.
- Sales channel analysis.
- Sales representative performance review.
- Date-based filtering.

[Open the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/e65c5e71-f4ad-4efd-abec-0f6c8f749aff).

A static PDF export is included as `Sales_Report-Dashboard.pdf`.

## 6. Data Preparation

### Parsed Date calculated field

The original date values were not consistently interpreted as dates in the reporting environment. A calculated field named `Parsed Date` was created in Looker Studio.

The formula:
1. Trims whitespace from the source date value.
2. Attempts parsing in `YYYY-MM-DD`, `DD-MM-YYYY`, and `DD/MM/YYYY` formats.
3. Uses `COALESCE()` to return the first successfully parsed date.

The resulting date field is used for date-based filters and visualizations. The formula is documented in [parsed-date-formula.md](../looker-studio/parsed-date-formula.md).

## 7. Tools and Technologies

- **Google Looker Studio** — interactive dashboard and report development.
- **Looker Studio calculated fields** — date parsing and transformation.
- **CSV** — source dataset format.
- **Data visualization and business intelligence** — analysis and presentation of sales metrics.

## 8. Repository Contents

- `dataset/sales_data_last_3_months.csv` — source sales dataset.
- `Sales_Report-Dashboard.pdf` — static dashboard export.
- `looker-studio/parsed-date-formula.md` — calculated date field formula and explanation.
- `README.md` — repository overview and key findings.
- `LICENSE` — MIT License.

## Author

Sifat Singh Bhatia
