# Machine Learning & Deep Learning for Energy Systems

**A bilingual, project-based course portfolio by Mahugnon Gildas Dadjo**  
**Cours bilingue et progressif de Machine Learning et Deep Learning, orienté systèmes énergétiques**

> **Status / État :** course materials are being developed. The energy applications below are learning activities and project directions, not claims of completed results.  
> Les supports sont en cours de construction. Les applications énergétiques ci-dessous sont des activités et pistes de projets, pas des résultats déjà obtenus.

## 🇬🇧 English

This repository is a structured learning path from core Machine Learning concepts to Deep Learning and data-driven energy-system optimization. It is designed to connect predictive models with operational decisions: forecasting is a means to support decisions, not an end in itself.

### Learning outcomes

By the end of the course, learners should be able to:

- prepare and explore a dataset while avoiding leakage;
- establish simple baselines and choose metrics appropriate to the task;
- train, validate and interpret regression and classification models;
- compare decision trees, ensemble methods and a basic neural network;
- evaluate time-series forecasts with chronological splits;
- explain how forecast uncertainty can affect a constrained energy decision;
- document a reproducible experiment and communicate its limitations.

### Curriculum

| Module | Topics | Energy-system connection |
| --- | --- | --- |
| [01 · Introduction](01-introduction/README.md) | ML workflow, problem framing, data splits, baselines, leakage | Define a forecasting or classification question |
| [02 · Regression](02-regression/README.md) | Linear regression, regularization, residuals, metrics | Demand or renewable-generation estimation |
| [03 · Classification](03-classification/README.md) | Logistic regression, decision boundaries, metrics, imbalance | Equipment state or event classification |
| [04 · Trees and ensembles](04-trees-and-ensembles/README.md) | Decision trees, bagging, random forests, boosting | Nonlinear prediction and model comparison |
| [05 · Time-series forecasting](05-time-series-forecasting/README.md) | Temporal features, naive forecasts, chronological validation | Load, solar or wind forecasting |
| [06 · Deep Learning](06-deep-learning/README.md) | Perceptron, MLP, training loop, regularization | Compare a neural network against simpler baselines |
| [07 · ML + energy optimization](07-ml-for-energy-systems/README.md) | Prediction-to-decision pipeline, constraints, uncertainty | Connect forecasts to storage or dispatch models |
| [Datasets guide](datasets/README.md) | Data sourcing, licenses, documentation and reproducibility | Use energy data responsibly |

### Suggested sequence

Work through modules 01–04 first, then module 05 for temporal data. Module 06 introduces Deep Learning; module 07 brings the techniques together in an energy decision-making project. The modules can also be used independently if their prerequisites are met.

### Getting started

1. Open a module's `README.md` and review its prerequisites and learning goals.
2. Select a dataset whose license permits your intended use; document its source and units.
3. Keep raw data out of Git unless it is small, redistributable and appropriately licensed. See the [datasets guide](datasets/README.md).
4. Record the split strategy, baseline, metrics, assumptions and limitations before interpreting results.

**Suggested tools:** Python, Jupyter, NumPy, pandas, Matplotlib, scikit-learn; PyTorch is introduced in module 06. Use the versions provided by your teaching environment and record them when publishing an experiment.

### Course project

Build a small, reproducible pipeline that forecasts an energy quantity (for example, demand or renewable generation) and explains how the forecast could inform an operational decision. A complete project should include a baseline, a time-aware evaluation where appropriate, clear units, a description of constraints, and a discussion of uncertainty and limitations. Do not report performance numbers until they have been computed and checked.

## 🇫🇷 Français

Ce dépôt propose un parcours structuré, des notions essentielles du Machine Learning au Deep Learning, jusqu'à l'optimisation de systèmes énergétiques fondée sur les données. L'objectif est de relier les modèles prédictifs aux décisions opérationnelles : la prévision sert à éclairer la décision, elle n'est pas une fin en soi.

### Objectifs pédagogiques

À l'issue du cours, l'apprenant devrait savoir :

- préparer et explorer un jeu de données en évitant les fuites d'information ;
- construire des références simples (*baselines*) et choisir des métriques adaptées ;
- entraîner, valider et interpréter des modèles de régression et de classification ;
- comparer arbres de décision, méthodes d'ensemble et réseau de neurones élémentaire ;
- évaluer des prévisions temporelles avec des séparations chronologiques ;
- expliquer comment l'incertitude d'une prévision influence une décision énergétique sous contraintes ;
- documenter une expérience reproductible et présenter ses limites.

### Parcours

| Module | Contenu | Lien avec l'énergie |
| --- | --- | --- |
| [01 · Introduction](01-introduction/README.md) | Démarche ML, formulation, séparation des données, référence, fuite | Formuler un problème de prévision ou de classification |
| [02 · Régression](02-regression/README.md) | Régression linéaire, régularisation, résidus, métriques | Estimer une demande ou une production renouvelable |
| [03 · Classification](03-classification/README.md) | Régression logistique, frontières, métriques, classes déséquilibrées | Classifier l'état d'un équipement ou un événement |
| [04 · Arbres et ensembles](04-trees-and-ensembles/README.md) | Arbres, bagging, forêts aléatoires, boosting | Prédiction non linéaire et comparaison de modèles |
| [05 · Séries temporelles](05-time-series-forecasting/README.md) | Variables temporelles, prévisions naïves, validation chronologique | Prévision de charge, solaire ou éolienne |
| [06 · Deep Learning](06-deep-learning/README.md) | Perceptron, MLP, boucle d'entraînement, régularisation | Comparer un réseau de neurones à des références simples |
| [07 · ML et optimisation énergétique](07-ml-for-energy-systems/README.md) | Chaîne prévision-décision, contraintes, incertitude | Relier les prévisions au stockage ou au dispatch |
| [Guide des données](datasets/README.md) | Sources, licences, documentation et reproductibilité | Utiliser les données énergétiques de manière responsable |

### Ordre conseillé

Commencer par les modules 01 à 04, puis aborder les séries temporelles au module 05. Le module 06 introduit le Deep Learning et le module 07 rassemble les méthodes dans un projet de décision énergétique. Les modules peuvent aussi être suivis indépendamment si les prérequis sont maîtrisés.

### Pour commencer

1. Lire le `README.md` du module et vérifier les prérequis et objectifs.
2. Choisir un jeu de données dont la licence autorise l'usage prévu ; documenter sa source et ses unités.
3. Ne pas versionner de données brutes volumineuses ou non redistribuables ; consulter le [guide des données](datasets/README.md).
4. Avant d'interpréter les résultats, noter la stratégie de séparation, la référence, les métriques, les hypothèses et les limites.

**Outils suggérés :** Python, Jupyter, NumPy, pandas, Matplotlib et scikit-learn ; PyTorch est introduit au module 06. Utiliser l'environnement du cours et noter les versions pour toute expérience publiée.

### Projet de synthèse

Construire une petite chaîne reproductible qui prévoit une grandeur énergétique (par exemple, la demande ou la production renouvelable) et explique comment cette prévision pourrait éclairer une décision opérationnelle. Le projet complet doit inclure une référence, une évaluation chronologique lorsque nécessaire, des unités explicites, la description des contraintes et une discussion de l'incertitude et des limites. Ne publier des mesures de performance qu'après les avoir calculées et vérifiées.

## Repository structure / Organisation du dépôt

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
