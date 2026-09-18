# Rebtel Telecom & Fintech — Data Intelligence & Fraud Detection Platform

> **Modernizing Telecom & Fintech Data with Cloud ELT, dbt Analytics, Business Intelligence, and Machine Learning**

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Business Context](#2-business-context)
- [3. Problem Statement](#3-problem-statement)
- [4. Legacy Data Stack Challenges](#4-legacy-data-stack-challenges)
- [5. Original Rebtel Architecture](#5-original-rebtel-architecture)
- [6. Rebtel's Modernization Approach](#6-rebtels-modernization-approach)
- [7. Modern Rebtel Architecture](#7-modern-rebtel-architecture)
- [8. Reported Business Outcomes](#8-reported-business-outcomes)
- [9. Our GCP-Based Implementation](#9-our-gcp-based-implementation)
- [10. Proposed Architecture](#10-proposed-architecture)
- [11. End-to-End Data Flow](#11-end-to-end-data-flow)
- [12. Data Sources](#12-data-sources)
- [13. Ingestion Layer](#13-ingestion-layer)
- [14. Google Cloud Storage](#14-google-cloud-storage)
- [15. BigQuery Data Warehouse](#15-bigquery-data-warehouse)
- [16. dbt Transformation Layer](#16-dbt-transformation-layer)
- [17. Staging Layer](#17-staging-layer)
- [18. Fact Tables](#18-fact-tables)
- [19. Gold Analytics Marts](#19-gold-analytics-marts)
- [20. Reporting Views](#20-reporting-views)
- [21. Machine Learning Fraud Detection](#21-machine-learning-fraud-detection)
- [22. ML Features](#22-ml-features)
- [23. Target Definition](#23-target-definition)
- [24. Train-Test Split](#24-train-test-split)
- [25. Machine Learning Models](#25-machine-learning-models)
- [26. Model Evaluation](#26-model-evaluation)
- [27. Model Selection](#27-model-selection)
- [28. Streamlit Analytics Hub](#28-streamlit-analytics-hub)
- [29. Technology Stack](#29-technology-stack)
- [30. Implementation Scope](#30-implementation-scope)
- [31. Key Architectural Benefits](#31-key-architectural-benefits)
- [32. Limitations and Production Considerations](#32-limitations-and-production-considerations)
- [33. Future Improvements](#33-future-improvements)
- [34. Key Learnings](#34-key-learnings)
- [35. Conclusion](#35-conclusion)
- [References](#references)

---

# 1. Introduction

Modern telecommunications and fintech businesses generate data from several operational systems, including telecom call records, payment transactions, international money transfers, customer-support platforms, and subscription services.

Having large amounts of data, however, does not automatically create business value.

The data must be:

- reliably ingested,
- consistently transformed,
- properly documented,
- easy to trace,
- trusted by business users,
- and reusable for analytics and machine learning.

Rebtel provides a real-world example of this challenge.

Rebtel was founded in Sweden in 2006 as a telecommunications company focused on affordable international calling. Over time, the business expanded into additional services such as international money transfers and mobile top-ups.

This expansion also increased the variety and complexity of data that the organization needed to manage.

The original **Rebtel dbt case study** describes how the company's legacy data environment became increasingly difficult to maintain. Infrastructure incidents, fragmented transformation responsibilities, limited documentation, and poor visibility into data lineage affected engineering productivity and trust in analytical data.

This project takes the Rebtel modernization case study as its foundation and extends it by implementing a modern **Google Cloud Platform (GCP) Data Intelligence Platform** combining:

- Multi-source ingestion
- Batch and streaming pipelines
- Google Cloud Storage
- BigQuery
- dbt
- Business Analytics
- Machine Learning Fraud Detection
- Streamlit
- Plotly

The objective is to demonstrate how modern data-engineering practices can transform operational telecom and fintech data into trusted, business-ready, and ML-ready data products.

---

# 2. Business Context

Rebtel operates across both telecommunications and financial services.

This results in several important data domains.

### Telecom Data

Includes information such as:

- call volumes,
- failed calls,
- call duration,
- connection success,
- delivery rates,
- call-quality metrics.

### Financial and Remittance Data

Includes:

- money transfers,
- transfer values,
- international corridors,
- payment transactions,
- subscriptions,
- potentially suspicious financial activity.

### Customer Support Data

Includes:

- support tickets,
- complaint categories,
- resolution times,
- priorities,
- satisfaction scores,
- fraud-related support signals.

As the company expanded into additional services, the data platform needed to support more than traditional reporting.

It also needed to provide a reliable foundation for:

- Customer 360 analytics
- Revenue analysis
- Network-quality monitoring
- Remittance-corridor analysis
- Fraud prevention
- Machine learning

---

# 3. Problem Statement

Rebtel's legacy data platform had become increasingly complex and maintenance-heavy because multiple technologies were involved in ingestion, transformation, orchestration, and infrastructure management.

Transformation logic was distributed across different tools, while limited documentation, testing, version control, CI/CD, and data lineage made debugging and root-cause analysis difficult.

Infrastructure incidents also reduced business confidence in analytical data and required significant engineering effort to validate whether reported numbers were correct.

As a result, the data team spent substantial time maintaining infrastructure instead of focusing on data products, business analytics, and advanced use cases such as machine-learning-based fraud prevention.

> **The problem was not the availability of data. The problem was managing that data reliably, transparently, and efficiently.**

---

# 4. Legacy Data Stack Challenges

## 4.1 Complex Technology Stack

The legacy Rebtel environment involved multiple technologies, including:

- Matillion
- dbt Core
- Snowflake
- Airflow
- Kubernetes
- Azure infrastructure

Airflow was hosted on Kubernetes within Azure, which meant the data team was responsible for maintaining not only analytical workloads but also significant infrastructure.

This resulted in operational complexity and multiple possible failure points.

---

## 4.2 High Maintenance Overhead

A significant amount of engineering time was spent maintaining:

- Airflow
- infrastructure components
- pipeline dependencies
- legacy jobs
- platform upgrades

This reduced the amount of time available for developing new business-facing data products.

---

## 4.3 Fragmented Transformation Logic

Transformation responsibilities existed in both:

- Matillion
- dbt

This created duplicated and fragmented business logic.

Instead of having one clearly governed transformation layer, the team had to understand transformations across different technologies.

This made:

- debugging,
- maintenance,
- dependency tracking,
- onboarding,
- and root-cause analysis

more difficult.

---

## 4.4 Limited Documentation and Testing

The legacy environment lacked strong engineering practices around:

- automated testing,
- documentation,
- version control,
- CI/CD,
- code-quality enforcement,
- lineage.

Without proper documentation and lineage, determining exactly how a business metric had been calculated could require significant manual investigation.

---

## 4.5 Data Trust Issues

Repeated infrastructure incidents eventually affected stakeholder confidence.

Business users frequently needed confirmation that reported data was correct.

For the data team, answering a simple question such as:

> "Is this number correct?"

could require hours of investigation across pipelines and transformations.

The technical problem had therefore evolved into a **data trust problem**.

---

## 4.6 Critical Pipeline Failure

One major incident highlighted the limitations of the legacy architecture.

A roughly **two-hour ingestion job failure affected around 70 tables**.

A critical accounting table alone required approximately two weeks of recovery work.

The team also discovered that rerunning historical transformations through the existing Matillion implementation could require weeks or even months.

The difficulty of recovering historical data became a major trigger for moving away from the legacy approach.

---

## 4.7 Limited Advanced Analytics

Infrastructure instability had another important consequence.

The team had less time and confidence to work on advanced analytical initiatives.

Machine-learning projects, including fraud prevention, were difficult to begin when the team could not always guarantee that upstream data was complete and reliable.

This showed an important relationship:

```text
Unreliable Data
      ↓
Low Data Trust
      ↓
Difficult Analytics
      ↓
Difficult Machine Learning
```

---

# 5. Original Rebtel Architecture

<img width="1215" height="658" alt="image" src="https://github.com/user-attachments/assets/dd681ffd-f485-4cf6-b8f3-3f0f55bd8cb3" />
**Figure 1 — Original Rebtel legacy architecture showing multiple infrastructure and transformation dependencies.**

---

# 6. Rebtel's Modernization Approach

The Rebtel data team began by mapping the complete architecture and identifying unnecessary dependencies and overlapping responsibilities.

A major architectural principle emerged:

> **Separate extraction and loading from transformation.**

Instead of maintaining a large platform where ingestion, scheduling, and transformation responsibilities overlapped, the architecture was simplified into clearer layers.

The transformation logic was consolidated around **dbt**, while ingestion responsibilities were separated.

Rebtel also moved from **dbt Core to dbt Cloud** and used **Stitch** for ingestion while continuing to use Snowflake as part of its analytical platform.

The simplified conceptual architecture became:

```text
Source Systems
      ↓
Extract & Load
      ↓
Data Warehouse
      ↓
dbt Transformation
      ↓
Analytics
```

This separation reduced infrastructure responsibility while providing a more transparent transformation workflow.

---

# 7. Modern Rebtel Architecture

<img width="1208" height="618" alt="image" src="https://github.com/user-attachments/assets/1b0f3fef-d299-4cdd-aac6-c30f5d07ebe6" />

**Figure 2 — Rebtel's simplified modern architecture after separating ingestion and transformation responsibilities.**

---

# 8. Reported Business Outcomes

The original Rebtel case study reported several measurable improvements after modernization.

| Outcome | Reported Result |
|---|---:|
| Licensing / infrastructure cost reduction | **80%** |
| New data stack implementation | **6 months** |
| Infrastructure maintenance saved | **3–4 weeks/year** |

In addition to these quantitative outcomes, the new architecture provided:

- improved documentation,
- stronger testing,
- improved data lineage,
- better engineering standards,
- reduced infrastructure maintenance,
- increased confidence in analytical data,
- greater capacity for advanced analytics.

The improved data foundation also gave the team more capacity to explore machine-learning-based fraud prevention.

> **Note:** These are reported outcomes from the original Rebtel/dbt case study and should not be confused with metrics from the GCP implementation described below.

---

# 9. Our GCP-Based Implementation

The original Rebtel modernization inspired the architecture implemented in this project.

The objective was **not to claim that Rebtel currently uses this exact GCP architecture**.

Instead, the project applies the same architectural principles to a modern Google Cloud environment.

The implementation focuses on:

1. separating ingestion from transformation,
2. centralizing analytical data,
3. using dbt as the transformation layer,
4. creating reusable business-ready marts,
5. supporting both analytics and machine learning,
6. providing an interactive business-intelligence layer.

The resulting platform combines:

```text
GCP
+
BigQuery
+
Cloud Storage
+
Pub/Sub
+
Airbyte
+
dbt
+
Python
+
Scikit-learn
+
Streamlit
+
Plotly
```

---
# 10. Proposed Architecture

The proposed solution is presented in two views: the core data engineering architecture and the extended architecture including the machine learning fraud-detection layer.

## 10.1 Core Data Engineering Architecture

<p align="center">
  <img src="https://github.com/arhamsheikh17/telecom-project/blob/main/architecture/DBTCaseStudyArchitecture.drawio.png?raw=true" width="900">
</p>

<p align="center">
  <em>Figure 3 — Proposed GCP-based Rebtel Data Engineering Architecture.</em>
</p>

This view focuses on the core data platform, including ingestion, storage, BigQuery warehousing, dbt transformations, fact tables, Gold Marts, reporting views, and downstream analytics.

---

## 10.2 Extended Architecture with Machine Learning

<p align="center">
  <img src="https://github.com/arhamsheikh17/telecom-project/blob/main/architecture/DBTCaseStudyArchitectureWithML.png?raw=true" width="900">
</p>

<p align="center">
  <em>Figure 4 — Extended Rebtel Data Intelligence Architecture with ML-based fraud detection.</em>
</p>

This architecture extends the core data platform by connecting the `mart_fraud_prevention` Gold Mart to the machine learning pipeline for feature preparation, model training, evaluation, fraud prediction, and Streamlit-based fraud intelligence.---

# 11. End-to-End Data Flow

The platform follows a layered data flow from source ingestion to analytics and fraud detection.

Data enters the platform from four main sources: Zendesk support data, telecom CDR events, money-transfer events, and batch payment files. SaaS data is ingested through Airbyte, while streaming events are handled through Google Cloud Pub/Sub. Batch and streamed files are landed in Google Cloud Storage before being loaded into BigQuery.

Once the data reaches BigQuery, dbt manages the transformation workflow. Raw records are first cleaned and standardized in the staging layer, then aggregated into fact tables, and finally transformed into business-ready Gold Marts and reporting views.

The Gold Marts support two downstream paths:

1. **Business Analytics** — Customer, revenue, network, corridor, and fraud-related analytics are consumed by the Streamlit BI application.
2. **Fraud Detection** — `mart_fraud_prevention` is used as the source for the machine-learning pipeline, where 16 features are prepared, three classification models are evaluated, and the best-performing model is selected using F1 Score.

The overall flow is:

```text
Source Systems
    |
    v
Airbyte / Pub/Sub / Batch Loading
    |
    v
Google Cloud Storage
    |
    v
BigQuery Raw Data
    |
    v
dbt Transformation
    |
    +--> Staging
    |       |
    |       v
    +--> Fact Tables
            |
            v
        Gold Marts
            |
        +---+----------------------+
        |                          |
        v                          v
 Business Analytics       Fraud Prevention Mart
        |                          |
        |                    16 ML Features
        |                          |
        |                    70/30 Split
        |                          |
        |                 3 Classification Models
        |                          |
        |                    Model Evaluation
        |                          |
        |                   Best F1 Model
        |                          |
        |                   Fraud Prediction
        |                          |
        +------------+-------------+
                     |
                     v
              Streamlit BI Hub

# 12. Data Sources

The project uses multiple data-delivery patterns to represent a realistic telecom and fintech environment.

## 12.1 Zendesk SaaS API

Represents customer-support data.

Typical information includes:

- support tickets,
- ticket categories,
- ticket priorities,
- ticket status,
- resolution information,
- customer satisfaction,
- fraud-related complaints.

---

## 12.2 Telecom CDR Events

Call Detail Records represent telecom activity.

They support metrics such as:

- total calls,
- failed calls,
- connection success,
- call duration,
- delivery rates,
- quality scores,
- poor-quality calls.

These records are modeled as streaming events.

---

## 12.3 Money Transfer Events

Money-transfer events represent the fintech/remittance domain.

They provide information including:

- total transfers,
- transfer amount,
- sender/receiver corridor,
- average transfer size,
- unusually large transfers,
- suspicious transfers,
- fraud indicators.

These events are also modeled as streaming data.

---

## 12.4 Payment CSV Data

Payments are represented as batch data.

They provide information related to:

- successful payments,
- failed payments,
- subscription plans,
- payment amounts,
- revenue,
- customer economics.

The platform therefore demonstrates three important ingestion patterns:

```text
SaaS + Streaming + Batch
```

---

# 13. Ingestion Layer

The ingestion layer is intentionally separated from analytical transformation logic.

## Airbyte

Airbyte is used for SaaS-oriented ingestion, particularly Zendesk support data.

## Google Cloud Pub/Sub

Pub/Sub is used for streaming:

- telecom CDR events,
- money-transfer events.

## Python Utilities

Python scripts support operations including:

- synthetic event generation,
- Pub/Sub publishing,
- file loading,
- GCS operations,
- BigQuery loading.

The principle is:

> **Ingestion tools should move data. Business transformation logic should remain inside dbt.**

---

# 14. Google Cloud Storage

Google Cloud Storage acts as the landing zone for incoming files and streamed events.

The implementation logically separates data into:

```text
/stream/
/batch/
```

### `/stream/`

Used for streamed event data such as:

- telecom CDR events,
- transfer events.

### `/batch/`

Used for batch datasets such as:

- payment CSV files.

This layer provides separation between data ingestion and warehouse transformation.

---

# 15. BigQuery Data Warehouse

Google BigQuery acts as the central analytical warehouse.

Raw data is organized into source-oriented datasets including:

```text
rebtel_raw_airbyte
rebtel_raw_stream
rebtel_raw_batch
```

Transformed analytical models are stored in:

```text
rebtel_analytics
```

Conceptually:

```text
Raw Source Datasets
        ↓
      dbt
        ↓
rebtel_analytics
```

BigQuery provides:

- scalable SQL execution,
- analytical storage,
- warehouse compute,
- integration with Python,
- integration with dbt,
- downstream access for Streamlit and machine learning.

---

# 16. dbt Transformation Layer

dbt acts as the central **Transform** component of the ELT architecture.

It is important to distinguish the responsibilities of dbt and BigQuery.

### BigQuery

Provides:

- storage,
- SQL execution,
- analytical compute.

### dbt

Provides:

- SQL model organization,
- transformation logic,
- dependencies,
- reusable models,
- testing,
- documentation,
- lineage.

The SQL transformations are executed inside BigQuery.

The project follows four transformation layers:

```text
Raw Data
   ↓
Staging
   ↓
Facts
   ↓
Gold Marts
   ↓
Reporting Views
```

This creates one organized transformation workflow instead of distributing analytical logic across ingestion tools.

---

# 17. Staging Layer

Staging models clean and standardize source data before aggregation.

Typical operations include:

- null handling,
- trimming whitespace,
- standardizing text,
- type casting,
- timestamp conversion,
- categorization,
- derived attributes.

The main staging models are:

    Staging Model                                  Purpose 
`stg_airbyte_zendesk`                Cleans and standardizes Zendesk ticket data 
`stg_stream_cdrs`                    Cleans telecom CDR events 
`stg_stream_transfers`               Standardizes remittance-transfer events 
`stg_batch_payments`                 Cleans and standardizes batch payment data 

Additional attributes are also derived at this layer, such as:

- call-duration buckets,
- quality tiers,
- transfer-size tiers,
- transfer corridors,
- resolution hours,
- payment-success flags.

---

# 18. Fact Tables

After staging, reusable business-level fact models are created.

The project contains four primary fact tables.

### `fct_telecom_calls`

Aggregates telecom activity and metrics including:

- total calls,
- failed calls,
- call-failure rates,
- delivery rates,
- quality information.

### `fct_financial_transfers`

Aggregates money-transfer activity including:

- total transfers,
- transfer value,
- average transfer value,
- suspicious transfers,
- large transfers.

### `fct_payments`

Contains aggregated payment and revenue information.

### `fct_support_tickets`

Aggregates customer-support interactions including:

- support-ticket counts,
- fraud-related tickets,
- satisfaction information.

The purpose of fact tables is to create reusable metrics instead of recalculating the same business logic repeatedly.

---

# 19. Gold Analytics Marts

The fact layer feeds **five business-ready analytical marts**.

---

## 19.1 Fraud Prevention Mart

```text
mart_fraud_prevention
```

Combines fraud-related signals across telecom, financial, and support domains.

It provides the analytical foundation for:

- fraud-risk analysis,
- high-risk user identification,
- fraud-signal analysis,
- machine-learning fraud detection.

---

## 19.2 Customer 360 Mart

```text
mart_customer_360
```

Creates a consolidated customer-level analytical view.

It supports:

- customer behavior analysis,
- engagement,
- customer health,
- satisfaction,
- segmentation,
- churn-risk analysis.

---

## 19.3 Revenue Analytics Mart

```text
mart_revenue_analytics
```

Supports financial analysis including:

- revenue,
- payment performance,
- revenue per call,
- revenue per transfer,
- subscription performance,
- estimated Customer Lifetime Value.

---

## 19.4 Network Quality Mart

```text
mart_network_quality
```

Supports telecom network and service-quality monitoring.

Metrics include:

- call success,
- failed calls,
- MOS scores,
- connection rates,
- route quality,
- call-duration profiling.

---

## 19.5 Corridor Analytics Mart

```text
mart_corridor_analytics
```

Provides international remittance intelligence.

It supports:

- transaction volume by corridor,
- unique senders,
- average transfer size,
- fraud rates,
- high-risk corridor identification.

---

# 20. Reporting Views

Lightweight analytical views are created above the Gold Marts for common dashboard queries.

The implementation includes:

      View                                          Purpose 
`vw_fraud_summary`                  Summarizes fraud-risk distribution 
`vw_customer_health`                Provides customer-health summaries 
`vw_revenue_by_plan`                Aggregates revenue by subscription plan 
`vw_corridor_top20`                 Identifies leading remittance corridors 

These views simplify common downstream analytical queries.

---

# 21. Machine Learning Fraud Detection

The project extends the data platform with a machine-learning fraud-detection workflow.

An important architectural decision is that ML does **not consume raw operational data directly**.

Instead:

```text
Raw Data
   ↓
dbt Transformation
   ↓
Fraud Prevention Mart
   ↓
Machine Learning
```

The ML source is:

```text
telecom-project-504210
.rebtel_analytics
.mart_fraud_prevention
```

This ensures that machine learning consumes data that has already passed through the analytical transformation layer.

---

# 22. ML Features

The model uses **16 features**.

## Telecom Features

1. `total_calls`
2. `failed_calls`
3. `call_failure_rate_pct`
4. `avg_quality_score`
5. `avg_delivery_rate_pct`
6. `poor_quality_calls`

## Financial Features

7. `total_transfers`
8. `total_transfer_usd`
9. `avg_transfer_usd`
10. `fraud_transfers`
11. `fraud_rate_pct`
12. `very_large_transfers`

## Support Features

13. `support_tickets`
14. `fraud_tickets`
15. `avg_satisfaction_score`
16. `total_fraud_signals`

Missing values in the selected features are filled with zero before model training.

---

# 23. Target Definition

The ML problem is treated as a **binary classification problem**.

The target is:

```text
is_fraud
```

where:

```text
1 = Fraud
0 = Safe / Non-Fraud
```

The label is derived from `fraud_risk_level`.

```text
CRITICAL_RISK
      OR
HIGH_RISK_FRAUD
      ↓
is_fraud = 1
```

Other risk categories are mapped to:

```text
is_fraud = 0
```

The important distinction is:

```text
16 Features = Model Inputs (X)

is_fraud = Target / Label (y)
```

The model learns patterns in the 16 features that are associated with historical fraud and non-fraud labels.

---

# 24. Train-Test Split

The dataset is divided into:

```text
70% Training Data
30% Testing Data
```

The training data is used to teach the models.

The testing data remains unseen during training and is later used to evaluate model performance.

Conceptually:

```text
Historical Labeled Dataset
           ↓
       70% / 30%
       ↙       ↘
 Training     Testing
 X_train      X_test
 y_train      y_test
```

A stratified split is used when sufficient positive fraud samples exist so that fraud and non-fraud proportions remain reasonably consistent across training and testing sets.

A fixed:

```text
random_state = 42
```

is used for reproducibility.

---

# 25. Machine Learning Models

Three classification algorithms are evaluated independently.

---

## 25.1 Logistic Regression

Logistic Regression acts as a relatively simple **baseline classifier**.

It learns a weighted relationship between input features and the probability of fraud.

Using a baseline model makes it easier to determine whether more complex tree-based models provide meaningful improvement.

Feature scaling using `StandardScaler` is applied for Logistic Regression.

---

## 25.2 Random Forest

Random Forest combines multiple randomized Decision Trees.

The implementation uses:

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42,
    class_weight="balanced"
)
```

The 100 trees make predictions based on different data and feature combinations.

Their results are combined to produce the final classification.

---

## 25.3 Gradient Boosting

Gradient Boosting also uses Decision Trees but follows a different training strategy.

Instead of building trees largely independently, it builds them **sequentially**.

Each new tree attempts to reduce the remaining prediction errors of the current ensemble.

The implementation uses:

```python
GradientBoostingClassifier(
    n_estimators=100,
    random_state=42
)
```

Conceptually:

```text
Initial Prediction
       ↓
Tree 1
       ↓
Remaining Error
       ↓
Tree 2 Correction
       ↓
Remaining Error
       ↓
Tree 3 Correction
       ↓
...
       ↓
Final Strong Classifier
```

---

# 26. Model Evaluation

After training, the same unseen test dataset is used to evaluate all three models.

Each model generates:

```text
y_pred
```

which is compared against:

```text
y_test
```

This produces four possible outcomes.

     Result                                   Meaning 
True Positive (TP)                Fraud correctly predicted as Fraud 
True Negative (TN)                Safe correctly predicted as Safe 
False Positive (FP)               Safe incorrectly predicted as Fraud 
False Negative (FN)               Fraud incorrectly predicted as Safe 

From these results, several metrics are calculated.

---

## Accuracy

Measures overall prediction correctness.

```text
Accuracy = (TP + TN) / Total Predictions
```

In simple terms:

> **Out of all predictions, how many were correct?**

---

## Precision

Measures how reliable Fraud predictions are.

```text
Precision = TP / (TP + FP)
```

In simple terms:

> **Of everyone predicted as Fraud, how many were actually Fraud?**

---

## Recall

Measures how many actual Fraud cases were detected.

```text
Recall = TP / (TP + FN)
```

In simple terms:

> **Of all actual Fraud cases, how many did the model catch?**

---

## F1 Score

F1 combines Precision and Recall using their harmonic mean.

```text
F1 = 2 × (Precision × Recall)
     -------------------------
       Precision + Recall
```

It provides a single measure of the balance between:

- catching actual fraud,
- avoiding unnecessary false fraud alerts.

---

## ROC-AUC

ROC-AUC measures how effectively the model distinguishes Fraud from Safe observations across different classification thresholds.

---

## Confusion Matrix

The Confusion Matrix provides a direct view of:

```text
TP   FP
FN   TN
```

and helps explain the specific kinds of errors made by the model.

---

# 27. Model Selection

All three models are compared using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

The primary model-selection metric used in this implementation is:

> **F1 Score**

This is useful for fraud classification because Accuracy alone can be misleading when one class is much more common than another.

For example:

```text
990 Safe
10 Fraud
```

A model that predicts every customer as Safe would achieve:

```text
99% Accuracy
```

but catch:

```text
0 Fraud Cases
```

Therefore, Precision and Recall must also be considered.

The implementation selects:

```text
Highest F1 Score
       ↓
Best Model
```

The selected model is then saved as a serialized `.pkl` artifact for reuse.

---

# 28. Streamlit Analytics Hub

The final consumption layer is implemented using:

- Streamlit
- Plotly
- Python
- BigQuery

The dashboard combines two analytical paths.

## Business Intelligence Path

```text
Gold Marts
     ↓
Reporting / Analytics
     ↓
Streamlit
```

This provides analysis for:

- Fraud Risk
- Customer 360
- Revenue
- Network Quality
- Remittance Corridors

---

## Machine Learning Path

```text
Fraud Prevention Mart
        ↓
Machine Learning
        ↓
Fraud Intelligence
        ↓
Streamlit
```

This allows business analytics and ML fraud intelligence to exist within the same platform.

---

# 29. Technology Stack

    Layer                                                          Technology                                                  Purpose 
Cloud Platform                                               Google Cloud Platform                                     Core cloud environment 
Data Warehouse                                                      BigQuery                                        Analytical storage and compute 
Object Storage                                                Google Cloud Storage                                    Batch and streaming landing 
Streaming                                                     Google Cloud Pub/Sub                                          Event streaming 
SaaS Ingestion                                                       Airbyte                                                Zendesk ingestion 
Transformation                                                         dbt                                          SQL modeling, testing, lineage 
Programming                                                           Python                                          Pipeline and ML development 
Query Language                                                          SQL                                            Transformation and analytics 
Data Processing                                                       Pandas                                               ML data preparation 
Machine Learning                                                  Scikit-learn                                             Fraud classification 
BI Application                                                      Streamlit                                       Interactive analytical application 
Visualization                                                         Plotly                                                Interactive charts 

---

# 30. Implementation Scope

The completed implementation contains:

### 4 Fact Tables

```text
fct_telecom_calls
fct_financial_transfers
fct_payments
fct_support_tickets
```

### 5 Analytics Marts

```text
mart_fraud_prevention
mart_customer_360
mart_revenue_analytics
mart_network_quality
mart_corridor_analytics
```

### 4 Reporting Views

```text
vw_fraud_summary
vw_customer_health
vw_revenue_by_plan
vw_corridor_top20
```

### Machine Learning

```text
16 Features
3 Classification Models
70/30 Train-Test Split
F1-Based Model Selection
```

### ML Models

```text
Logistic Regression
Random Forest
Gradient Boosting
```

These numbers describe the **scope of this project implementation**, not Rebtel's production environment.

---

# 31. Key Architectural Benefits

## Decoupled

Ingestion is separated from transformation logic.

```text
Ingestion
   ≠
Business Transformation
```

Airbyte and Pub/Sub move data, while dbt manages business transformation.

---

## Governed

dbt provides a structured transformation layer with:

- reusable models,
- dependencies,
- tests,
- documentation,
- lineage.

---

## Scalable

GCP services provide scalable storage, streaming, and analytical compute.

---

## Business Ready

Raw data is transformed into purpose-specific analytical marts instead of being exposed directly to business users.

---

## ML Ready

Machine learning consumes an analytical Gold Mart instead of rebuilding transformations directly from raw sources.

---

## Reusable

The same governed data products can serve:

```text
Business Intelligence
        +
Machine Learning
```

This reduces duplicated analytical logic.

---

# 32. Limitations and Production Considerations

The ML component should currently be considered a **case-study / demonstration implementation**, rather than a production fraud-detection system.

One important limitation is the relationship between the target and selected features.

The target:

```text
is_fraud
```

is derived from:

```text
fraud_risk_level
```

while some features already contain strong fraud-related information, including:

```text
fraud_transfers
fraud_rate_pct
fraud_tickets
total_fraud_signals
```

This may introduce strong correlation or potential **target leakage**.

Therefore, extremely high model performance should not automatically be interpreted as real-world generalization performance.

A production system should preferably use independently confirmed fraud outcomes as ground-truth labels.

Additional production validation should include:

- target leakage analysis,
- cross-validation,
- temporal validation,
- independent fraud labels,
- threshold optimization,
- class-imbalance analysis,
- drift detection,
- experiment tracking,
- model versioning,
- retraining strategies.

---

# 33. Future Improvements

The project can be extended in several areas.

## 33.1 Production Orchestration

Introduce a production-grade orchestration layer for:

- scheduling,
- dependencies,
- retries,
- failure handling,
- monitoring.

---

## 33.2 Stronger dbt Data Quality

Expand tests including:

- `not_null`
- `unique`
- relationships
- accepted values
- source freshness
- model contracts

---

## 33.3 CI/CD

Introduce automated validation.

```text
Pull Request
      ↓
dbt Build
      ↓
Tests
      ↓
Code Quality Checks
      ↓
Deployment
```

---

## 33.4 Incremental Models

Large Fact and Mart models could use incremental materializations instead of rebuilding complete datasets.

---

## 33.5 BigQuery Optimization

Future optimization could include:

- partitioning,
- clustering,
- query-cost monitoring,
- optimized materializations.

---

## 33.6 ML Improvements

The ML pipeline can be extended through:

- cross-validation,
- hyperparameter tuning,
- threshold optimization,
- additional feature engineering,
- independent fraud labels,
- experiment tracking.

---

## 33.7 ML Lifecycle Management

A production system could add:

```text
Model Training
      ↓
Validation
      ↓
Model Registry
      ↓
Deployment
      ↓
Monitoring
      ↓
Drift Detection
      ↓
Retraining
```

---

# 34. Key Learnings

This case study demonstrates that modernizing a data platform is not simply about replacing old technologies with newer technologies.

The larger objective is to improve **architectural clarity**.

A successful data platform should clearly define responsibilities.

### Ingestion tools should ingest.

### Storage systems should store.

### Warehouses should provide analytical compute.

### dbt should organize transformation logic.

### Gold Marts should provide business-ready data.

### Machine Learning should consume governed data.

### BI applications should deliver insights to users.

The complete architecture therefore becomes easier to:

- understand,
- maintain,
- debug,
- test,
- extend,
- govern.

---

# 35. Conclusion

The Rebtel case study demonstrates an important transition in modern data engineering:

> **From maintaining infrastructure to building valuable data products.**

Rebtel's legacy data environment contained multiple infrastructure dependencies, fragmented transformation logic, and limited engineering standards.

These challenges created:

- high maintenance overhead,
- pipeline failures,
- difficult recovery,
- limited lineage,
- lower confidence in analytical data,
- less time for advanced use cases.

The modernization strategy focused on simplifying the platform and separating extraction/loading responsibilities from transformation.

This allowed dbt to become the central transformation layer and gave the data team a more transparent and governed workflow.

The project presented here extends those architectural principles through a GCP-based implementation.

The resulting platform integrates:

```text
Airbyte
   +
Pub/Sub
   +
Google Cloud Storage
   +
BigQuery
   +
dbt
   +
Scikit-learn
   +
Streamlit
```

to create an end-to-end data platform capable of transforming telecom, remittance, payment, and support data into:

- standardized datasets,
- reusable Fact Tables,
- business-ready Gold Marts,
- analytical reporting views,
- executive dashboards,
- machine-learning fraud intelligence.

The final platform is designed around four core qualities:

### Scalable

Cloud-native storage, streaming, and warehouse compute.

### Governed

Centralized dbt transformation, testing, documentation, and lineage.

### Business Ready

Purpose-built analytical marts for fraud, customers, revenue, networks, and remittances.

### Intelligent

A shared analytical foundation supporting both business intelligence and machine learning.

---

# Architecture Summary

The complete evolution of the case study can be viewed as:

```text
REBTEL LEGACY ARCHITECTURE
          ↓
   Identified Problems
          ↓
Complexity • Maintenance
Low Data Trust • Failures
          ↓
REBTEL MODERNIZATION
          ↓
Separate EL from Transform
          ↓
Centralize Transformations in dbt
          ↓
OUR CASE-STUDY EXTENSION
          ↓
GCP + BigQuery + dbt
          ↓
Staging → Facts → Gold Marts
          ↓
┌───────────────────────────┐
│                           │
Business Analytics      ML Fraud Detection
│                           │
└─────────────┬─────────────┘
              ↓
        Streamlit BI Hub
```

---

# Project Summary

| Component | Implementation |
|---|---|
| Data Sources | Zendesk, CDRs, Transfers, Payments |
| Ingestion Types | SaaS, Streaming, Batch |
| Streaming | Google Cloud Pub/Sub |
| Landing | Google Cloud Storage |
| Warehouse | Google BigQuery |
| Transformation | dbt |
| Fact Tables | 4 |
| Gold Marts | 5 |
| Reporting Views | 4 |
| Fraud Features | 16 |
| ML Models | 3 |
| Primary Model Metric | F1 Score |
| Analytics | Streamlit + Plotly |

---

# References

## Original Rebtel Case Study Reference Url

[reference url](https://www.getdbt.com/case-studies/rebtel)

## Disclaimer

This project is an educational and engineering case-study implementation inspired by the publicly available Rebtel/dbt modernization case study.

The GCP architecture, BigQuery implementation, analytical marts, machine-learning pipeline, and Streamlit application documented here represent the project implementation and should not be interpreted as Rebtel's current production architecture.

Reported metrics such as the **80% cost reduction**, **3–4 weeks of annual maintenance savings**, and **six-month migration timeline** originate from the original Rebtel/dbt case study.

---

## Author

**Arham Sheikh**  
Data Engineer

**Project Focus:** Data Engineering • Cloud ELT • dbt Analytics • Machine Learning