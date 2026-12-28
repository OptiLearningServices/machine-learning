# 07 · ML for Energy Systems Optimization

**Level:** Capstone project  
**Prerequisites:** Modules 01–06; introductory optimization is recommended

## Purpose

Connect a forecast to a decision model. A predictive model estimates uncertain inputs; an optimization model selects a feasible action under explicit constraints. Keeping these roles separate makes assumptions and errors easier to examine.

## Suggested project · Forecast-informed storage scheduling

1. **Define the question:** choose a documented demand or renewable-generation time series, units, time step and decision horizon.
2. **Create a forecast:** compare a naive baseline with a regression, tree-based model or MLP; use a time-aware evaluation.
3. **Formulate a decision model:** define charge/discharge variables, storage state of charge, power and capacity limits, efficiency assumptions, and an objective such as minimizing a clearly specified operating-cost proxy.
4. **Check feasibility:** state initial/final state-of-charge assumptions, energy balance, units and any simplifications. Avoid simultaneous charge and discharge unless the formulation explicitly rules it out or models it correctly.
5. **Compare decisions:** contrast the optimized schedule using the forecast with a baseline schedule and, where useful, a perfect-foresight benchmark clearly labeled as an unattainable reference.
6. **Study uncertainty:** perturb forecast inputs or compare scenarios; explain how forecast errors alter costs, feasibility or schedules.

## Guardrails

- A predicted value is not a guaranteed value; do not treat a point forecast as certainty without justification.
- Do not claim real-world savings from a simplified model.
- Identify the source, license, time zone and units of every dataset.
- Separate measured results from assumptions and future work.
- This project is educational; it is not operational advice for a real power system.

## Final deliverable

A reproducible notebook or repository with problem statement, data provenance, forecasting baseline and model, optimization formulation, constraints, scenario analysis, results, limitations and instructions to reproduce.
