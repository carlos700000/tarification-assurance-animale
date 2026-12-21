<div align="center">

# Tarification & sinistralité en assurance santé animale

**Modélisation du coût et du type de sinistre par Machine Learning sur un portefeuille d'assurance pour chiens et chats**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-1A7DBB)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Domaine](https://img.shields.io/badge/Domaine-Actuariat-6E4AA6)

*Master 1 Actuariat — ISFA · 2025-2026*
Hugo Roanet · Antonin Boucard · Charles Millardet

</div>

---

## Sommaire

- [Aperçu](#aperçu)
- [Problématique métier](#problématique-métier)
- [Données](#données)
- [Démarche](#démarche)
- [Résultats](#résultats)
- [Enseignements métier](#enseignements-métier)
- [Stack technique](#stack-technique)
- [Structure du dépôt](#structure-du-dépôt)
- [Installation & exécution](#installation--exécution)
- [Limites & perspectives](#limites--perspectives)
- [Bibliographie](#bibliographie)

---

## Aperçu

Ce projet applique des méthodes de Machine Learning à un problème classique d'actuariat non-vie : la **tarification de l'assurance santé animale**. À partir d'un portefeuille de 2 616 sinistres, deux modèles sont construits pour prédire, à partir des seules informations connues **avant** la survenance du sinistre :

| Tâche | Type | Cible |
|---|---|---|
| **A** | Régression | Montant remboursé (`claims_reimbursed`) |
| **B** | Classification | Type de sinistre : `MALADIE`, `ACCIDENT`, `PREVENTION` |

Une attention particulière est portée à l'élimination du **data leakage** : toute variable calculée après le sinistre est exclue de la régression, afin d'obtenir des performances réalistes et interprétables dans un contexte de tarification réel.

---

## Problématique métier

La rentabilité technique d'un assureur santé animale repose sur le **ratio sinistres / primes** (S/P) :

$$S/P = \frac{\sum \text{montants remboursés}}{\sum \text{primes santé}}$$

Bien tarifer suppose d'anticiper, pour chaque animal, le coût attendu des sinistres et leur nature. Le projet évalue dans quelle mesure des modèles prédictifs peuvent appuyer cette décision, et jusqu'où l'aléa individuel en limite la portée.

---

## Données

Le jeu de données `Dalma_enrichi.xlsx` est inclus dans [`data/`](data/) et comprend quatre feuilles :

| Feuille | Contenu |
|---|---|
| `claims_enrichi` | 2 616 sinistres × 34 variables (originales + enrichies) |
| `dictionnaire_variables` | Description de chaque variable (type, format, source, note métier) |
| `racier_races` | Racier : groupe de risque, coût moyen et part d'accidents par race |
| `premium_original` | Primes mensuelles par animal (7 432 lignes, 1 148 animaux) |

**Features enrichies notables :** groupes de risque par race (classification ascendante hiérarchique de Ward sur la sinistralité observée), tranches d'âge, historique individuel de sinistralité. Le détail du format est documenté dans [`data/README.md`](data/README.md).

---

## Démarche

1. **Préparation** — nettoyage, encodage des variables catégorielles, sélection des features sans data leakage.
2. **Analyse exploratoire** — distributions, transformation logarithmique de la cible, corrélations, sévérité par type de sinistre et par espèce.
3. **Régression** — baseline naïve, GLM Tweedie (référence actuarielle), régressions régularisées (OLS, Ridge), Random Forest, XGBoost et Gradient Boosting, avec optimisation d'hyperparamètres (RandomizedSearch puis GridSearch).
4. **Classification** — régression logistique multinomiale, Random Forest et XGBoost, avec rééquilibrage des classes par SMOTE.
5. **Interprétation & diagnostic** — importance des variables, valeurs SHAP, analyse des résidus, matrices de confusion, AUC-ROC, courbes d'apprentissage, choix de seuil et test statistique de comparaison des modèles.

---

## Résultats

### Régression — montant remboursé (sans data leakage)

| Rang | Modèle | MAE (€) | RMSE (€) | R² |
|:---:|---|---:|---:|---:|
| 1 | **Random Forest (optimisé)** | 34.88 | 86.37 | **0.056** |
| 2 | XGBoost (optimisé) | 34.12 | 87.19 | 0.038 |
| 3 | Régression OLS | 35.30 | 87.54 | 0.030 |
| 4 | GLM Tweedie (p = 1.5) | 35.21 | 87.95 | 0.021 |
| 5 | Baseline (moyenne) | 35.55 | 88.93 | ≈ 0 |

Les R² restent volontairement faibles : ce résultat est **cohérent avec la réalité actuarielle**, le coût d'un sinistre individuel étant dominé par l'aléa. Un R² élevé sur ce problème, sans leakage, signalerait une fuite de données.

### Classification — type de sinistre

| Rang | Modèle | Accuracy | F1-macro |
|:---:|---|---:|---:|
| 1 | **Random Forest (optimisé)** | 0.751 | **0.683** |
| 2 | XGBoost (optimisé) | 0.759 | 0.678 |
| 3 | Régression logistique | 0.642 | 0.573 |

Pouvoir de discrimination (AUC-ROC) : **PRÉVENTION ≈ 0.93**, **MALADIE ≈ 0.84**, **ACCIDENT ≈ 0.77**.

---

## Enseignements métier

- **Racier granulaire indispensable** — la variable de groupe de race capte l'essentiel du signal de sévérité ; un racier fin et régulièrement mis à jour limite le risque d'anti-sélection.
- **Effet d'âge** — un pic de sévérité à 6-8 ans justifie la constitution d'une réserve de vieillissement.
- **Changement de paradigme** — la faiblesse du R² plaide pour une bascule vers un **modèle fréquence-sévérité annuel**, plutôt que la prédiction du coût d'un acte isolé. La tarification repose sur la mutualisation (loi des grands nombres), non sur le déterminisme individuel.

---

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

Reproductibilité garantie par `random_state = 42` sur l'ensemble des splits et des modèles.

---

## Structure du dépôt

```
.
├── tarification_sinistralite_assurance_animale.ipynb   Notebook complet (analyse, modèles, résultats)
├── data/
│   ├── Dalma_enrichi.xlsx                               Jeu de données (4 feuilles)
│   └── README.md                                        Description des données
├── requirements.txt                                    Dépendances Python
├── .gitignore
└── README.md
```

---

## Installation & exécution

```bash
# 1. Cloner le dépôt
git clone https://github.com/carlos700000/tarification-assurance-animale.git
cd tarification-assurance-animale

# 2. Installer les dépendances (de préférence dans un environnement virtuel)
pip install -r requirements.txt

# 3. Lancer le notebook
jupyter notebook tarification_sinistralite_assurance_animale.ipynb
```

> Le notebook est versionné **avec ses sorties** : graphiques et tableaux sont visibles directement sur GitHub, sans exécution.
>
> La donnée se trouve dans `data/Dalma_enrichi.xlsx`. Selon la ligne de lecture du notebook, il peut être nécessaire d'ajuster le chemin (`data/Dalma_enrichi.xlsx`).

---

## Limites & perspectives

**Limites** — volume modéré (2 616 sinistres, une seule année), absence de variables de risque intrinsèque (sexe, région, antécédents médicaux), surapprentissage visible des forêts aléatoires, racier construit sur la variable cible (risque de circularité).

**Perspectives** — modèle fréquence-sévérité séparant la probabilité de sinistre (Poisson / logistique) du coût conditionnel (Gamma / log-normale), extension à plusieurs exercices pour capter l'inflation médicale, enrichissement par des données d'identification nationale (race → profil génétique de risque).

---

## Bibliographie

1. **Lefevre, A.** (2018). *Mise en place d'un racier et tarification d'une assurance santé animale par GLM*. Mémoire d'actuariat, Institut des Actuaires / ISFA.
2. **Frees, E. W.** (2010). *Regression Modeling with Actuarial and Financial Applications*. Cambridge University Press.
3. **Chen, T. & Guestrin, C.** (2016). XGBoost: A Scalable Tree Boosting System. *KDD 2016*.
4. **Debes, A. K. et al.** (2023). Prediction of disease in dogs using machine learning and insurance data. *Scientific Reports, 13*, 8859.
5. **Lundberg, S. & Lee, S. I.** (2017). A Unified Approach to Interpreting Model Predictions (SHAP). *NeurIPS 2017*.
