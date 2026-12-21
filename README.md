# Tarification & sinistralité en assurance animale

Projet de Machine Learning appliqué à l'actuariat : modélisation du montant remboursé et du type de sinistre à partir d'un portefeuille d'assurance santé animale (chiens et chats), sur le cas d'un assureur de type Dalma.

> Projet réalisé dans le cadre du **Master 1 Actuariat — ISFA**, 2025-2026.
> **Auteurs :** Hugo Roanet, Antonin Boucard, Charles Millardet.

## Problématique

La rentabilité technique d'un assureur santé animale repose sur le **ratio sinistres / primes** (S/P). Le projet traite deux tâches complémentaires de prédiction, à partir des seules informations connues **avant** la survenance du sinistre :

- **Tâche A — Régression :** prédire le montant remboursé (`claims_reimbursed`).
- **Tâche B — Classification :** prédire le type de sinistre (`MALADIE`, `ACCIDENT`, `PREVENTION`).

Un soin particulier est apporté à l'élimination du **data leakage** : toutes les variables calculées après le sinistre (facture totale, taux de remboursement effectif, cumuls) sont exclues de la régression.

## Démarche

1. **Données** — portefeuille de 2 616 sinistres × 34 variables et primes mensuelles (1 148 animaux), avec des features enrichies : groupes de risque par race (CAH de Ward), tranches d'âge, historique individuel de sinistralité.
2. **Analyse exploratoire** — distributions, transformation logarithmique de la cible, corrélations, sévérité par type de sinistre et par espèce.
3. **Modélisation régression** — baseline naïve, GLM Tweedie (référence actuarielle), régressions régularisées (OLS, Ridge), Random Forest, XGBoost et Gradient Boosting, avec optimisation d'hyperparamètres (RandomizedSearch + GridSearch).
4. **Modélisation classification** — régression logistique multinomiale, Random Forest, XGBoost, avec rééquilibrage des classes par SMOTE.
5. **Interprétation** — importance des variables, valeurs SHAP, matrices de confusion, AUC-ROC, courbes d'apprentissage, choix de seuil, test statistique de comparaison des modèles.

## Principaux résultats

### Régression (sans data leakage)

| Modèle | MAE (€) | RMSE (€) | R² |
|---|---:|---:|---:|
| Random Forest (optimisé) | 34.88 | 86.37 | 0.056 |
| XGBoost (optimisé) | 34.12 | 87.19 | 0.038 |
| Régression OLS | 35.30 | 87.54 | 0.030 |
| GLM Tweedie (p=1.5) | 35.21 | 87.95 | 0.021 |
| Baseline (moyenne) | 35.55 | 88.93 | ≈ 0 |

Les R² restent faibles, ce qui est **cohérent avec la réalité actuarielle** : le coût d'un sinistre individuel est dominé par l'aléa. Un R² élevé sur ce problème, sans leakage, serait suspect.

### Classification du type de sinistre

| Modèle | Accuracy | F1-macro |
|---|---:|---:|
| Random Forest (optimisé) | 0.751 | 0.683 |
| XGBoost (optimisé) | 0.759 | 0.678 |
| Régression logistique | 0.642 | 0.573 |

Discrimination (AUC-ROC) : PRÉVENTION ≈ 0.93, MALADIE ≈ 0.84, ACCIDENT ≈ 0.77.

### Enseignements métier

- La variable de **groupe de race** capte l'essentiel du signal de sévérité : un racier granulaire est indispensable pour limiter l'anti-sélection.
- Un **pic de sévérité à 6-8 ans** justifie la constitution d'une réserve de vieillissement.
- La tarification gagne à basculer vers un **modèle fréquence-sévérité annuel** plutôt que de prédire le coût d'un acte isolé.

## Stack technique

| Domaine | Outils |
|---|---|
| Langage | Python 3.13 |
| Données | pandas, openpyxl |
| Machine Learning | scikit-learn, XGBoost |
| Rééchantillonnage | imbalanced-learn (SMOTE) |
| Interprétabilité | SHAP |
| Visualisation | matplotlib, seaborn |
| Statistiques | scipy |

Reproductibilité assurée par `random_state=42` sur l'ensemble des splits et des modèles.

## Structure du dépôt

```
.
├── tarification_sinistralite_assurance_animale.ipynb   Notebook complet (analyse, modèles, résultats)
├── data/                                               Données (non versionnées, voir data/README.md)
├── requirements.txt                                    Dépendances Python
└── README.md
```

## Exécution

```bash
# 1. Installer les dépendances (idéalement dans un environnement virtuel)
pip install -r requirements.txt

# 2. Le fichier de données est déjà dans data/ (voir data/README.md)
#    Vérifier le chemin de lecture au début du notebook si besoin.

# 3. Ouvrir le notebook
jupyter notebook tarification_sinistralite_assurance_animale.ipynb
```

> Le notebook est versionné **avec ses sorties** : les graphiques et tableaux sont donc visibles directement sur GitHub, sans exécution.

## Données

Le jeu de données `Dalma_enrichi.xlsx` est inclus dans [`data/`](data/). Il contient les sinistres enrichis, les primes, un dictionnaire des variables et le racier des races. Le détail du format est décrit dans [`data/README.md`](data/README.md).

## Bibliographie

- Lefevre, A. (2018). *Mise en place d'un racier et tarification d'une assurance santé animale par GLM*. Mémoire d'actuariat, Institut des Actuaires / ISFA.
- Frees, E. W. (2010). *Regression Modeling with Actuarial and Financial Applications*. Cambridge University Press.
- Chen, T. & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System. *KDD 2016*.
- Debes, A. K. et al. (2023). Prediction of disease in dogs using machine learning and insurance data. *Scientific Reports, 13*, 8859.
- Lundberg, S. & Lee, S. I. (2017). A Unified Approach to Interpreting Model Predictions (SHAP). *NeurIPS 2017*.
