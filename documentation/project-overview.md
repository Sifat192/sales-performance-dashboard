# Project Overview

## Project Summary

This project presents an interactive sales performance dashboard built with Google Looker Studio. It turns sales data into a visual reporting interface for monitoring business metrics, reviewing revenue performance, and exploring results over time.

## Objective

The objective is to make sales performance easier to monitor by bringing key business metrics into one interactive dashboard and supporting date-based analysis.

## Tools and Technologies

- **Google Looker Studio** — dashboard development, interactive reporting, and visualization.
- **SQL** — date parsing and transformation.
- **Data visualization and business intelligence** — presenting sales metrics in a form that supports analysis.

## Data Preparation

The source data contained date values that were not interpreted correctly by the reporting environment. SQL was used to parse and standardize those values into a separate `parsed_date` column. The transformed column was then used for date-based reporting and filtering.

The exact SQL dialect and query are not documented here; they should be added once the original query is available.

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

- `README.md` — project summary and setup/context.
- `Sales_Report-Dashboard.pdf` — static export of the dashboard.
- `documentation/project-overview.md` — detailed project overview.

## Author

Sifat Singh Bhatia
