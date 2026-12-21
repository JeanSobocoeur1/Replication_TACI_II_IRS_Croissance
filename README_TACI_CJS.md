# Replication package — TACI, résilience systémique et croissance

**Article** :  Institutions inclusives, résilience systémique et croissance : effets conditionnels de l'alignement culture-élites dans les PEID et les pays non-PEID.

## Contenu du paquet

| Fichier | Rôle |
|---|---|
| `TACI_InstitutionResilience.ipynb` | Notebook complet (construction du panel + toutes les estimations) |
| `requirements.txt` | Versions exactes des packages (capturées par `pip freeze`) |
| `data/panel_final_robuste.csv` | Panel final (2 428 observations, 143 pays) |
| `outputs/*.csv` | Sorties des modèles correspondant aux tableaux |
| `outputs/*.png` | Figures |
| `logs/run_all.log` | Journal de vérification |

## Exécution

1. Ouvrir `TACI_InstitutionResilience.ipynb` dans Google Colab ou Jupyter.
2. Exécuter la cellule Setup en tête du notebook (graines, dossiers).
3. **Restart & Run All**.
4. Les sorties CSV sont écrites dans `/content/`.

**Durée estimée** : 15–25 minutes.

**Graine aléatoire** : `SEED = 42` (fixée dans la cellule Setup et à chaque bootstrap/DML).

## Correspondance tableau → sortie CSV

| Tableau de l'article | Fichier de sortie |
|---|---|
| Tableau 3 (CS-ARDL Dce → Readiness) | `csardl_results_corrige.csv` |
| Tableau 4 (CS-ARDL Readiness → PIB) | `csardl_results_corrige.csv` |
| Tableau 5 (seuil dynamique) | `threshold_dynamic_raw_bootstrap.csv` |
| Tableau 6 (projections locales) | `lp_continuous_main_results.csv` |
| Tableau 7 (event study TWFE) | `event_study_results.csv` |
| Tableau 8 (DML forward) | `dml_forward_results.csv` |
| Tableau 9 (CATE quartiles) | `cate_by_quartile.csv` |
| Tableau 10 (PEID vs non-PEID) | `robust_C_*.csv`, `robust_D_*.csv` |
| Tableau 11 (causalité inverse) | `dh_causality_results.csv`, `csardl_inverse_results.csv` |
| Annexe B1 (CS-ARDL HC3/Cluster/DK) | `robust_A_*.csv`, `robust_B_*.csv` |
| Annexe B3 (leave-one-out PEID) | `peid_leave_one_out_sensitivity.csv` |
| Annexe D1 (LLC) | `llc_results_complet.csv` |

## Données sources

Le notebook télécharge les données brutes depuis `BASE_URL` (ND-GAIN, WGI, EIU, V-Dem, EM-DAT, WDI). Aucune donnée propriétaire n'est redistribuée. Le panel traité (`panel_final_robuste.csv`) est fourni à titre de vérification.

## Vérifications effectuées

- Le notebook s'exécute de bout en bout après Restart & Run All.
- Les sorties CSV correspondent aux valeurs rapportées dans les tableaux.
- Les graines aléatoires (42) sont fixées pour bootstrap et DML.

## Licence

CC-BY 4.0


## Logs (récapitulatif)

- `logs/run_all.log` : journal d'exécution complet (~240 Ko, stdout de la cellule d'analyse)
- `logs/robust_summary.log` : résultats robust (HC3 / Cluster / DK) extraits des CSV, dont `se_Cluster` et `se_DK`
- `logs/file_inventory.txt` : liste des 33 CSV et 6 PNG copiés

**Graine aléatoire** : SEED = 42.

**Reproduction complète** : ouvrir `TACI_InstitutionResilience.ipynb`,
`Runtime → Restart session and run all` (~15–25 min). Les 33 CSV sont régénérés.
