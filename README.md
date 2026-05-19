# Dashboard Marketing — Prédiction de Réponse aux Campagnes

## Contexte
Prédiction des clients susceptibles de répondre positivement à une campagne marketing, sur un dataset de 2 240 clients avec historique d'achats.

## Problème
Identifier les clients à cibler en priorité pour maximiser le ROI des campagnes marketing et réduire les coûts d'acquisition.

## Résultats

| Modèle | Précision | Rappel | F1-Score | ROC-AUC |
|--------|-----------|--------|----------|---------|
| Random Forest | 65% | 48% | 55% | 0.8753 |
| XGBoost | - | - | - | 0.9000 |
| Régression Logistique | - | - | - | 0.8817 |

**Meilleur modèle : XGBoost (ROC-AUC = 0.9000)**

## Facteurs clés (SHAP)
1. Recency (dernière interaction)
2. Ancienneté client (Customer_Days)
3. Total campagnes acceptées (TotalCampaignsAccepted)

## Technologies
- Python, Scikit-learn, XGBoost, SHAP
- Imbalanced-learn (SMOTE)
- Feature Engineering (TotalSpent, TotalPurchases, Age)
- Pandas, NumPy, Matplotlib, Seaborn

## Structure