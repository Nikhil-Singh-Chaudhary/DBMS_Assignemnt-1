# Assignment 2: MongoDB Basics & Data Preparation — E-Commerce Shipping

Modeled on the **Kaggle E-Commerce Shipping Data** (`prachi13/customer-analytics`).

## Files
- `raw_ecommerce_shipping_data.csv` (155 rows with injected anomalies)
- `clean_ecommerce_shipping_data.csv` (147 cleaned & validated rows)
- `shipping_mongodb_queries.json` (Runnable MongoDB queries)
- `shipments_by_mode_status.png` (On-Time vs Delayed chart)
- `shipping_cleaning_audit.png` (Before vs After audit)

## Quick Import
```bash
mongoimport --db logistics_shipping_db --collection shipments --type csv --headerline --file clean_ecommerce_shipping_data.csv
```
