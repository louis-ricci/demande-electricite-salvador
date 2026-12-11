# Demande d'électricité au Salvador : stationnarité et ruptures structurelles

Projet de séries temporelles réalisé en R dans le cadre du Master 2 Ingénierie des Risques Économiques et Financiers (Université de Bordeaux).

**Question :** la forte hausse de la demande d'électricité au Salvador fin 2021 (relance post-COVID, adoption du Bitcoin, hausse du niveau de vie) a-t-elle un effet durable, ou la série revient-elle vers une tendance stable ?

👉 **[Lire le rapport complet](demande_electricite_salvador.md)** (graphiques, tests et interprétations)

## Données

Demande mensuelle d'électricité du Salvador en TWh, de janvier 2019 à décembre 2024, issue de la base mensuelle mondiale d'[Ember](https://ember-energy.org/data/monthly-electricity-data/) (version de février 2026). Ember ne diffuse plus ce fichier, et sa version actuelle ne couvre le Salvador qu'à partir de 2022 : les données ne sont donc pas incluses, mais le rapport conserve tous les graphiques et résultats.

## Méthode

1. **Analyse exploratoire** : évolution de la série, saisonnalité (monthplot), puis désaisonnalisation par différence à 12 mois.
2. **Dickey-Fuller** : démarche descendante (tendance, dérive, sans constante), puis analyse des résidus.
3. **Dickey-Fuller augmenté** : choix des retards (MAIC, BIC, puis PACF), 13 retards retenus.
4. **Zivot-Andrews** : racine unitaire avec une rupture endogène (spécifications « both » et « intercept »).
5. **Lee-Strazicich** : racine unitaire avec ruptures sous les deux hypothèses (une et deux ruptures, modèle « crash »).

## Résultats

| Test | Statistique | Valeur critique 5 % | Conclusion |
|---|---|---|---|
| ADF (13 retards) | −0,50 | −1,95 | racine unitaire (DS) |
| Zivot-Andrews (intercept) | −4,955 | −4,80 | stationnaire avec rupture (TS) |
| Lee-Strazicich, 1 rupture | −3,253 | −3,566 | racine unitaire (DS) |
| Lee-Strazicich, 2 ruptures | −4,544 | −5,67 | racine unitaire (DS) |

- Une rupture de niveau est détectée en **décembre 2021**, au moment de l'envolée de la demande.
- Le test de Zivot-Andrews conclut à la stationnarité, mais il suppose l'absence de rupture sous l'hypothèse nulle. Le test de Lee-Strazicich, plus robuste, conclut à une **racine unitaire** : les chocs sur la demande d'électricité ont un effet persistant.
- **Limite :** 60 observations seulement après désaisonnalisation ; une version bootstrap du test LS renforcerait la conclusion.

## Lancer le projet

Le code complet est dans `demande_electricite_salvador.Rmd` (à ouvrir dans RStudio). Packages : `dplyr`, `urca`, `CADFtest`. Le test de Lee-Strazicich utilise le script `LeeStrazicichUnitRootTest.R` de Johannes Lips ([dépôt d'origine](https://github.com/hannes101/LeeStrazicichUnitRoot)), placé à la racine du dossier.

## Outils

R · urca · CADFtest · R Markdown
