# Pricing Optimization Pipeline

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)](https://cloud.google.com/bigquery)
[![BigQuery ML](https://img.shields.io/badge/BigQuery_ML-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/bigquery/docs/bqml-introduction)
[![Looker](https://img.shields.io/badge/Looker-4285F4?logo=looker&logoColor=white)](https://cloud.google.com/looker)
[![LookML](https://img.shields.io/badge/LookML-1A73E8?logo=looker&logoColor=white)](https://cloud.google.com/looker/docs/learn-what-is-looker)
[![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)](https://cloud.google.com/bigquery/docs/reference/standard-sql)
[![CSV](https://img.shields.io/badge/CSV-217346?logo=databricks&logoColor=white)](https://en.wikipedia.org/wiki/Comma-separated_values)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/moonpy-a11y/pricing-optimization-pipeline)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

This repository implements a pricing analytics and forecasting pipeline for sales, pricing, and product volume data. It combines Google BigQuery SQL transformations with BigQuery ML's `ARIMA_PLUS` forecasting and Looker/LookML derived views.

The pipeline supports:

- Customer and company-description data setup
- Monthly pricing data transformation
- Historical price-change and order-volume analysis
- 30-day product demand forecasting
- Revenue simulation from forecast quantities and recent list prices

## Framework

The pipeline is organized around three analytical layers:

1. **Data ingestion and preparation**
   The `CDM_Pricing_large_table.csv` data file is loaded into a BigQuery table. `create_company_descriptions.sql` creates supporting customer metadata, while `transform_product_pricing.sql` unpivots monthly price columns and joins them to transaction-level records.

2. **Analytics and forecasting**
   `analyze_price_changes.sql` uses lag window functions to compare sequential list prices and order volume. `build_arima_forecast.sql` trains an `ARIMA_PLUS` model per `product_id`, generates a 30-day forecast, and applies recent list prices to estimate future revenue.

3. **Looker semantic modeling**
   `price_changes.view.lkml` exposes price-change metrics as a derived view. `arima_model.view.lkml` creates or replaces the BigQuery ML ARIMA model through a persistent derived table, allowing Looker-based analysis to consume the framework's modeled data.

```text
CSV / BigQuery source tables
            |
            v
SQL transformations
            |
            +--> Price-change analysis
            |
            +--> ARIMA_PLUS model --> 30-day forecast --> Revenue estimate
                                     |
                                     v
                         Looker / LookML views
```

## Repository Structure

| File | Purpose |
| --- | --- |
| `CDM_Pricing_large_table.csv` | Source sales and pricing dataset |
| `create_company_descriptions.sql` | Creates customer-description reference data |
| `transform_product_pricing.sql` | Unpivots monthly prices and joins transaction aggregates |
| `analyze_price_changes.sql` | Calculates price and order-volume changes |
| `build_arima_forecast.sql` | Builds the ARIMA_PLUS model and forecasts demand/revenue |
| `arima_model.view.lkml` | LookML definition for the ARIMA model |
| `price_changes.view.lkml` | LookML derived view for price-change analysis |

## Prerequisites

- A Google Cloud project with BigQuery enabled
- A BigQuery dataset such as `Pricing_CDM`
- Access to BigQuery ML and the required `ARIMA_PLUS` permissions
- Looker or Looker (Google Cloud core) with a connection to the same project
- Source tables matching the schemas and column names in the SQL files

## Setup

1. Update the hard-coded project and dataset reference in the SQL files if they differ from `lookml-agentic-20260621.Pricing_CDM`.
2. Load `CDM_Pricing_large_table.csv` into `Pricing_CDM.CDM_Pricing_Large_Table`.
3. Create the supporting `Pricing_CDM.Clean_Transaction_Data`, `Pricing_CDM.Raw_Pricing_Data`, and `Pricing_CDM.CDM_Pricing_Large_Table` sources used by the scripts.
4. Run `create_company_descriptions.sql`.
5. Run `transform_product_pricing.sql` and `analyze_price_changes.sql` to prepare and inspect pricing analytics.
6. Run `build_arima_forecast.sql` to create the model and generate forecasts.
7. Connect the repository's `.lkml` views to the corresponding Looker project and update table references if needed.

## Key Analysis

### Price-change analysis

The SQL uses `LAG` partitioned by `product_id` and ordered by price date to compare:

- Previous and current list price
- Previous and current ordered quantity
- Previous and current net sales
- Percentage change in price
- Percentage change in order volume

### Demand forecasting

The model aggregates daily invoiced quantity by product, training an automatic `ARIMA_PLUS` model over the resulting time series. Forecasting requests a 30-day horizon with an 80% confidence level.

### Revenue estimation

Forecast quantities are multiplied by each product's most recent converged list price to estimate total 30-day revenue.

## License

This project is licensed under the [MIT License](LICENSE).
