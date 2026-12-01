# Dataset

The notebook expects the **IBM HR Analytics Employee Attrition & Performance**
CSV, commonly distributed as
`WA_Fn-UseC_-HR-Employee-Attrition.csv`. The dataset is a fictional dataset
created by IBM data scientists; it contains 1,470 rows, 35 columns, and the
`Attrition` target.

Obtain the CSV from the IBM HR Analytics Employee Attrition & Performance
dataset page on Kaggle:
<https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset>.
Access may require a Kaggle account and acceptance of the dataset's terms.
Review the source license and terms before reuse or redistribution. The data is
not included in this repository.

Save the downloaded file as:

```text
data/WA_Fn-UseC_-HR-Employee-Attrition.csv
```

The notebook reads this relative path from the repository root. Do not commit
employee-level data or other sensitive information.
