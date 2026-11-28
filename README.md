# Data Cleaning & Transformation — HR Employee Data

Standardizes and merges employee records exported from two differently formatted HR systems into one clean, analysis-ready dataset, using a reusable Python cleaning function.

## Objective

Simulate a common real-world scenario, merging exports from two HR/payroll systems with inconsistent formats, into a single standardized dataset using a repeatable cleaning workflow instead of one-off manual fixes.

## Tools Used

- **Python**
- **Pandas**: data cleaning, standardization, and merging

## Data Sources

Two simulated HR system exports (510 records each, 1,020 in total), deliberately formatted differently to reflect realistic inconsistencies between systems. The data is simulated, not real employee records.

| | `hr_system_a.csv` | `hr_system_b.csv` |
|---|---|---|
| Column names | `Employee_ID`, `First_Name`, `Join_Date`, ... | `EmpID`, `FirstName`, `DateJoined`, ... |
| Date format | `M/D/YYYY` | `YYYY-MM-DD` |
| Status casing | `Active`, `Inactive` | `active`, `inactive` |

## Data Quality Issues Identified & Resolved

1. **Inconsistent column naming** across the two systems (e.g., `Employee_ID` vs `EmpID`): standardized to a single schema.
2. **Inconsistent date formats** (`M/D/YYYY` vs `YYYY-MM-DD`): converted both to datetime.
3. **Inconsistent text casing** in the Status field (`Active` vs `active`): standardized to Title Case.
4. **Combined field** (`Department_Region`) mixing two attributes: split into separate `Department` and `Region` columns.
5. **Corrupted phone numbers** stored as negative integers: converted to positive, padded to 10 digits, and reformatted as `(XXX) XXX-XXXX`.
6. **Missing values** in Age (211 records, about 21%) and Salary (24 records): imputed with each column's median.
7. **Duplicate records**: verified zero duplicate rows and zero duplicate Employee_IDs after the merge.

## Cleaning Function

All steps are wrapped in one function that takes the two raw exports and returns one clean dataset:

```python
def clean_hr_data(df_a, df_b):
    # Standardize column names, dates, and text casing
    # Merge both sources
    # Split combined fields, fix corrupted phone numbers, fill missing values
    # Remove duplicates
    return df

df_final = clean_hr_data(raw_a, raw_b)
```

This turns repeated manual cleaning into a single call that can be reused on future exports with the same two layouts.

## Outcome

- **Input:** 1,020 raw records across two inconsistent formats
- **Output:** 1,020 clean records, 0 missing values, standardized schema (13 columns)

## Notes & Limitations

- Median imputation is simple, but Age was missing in about 21% of records, so imputed values reduce the real spread of ages. With real data I would flag imputed rows or consider other methods.
- The function is written for the column layout of these two specific exports.

## Repo Structure

```
data-cleaning-transformation/
├── README.md
├── data_cleaning_transformation.ipynb
├── hr_system_a.csv           (raw source 1)
├── hr_system_b.csv           (raw source 2)
└── cleaned_employee_data.csv (final cleaned output)
```
