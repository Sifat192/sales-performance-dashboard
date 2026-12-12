# Sales Performance Dashboard

## Overview

An interactive sales analytics dashboard built using Google Looker Studio to monitor sales performance and visualize key business metrics.

## Live Dashboard

[View Interactive Dashboard](https://datastudio.google.com/reporting/e65c5e71-f4ad-4efd-abec-0f6c8f749aff)

## Tools & Technologies

- Google Looker Studio
- Looker Studio calculated fields
- Date parsing and data transformation
- Data visualization
- Business intelligence

## Technical Implementation

### Date Parsing and Transformation

The source dataset contained date values that were not consistently interpreted as dates by the reporting environment. To make date-based reporting reliable, a calculated field named `Parsed Date` was created in Looker Studio.

The formula:
- Trims whitespace from the original date value.
- Attempts to parse the value using `YYYY-MM-DD`, `DD-MM-YYYY`, and `DD/MM/YYYY` formats.
- Uses `COALESCE()` to return the first successfully parsed date.

The calculated field is then used for date-based filtering and visualization.

**Formula documentation:** [Looker Studio Parsed Date Formula](looker-studio/parsed-date-formula.md)

## Key Features

- Interactive sales analytics
- KPI monitoring
- Revenue performance analysis
- Date-based filtering and analysis
- Visual representation of business metrics

## Project Objective

To convert raw sales data into an interactive reporting dashboard that supports business performance monitoring and data-driven analysis.

## Repository Contents

- `Sales_Report-Dashboard.pdf` — static export of the dashboard.
- `looker-studio/parsed-date-formula.md` — calculated field formula and explanation.
- `documentation/project-overview.md` — detailed project overview.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

Sifat Singh Bhatia
