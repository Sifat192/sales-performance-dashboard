# Project Overview

## Project Summary

This project presents an interactive sales performance dashboard built with Google Looker Studio. It turns sales data into a visual reporting interface for monitoring business metrics, reviewing revenue performance, and exploring results over time.

## Objective

The objective is to make sales performance easier to monitor by bringing key business metrics into one interactive dashboard and supporting date-based analysis.

## Tools and Technologies

- **Google Looker Studio** — dashboard development, interactive reporting, and visualization.
- **Looker Studio calculated fields** — date parsing and transformation.
- **Data visualization and business intelligence** — presenting sales metrics in a form that supports analysis.

## Data Preparation

The source data contained date values that were not consistently interpreted as dates by the reporting environment. A Looker Studio calculated field named `Parsed Date` was created to normalize the values.

The formula trims whitespace and attempts to parse the source date using three formats: `YYYY-MM-DD`, `DD-MM-YYYY`, and `DD/MM/YYYY`. `COALESCE()` returns the first successfully parsed date. The resulting field is used for date-based reporting and filtering.

The exact formula and its explanation are documented in [parsed-date-formula.md](../looker-studio/parsed-date-formula.md).

## Dashboard Capabilities

- Sales performance monitoring.
- KPI overview.
- Revenue analysis.
- Date-based filtering and exploration.
- Visual summaries of business metrics.

## Live Dashboard

[Open the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/e65c5e71-f4ad-4efd-abec-0f6c8f749aff)

A PDF export of the dashboard is available in the repository as `Sales_Report-Dashboard.pdf`.

## Repository Contents

- `README.md` — project summary.
- `Sales_Report-Dashboard.pdf` — static export of the dashboard.
- `looker-studio/parsed-date-formula.md` — date parsing calculated field.
- `documentation/project-overview.md` — detailed project overview.

## Author

Sifat Singh Bhatia
