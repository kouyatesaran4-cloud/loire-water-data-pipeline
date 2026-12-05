# Loire Water Data Pipeline
Objectif : surveiller le débit, la température et la qualité de l'eau des rivières du bassin de la Loire, et détecter les épisodes de basses eaux.
Zone : bassin versant de la Loire.
Sources : API Hub'Eau (hydrométrie, température, qualité des cours d'eau).

## Architecture

API Hub'Eau (v2)
      |
      v
BRONZE  : données brutes (Delta), date de chargement
      |
      v
SILVER  : nettoyées, typées, débit en m³/s, statut "validée"
      |
      v
GOLD    : débits mensuels par station, indicateur d'étiage
      |
      v
Tableau de bord Databricks SQL

Orchestration : Databricks Workflow
