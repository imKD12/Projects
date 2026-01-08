# Ecommerce Data Warehouse – PySpark, Delta Lake & Databricks

This repository implements an end-to-end **Ecommerce Data Warehouse** using **PySpark**, **Delta Lake**, and **Databricks Unity Catalog**, following the **Medallion Architecture (Bronze → Silver → Gold)**.

The project demonstrates industry-grade data engineering practices for ingesting raw data, cleaning and standardizing it, and producing **BI-ready fact and dimension tables**.

---

## 🏗 Architecture Overview

```
Raw Source Files (CSV, Landing Zone)
        │
        ▼
Bronze Layer  – Raw ingestion with schema enforcement
        │
        ▼
Silver Layer  – Data cleansing, standardization, enrichment
        │
        ▼
Gold Layer    – Analytics & BI-ready dimensions and facts
```

Unity Catalog hierarchy:

```
Catalog: ecommerce
 ├── bronze
 ├── silver
 └── gold
```

---

## 📁 Repository Structure

```
├── catalog_setup.py        # Unity Catalog & schema creation
├── bronze.py               # Dimension data ingestion (Bronze)
├── silver.py               # Dimension data cleansing (Silver)
├── gold.py                 # Dimension BI tables (Gold)
│
├── fact_bronze.py          # Fact data ingestion (Bronze)
├── fact_silver.py          # Fact data cleansing & transformation (Silver)
├── fact_gold.py            # Fact metrics & currency conversion (Gold)
├── fact_OBT.py             # One Big Table (OBT) view for analytics
└── README.md
```

---

## ⚙️ Catalog & Schema Setup

### `catalog_setup.py`

Initializes **Databricks Unity Catalog** objects.

**Responsibilities:**

* Create catalog `ecommerce`
* Create schemas: `bronze`, `silver`, `gold`
* (Optional) Drop catalog for clean re-runs

> **Run this script first** before executing any other pipeline scripts.

---

## 🧱 Dimension Pipelines

### Bronze Layer – `bronze.py`

**Purpose:** Raw ingestion of dimension data.

**Entities ingested:**

* Brands
* Categories
* Products
* Customers
* Calendar / Date

**Key characteristics:**

* Explicit schema definitions (`StructType`)
* Minimal transformations
* Metadata columns (`ingested_at`, `source_file`)
* Stored as Delta tables in `ecommerce.bronze`

---

### Silver Layer – `silver.py`

**Purpose:** Data quality enforcement and standardization.

**Transformations include:**

* Removing special characters from business keys
* Handling nulls and duplicates
* Type casting (string → numeric/date)
* Fixing spelling anomalies
* Normalizing casing and formats

**Output:**

* Cleaned dimension tables in `ecommerce.silver`

---

### Gold Layer – `gold.py`

**Purpose:** Business-ready dimension tables.

**Highlights:**

* Product enrichment with brand & category
* Customer regional mapping
* Date dimension enhancements (date_id, month_name, is_weekend)

**Output:**

* Analytics-ready dimension tables in `ecommerce.gold`

---

## 📊 Fact Pipelines

### Bronze Layer – `fact_bronze.py`

**Purpose:** Raw ingestion of transactional order data.

**Features:**

* Schema-enforced ingestion
* Metadata tracking
* Stored in `ecommerce.bronze.brz_order_items`

---

### Silver Layer – `fact_silver.py`

**Purpose:** Transaction data cleansing and normalization.

**Transformations include:**

* Deduplication (order_id, item_seq)
* Data type corrections
* Channel normalization (web/app → Website/Mobile)
* Coupon code standardization
* Timestamp normalization

**Output:**

* `ecommerce.silver.slv_order_items`

---

### Gold Layer – `fact_gold.py`

**Purpose:** Business metrics and revenue calculations.

**Key calculations:**

* Gross amount
* Discount amount
* Net sale amount
* Currency conversion to INR
* Coupon usage flag

**Output:**

* `ecommerce.gold.gld_fact_order_items`

---

## 📈 Analytics View (OBT)

### `fact_OBT.py`

Creates a **One Big Table (OBT)** for analytics and BI tools.

**Joins:**

* Fact transactions
* Product dimension
* Date dimension

**Use cases:**

* Power BI / Tableau
* Ad-hoc analytics
* Reporting

---

## 🛠 Technologies Used

* **PySpark** – Distributed data processing
* **Delta Lake** – ACID-compliant storage
* **Databricks Unity Catalog** – Governance & metadata
* **SQL & Spark SQL** – Transformations

---

## ▶️ Execution Order (Important)

1. `catalog_setup.py`
2. `bronze.py`
3. `silver.py`
4. `gold.py`
5. `fact_bronze.py`
6. `fact_silver.py`
7. `fact_gold.py`
8. `fact_OBT.py`

---

## ✅ Best Practices Demonstrated

* Medallion architecture
* Schema enforcement & evolution
* Separation of dimensions and facts
* Idempotent overwrite strategy
* Broadcast joins for reference data

---

## 🧩 Data Model (Facts & Dimensions)

The Gold layer follows a **star schema** design optimized for analytics and BI workloads.

### Fact Table

**`gld_fact_order_items`** (central fact table)

* One row per **order item transaction**
* Stores measurable business metrics

**Key measures:**

* `gross_amount`
* `discount_amount`
* `net_amount`
* `net_amount_inr`
* `quantity`

**Foreign keys:**

* `date_id`
* `product_id`
* `customer_id`

---

### Dimension Tables

**`gld_products`**

* Product master data
* Brand & category enrichment

**`gld_customers`**

* Customer master data
* Country, state, and region mapping

**`gld_date`**

* Calendar dimension
* Supports time-based analysis (year, quarter, week, weekend flag)

---

### Star Schema Diagram

```
                        ┌──────────────┐
                        │  gld_date    │
                        │──────────────│
                        │ date_id (PK) │
                        │ date         │
                        │ year         │
                        │ month_name   │
                        │ quarter      │
                        │ week         │
                        │ is_weekend   │
                        └──────┬───────┘
                               │
                               │
┌──────────────┐        ┌───────▼────────────────┐        ┌──────────────┐
│ gld_customers│        │ gld_fact_order_items   │        │ gld_products │
│──────────────│        │────────────────────────│        │──────────────│
│ customer_id  │◄───────┤ customer_id (FK)       │        │ product_id   │
│ country      │        │ product_id  (FK)       ├───────►│ sku          │
│ state        │        │ date_id     (FK)       │        │ brand_code   │
│ region       │        │ quantity               │        │ brand_name   │
└──────────────┘        │ gross_amount           │        │ category     │
                        │ discount_amount        │        │ attributes…  │
                        │ net_amount             │        └──────────────┘
                        │ net_amount_inr         │
                        └────────────────────────┘
```

---

### Analytics View (OBT)

**`fact_transactions_obt`**

* Denormalized view built on top of Gold tables
* Joins fact + all dimensions
* Designed for:

  * BI dashboards
  * Ad-hoc SQL analytics
  * Minimal join complexity

---

## 🚀 Future Enhancements

* Incremental loads (CDC)
* Slowly Changing Dimensions (SCD Type 2)
* Data quality checks & expectations
* Parameterized FX rates with effective dates
* Orchestration with Databricks Workflows

---

## 👤 Author

This project is designed as a **portfolio-grade ecommerce data warehouse** showcasing practical data engineering skills with PySpark and Databricks.
