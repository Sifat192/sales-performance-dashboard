# Sales Performance Dashboard

An interactive sales analytics dashboard built with **Google Looker Studio** using a 300-record sales dataset covering September–November 2026.

## Live Dashboard

[View Interactive Dashboard](https://datastudio.google.com/reporting/e65c5e71-f4ad-4efd-abec-0f6c8f749aff)

## Dataset

The dataset is available at [`dataset/sales_data_last_3_months.csv`](dataset/sales_data_last_3_months.csv).

| Attribute | Details |
|---|---:|
| Records / orders | 300 |
| Date coverage | 1 September – 30 November 2026 |
| Products | 12 |
| Product categories | 5 |
| Regions | 5 |
| Sales channels | 4 |
| Sales representatives | 8 |
| Units sold | 2,907 |
| Total sales amount | 28,948,368.05 |
| Average sales amount per order | 96,494.56 |

The dataset contains order ID, date, product, category, quantity, unit price, discount, sales amount, region, sales channel, and sales representative. The currency is not specified in the CSV, so sales amounts are shown without a currency symbol.

## Business Insights

The following findings were calculated directly from the CSV dataset:

1. **October recorded the highest sales.** Sales amounted to 12,759,195.09 across 111 orders, representing 44.08% of the three-month total. September contributed 9,634,590.90 (96 orders), while November contributed 6,554,582.06 (93 orders).
2. **Electronics dominated category revenue.** The category generated 22,846,779.95, accounting for 78.92% of total sales. Furniture was the second-largest category at 13.46%.
3. **Online and Distributor channels were nearly tied.** Online generated 9,047,348.67 (31.25%), narrowly ahead of Distributor at 8,895,950.72 (30.73%). Together, they contributed 61.98% of total sales.

Additional product-level observation: **Laptops** were the largest individual product by sales amount at 9,105,000.88 (31.45% of total sales).

## Dashboard Features

- Sales performance and KPI monitoring.
- Revenue analysis across product categories and individual products.
- Comparison by region and sales channel.
- Sales representative performance analysis.
- Date-based filtering and exploration.

## Data Preparation: Parsed Date

The source date field was not consistently interpreted as a date by the reporting environment. A Looker Studio calculated field named `Parsed Date` was created to normalize date values.

The formula trims whitespace and attempts to parse the source value using three formats: `YYYY-MM-DD`, `DD-MM-YYYY`, and `DD/MM/YYYY`. `COALESCE()` returns the first successfully parsed date.

See [the parsed-date formula documentation](looker-studio/parsed-date-formula.md).

## Tools & Technologies

- Google Looker Studio
- Calculated fields and date parsing
- Data visualization
- Business intelligence
- CSV data analysis

## Repository Structure

```text
sales-performance-dashboard/
├── dataset/
│   └── sales_data_last_3_months.csv
├── documentation/
│   └── project-overview.md
├── looker-studio/
│   └── parsed-date-formula.md
├── LICENSE
├── README.md
└── Sales_Report-Dashboard.pdf
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Author

Sifat Singh Bhatia
