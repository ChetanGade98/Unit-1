# Business Problem Statement

## Context

Employee attrition can create recruitment, onboarding, continuity, and
knowledge-retention costs. HR and business leaders need a better understanding
of the workplace factors that may be associated with employees leaving so they
can evaluate fair, practical ways to improve the employee experience.

## Problem

Using the fictional IBM HR Analytics Employee Attrition & Performance dataset,
describe how recorded job and employee characteristics vary with the
`Attrition` outcome. The project is intended to frame a responsible analysis
and its future workflow; it does not establish why a specific employee leaves
or predict an individual's behavior.

## Stakeholders and users

- HR analysts: explore aggregate patterns and propose questions for further
  investigation.
- HR leaders and managers: assess organization-level retention practices and
  whether changes are equitable.
- Employees: expect privacy, transparency, and fair treatment in any use of
  workforce data.

## Questions

1. What is the overall attrition rate in the dataset?
2. How do descriptive rates differ by department, job role, overtime,
   satisfaction, and business travel?
3. What data-quality, sampling, and ethical limitations affect interpretation?
4. What additional evidence would be required before making a retention
   recommendation?

## Success measures

The initial deliverable is successful when it documents the target and feature
types, performs reproducible data-quality checks and exploratory summaries,
reports clearly defined aggregate KPIs, and records limitations and safeguards.
Exploratory findings alone are not evidence that a policy intervention will
reduce attrition.

## Scope and assumptions

In scope: descriptive analysis of the supplied fictional dataset and planning
for possible future analysis. Out of scope: causal claims, employee-level
scoring, employment decisions, and prescriptive conclusions. The analysis
assumes the downloaded CSV is the expected IBM dataset; the notebook checks
basic dimensions and the target column but cannot independently verify
provenance.
