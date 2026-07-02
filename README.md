# Zindi — Fraud Detection in Electricity & Gas Consumption (STEG)

> 🇫🇷 Une version française de ce README est disponible en bas de page.

---

## Context

The Tunisian Company of Electricity and Gas (STEG) suffered losses of approximately 200 million Tunisian Dinars due to fraudulent meter manipulation by consumers. The goal of this challenge is to detect clients involved in fraudulent activities using their billing history.

🔗 Challenge: https://zindi.africa/competitions/fraud-detection-in-electricity-and-gas-consumption-challenge

---

## Dataset

Two tables provided for both train and test sets:

| Table | Train | Test |
|---|---|---|
| Client profiles | 135,493 rows | 58,069 rows |
| Invoice history | 4,476,749 rows | 1,939,730 rows |

---

## Methodology

**1. Multi-table feature engineering**
Aggregated invoice-level data (consumption levels, transaction counts) per client before merging with the client profile table.

**2. Train/validation split**
Standard 70/30 split before any resampling.

**3. Class imbalance handling**
Applied SMOTE on the training set only — after the split — to avoid data leakage.

**4. Modelling**
Trained a LightGBM classifier (500 estimators) on the resampled training set. Evaluated using predict_proba to generate probability scores for AUC computation.

---

## Results

| Metric | Score |
|---|---|
| AUC-ROC (validation) | 0.708 |

---

## Tech stack

- Python
- pandas, numpy
- LightGBM
- imbalanced-learn (SMOTE)
- scikit-learn

---

## Key decisions

- SMOTE applied **after** train/val split to prevent leakage
- AUC-ROC chosen as metric given the class imbalance in fraud detection
- Dropped `client_id` and `creation_date` before modelling (non-predictive identifiers)

---
---

# Zindi — Détection de Fraude dans la Consommation d'Électricité et de Gaz (STEG)

## Contexte

La Société Tunisienne de l'Électricité et du Gaz (STEG) a subi des pertes estimées à 200 millions de dinars tunisiens 
suite à des manipulations frauduleuses de compteurs par des consommateurs. L'objectif de ce challenge est 
d'identifier les clients impliqués dans ces activités frauduleuses à partir de leur historique de facturation.

🔗 Challenge : https://zindi.africa/competitions/fraud-detection-in-electricity-and-gas-consumption-challenge

---

## Données

Deux tables fournies pour les ensembles d'entraînement et de test :

| Table | Train | Test |
|---|---|---|
| Profils clients | 135 493 lignes | 58 069 lignes |
| Historique de facturation | 4 476 749 lignes | 1 939 730 lignes |

---

## Méthodologie

**1. Feature engineering multi-tables**
Agrégation des données de facturation (niveaux de consommation, nombre de transactions) par client, avant fusion avec la table des profils clients.

**2. Découpage train/validation**
Split 70/30 appliqué avant tout rééchantillonnage.

**3. Gestion du déséquilibre des classes**
Application de SMOTE uniquement sur l'ensemble d'entraînement — après le split — pour éviter tout data leakage.

**4. Modélisation**
Entraînement d'un classificateur LightGBM (500 estimators) sur les données rééchantillonnées. Évaluation via predict_proba pour générer des scores de probabilité utilisés dans le calcul de l'AUC.

---

## Résultats

| Métrique | Score |
|---|---|
| AUC-ROC (validation) | 0.708 |

---

## Stack technique

- Python
- pandas, numpy
- LightGBM
- imbalanced-learn (SMOTE)
- scikit-learn

---

## Décisions clés

- SMOTE appliqué **après** le split train/validation pour éviter le data leakage
- AUC-ROC retenu comme métrique en raison du déséquilibre des classes, fréquent en détection de fraude
- Suppression de `client_id` et `creation_date` avant la modélisation (identifiants non prédictifs)


- SMOTE applied **after** train/val split to prevent leakage
- AUC-ROC chosen as metric given the class imbalance in fraud detection
- Dropped `client_id` and `creation_date` before modelling 
  (non-predictive identifiers)
