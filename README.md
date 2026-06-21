# Delta Lake Incremental Processing (Superstore Dataset)

## Overview
This project demonstrates incremental data processing using **Delta Lake with PySpark**.  
It covers loading a dataset, performing basic data validation, creating incremental updates, and applying a **MERGE operation** to simulate real-world ETL workflows.

---

## Objective

Perform incremental data processing using Delta Lake.

### Steps Covered
1. Load dataset into a Delta table.
2. Perform basic data validation (null check, duplicate check).
3. Create incremental dataset simulating new and updated records.
4. Apply Delta MERGE operation to update existing records and insert new ones.
5. Validate final results (row count and duplicates).
6. Display final dataset and summary statistics.

---

## Project Struture


```text
celebal_assignment_7/
│
├── data/
│   └── SampleSuperstore.csv
│
├── notebooks/
│   └── DeltaLake_Incremental_Processing.ipynb
│
└── README.md
 
 --- 

## Author

Archit Sahay
