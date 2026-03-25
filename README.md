# CM2606 Data Engineering — End-to-End AWS ETL Pipeline

## Introduction

This repository contains the source code and configuration files for a cloud-based ETL data pipeline built on Amazon Web Services (AWS). It was developed as part of the CM2606 Data Engineering module at Robert Gordon University (RGU) / Informatics Institute of Technology (IIT), Academic Year 2025–2026.

The pipeline ingests raw transactional e-commerce data, performs distributed data cleansing and transformation using PySpark on AWS Glue, and outputs a clean customer-level RFM feature table in Amazon S3 in Parquet format. This output is then used as direct input to a customer churn prediction machine learning model (Random Forest binary classifier).

---

## Scenario

The use case chosen for this project is customer churn prediction for an online retail business. In this context, a customer is considered churned if their recency is greater than 90 days and their purchase frequency is equal to 1, which means they are a one-time buyer who has not returned. The pipeline prepares the feature table that a data scientist would use to train a Random Forest classifier in Amazon SageMaker to identify customers likely to churn, so the business can proactively run re-engagement campaigns.

---

## Dataset

* **Name:** Online Retail II UCI Dataset
* **Source:** [https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
* **Full dataset size:** Over 1,000,000 transactional records (December 2009 to December 2011)
* **Subset used:** 149,999 records (1 December 2009 to 6 April 2010)
* **Reason for subset:** A chronological subset was selected instead of random sampling so that temporal coherence is preserved for RFM calculations. Random sampling across years would distort recency values.
* **Unique customers in subset:** 2,268 across 29 countries
* **Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

---

## Pipeline Architecture

Local CSV (Data Source)
↓ upload via AWS CloudShell
AWS Lambda — retail-ingestion (Ingestion Flow)
↓ verifies file exists in S3
Amazon S3 — s3://retail-pipeline-mevin/raw/ (Data Lake)
↓ PySpark distributed processing
AWS Glue — DataEngineering job, Glue v5.0, Spark 3.5 (ETL Flow)
↓ writes Parquet output
Amazon S3 — s3://retail-pipeline-mevin/features/churn_features/ (Data Sink)
↓ SQL query layer
Amazon Athena — churn_features external table (Data Warehouse / Query Layer)

All steps above are orchestrated by:
AWS Step Functions — retail-pipeline-v2 (Orchestration)

---

## Pipeline Components

### 1. Data Source

* Raw CSV file: online_retail_II.csv (149,999 rows, 12.1 MB)
* Uploaded to Amazon S3 via AWS CloudShell

### 2. Data Lake — Amazon S3 (raw/)

* S3 bucket: retail-pipeline-mevin
* Folder: raw/
* Acts as the distributed staging area for raw, unprocessed data
* Selected because it is scalable, durable, and integrates natively with AWS Glue and Athena

### 3. Ingestion Flow — AWS Lambda (retail-ingestion)

* File: lambda_function.py
* A Python Lambda function that checks whether the CSV exists in the S3 raw layer before the ETL step is allowed to continue
* Helps decouple ingestion verification from transformation

### 4. ETL Flow — AWS Glue (DataEngineering)

* File: DataEngineering.py
* Glue version 5.0, Spark 3.5, Python 3, Worker type G.1X
* Distributed processing is provided by Glue’s managed Spark environment
* Reads from S3 raw/, applies all transformations, and writes Parquet output to S3 features/

### 5. Data Storage / Sink — Amazon S3 (features/) + Amazon Athena

* Output folder: s3://retail-pipeline-mevin/features/churn_features/
* Output file: part-00000-e8f22b68-f867-43ab-b971-d27a68f5e431-c000.snappy.parquet
* Amazon Athena external table (churn_features) provides a SQL query layer over the Parquet output
* Serves as the data warehouse component of the pipeline

### 6. Orchestration — AWS Step Functions (retail-pipeline-v2)

* File: step_functions.json
* Standard state machine that chains Lambda ingestion and Glue ETL into a single executable workflow
* Allows the full pipeline to run in one execution without manually starting each component

---

## Repository Structure

cm2606-pipeline/
├── DataEngineering.py       # AWS Glue PySpark ETL script (main pipeline logic)
├── lambda_function.py       # AWS Lambda ingestion verification function
├── step_functions.json      # AWS Step Functions state machine definition
└── README.md                # Project documentation

---

## How to Run

1. Upload online_retail_II.csv to s3://your-bucket/raw/ via AWS CloudShell
2. Upload DataEngineering.py to s3://your-bucket/scripts/ via AWS S3 console
3. Create an AWS Glue ETL job pointing to the script in S3
4. Create an AWS Lambda function using lambda_function.py
5. Create an AWS Step Functions state machine using step_functions.json
6. Execute the Step Functions state machine — the full pipeline runs automatically

