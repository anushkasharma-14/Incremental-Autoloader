# Incremental File Ingestion Pipeline using Auto Loader & Delta Lake

This repository contains my **Major Project** developed as part of the **Celebal Excellence Internship Program – Data Engineering**.

---

## Project Objective

Build an end-to-end **Incremental File Ingestion Pipeline** that processes only newly arrived files using **Azure Databricks, Auto Loader, Delta Lake, and Azure Data Factory (ADF)** following the **Medallion Architecture (Bronze → Silver → Gold)**.

---

## Technologies Used

- Azure Databricks
- Apache Spark (PySpark)
- Delta Lake
- Azure Data Factory (ADF)
- Azure Data Lake Storage Gen2
- Auto Loader

---

## Workflow

1. Upload transaction files to the Raw folder in Azure Data Lake Storage.
2. Azure Data Factory triggers the Databricks pipeline.
3. Auto Loader detects and ingests only newly uploaded files.
4. The Bronze layer stores raw transaction data.
5. The Silver layer cleans the data, removes duplicates, and performs incremental updates using the Delta Lake MERGE operation.
6. The Gold layer generates business-ready summary tables.
7. The Validation notebook verifies record counts and confirms successful incremental processing.

---

## Files Included

- **Notebooks/Setup.ipynb** – Project setup and configuration.
- **Notebooks/BronzeLayer.ipynb** – Raw data ingestion.
- **Notebooks/SilverLayer.ipynb** – Data cleaning and MERGE processing.
- **Notebooks/GoldLayer.ipynb** – Summary table generation.
- **Notebooks/Validation.ipynb** – Pipeline validation.
- **Data/Fact_Sales_1.csv** – Initial dataset.
- **Data/Fact_Sales_2.csv** – Incremental dataset.
- **Data/Fact_Sales_3.csv** – Late-arriving data dataset.
- **Major_Project_Report.pdf** – Complete project report.
- **README.md** – Project overview and repository documentation.

---

## Features

- **Incremental File Processing** – Processes only newly uploaded files.
- **Auto Loader** – Automatically detects and ingests new files.
- **Medallion Architecture** – Organizes data into Bronze, Silver, and Gold layers.
- **Delta Lake MERGE** – Updates existing records and inserts new records efficiently.
- **Checkpointing** – Prevents previously processed files from being ingested again.
- **Schema Evolution** – Handles newly added columns without breaking the pipeline.
- **Data Cleaning** – Removes duplicate and invalid records before processing.
- **Late-arriving Data Handling** – Correctly processes updated historical records.
- **ADF Automation** – Automates notebook execution using Azure Data Factory.
- **Validation Notebook** – Verifies record counts after each pipeline execution.
---

## Validation

The pipeline was tested using:

- **Fact_Sales_1.csv** – Initial data load.
- **Fact_Sales_2.csv** – Incremental file processing.
- **Fact_Sales_3.csv** – MERGE and late-arriving data handling.

Validation confirmed that only new files are processed, existing records are updated correctly, and duplicate records are avoided.

---

## Output

The pipeline generates the following summary tables:

- Sales Summary
- Product Summary
- Customer Summary
- Payment Summary
- KPI Summary
