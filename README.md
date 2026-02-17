# 🧹 Exam Dataset Cleaning Using Python Pandas

## 📌 Project Overview

This project focuses on cleaning and preprocessing a real-world **exam performance dataset from Kaggle** using Python and Pandas.  
The goal is to transform a raw, messy dataset into a **clean, structured, and analysis-ready dataset** by applying common data cleaning techniques used in real-world data engineering workflows.

The project demonstrates a complete data cleaning pipeline including column pruning, column renaming, duplicate handling, missing value treatment, data type corrections, and feature transformation.

---

## 🎯 Objectives

- Remove redundant and unnecessary columns  
- Standardize and rename columns for clarity  
- Identify and remove duplicate records  
- Detect and handle missing (NaN) values  
- Convert categorical values to numeric format  
- Fix incorrect data types  
- Export cleaned dataset for downstream use  

---

## 🛠 Tech Stack

- Python  
- Pandas  
- Jupyter Notebook  

---

## 📂 Dataset Description

- Source: Kaggle (Exam Performance Dataset)  
- Rows: ~30,000  
- Columns: 15 (before cleaning)  

### Sample Columns

- Gender  
- EthnicGroup  
- ParentEduc  
- LunchType  
- TransportMeans  
- WklyStudyHours  
- NumberOfSiblings  
- MathScore  
- ReadingScore  
- WritingScore  

---

## 🔍 Data Cleaning Workflow

### 1️⃣ Remove Redundant Columns

Unnecessary columns such as index-like fields and less relevant attributes were dropped to reduce noise and optimize the dataset.

---

### 2️⃣ Rename Columns

Columns were renamed to improve readability and follow consistent naming conventions.

Example:  
`NrSiblings` → `NumberOfSiblings`

---

### 3️⃣ Duplicate Record Handling

- Checked for duplicate rows  
- Identified 9 duplicate records  
- Removed duplicate rows to maintain data integrity  

---

### 4️⃣ Missing Value Analysis

- Checked missing values per column  
- Calculated total missing values across the dataset  
- Removed rows containing missing values to keep only complete records  

*(For production systems, column-level imputation would be preferred.)*

---

### 5️⃣ Feature Transformation

- Converted `Gender` column into binary numeric format  
  - Female → 1  
  - Others → 0  

This makes the column suitable for numerical analysis and modeling.

---

### 6️⃣ Index Reset

After row deletions, the index was reset and unnecessary index columns were removed.

---

### 7️⃣ Data Type Correction

- Converted `NumberOfSiblings` column from float to integer  
- Ensured numeric consistency for accurate analysis  

---

### 8️⃣ Export Cleaned Dataset

The final cleaned dataset was saved in:

- CSV format  
- Excel format  
