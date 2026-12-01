# Feature Dictionary

The IBM HR Analytics Employee Attrition & Performance dataset has 35 columns.
`Attrition` is the binary outcome (`Yes` or `No`); all other columns are
potential descriptive features or identifiers. Numeric codes such as
`Education`, `JobLevel`, and satisfaction scores are ordered categories and
should not automatically be interpreted as continuous measurements.

| Feature | Type | Description |
|---|---|---|
| Age | Numeric | Employee age in years |
| Attrition | Binary categorical (target) | Whether the employee left (`Yes`/`No`) |
| BusinessTravel | Categorical | Frequency/category of business travel |
| DailyRate | Numeric | Daily rate value in the source dataset |
| Department | Categorical | Organizational department |
| DistanceFromHome | Numeric | Distance from home, in source-defined units |
| Education | Ordinal | Education level code (1–5) |
| EducationField | Categorical | Field of education |
| EmployeeCount | Numeric/constant | Employee count field; constant in this dataset |
| EmployeeNumber | Identifier | Dataset employee identifier; not a predictive feature |
| EnvironmentSatisfaction | Ordinal | Environment satisfaction code (1–4) |
| Gender | Categorical | Recorded gender category |
| HourlyRate | Numeric | Hourly rate value in the source dataset |
| JobInvolvement | Ordinal | Job involvement code (1–4) |
| JobLevel | Ordinal | Job level code (1–5) |
| JobRole | Categorical | Job role |
| JobSatisfaction | Ordinal | Job satisfaction code (1–4) |
| MaritalStatus | Categorical | Marital status category |
| MonthlyIncome | Numeric | Monthly income in source-defined units |
| MonthlyRate | Numeric | Monthly rate value in the source dataset |
| NumCompaniesWorked | Numeric/count | Number of companies previously worked for |
| Over18 | Categorical/constant | Over-18 field; constant in this dataset |
| OverTime | Binary categorical | Whether the employee works overtime |
| PercentSalaryHike | Numeric | Percentage salary-hike value |
| PerformanceRating | Ordinal | Performance rating code (1–4) |
| RelationshipSatisfaction | Ordinal | Relationship satisfaction code (1–4) |
| StandardHours | Numeric/constant | Standard-hours field; constant in this dataset |
| StockOptionLevel | Ordinal | Stock option level code (0–3) |
| TotalWorkingYears | Numeric | Total years worked |
| TrainingTimesLastYear | Numeric/count | Training sessions in the previous year |
| WorkLifeBalance | Ordinal | Work-life-balance code (1–4) |
| YearsAtCompany | Numeric | Years at the current company |
| YearsInCurrentRole | Numeric | Years in the current role |
| YearsSinceLastPromotion | Numeric | Years since the last promotion |
| YearsWithCurrManager | Numeric | Years with the current manager |

Codes and units should be confirmed against the original dataset documentation
before operational use. `EmployeeNumber` is an identifier and the constant
fields (`EmployeeCount`, `Over18`, and `StandardHours`) provide no useful
variation; exclude them from any future predictive feature set.
