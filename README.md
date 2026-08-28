# Sales Data Pipeline -- GCP

## 📌 Project Overview

This project implements a **manual batch sales data pipeline on Google
Cloud Platform (GCP)**.

The source data is available as CSV files on a local machine. The
pipeline uploads the files to **Google Cloud Storage (GCS)**, loads them
into **BigQuery Raw**, transforms and cleans the data into the
**Refine** layer, performs data auditing, and creates an **Authorized
Views** layer for business consumption.

The project is implemented using **Python, BigQuery SQL, and the Google
Cloud Python SDK** in a Jupyter Notebook.

---

## 🏗️ Architecture

```text
Local CSV Files
      │
      ▼
Google Cloud Storage (GCS)
      │
      ▼
┌───────────────────────────────┐
│ BigQuery                      │
│                               │
│  Raw Layer                    │
│  raw_sales                    │
│       │                       │
│       ├── Raw Audit           │
│       │                       │
│       ▼                       │
│  Refine Layer                 │
│  refine_sales                 │
│       │                       │
│       ├── Refine Audit        │
│       │                       │
│       ▼                       │
│  Authorized Views             │
│  auth_views_sales             │
└───────────────────────────────┘
      │
      ▼
Business / Analytics Consumption
```

---

## 📂 Project Structure

```text
sales_pipeline/
│
├── .venv/
│
├── dataset/
│   ├── customers.csv
│   ├── products.csv
│   ├── sales_transactions.csv
│   └── stores.csv
│
├── DIS_sheet/
│   ├── customers_mapping.csv
│   ├── products_mapping.csv
│   ├── sales_transactions_mapping.csv
│   └── stores_mapping.csv
│
├── src/
│
├── sales_pipeline.ipynb
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## 📊 Source Datasets

The pipeline uses four source datasets.

### Customers

Column Description

---

customer_id Customer identifier
customer_name Customer name
email Customer email
phone Customer phone number
address Customer address
join_date Customer joining date

### Products

Column Description

---

product_id Product identifier
product_name Product name
category Product category
price Product price

### Sales Transactions

Column Description

---

transaction_id Transaction identifier
product_id Product identifier
store_id Store identifier
customer_id Customer identifier
quantity Quantity sold
sale_date Transaction date
sale_amount Sale amount

### Stores

Column Description

---

store_id Store identifier
store_name Store name
location Store location
store_type Store type

---

# 🧰 Technologies Used

- **Python**
- **Google Cloud Storage (GCS)**
- **Google BigQuery**
- **BigQuery SQL**
- **Google Cloud Python SDK**
- **Jupyter Notebook**
- **VS Code**
- **Virtual Environment (`.venv`)**

Python libraries used:

```text
google-cloud-bigquery
google-cloud-storage
google-auth
```

---

# 🔐 Authentication

The notebook uses a Google Cloud service-account JSON key to create
authenticated BigQuery and GCS clients.

Example:

```python
from google.oauth2 import service_account
from google.cloud import bigquery
from google.cloud import storage

credentials = service_account.Credentials.from_service_account_file(
    KEY_PATH
)

client = bigquery.Client(
    credentials=credentials,
    project=credentials.project_id
)

storage_client = storage.Client(
    credentials=credentials,
    project=credentials.project_id
)
```

> **Security:** Never commit service-account JSON keys to GitHub. Store
> credentials securely and add credential files to `.gitignore`.

---

# 🔄 End-to-End Pipeline

```text
1. Local CSV files
        ↓
2. Upload files to GCS
        ↓
3. Create BigQuery datasets
        ↓
4. Load GCS files into Raw layer
        ↓
5. Audit Raw layer
        ↓
6. Transform Raw → Refine
        ↓
7. Audit Refine layer
        ↓
8. Create Authorized Views
        ↓
9. Business/Analytics consumption
```

---

# 📈 Data Quality / Audit Approach

The project uses audit tables to monitor:

- Dataset name
- Table name
- Audit date
- Total record count
- User/team responsible for the audit

This provides a basic mechanism to verify that data was successfully
loaded between layers.

---

# 🎯 Project Objectives

The main objectives of this project are:

1.  Practice loading local data into GCS.
2.  Learn GCS-to-BigQuery ingestion.
3.  Implement Raw and Refine data layers.
4.  Apply SQL-based data cleansing and type conversion.
5.  Implement audit tables for data validation.
6.  Create business-facing BigQuery views.
7.  Work with the Google Cloud Python SDK.
8.  Understand a basic cloud data engineering architecture.

---

# 🚀 Future Enhancements

The current implementation is a **manual notebook-based pipeline**.
Possible production-oriented improvements include:

- Apache Airflow / Cloud Composer orchestration
- Automated scheduling
- Incremental data loading
- Error handling and retry mechanisms
- Data quality checks
- Schema evolution handling
- Partitioning and clustering
- Centralized logging
- Secret Manager for credentials
- CI/CD deployment
- Monitoring and alerting
- dbt-based transformation management

---

# 📁 Main Notebook

The complete implementation is available in:

```text
sales_pipeline.ipynb
```

The notebook demonstrates the GCS upload, BigQuery dataset/table
creation, Raw loading, auditing, Refine transformations, and Authorized
View creation.

---

## 👨‍💻 Author

**SASI SAI DIVI**

### Role Focus

**GCP Cloud Data Engineer**

### Skills Demonstrated

```text
Python
SQL
Google Cloud Storage
BigQuery
Data Warehousing
ETL / ELT
Data Quality & Auditing
```
