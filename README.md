# GGEXPLORER is a personal project - Originaly think to be used with student willing to discover Individual-Based Models and landscape ecology for conservation purposes (in french) 
# Analyse de la Biodiversité - Suivi des Animaux et Cartographie

## 📊 Description du Projet

Ce projet combine **des APIs de biodiversité** avec des **outils de visualisation R** pour créer une plateforme interactive d'analyse du déplacement et de la présence d'animaux. L'objectif est de fournir une interface dynamique permettant d'explorer les données écologiques et de mieux comprendre les mouvements de la faune sauvage.

## 🎯 Fonctionnalités Principales

### 1. **Connexion aux APIs de Biodiversité**
- Intégration avec des sources de données publiques sur la biodiversité
- Récupération de données en temps réel sur la présence et le suivi d'espèces
- Gestion des données géospatiales relatives aux animaux

### 2. **Visualisations avec ggplot2**
- Graphiques statistiques avancés pour l'analyse des déplacements
- Représentation des modèles de migration et de présence
- Visualisations exploratoires des données de biodiversité

### 3. **Application Interactive avec Shiny**
- Interface utilisateur réactive pour explorer les données
- Filtrage dynamique par espèce, localisation et période
- Visualisations interactives en temps réel
- Tableaux de bord complets pour l'analyse comparative

### 4. **Cartographie Spatiale**
- Cartes géographiques montrant la distribution des animaux
- Suivi des trajectoires et corridors écologiques
- Couches interactives et superposition de données

## 📁 Structure du Projet

```
.
├── README.md                 # Ce fichier
├── requirements.txt          # Dépendances Python
├── data/                     # Données d'exemple et sources de données
│   └── atlantis.csv         # Données de test
├── notebooks/               # Notebooks Jupyter d'exploration
│   ├── image-classifier.ipynb
│   ├── matplotlib.ipynb
│   └── population.ipynb
└── r/                       # Scripts et applications R (à développer)
    ├── app.R                # Application Shiny principale
    ├── modules/             # Modules Shiny réutilisables
    └── scripts/             # Scripts d'analyse
```

## 🛠️ Technologies Utilisées

| Technologie | Usage |
|-------------|-------|
| **R** | Langage principal d'analyse |
| **ggplot2** | Visualisations avancées |
| **Shiny** | Application web interactive |
| **leaflet** | Cartographie interactive |
| **Python/Jupyter** | Exploration et nettoyage des données |
| **APIs REST** | Accès aux données de biodiversité |

## 🚀 Démarrage Rapide

### Prérequis
- R 4.0+ avec les packages : `ggplot2`, `shiny`, `leaflet`, `dplyr`
- Python 3.8+ avec les dépendances du `requirements.txt`

### Installation

```bash
# Installer les dépendances Python
pip install -r requirements.txt

# Installer les packages R (dans R/RStudio)
install.packages(c("shiny", "ggplot2", "leaflet", "dplyr"))
```

### Lancer l'Application Shiny

```r
# Dans R/RStudio
setwd("./r")
shiny::runApp("app.R")
```

## 📊 Sources de Données

Le projet exploite plusieurs APIs de biodiversité :
- **GBIF** (Global Biodiversity Information Facility)
- **eBird** pour les données ornithologiques
- **Sentinelle** pour les données de suivi
- Données publiques de biodiversité locale

## 📝 Utilisation

1. **Exploration dans Jupyter** : Nettoyage et analyse exploratoire des données
2. **Visualisations statiques** : Graphiques ggplot2 pour les rapports
3. **Dashboard interactif** : Application Shiny pour l'exploration dynamique
4. **Cartographie** : Visualisation spatiale des déplacements et présences

## 🎨 Exemples de Visualisations

- Heatmaps des zones de concentration d'espèces
- Trajectoires temporelles des déplacements animaux
- Comparaisons multidimensionnelles de populations
- Cartes interactives avec filtrage en temps réel

## 📧 Support et Contribution

Pour des questions ou contributions, n'hésitez pas à ouvrir une issue ou une pull request.
