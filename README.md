# Indian E-Commerce Transaction Analysis — EDA Capstone Project

An end-to-end Exploratory Data Analysis (EDA) project using **Databricks, Apache Spark / PySpark, SQL, Python, Pandas and Matplotlib**. The project explores Indian e-commerce transactions and answers business questions about returns, delivery performance, payment methods, regional performance, customer value, seasonality and data anomalies.

**GitHub repository:** https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Technology Stack](#2-technology-stack)
- [3. Repository Structure](#3-repository-structure)
- [4. Databricks Architecture](#4-databricks-architecture)
- [5. Prerequisites](#5-prerequisites)
- [6. Step-by-Step Databricks Setup](#6-step-by-step-databricks-setup)
  - [Step 1 — Create a Databricks workspace](#step-1--create-a-databricks-workspace)
  - [Step 2 — Open the workspace and choose compute](#step-2--open-the-workspace-and-choose-compute)
  - [Step 3 — Connect the GitHub repository](#step-3--connect-the-github-repository)
  - [Step 4 — Run eda_sql.ipynb](#step-4--run-eda_sqlipynb)
  - [Step 5 — Upload the CSV dataset](#step-5--upload-the-csv-dataset)
  - [Step 6 — Run eda_01.ipynb](#step-6--run-eda_01ipynb)
  - [Step 7 — Run the analysis notebooks](#step-7--run-the-analysis-notebooks)
- [7. Notebook Execution Order](#7-notebook-execution-order)
- [8. Data Cleaning and Quality Checks](#8-data-cleaning-and-quality-checks)
- [9. Business Questions](#9-business-questions)
- [10. Verify Tables in Databricks](#10-verify-tables-in-databricks)
- [11. Common Errors and Solutions](#11-common-errors-and-solutions)
- [12. Cost Management](#12-cost-management)
- [13. Final Notes](#13-final-notes)

---

## 1. Project Overview

The project analyses an Indian e-commerce transactions dataset containing approximately **2 million transaction records** and 30 columns.

The main business objective is to understand the factors affecting e-commerce performance, especially the return rate, delivery experience, payment behaviour and customer value.

### Main analysis areas

| Area | Objective |
|---|---|
| Return Analysis | Understand return rates, reasons and possible root causes |
| Delivery Performance | Analyse delivery duration and delivery performance |
| Payment Mode Analysis | Compare transaction behaviour across payment methods |
| Regional Performance | Compare business performance across buyer and seller states |
| Category Performance | Compare product categories |
| Customer Segmentation & LTV | Understand customer groups and lifetime value |
| Time Series & Seasonality | Explore transaction trends over time |
| Outliers & Data Anomalies | Identify unusual or invalid data values |

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Cloud platform for data engineering and analytics |
| Unity Catalog | Manage catalogs, schemas, volumes and tables |
| Apache Spark | Distributed data processing |
| PySpark | Process large datasets using Python |
| Spark SQL | Query data stored in Delta tables |
| Python | General-purpose analysis |
| Pandas | Data inspection and small-result analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Delta Lake | Store tables in Delta format |

---

## 3. Repository Structure

The repository contains the following notebooks:

```text
EDA-CAPSTONE-PROJECT/
│
├── eda_sql.ipynb
├── eda_01.ipynb
├── eda_Q1 – Return Analysis.ipynb
├── EDA_RETURN_ANALYSIS.ipynb
│
├── CATEGORY PERFORMANCE.ipynb
├── CUSTOMER SEGMENTATION & LTV.ipynb
├── DELIVERY PERFORMANCE.ipynb
├── PAYMENT MODE ANALYSIS.ipynb
├── REGIONAL PERFORMANCE.ipynb
├── TIME SERIES & SEASONALITY.ipynb
├── OUTLIERS & DATA ANOMALIES.ipynb
│
└── README.md
```

> **Dataset note:** The CSV dataset is not included in the repository. You must obtain the project dataset separately and upload it to your Databricks Unity Catalog volume. The expected file name is `ecommerce-transactions-raw.csv`.

---

## 4. Databricks Architecture

This project uses a simple **Medallion Architecture**.

```text
                   CSV DATASET
                        |
                        v
                 UNITY CATALOG
                        |
                        v
                  RAW VOLUME
                        |
                        v
                 BRONZE LAYER
              Original transaction data
                        |
                        v
                 SILVER LAYER
              Cleaned transaction data
                        |
                        v
                   GOLD LAYER
             Analysis-ready summary tables
                        |
                        v
              Business Insights & Charts
```

### Catalog and schema structure

The SQL setup notebook creates this structure:

```text
eda_capstone_project_data
│
├── raw
│   └── raw                 (Unity Catalog Volume)
│
├── bronze
│   └── transactions
│
├── silver
│   └── ecommerce_transactions_clean
│
└── gold
    ├── return_rate_by_category
    └── other analysis summary tables
```

**What are these layers?**

- **Raw:** Stores the original CSV file without changing it.
- **Bronze:** Stores the source transactions in a Delta table.
- **Silver:** Stores cleaned and prepared transaction data.
- **Gold:** Stores aggregated tables designed for specific business questions and reporting.

---

## 5. Prerequisites

Before starting, you need:

1. A Databricks account.
2. Access to a Databricks workspace.
3. Permission to create a catalog, schemas and a Unity Catalog volume.
4. Access to compute (for example, Databricks serverless compute if enabled for your workspace).
5. A GitHub account.
6. The original `ecommerce-transactions-raw.csv` dataset.

**Important:** Unity Catalog features and available compute options depend on your Databricks workspace and account configuration. If you cannot create a catalog or volume, check your workspace permissions or ask the workspace administrator.

---

# 6. Step-by-Step Databricks Setup

Follow these steps in order if you are setting up the project for the first time.

## Step 1 — Create a Databricks workspace

1. Open the Databricks website: https://www.databricks.com/
2. Sign up or log in.
3. Open the Databricks account console.
4. Create a workspace using an available cloud provider and region.
5. Wait until the workspace is ready.
6. Open the workspace.

You should now see the Databricks workspace interface with options such as Workspace, Catalog, Compute and SQL Editor.

> The exact workspace creation process depends on the cloud provider and Databricks account type. Some users may already have a workspace provided by their organisation or course.

## Step 2 — Open the workspace and choose compute

1. Open your Databricks workspace.
2. Open **Compute** from the left navigation.
3. Choose an available compute option.
4. If your workspace provides serverless notebook compute, you can use it.
5. Otherwise, create or select an available cluster.
6. Wait until compute is ready.
7. When opening a notebook, connect it to the selected compute if it is not already connected.

For this project, use a compute configuration that can handle a dataset of approximately 2 million rows.

**Cost tip:** Stop or terminate dedicated compute when you finish working. Serverless compute may have different usage and billing behaviour, so review the usage details for your workspace.

## Step 3 — Connect the GitHub repository

The easiest way to bring all project notebooks into Databricks is by using **Git folders**.

1. Open **Workspace** in the Databricks left navigation.
2. Find the **Git folders** option or the Git folder creation option available in your workspace.
3. Select **Add Git folder**.
4. Choose GitHub as the Git provider.
5. If prompted, configure GitHub authentication.
6. Paste the repository URL:

   ```text
   https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT.git
   ```

7. Select the `main` branch.
8. Click **Create**.

After the repository is connected, you should see the project notebooks in your Databricks workspace.

**Alternative:** If Git folders are not available, download the notebooks from GitHub and import the `.ipynb` files into your Databricks Workspace.

Repository link: https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT

## Step 4 — Run `eda_sql.ipynb`

This is the first notebook to run for the project setup.

Notebook: [`eda_sql.ipynb`](https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT/blob/main/eda_sql.ipynb)

It creates the catalog, schemas and volume required by the remaining notebooks.

### 4.1 Open the notebook

1. Open the connected Git folder.
2. Click `eda_sql.ipynb`.
3. Confirm that the notebook language is SQL.
4. Connect the notebook to available compute if required.

### 4.2 Execute the setup cells

The first SQL cell creates the catalog, raw schema and raw volume:

```sql
CREATE CATALOG IF NOT EXISTS eda_capstone_project_data;

CREATE SCHEMA IF NOT EXISTS
eda_capstone_project_data.raw;

CREATE VOLUME IF NOT EXISTS
eda_capstone_project_data.raw.raw;
```

The next setup cell creates the Bronze, Silver and Gold schemas:

```sql
CREATE SCHEMA IF NOT EXISTS
eda_capstone_project_data.bronze;

CREATE SCHEMA IF NOT EXISTS
eda_capstone_project_data.silver;

CREATE SCHEMA IF NOT EXISTS
eda_capstone_project_data.gold;
```

Run these setup cells first.

### 4.3 Understand the SQL notebook

The notebook also contains example queries that read from:

```sql
eda_capstone_project_data.bronze.transactions
```

**Run those query cells only after the Bronze table has been created in Step 6.** The setup cells create the catalog, schemas and volume; they do not create the Bronze transaction table.

### 4.4 Verify the catalog

Open **Catalog** from the left navigation and refresh the catalog list.

You should find:

```text
eda_capstone_project_data
```

Inside it, verify the schemas:

- raw
- bronze
- silver
- gold

Inside the `raw` schema, verify that the `raw` volume exists.

---

## Step 5 — Upload the CSV dataset

The notebooks expect the dataset at this exact path:

```text
/Volumes/eda_capstone_project_data/raw/raw/ecommerce-transactions-raw.csv
```

### 5.1 Open the volume

1. Open **Catalog**.
2. Expand `eda_capstone_project_data`.
3. Expand the `raw` schema.
4. Open the `raw` volume.

### 5.2 Upload the file

1. Open the volume's file browser.
2. Select the upload option.
3. Choose the original CSV file:

   ```text
   ecommerce-transactions-raw.csv
   ```

4. Upload the file directly into the `raw` volume root.
5. Confirm that the file is visible.

### 5.3 Verify the file path

The complete path must be:

```text
/Volumes/eda_capstone_project_data/raw/raw/ecommerce-transactions-raw.csv
```

The following Python code can verify that the file exists:

```python
path = "/Volumes/eda_capstone_project_data/raw/raw/ecommerce-transactions-raw.csv"

display(dbutils.fs.ls(
    "/Volumes/eda_capstone_project_data/raw/raw/"
))
```

**Important:** Do not upload the CSV into the `bronze`, `silver` or `gold` schema. The project notebooks expect it in the `raw` volume.

---

## Step 6 — Run `eda_01.ipynb`

Notebook: [`eda_01.ipynb`](https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT/blob/main/eda_01.ipynb)

This notebook performs initial dataset exploration and creates the Bronze Delta table.

### 6.1 Import libraries

The notebook uses libraries such as:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

import pyspark

from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *
from pyspark.sql.window import Window
```

Databricks provides Spark and commonly used Python libraries in its runtime. If an import fails, check the runtime and library availability before installing anything.

### 6.2 Load the CSV file

The notebook reads the dataset using the Unity Catalog volume path:

```python
path = "/Volumes/eda_capstone_project_data/raw/raw/ecommerce-transactions-raw.csv"

df = spark.read.csv(
    path,
    header=True,
    inferSchema=True
)

display(df)
```

- `header=True` uses the first row as column names.
- `inferSchema=True` asks Spark to infer column data types.

### 6.3 Perform initial data exploration

The notebook checks:

```python
print("Total Rows:", df.count())
print("Total Columns:", len(df.columns))

print("Columns:", df.columns)

df.printSchema()

display(df.describe())
```

It also explores:

- Product category distribution.
- Payment mode distribution.
- Order status distribution.
- Buyer state distribution.
- Numeric column statistics.
- Missing values.
- Duplicate transaction IDs.
- Invalid discounts and prices.
- Invalid customer and seller ratings.

### 6.4 Create the Bronze table

The notebook saves the source data as a Delta table:

```python
df.write.format("delta") \
    .mode("overwrite") \
    .saveAsTable(
        "eda_capstone_project_data.bronze.transactions"
    )
```

Verify that the table exists:

```sql
SELECT *
FROM eda_capstone_project_data.bronze.transactions
LIMIT 10;
```

**Bronze layer created successfully!**

The Bronze table is the starting point for the analysis notebooks that read from the transaction table.

---

## Step 7 — Run the analysis notebooks

After the Bronze table is created, run the analysis notebooks.

### Recommended execution order

| Order | Notebook | Purpose |
|---:|---|---|
| 1 | `eda_sql.ipynb` | Create catalog, schemas and volume; run remaining SQL examples after Bronze exists |
| 2 | `eda_01.ipynb` | Load the CSV, profile the dataset and create the Bronze table |
| 3 | `eda_Q1 – Return Analysis.ipynb` | Initial return analysis using the Bronze table |
| 4 | `EDA_RETURN_ANALYSIS.ipynb` | Return analysis with data cleaning, Silver data and Gold summaries |
| 5 | `DELIVERY PERFORMANCE.ipynb` | Delivery performance analysis |
| 6 | `PAYMENT MODE ANALYSIS.ipynb` | Payment mode analysis |
| 7 | `REGIONAL PERFORMANCE.ipynb` | Regional performance analysis |
| 8 | `CATEGORY PERFORMANCE.ipynb` | Product category analysis |
| 9 | `CUSTOMER SEGMENTATION & LTV.ipynb` | Customer segmentation and lifetime value |
| 10 | `TIME SERIES & SEASONALITY.ipynb` | Time-based analysis and seasonal patterns |
| 11 | `OUTLIERS & DATA ANOMALIES.ipynb` | Outlier and anomaly analysis |

> **Notebook dependency note:** The order above is a practical starting sequence based on the notebook purposes and shared data setup. Before running an individual analysis notebook, check its first cells for the exact input table and path it expects. Run its prerequisite notebook first if it reads a Silver or Gold table that has not yet been created. The notebooks are separate analysis files; do not assume every notebook automatically creates all upstream tables.

### How to run each notebook

For every notebook:

1. Open the notebook in Databricks.
2. Select the required compute.
3. Check that the input table or file path exists.
4. Click **Run all**.
5. Wait for all cells to finish.
6. Review the output tables and charts.
7. If a cell fails, fix the error before moving to the next dependent notebook.

---

# 7. Notebook Execution Order

The overall workflow is:

```text
Create Databricks Workspace
          |
          v
Connect GitHub Repository
          |
          v
Run eda_sql.ipynb
          |
          v
Create Catalog, Schemas and Volume
          |
          v
Upload CSV to Raw Volume
          |
          v
Run eda_01.ipynb
          |
          v
Create Bronze Transactions Table
          |
          v
Run Analysis Notebooks
          |
          v
Clean Data for Return Analysis
          |
          v
Create Silver Table
          |
          v
Create Gold Summary Tables
          |
          v
Business Insights and Visualizations
```

### Important table names

| Layer | Full table name | Description |
|---|---|---|
| Bronze | `eda_capstone_project_data.bronze.transactions` | Source transaction data |
| Silver | `eda_capstone_project_data.silver.ecommerce_transactions_clean` | Cleaned transaction data created by the return-analysis workflow |
| Gold | `eda_capstone_project_data.gold.return_rate_by_category` | Return rate summary by category |

The Gold layer may contain additional summary tables created by the analysis notebooks.

---

## 8. Data Cleaning and Quality Checks

The initial EDA notebook identifies data quality issues. The return-analysis workflow in `EDA_RETURN_ANALYSIS.ipynb` demonstrates a raw-to-Silver cleaning process.

### 8.1 Duplicate records

The return-analysis notebook uses:

```python
dedup_df = raw_df.distinct()
```

This removes exact duplicate rows, where all column values are identical.

The notebook compares row counts before and after deduplication.

**Why remove duplicates?**

Duplicate transactions can inflate transaction counts, returned order counts and calculated return rates.

### 8.2 Missing values

The initial EDA notebook calculates missing values using Spark:

```python
from pyspark.sql.functions import *

null_values = df.select([
    count(when(col(c).isNull(), c)).alias(c)
    for c in df.columns
])

display(null_values)
```

It also calculates the percentage of missing values in each column.

**Important cleaning decision:** Missing values should not automatically lead to deletion of the entire transaction. For example, the return-analysis notebook retains rows with missing `seller_rating` and excludes missing ratings from the seller-rating analysis.

### 8.3 Invalid discount values

A discount percentage should be between 0 and 100.

The return-analysis notebook sets invalid discount values to NULL:

```python
.withColumn(
    "discount_percent",
    F.when(
        (F.col("discount_percent") < 0) |
        (F.col("discount_percent") > 100),
        None
    ).otherwise(F.col("discount_percent"))
)
```

This preserves the transaction while correcting the invalid field.

### 8.4 Standardize text values

The cleaning notebook trims extra spaces from selected columns:

```python
.withColumn(
    "product_category",
    F.trim(F.col("product_category"))
)
```

It also trims `return_reason` and `loyalty_member`.

### 8.5 Create a days-to-return column

The return-analysis notebook creates a new column:

```python
.withColumn(
    "days_to_return",
    F.datediff("return_date", "transaction_date")
)
```

This calculates the number of days between the transaction date and return date.

The column is used to analyse when customers return products and whether a 30-day return window is appropriate.

### 8.6 Save cleaned data to Silver

```python
clean_df.write.mode("overwrite").saveAsTable(
    "eda_capstone_project_data.silver.ecommerce_transactions_clean"
)
```

The cleaned data is then used to build analysis-ready Gold summary tables.

> The cleaning logic described here is the logic present in the return-analysis notebook. Other analysis notebooks may apply their own filters or transformations. Always check the notebook code before assuming that every data-quality issue has been handled globally.

---

## 9. Business Questions

The project investigates the following business areas.

### A. Return Analysis

**Main objective:** Understand the factors contributing to product returns.

1. Which product categories have the highest return rates?
2. What are the top return reasons by category?
3. Do return rates differ significantly by state?
4. Is seller rating correlated with return likelihood?
5. Is a 30-day return window optimal? When do 80% of returns happen?

The return-analysis notebook creates the Gold table:

```text
eda_capstone_project_data.gold.return_rate_by_category
```

The return rate is calculated as:

```text
Return Rate =
(Returned Transactions / Total Transactions) * 100
```

### B. Delivery Performance

Analyse delivery duration and compare delivery performance across regions.

### C. Payment Mode Analysis

Compare transaction patterns across payment methods such as COD, UPI, Card, Wallet and Net Banking.

### D. Regional Performance

Understand differences in business performance across Indian states.

### E. Category Performance

Compare product categories using transaction and performance metrics.

### F. Customer Segmentation & LTV

Analyse customer segments and estimate customer lifetime value.

### G. Time Series & Seasonality

Explore transaction trends and identify time-based patterns.

### H. Outliers & Data Anomalies

Identify unusual values and potential data quality issues.

---

## 10. Verify Tables in Databricks

Use the following SQL queries in `eda_sql.ipynb` or Databricks SQL Editor.

### Show catalogs

```sql
SHOW CATALOGS;
```

### Show schemas

```sql
SHOW SCHEMAS IN eda_capstone_project_data;
```

### Show Bronze tables

```sql
SHOW TABLES IN eda_capstone_project_data.bronze;
```

### Show Silver tables

```sql
SHOW TABLES IN eda_capstone_project_data.silver;
```

### Show Gold tables

```sql
SHOW TABLES IN eda_capstone_project_data.gold;
```

### Preview Bronze data

```sql
SELECT *
FROM eda_capstone_project_data.bronze.transactions
LIMIT 10;
```

### Count Bronze records

```sql
SELECT COUNT(*) AS total_records
FROM eda_capstone_project_data.bronze.transactions;
```

### Preview cleaned Silver data

```sql
SELECT *
FROM eda_capstone_project_data.silver.ecommerce_transactions_clean
LIMIT 10;
```

### Preview category return rates

```sql
SELECT *
FROM eda_capstone_project_data.gold.return_rate_by_category
ORDER BY return_rate_pct DESC;
```

Run queries only after the corresponding tables have been created.

---

## 11. Common Errors and Solutions

### Error 1 — Path does not exist

**Possible reason:** The CSV file is not uploaded to the expected volume path.

**Solution:**

1. Open Catalog.
2. Navigate to `eda_capstone_project_data > raw > raw`.
3. Confirm that `ecommerce-transactions-raw.csv` is present.
4. Check the spelling of the file name and path.

Expected path:

```text
/Volumes/eda_capstone_project_data/raw/raw/ecommerce-transactions-raw.csv
```

### Error 2 — Catalog or schema does not exist

**Possible reason:** The SQL setup cells were not executed successfully.

**Solution:** Open `eda_sql.ipynb` and run the catalog and schema creation cells. Confirm that you have permission to create Unity Catalog objects.

### Error 3 — Table or view not found

**Possible reason:** A downstream notebook was executed before its input table was created.

**Solution:**

1. Run `eda_01.ipynb` to create the Bronze table.
2. Run the cleaning workflow to create the Silver table when required.
3. Run the analysis notebook after its input table is available.

### Error 4 — Permission denied

**Possible reason:** Your user does not have the required Unity Catalog permissions.

**Solution:** Ask the workspace administrator for the necessary catalog, schema, volume and compute permissions.

### Error 5 — PySpark Column type error

**Possible reason:** A Spark SQL function name may conflict with a Python built-in function or an imported function.

**Solution:** Use explicit imports or the `pyspark.sql.functions` alias:

```python
from pyspark.sql import functions as F

df.filter(F.col("return_flag") == 1)
```

For ordinary Python calculations, use Python's built-in functions instead of accidentally calling a Spark SQL function.

### Error 6 — Notebook is not connected to compute

**Possible reason:** No compute resource is attached or the selected compute is stopped.

**Solution:** Open the compute selector in the notebook, select available compute and wait until it is ready.

---

## 12. Cost Management

Databricks compute and cloud storage may incur charges depending on your workspace, cloud provider, account type and usage.

Follow these practices:

1. Use the smallest suitable compute configuration for learning and testing.
2. Avoid keeping dedicated clusters running when not in use.
3. Review compute usage and billing information regularly.
4. Avoid repeatedly running expensive full-dataset operations unnecessarily.
5. Use Gold summary tables for repeated reporting queries instead of recalculating large aggregations each time.
6. Remove unused compute resources.
7. Review cloud storage costs and clean up test data only when it is no longer needed.

**Important:** Stopping compute does not necessarily delete stored Delta tables or files. Storage and compute may have separate costs.

---

## 13. Final Notes

- Run the SQL setup notebook before uploading the dataset.
- Upload the CSV file to the exact Unity Catalog volume path.
- Create the Bronze table before running notebooks that depend on it.
- Run the return-analysis cleaning workflow before querying its Silver and Gold tables.
- Check the input paths and table dependencies in each notebook before execution.
- Review notebook outputs and validate results instead of assuming that a successful cell execution guarantees correct business conclusions.

### Project Author

**Sourabh Suresh Patil**

B.Tech — Artificial Intelligence & Data Science

GitHub: https://github.com/Er-Sourabh-Patil

Project Repository: https://github.com/Er-Sourabh-Patil/EDA-CAPSTONE-PROJECT

---

**If you find this project useful, consider giving the repository a star!**
