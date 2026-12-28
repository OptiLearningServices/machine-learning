# Machine Learning & Deep Learning for Energy Systems

**A project-based course portfolio by Mahugnon Gildas Dadjo**

> **Status:** Course materials are being developed. The energy applications below are learning activities and project directions, not claims of completed results.
>
> **French translation:** The course is written in English so it can be translated with your browser. On GitHub, open the page menu or right-click and choose **Translate to French** (the exact option depends on your browser). Chrome and Edge usually offer page translation directly; in other browsers, use their translation feature or an approved translation extension.

This repository is a structured learning path from core Machine Learning concepts to Deep Learning and data-driven energy-system optimization. It connects predictive models with operational decisions: forecasting is a means to support decisions, not an end in itself.

## Learning outcomes

By the end of the course, learners should be able to:

- prepare and explore a dataset while avoiding data leakage;
- establish simple baselines and choose metrics appropriate to the task;
- train, validate and interpret regression and classification models;
- compare decision trees, ensemble methods and a basic neural network;
- evaluate time-series forecasts with chronological splits;
- explain how forecast uncertainty can affect a constrained energy decision;
- document a reproducible experiment and communicate its limitations.

## Curriculum

| Module | Topics | Energy-system connection |
| --- | --- | --- |
| [01 · Introduction](01-introduction/README.md) | ML workflow, problem framing, data splits, baselines, leakage | Define a forecasting or classification question |
| [02 · Regression](02-regression/README.md) | Linear regression, regularization, residuals, metrics | Demand or renewable-generation estimation |
| [03 · Classification](03-classification/README.md) | Logistic regression, decision boundaries, metrics, imbalance | Equipment-state or event classification |
| [04 · Trees and ensembles](04-trees-and-ensembles/README.md) | Decision trees, bagging, random forests, boosting | Nonlinear prediction and model comparison |
| [05 · Time-series forecasting](05-time-series-forecasting/README.md) | Temporal features, naive forecasts, chronological validation | Load, solar or wind forecasting |
| [06 · Deep Learning](06-deep-learning/README.md) | Perceptron, MLP, training loop, regularization | Compare a neural network against simpler baselines |
| [07 · ML + energy optimization](07-ml-for-energy-systems/README.md) | Prediction-to-decision pipeline, constraints, uncertainty | Connect forecasts to storage or dispatch models |
| [Datasets guide](datasets/README.md) | Data sourcing, licenses, documentation and reproducibility | Use energy data responsibly |

## Suggested sequence

Work through modules 01–04 first, then module 05 for temporal data. Module 06 introduces Deep Learning; module 07 brings the techniques together in an energy decision-making project. The modules can also be used independently if their prerequisites are met.

## Getting started

1. Open a module's `README.md` and review its prerequisites and learning goals.
2. Select a dataset whose license permits your intended use; document its source and units.
3. Keep raw data out of Git unless it is small, redistributable and appropriately licensed. See the [datasets guide](datasets/README.md).
4. Record the split strategy, baseline, metrics, assumptions and limitations before interpreting results.

**Suggested tools:** Python, Jupyter, NumPy, pandas, Matplotlib and scikit-learn; PyTorch is introduced in module 06. Use the versions provided by your teaching environment and record them when publishing an experiment.

## Course project

Build a small, reproducible pipeline that forecasts an energy quantity (for example, demand or renewable generation) and explains how the forecast could inform an operational decision. A complete project should include a baseline, a time-aware evaluation where appropriate, clear units, a description of constraints, and a discussion of uncertainty and limitations. Do not report performance numbers until they have been computed and checked.

## Repository structure

```text
.
├── README.md
├── 01-introduction/
├── 02-regression/
├── 03-classification/
├── 04-trees-and-ensembles/
├── 05-time-series-forecasting/
├── 06-deep-learning/
├── 07-ml-for-energy-systems/
└── datasets/
```
