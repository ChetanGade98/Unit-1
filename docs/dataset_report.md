# Dataset Report

## Dataset profile

The IBM HR Analytics Employee Attrition & Performance dataset is a fictional
dataset created by IBM data scientists. The expected CSV contains 1,470
employee records and 35 columns. `Attrition` is the binary target with values
`Yes` and `No`. See the [feature dictionary](feature_dictionary.md) for
definitions and feature types.

## Exploratory analysis plan

The notebook checks shape, column names, data types, sample records, missing
values, duplicate rows, and distinct values. It summarizes numeric and
categorical columns, then visualizes target, age, and monthly income
distributions. Grouped summaries compare attrition rates by department, job
role, overtime, job satisfaction, and business travel. A numeric correlation
heatmap provides an exploratory view of linear relationships between encoded
numeric columns.

## KPI definitions

For any group, the attrition rate is the number of records with `Attrition =
Yes` divided by the number of records in that group. The retention rate is the
number of records with `Attrition = No` divided by all records. The notebook
reports:

- **Employee attrition rate:** share of all records marked `Yes`.
- **Department-wise attrition rate:** share marked `Yes` within each
  department.
- **Job role-wise attrition rate:** share marked `Yes` within each job role.
- **Overtime-related attrition rate:** share marked `Yes` within each overtime
  category.
- **Job satisfaction and attrition rate:** share marked `Yes` at each
  satisfaction score.
- **Employee retention rate:** share of all records marked `No`.

These are sample-level descriptive measures, not forecasts or performance
targets. Small group denominators can make rates unstable and should be shown
with counts and handled carefully.

## Limitations

This dataset is fictional and may not represent any real employer, workforce,
or current labor market. It is a single, static sample with no documented
sampling process or time period here. Recorded categories may hide important
context; missing-value checks do not address measurement error, label quality,
or omitted variables. Correlation does not establish causation, and group
comparisons do not explain why employees leave. Analyses should not be
generalized without validation against appropriate, lawfully collected data.
