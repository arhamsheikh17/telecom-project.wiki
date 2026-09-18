# Rebtel Telecom & Fintech — Data Intelligence Platform

Welcome to the project wiki for the **Rebtel Telecom & Fintech Data Intelligence Platform**.

This project is an end-to-end data engineering and analytics case study inspired by Rebtel's modernization journey. It demonstrates how telecom, remittance, payment, and customer-support data can be ingested, transformed, modeled, analyzed, and extended into machine-learning-based fraud detection.

---

## Project Overview

The platform combines:

- **Google Cloud Platform**
- **BigQuery**
- **Google Cloud Storage**
- **Pub/Sub**
- **Airbyte**
- **dbt**
- **Python & SQL**
- **Scikit-learn**
- **Streamlit & Plotly**

The architecture follows a layered approach:

```text
Data Sources
   ↓
Ingestion
   ↓
GCS / BigQuery
   ↓
dbt Transformations
   ↓
Staging → Facts → Gold Marts
   ↓
Business Analytics + ML Fraud Detection
   ↓
Streamlit BI Hub