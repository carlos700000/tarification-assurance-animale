# Données

Le notebook lit le fichier **`Dalma_enrichi.xlsx`**, présent dans ce dossier. Selon le chemin utilisé dans le notebook, il peut être nécessaire d'adapter la ligne de lecture (`data/Dalma_enrichi.xlsx` plutôt que `Dalma_enrichi.xlsx`).

## Contenu du classeur

| Feuille | Contenu |
|---|---|
| `claims_enrichi` | Dataset principal : 2 616 sinistres × 34 variables (variables originales + features enrichies). |
| `dictionnaire_variables` | Description de chacune des 34 variables (type, format, source, notes métier). |
| `racier_races` | Racier : groupe de risque, montant moyen et part d'accidents par race. |
| `premium_original` | Primes mensuelles par animal (7 432 lignes, 1 148 animaux). |

## Variables principales

- **Cibles :** `claims_reimbursed` (montant remboursé, régression), `claim_type` ∈ {MALADIE, ACCIDENT, PREVENTION} (classification).
- **Animal :** `pet_type`, `pet_race`, `pet_age_at_subscription`, `race_group_3`, `age_group`.
- **Contrat :** `health_limit`, `rate`, `prevention_ttc`, primes annualisées, `contrat_resilie`.
- **Temporel / historique :** `act_month`, `processing_days`, `nb_mois_assure`, `duree_souscription_jours`, `nb_sinistres_anterieurs`.

Les variables calculées après la survenance du sinistre (`paid_by_client`, `cout_total_facture`, `taux_remboursement_effectif`, `cumul_rbt_animal`, `ratio_sp_animal`) sont volontairement **exclues de la régression** pour éviter le data leakage.
