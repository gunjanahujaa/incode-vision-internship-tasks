# Task 1 - Data Cleaning & Preprocessing Pipeline

## Project Overview

This project implements a complete data cleaning and preprocessing pipeline using the **Hotel Booking Demand** dataset. The objective is to transform raw data into a clean and analysis-ready dataset by handling missing values, removing duplicate records, correcting data types, and validating the final output.

---

## Dataset

**Dataset:** Hotel Booking Demand Dataset

The dataset contains booking information for city and resort hotels, including customer details, reservation information, booking history, and booking outcomes.

---

## Project Objectives

- Load and explore the dataset
- Assess data quality
- Identify and remove duplicate records
- Handle missing values
- Convert data types where necessary
- Validate the cleaned dataset
- Export the final cleaned dataset

---

## Workflow

```
Load Dataset
      ↓
Dataset Exploration
      ↓
Data Quality Assessment
      ↓
Duplicate Analysis
      ↓
Duplicate Removal
      ↓
Missing Value Analysis
      ↓
Missing Value Handling
      ↓
Data Type Conversion
      ↓
Data Validation
      ↓
Export Cleaned Dataset
```

---

## Data Cleaning Summary

- Removed duplicate records
- Dropped the `company` column due to excessive missing values
- Filled missing values in:
  - `country`
  - `children`
  - `agent`
- Converted `reservation_status_date` to `datetime`
- Exported the cleaned dataset for future analysis

---

## Final Dataset

| Metric | Value |
|--------|------:|
| Rows | 87,396 |
| Columns | 31 |
| Missing Values | 0 |
| Duplicate Records | 0 |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

---

## Project Files

```
task1/
├── hotel_bookings.csv
├── cleaned_hotel_bookings.csv
├── incode_task_1.ipynb
└── README.md
```

---

## Outcome

The dataset was successfully cleaned and prepared for exploratory data analysis and machine learning applications.
