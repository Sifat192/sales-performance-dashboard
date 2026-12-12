# Parsed Date — Looker Studio Calculated Field

This project uses a calculated field in **Google Looker Studio** to normalize the source `Date` values. The original date values were not consistently interpreted as dates, so the formula attempts the supported formats in sequence.

## Field configuration

- **Field name:** Parsed Date
- **Output type:** Date
- **Source field:** Date

## Formula

```text
COALESCE(
  PARSE_DATE("%Y-%m-%d", TRIM(t0._2122702_)),
  PARSE_DATE("%d-%m-%Y", TRIM(t0._2122702_)),
  PARSE_DATE("%d/%m/%Y", TRIM(t0._2122702_))
)
```

## How it works

1. `TRIM()` removes leading and trailing whitespace from the source date text.
2. The first `PARSE_DATE()` attempts the `YYYY-MM-DD` format.
3. The second attempts `DD-MM-YYYY`.
4. The third attempts `DD/MM/YYYY`.
5. `COALESCE()` returns the first successfully parsed date value.

The field reference `t0._2122702_` is the generated source-field identifier shown in the Looker Studio formula editor screenshot. If recreating this calculated field in another data source or report, select the corresponding `Date` field from the field picker rather than assuming this internal identifier will be the same.

## Usage

Use `Parsed Date` for date-based charts, filters, and time-series analysis instead of the inconsistently interpreted source date field.

## Implementation note

This is a **Looker Studio calculated-field formula**, not a standalone SQL query. It is documented here in the form used by the dashboard.
