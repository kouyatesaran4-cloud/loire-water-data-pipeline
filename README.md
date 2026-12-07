# Loire Water Data Pipeline

Pipeline de données sur Databricks (PySpark, Delta Lake) pour suivre les débits
des cours d'eau du bassin de la Loire et repérer les épisodes de basses eaux (étiages).

**Source :** API Hub'Eau, hydrométrie (v2), débits moyens journaliers (QmnJ).

## Périmètre
8 stations en service : Loire (Gien, Orléans, Blois, Tours, Saumur, Montjean-sur-Loire),
la Vienne (Chinon) et le Cher (Châtillon-sur-Cher).

## Architecture

```
API Hub'Eau (v2, débits journaliers)
      |
      v
BRONZE : données brutes (Delta), depuis 1991
      |
      v
SILVER : typées, débit en m³/s, statut validé
      |
      v
GOLD : débits mensuels, indicateur d'étiage (réf. 1991-2020)
      |
      v
Tableau de bord Databricks SQL

Orchestration : Databricks Workflow (exécution quotidienne)
```

## Choix techniques
- **Batch quotidien** : utilisation des débits journaliers pour détecter les étiages
- **Période de référence 1991-2020** pour calculer les seuils, afin de comparer les stations
  sur la même période. Les données plus anciennes (Blois remonte à 1900) restent disponibles.
- **Stations retenues** après vérification de la couverture : deux stations initialement
  envisagées ont été écartées (série arrêtée en 2011 pour l'une: L870001010, 338 jours de données pour l'autre : M530001020).
- **Limite connue :** la Vienne à Chinon n'a des données que depuis 2009, son seuil repose
  donc sur une période de référence plus courte.
- **Contexte :** en été, le débit de la Loire est en partie soutenu par des barrages
  (Villerest, Naussac) : l'indicateur d'étiage reflète aussi cette gestion.

## Avancement
- [x] Semaine 1 : cadrage, choix des stations
- [ ] Semaine 2 : ingestion (bronze)
- [ ] Semaine 3 : transformation (silver, gold) et contrôles qualité
- [ ] Semaine 4 : orchestration (Workflow)
- [ ] Semaine 5 : tableau de bord et finalisation
