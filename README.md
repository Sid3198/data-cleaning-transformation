# Data Cleaning & Transformation — HR Employee Data

Standardizes and merges employee records exported from two differently-formatted HR systems into one clean, analysis-ready dataset, using a reusable Python cleaning pipeline.

## Objective

Simulate a common real-world scenario — merging exports from two HR/payroll systems with inconsistent formats — into a single standardized dataset, using a repeatable, automated cleaning workflow rather than one-off manual fixes.

## Tools Used

- **Python**
- **Pandas** — data cleaning, standardization, and merging

## Data Sources

Two simulated HR system exports (510 records each, 1,020 total), deliberately formatted differently to reflect realistic inconsistencies between systems:

| | `hr_system_a.csv` | `hr_system_b.csv` |
|---|---|---|
| Column names | `Employee_ID`, `First_Name`, `Join_Date`, ... | `EmpID`, `FirstName`, `DateJoined`, ... |
| Date format | `M/D/YYYY` | `YYYY-MM-DD` |
| Status casing | `Active`, `Inactive` | `active`, `inactive` |

## Data Quality Issues Identified & Resolved

1. **Inconsistent column naming** across the two source systems (e.g., `Employee_ID` vs `EmpID`) — standardized to a single schema.
2. **Inconsistent date formats** (`M/D/YYYY` vs `YYYY-MM-DD`) — converted both to proper datetime objects.
3. **Inconsistent text casing** in the Status field (`Active` vs `active`) — standardized to Title Case.
4. **Combined field** (`Department_Region`) mixing two distinct attributes — split into separate `Department` and `Region` columns.
5. **Corrupted phone numbers** stored as negative integers — corrected and reformatted into standard `(XXX) XXX-XXXX` format.
6. **Missing values** in Salary (24 records) — imputed using the column median.
7. **Duplicate records** — verified zero duplicates post-merge.

## Automated Cleaning Pipeline

All steps are wrapped into a single reusable function that takes two raw exports and returns one clean dataset:

```python
def clean_hr_data(df_a, df_b):
    # Standardize column names, dates, and text casing
    # Merge both sources
    # Split combined fields, fix corrupted data, handle missing values
    # Remove duplicates
    return df

df_final = clean_hr_data(raw_a, raw_b)
```

This turns what would otherwise be repeated manual cleaning into a single repeatable call — reusable on any future export from these two systems.

## Outcome

- **Input:** 1,020 raw records across two inconsistent formats
- **Output:** 1,020 clean records, 0 missing values, standardized schema
- Ready for downstream analysis or reporting

## Repo Structure

```
data-cleaning-transformation/
├── README.md
├── data_cleaning_transformation.ipynb
├── hr_system_a.csv          (raw source 1)
├── hr_system_b.csv          (raw source 2)
└── cleaned_employee_data.csv (final cleaned output)
```
