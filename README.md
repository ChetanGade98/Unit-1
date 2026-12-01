# Employee Attrition: Problem Definition and Planning

**Data Science Advanced Programming – IBM**  
**Author:** Chetan Gade

## Project overview

This project uses the fictional IBM HR Analytics Employee Attrition & Performance
dataset to explore factors associated with employees leaving and to plan
responsible, data-informed retention work. The analysis is exploratory: observed
associations are not evidence of causation, and results should not be used to
make decisions about individual employees.

## Objectives

- Define the attrition problem from a business and HR perspective.
- Inspect the dataset, target variable, feature types, data quality, and
  employee-level patterns.
- Calculate transparent retention and attrition indicators.
- Identify privacy, fairness, and responsible-use considerations.
- Document a reproducible workflow and possible next steps.

## Dataset

The IBM HR Analytics Employee Attrition & Performance dataset contains 1,470
fictional employee records, 35 columns, and the binary `Attrition` target
(`Yes`/`No`). The CSV is intentionally not committed: see
[`data/README.md`](data/README.md) for the source and local setup instructions.

## Project structure

```text
.
├── README.md
├── data/
│   └── README.md
├── notebooks/
│   └── employee_attrition_eda.ipynb
├── docs/
│   ├── business_problem_statement.md
│   ├── feature_dictionary.md
│   ├── dataset_report.md
│   ├── ethics_report.md
│   └── workflow_diagram.png
├── results/
│   └── README.md
└── requirements.txt
```

## Run the exploratory analysis

Use Python 3.9 or later. From the repository root, install the analysis
dependencies and launch the notebook in Jupyter or another compatible notebook
viewer:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Download the CSV as described in [`data/README.md`](data/README.md), place it at
`data/WA_Fn-UseC_-HR-Employee-Attrition.csv`, and run the notebook cells in
order. It checks the expected row/column counts and reports a clear message if
the data file is missing.

## Analysis

The notebook covers dataset overview, missing values and duplicates, numeric
and categorical summaries, attrition and age/income distributions,
department/job-role comparisons, overtime, job satisfaction, business travel,
and numeric correlations. It calculates overall, department, job-role,
overtime-related, and job-satisfaction attrition rates, plus retention rate.
See [`docs/dataset_report.md`](docs/dataset_report.md) for interpretation and
limitations.

## Deliverables and future work

Project documentation includes the
[business problem statement](docs/business_problem_statement.md),
[feature dictionary](docs/feature_dictionary.md),
[dataset report](docs/dataset_report.md),
[ethics report](docs/ethics_report.md), and
[workflow diagram](docs/workflow_diagram.png). Later phases could add
preprocessing, encoding, carefully validated classification, model evaluation,
explainability, and organization-level retention recommendations. Any future
model would require fairness review and should support—not replace—human
judgment.
