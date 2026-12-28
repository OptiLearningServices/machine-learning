# 05 · Time-Series Forecasting / Prévision de séries temporelles

**Level / Niveau:** intermediate · intermédiaire  
**Prerequisites / Prérequis:** modules 01–04 and basic time-series concepts · modules 01 à 04 et notions de séries temporelles

## 🇬🇧 English

### Goals
- Build a forecasting dataset without using information from the future.
- Compare a learned model with naive and seasonal-naive baselines.
- Use chronological holdouts or rolling-origin validation.
- Analyze errors across time, forecast horizons and operating conditions.

### Lesson outline
1. Trend, seasonality, calendar effects and sampling frequency.
2. Lagged features and rolling statistics; prevent look-ahead leakage.
3. Chronological train/validation/test splits and rolling-origin evaluation.
4. Naive baselines, MAE/RMSE and horizon-specific error analysis.

### Lab · Forecast load or renewable generation
Choose a time series and forecast horizon. Start with a persistence or seasonal-naive forecast. Build lag/calendar features using only information available at forecast time, then compare one ML model. Plot predictions and errors over a held-out future period. State whether weather or other external features were available at prediction time.

### Deliverable
A forecast report with time zone, units, sampling frequency, horizon, split dates, baseline, model, metrics by horizon and limitations.

## 🇫🇷 Français

### Objectifs
- Construire un jeu de prévision sans utiliser d'information future.
- Comparer un modèle appris à des références naïve et saisonnière naïve.
- Utiliser un test chronologique ou une validation à origine glissante.
- Analyser les erreurs selon le temps, l'horizon et le régime de fonctionnement.

### Plan de la leçon
1. Tendance, saisonnalité, effets calendaires et fréquence d'échantillonnage.
2. Retards et statistiques glissantes ; prévenir la fuite vers le futur.
3. Séparations chronologiques et évaluation à origine glissante.
4. Références naïves, MAE/RMSE et erreurs par horizon.

### TP · Prévoir la charge ou une production renouvelable
Choisir une série et un horizon. Commencer par une prévision persistante ou saisonnière naïve. Construire des variables retardées et calendaires disponibles au moment de la prévision, puis comparer un modèle ML. Tracer les prédictions et erreurs sur une période future mise de côté. Préciser si les variables météo ou externes étaient réellement disponibles.

### Livrable
Un rapport précisant fuseau horaire, unités, fréquence, horizon, dates de séparation, référence, modèle, métriques par horizon et limites.
