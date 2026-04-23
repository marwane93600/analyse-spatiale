# Analyse Spatiale Environnementale — Établissements Industriels France

> Projet R — Statistiques spatiales | L3 CMI Data Science, Université Paris Nanterre

Analyse géospatiale des établissements industriels français et de leurs impacts environnementaux : émissions, rejets et gestion des déchets.

## Contexte

Ce projet exploite les données du registre IREP (Inspection des Installations Classées) pour cartographier et analyser les établissements industriels en France, leurs émissions atmosphériques, rejets dans l'eau, et production de déchets.

## Structure

```
analyse-spatiale/
├── analysis/
│   └── analyse_spatiale.rmd          # Analyse complète (R Markdown)
├── data/
│   ├── etablissements.csv            # Liste des établissements industriels
│   ├── emissions.csv                 # Émissions atmosphériques
│   ├── rejets.csv                    # Rejets dans l'eau
│   ├── Prelevements.csv              # Prélèvements d'eau
│   ├── Prod_dechets_dangereux.csv
│   ├── Prod_dechets_non_dangereux.csv
│   ├── Trait_dechets_dangereux.csv
│   ├── Trait_dechets_non_dangereux.csv
│   ├── [à télécharger] maisons_geo.parquet   # ~367 Mo
│   └── [à télécharger] CLC12_FR_RGF.shp      # ~414 Mo
├── outputs/
│   ├── Rapport.pdf                   # Rapport d'analyse
│   └── presentation.pdf              # Présentation des résultats
└── README.md
```

## ⚠️ Données volumineuses non incluses

Deux fichiers dépassent la limite GitHub (100 Mo) et doivent être placés manuellement dans `data/` :

| Fichier | Taille | Source |
|---------|--------|--------|
| `maisons_geo.parquet` | ~367 Mo | [DVF+ — data.gouv.fr](https://www.data.gouv.fr/fr/datasets/demandes-de-valeurs-foncieres-geolocalisees/) |
| `CLC12_FR_RGF.shp` | ~414 Mo | [Corine Land Cover 2012 — Copernicus](https://land.copernicus.eu/pan-european/corine-land-cover/clc-2012) |

## Méthodologie

1. **Import & nettoyage** — consolidation de 8 sources CSV
2. **Géocodage** — localisation spatiale des établissements
3. **Jointures spatiales** — croisement avec les données territoriales (GADM)
4. **Cartographie** — visualisation thématique des émissions par région
5. **Modélisation** — analyse statistique des facteurs d'émissions

## Stack technique

| Outil | Usage |
|-------|-------|
| R / R Markdown | Langage & rapport |
| sf | Données géospatiales |
| tidyverse | Manipulation des données |
| ggplot2 | Visualisation |
| arrow | Lecture fichiers Parquet |
| geodata + rnaturalearth | Fonds de carte |
| stargazer | Tableaux statistiques |

## Auteur

**Marwane El Bachir** — [LinkedIn](https://www.linkedin.com/in/marwane-el-bachir-400b8a389/)  
L3 CMI Data Science — Université Paris Nanterre
