# Telco Customer Churn Prediction

## Contexte Business
Une entreprise de télécommunications perd **27% de ses clients** chaque année.
L'objectif est d'identifier les clients à risque **avant** qu'ils ne partent,
pour permettre aux équipes commerciales d'intervenir en amont.

## Dataset
- **Source** : IBM Telco Customer Churn Dataset
- **Volume** : 7 043 clients, 21 variables
- **Cible** : Churn (Yes/No)

## Insights Clés Découverts
- Les contrats **month-to-month** concentrent 88% du churn
- Les clients avec **moins de 12 mois** d'ancienneté churent à 47%
- Le paiement par **electronic check** est le plus associé au churn
- **TotalCharges**, **tenure** et **MonthlyCharges** sont les 3 variables les plus prédictives

## Modèles Testés & Résultats

| Modèle | AUC Score |
|--------|-----------|
| Logistic Regression | **0.861** |
| Gradient Boosting | 0.858 |
| Random Forest | 0.838 |

Meilleur modèle : **Logistic Regression (AUC = 0.861)**

## Stack Technique
`Python` `Pandas` `Scikit-Learn` `Matplotlib` `Seaborn`

## Visualisations
![Distribution du Churn](churn_distribution.png)
![Analyse Métier](churn_analyse_metier.png)
![Résultats du Modèle](churn_model_results.png)

## Structure du Projet
```
telco-churn-prediction/
├── churn_prediction.ipynb
├── churn_distribution.png
├── churn_analyse_metier.png
├── churn_model_results.png
└── README.md
```

## Compétences Démontrées
- Exploration et nettoyage de données réelles
- Feature engineering et encodage
- Comparaison de modèles supervisés
- Interprétation business des résultats
