# Prédiction de la Gravité des Accidents Routiers (2021–2023)

## Objectif

Développer un modèle de Machine Learning supervisé capable de prédire la gravité des accidents corporels de la route en France.

Classes prédites :
- Indemne
- Blessé léger
- Blessé hospitalisé
- Tué

Projet réalisé dans le cadre du Master 2 Data Science.

---

## Contexte

La sécurité routière constitue un enjeu majeur de santé publique.  
L'objectif de ce projet est d’identifier les facteurs influençant la gravité des accidents afin d’améliorer la compréhension des risques et d’orienter les politiques de prévention.

---

## Source des données

Base officielle :  
https://www.data.gouv.fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2024

Années étudiées :
- 2021
- 2022
- 2023

Chaque année contient 4 fichiers :
- Caractéristiques (date, heure, conditions)
- Lieux (infrastructure routière)
- Véhicules
- Usagers (âge, sexe, gravité)

Volume total après fusion :
- 2021 : 248 187 lignes  
- 2022 : 241 487 lignes  
- 2023 : 309 341 lignes  

Soit près de 800 000 observations.

---

## Pipeline du projet

### Chargement et Fusion
- Harmonisation des clés (`Accident_Id` → `Num_Acc`)
- Fusion des 4 tables par année
- Sauvegarde en format Parquet

### Analyse Exploratoire (EDA)
- Analyse des valeurs manquantes
- Recodage des variables catégorielles
- Création d’une variable `datetime`
- Visualisation des distributions

Observations majeures :
- Fort déséquilibre des classes
- Pics d’accidents aux heures de pointe (8h / 18h)

### Feature Engineering
- Variables temporelles :
  - `day_of_year`
  - `week_of_year`
  - `is_weekend`
- Variables d’agrégation :
  - total_accidents
  - average_severity
- Variables d’interaction :
  - type_route_conditions_interaction
  - hour_day_of_week_interaction

### Modélisation

Baseline :
- Régression Logistique
- Accuracy ≈ 0.46
- F1-score pondéré ≈ 0.29

Modèles avancés :
- Random Forest (+ SMOTE)
- XGBoost
- LightGBM

Après optimisation avec Optuna :
- Accuracy : 1.00
- F1-score pondéré : 1.00

Ces performances doivent être interprétées avec prudence (possible séparabilité forte ou fuite d’information).

---

## Interprétabilité (SHAP)

Analyse réalisée sur un échantillon de 3000 observations.

Résultats :
- Variables liées à la gravité déclarée très dominantes
- Variables comportementales importantes (sécurité, position)
- Variables temporelles peu influentes
- Mise en évidence d’un risque potentiel de data leakage

---

## Structure du projet