# 07 · ML for Energy Systems Optimization / ML pour l'optimisation des systèmes énergétiques

**Level / Niveau:** capstone · projet de synthèse  
**Prerequisites / Prérequis:** modules 01–06; introductory optimization is recommended · modules 01 à 06 ; des notions d'optimisation sont recommandées

## 🇬🇧 English

### Purpose
Connect a forecast to a decision model. A predictive model estimates uncertain inputs; an optimization model selects a feasible action under explicit constraints. Keeping these roles separate makes assumptions and errors easier to examine.

### Suggested project: forecast-informed storage scheduling
1. **Define the question:** choose a documented demand or renewable-generation time series, units, time step and decision horizon.
2. **Create a forecast:** compare a naive baseline with a regression, tree-based model or MLP; use a time-aware evaluation.
3. **Formulate a decision model:** define charge/discharge variables, storage state of charge, power and capacity limits, efficiency assumptions, and an objective such as minimizing a clearly specified operating-cost proxy.
4. **Check feasibility:** state initial/final state-of-charge assumptions, energy balance, units and any simplifications. Avoid simultaneous charge and discharge unless the formulation explicitly rules it out or models it correctly.
5. **Compare decisions:** contrast the optimized schedule using the forecast with a baseline schedule and, where useful, a perfect-foresight benchmark clearly labeled as an unattainable reference.
6. **Study uncertainty:** perturb forecast inputs or compare scenarios; explain how forecast errors alter costs, feasibility or schedules.

### Guardrails
- A predicted value is not a guaranteed value; do not treat a point forecast as certainty without justification.
- Do not claim real-world savings from a simplified model.
- Identify the source, license, time zone and units of every dataset.
- Separate measured results from assumptions and future work.
- This project is educational; it is not operational advice for a real power system.

### Final deliverable
A reproducible notebook or repository with problem statement, data provenance, forecasting baseline and model, optimization formulation, constraints, scenario analysis, results, limitations and instructions to reproduce.

## 🇫🇷 Français

### Objectif
Relier une prévision à un modèle de décision. Le modèle prédictif estime des entrées incertaines ; le modèle d'optimisation choisit une action réalisable sous des contraintes explicites. Distinguer ces rôles facilite l'analyse des hypothèses et des erreurs.

### Projet suggéré : planification d'un stockage à partir de prévisions
1. **Formuler la question :** choisir une série documentée de demande ou de production renouvelable, préciser unités, pas de temps et horizon de décision.
2. **Construire une prévision :** comparer une référence naïve à une régression, un modèle d'arbres ou un MLP, avec une évaluation temporelle.
3. **Formuler la décision :** définir charge/décharge, état de charge, limites de puissance et de capacité, rendements, ainsi qu'un objectif — par exemple minimiser un proxy de coût d'exploitation précisément défini.
4. **Vérifier la faisabilité :** préciser l'état de charge initial/final, le bilan énergétique, les unités et les simplifications. Éviter la charge et la décharge simultanées, sauf si la formulation l'interdit ou la représente correctement.
5. **Comparer les décisions :** comparer le programme optimisé sous prévision à un programme de référence et, si pertinent, à un cas de connaissance parfaite, présenté comme une référence théorique non atteignable.
6. **Étudier l'incertitude :** perturber les prévisions ou comparer plusieurs scénarios ; expliquer l'effet des erreurs sur les coûts, la faisabilité ou les décisions.

### Précautions
- Une valeur prévue n'est pas une valeur certaine ; justifier toute assimilation d'une prévision ponctuelle à une certitude.
- Ne pas revendiquer d'économies réelles à partir d'un modèle simplifié.
- Documenter source, licence, fuseau horaire et unités de chaque jeu de données.
- Séparer résultats mesurés, hypothèses et travaux futurs.
- Ce projet est pédagogique et ne constitue pas un conseil opérationnel pour un réseau électrique réel.

### Livrable final
Un notebook ou dépôt reproductible : question, provenance des données, références et modèle de prévision, formulation d'optimisation, contraintes, scénarios, résultats, limites et instructions de reproduction.
