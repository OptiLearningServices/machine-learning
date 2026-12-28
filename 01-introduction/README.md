# 01 · Introduction to Machine Learning

**Level:** Beginner  
**Prerequisites:** Basic Python and descriptive statistics

## Goals

- Distinguish supervised learning from unsupervised learning.
- Frame a practical question as a prediction task with a target, features and intended use.
- Separate training, validation and test data for the question being studied.
- Establish a simple baseline before trying a more complex model.

## Lesson outline

1. Examples of regression, classification and clustering.
2. Samples, features, targets and data quality.
3. Train/validation/test splits and why test data must remain untouched until final evaluation.
4. Data leakage: target leakage, preprocessing before splitting, and future information in time-dependent data.
5. Baselines, reproducibility and experiment notes.

## Lab · Frame an energy-data question

Choose a public, appropriately licensed energy dataset. Write a short problem statement that identifies the unit of observation, target, features available at prediction time, prediction horizon and intended decision. Compare a simple baseline (such as the training-set mean for regression or the majority class for classification) with a reasoned evaluation plan. Do not claim a result until it is measured.

## Deliverable

A one-page experiment brief: question, data source, target/features, split strategy, baseline, metric, risks of leakage and limitations.
