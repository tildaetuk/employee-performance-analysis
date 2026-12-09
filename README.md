# Employee Performance Analysis

## Overview

This project provides a dataset for exploring employee performance, workforce characteristics, compensation, tenure, attendance, and work-location patterns. The data can be used for exploratory data analysis, visualization, descriptive reporting, and experiments with machine learning models that analyze or predict employee performance.

The project currently contains 5,000 employee records in `employee_performance_dataset.csv`. The dataset has no missing values and can be used directly for tabular analysis.

## Short Description

A 5,000-record employee dataset for analyzing workforce demographics, compensation, tenure, attendance, work locations, promotions, and performance scores.

## Dashboard Screenshot

![Employee performance and workforce productivity dashboard](Screenshot%202026-12-07%20134101.png)

The dashboard summarizes total employees, average performance and salary, average absence days, promotion rate, performance by department and work location, and job-level distribution.

## Dataset Summary

- **Records:** 5,000
- **Columns:** 11
- **Missing values:** None
- **Age range:** 22 to 60 years
- **Salary range:** 3,002 to 9,000
- **Tenure range:** 1 to 20 years
- **Absence range:** 0 to 15 days
- **Performance score range:** 1 to 5
- **Job levels:** 1 to 3
- **Departments:** Engineering, HR, Marketing, and Sales
- **Work locations:** Hybrid, In-office, and Remote
- **Unique employee IDs:** 3,835 of 5,000 records, so Employee_ID should not be treated as a unique record key

## Data Dictionary

| Column | Type | Description |
|---|---|---|
| `Employee_ID` | String | Identifier assigned to an employee. IDs may appear more than once. |
| `Age` | Integer | Employee age in years. |
| `Gender` | Categorical | Employee gender category. Values include Female, Male, and Non-binary. |
| `Department` | Categorical | Employee department. Values include Engineering, HR, Marketing, and Sales. |
| `Job_Level` | Integer | Organizational job level, from 1 through 3. |
| `Salary` | Numeric | Employee salary. The original currency is not specified. |
| `Years_at_Company` | Integer | Number of years employed at the company. |
| `Performance_Score` | Integer | Employee performance rating on a scale from 1 to 5. |
| `Last_Promotion_Date` | Date | Date of the employee's most recent promotion, in `YYYY-MM-DD` format. |
| `Absence_Days` | Integer | Number of days absent. |
| `Work_Location` | Categorical | Work arrangement. Values include Hybrid, In-office, and Remote. |

## Distribution Overview

- **Gender:** Female: 1,669; Male: 1,647; Non-binary: 1,684
- **Department:** Engineering: 1,243; HR: 1,270; Marketing: 1,258; Sales: 1,229
- **Job level:** 1: 1,665; 2: 1,706; 3: 1,629
- **Work location:** Hybrid: 1,696; In-office: 1,673; Remote: 1,631
- **Performance score:** 1: 990; 2: 1,015; 3: 974; 4: 1,014; 5: 1,007

## Project Goals

Potential goals for this project include:

- Comparing performance scores across departments, job levels, genders, and work locations
- Identifying relationships between salary, tenure, age, absence days, and performance
- Measuring differences in promotions and promotion timing
- Building descriptive dashboards for workforce reporting
- Creating regression or classification models to explore factors associated with performance
- Testing whether work location is associated with attendance or performance

## Suggested Analysis

Recommended exploratory steps include:

1. Inspect distributions and summary statistics for numeric fields.
2. Create frequency tables for categorical fields.
3. Visualize performance score distributions across departments and job levels.
4. Examine salary and tenure patterns by department and work location.
5. Analyze the relationship between absence days and performance score.
6. Convert `Last_Promotion_Date` into a duration or recency feature if the reference date is known.
7. Check for duplicate `Employee_ID` values and decide whether repeated IDs represent real employee histories or dataset artifacts.
8. Evaluate correlations and group differences while avoiding unsupported causal conclusions.

## Example: Loading the Dataset with Python

```python
import pandas as pd

path = "employee_performance_dataset.csv"
df = pd.read_csv(path)

print(df.shape)
print(df.info())
print(df.describe(include="all"))
```

Convert the promotion date before time-based analysis:

```python
df["Last_Promotion_Date"] = pd.to_datetime(
    df["Last_Promotion_Date"],
    format="%Y-%m-%d",
)
```

Example summary:

```python
performance_by_department = (
    df.groupby("Department", as_index=False)
      .agg(
          Average_Performance=("Performance_Score", "mean"),
          Average_Salary=("Salary", "mean"),
          Employee_Count=("Employee_ID", "count"),
      )
      .sort_values("Average_Performance", ascending=False)
)

print(performance_by_department)
```

## Example: Loading the Dataset with R

```r
df <- read.csv("employee_performance_dataset.csv", stringsAsFactors = FALSE)
str(df)
summary(df)
```

## Data Quality Notes

- The file contains no missing values.
- `Employee_ID` is not unique across all 5,000 records.
- `Performance_Score` is stored as a numeric integer but may also be treated as an ordered categorical rating.
- `Salary` does not specify a currency or salary period.
- The dataset does not include additional company or time-period context, so trends over time should be interpreted with care.
- Promotion dates and other fields do not establish a complete employment history for repeated employee IDs.

## Responsible Use

Employee datasets can support useful workforce analysis, but demographic attributes should be handled carefully. Gender and performance-related variables must not be used for employment decisions without validation, human oversight, legal review, and safeguards against discrimination. Any modeling or reporting should:

- Validate results on held-out or representative data
- Check for demographic disparities and model bias
- Avoid ranking individuals solely through automated predictions
- Protect employee privacy and restrict access to identifiable data
- Clearly distinguish correlation from causation
- Account for uncertainty and changes in the data-generating process

## License and Attribution

A license and data provenance statement are not currently included in this repository. Confirm ownership and usage permissions before publishing or distributing derived datasets or findings.

## File Structure

```text
employee-performance-analysis/
|-- employee_performance_dataset.csv
`-- README.md
```
