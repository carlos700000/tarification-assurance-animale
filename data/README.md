# Données

Le notebook attend un fichier **`Dalma_enrichi.xlsx`** placé dans ce dossier (ou à la racine du projet, selon le chemin utilisé dans le notebook).

Ce fichier n'est pas versionné dans le dépôt.

## Format attendu

Le classeur contient deux feuilles :

| Feuille | Contenu |
|---|---|
| `claims_enrichi` | Dataset principal : 2 616 sinistres × 34 variables (variables originales + features enrichies). |
| `premium_original` | Primes mensuelles par animal (7 432 lignes, 1 148 animaux). |

## Variables principales

- **Cibles :** `claims_reimbursed` (montant remboursé, régression), `claim_type` ∈ {MALADIE, ACCIDENT, PREVENTION} (classification).
- **Animal :** `pet_type`, `pet_race`, `pet_age_at_subscription`, `race_group_3`, `age_group`.
- **Contrat :** `health_limit`, `rate`, `prevention_ttc`, primes annualisées, `contrat_resilie`.
- **Temporel / historique :** `act_month`, `processing_days`, `nb_mois_assure`, `duree_souscription_jours`, `nb_sinistres_anterieurs`.

Les variables calculées après la survenance du sinistre (`paid_by_client`, `cout_total_facture`, `taux_remboursement_effectif`, `cumul_rbt_animal`, `ratio_sp_animal`) sont volontairement **exclues de la régression** pour éviter le data leakage.
