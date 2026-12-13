# Gabarit d'analyse de données géospatiales

Ce dépôt fournit un point de départ pour un projet d'analyse en Python. Ses dépendances incluent notamment GeoPandas, pandas, NumPy, Shapely, pyproj et Matplotlib, ainsi que JupyterLab pour le travail interactif.

> **État du projet :** le dépôt ne contient actuellement ni jeu de données, ni notebook, ni script d'analyse. Les sections ci-dessous décrivent donc le contenu présent et les éléments à définir avant de pouvoir présenter des résultats.

## Question de recherche

La question à laquelle l'analyse doit répondre n'est pas encore spécifiée. Décrivez ici l'objectif, le contexte et les indicateurs qui permettront d'y répondre.

## Données

Aucun jeu de données n'est versionné dans le dépôt. Le fichier `.gitignore` exclut `data/raw/`, `data/processed/` et les fichiers `*.tif` : ces éléments restent donc locaux et ne sont pas inclus dans les versions Git.

Avant l'analyse, documentez les sources, la période couverte, le système de coordonnées, les formats, les traitements de préparation et les éventuelles restrictions d'utilisation des données.

## Méthode

Aucune méthode n'est encore implémentée. Les dépendances installées permettent notamment de manipuler des tableaux et données géographiques, de lire des formats géospatiaux, de réaliser des opérations spatiales, de produire des graphiques et de travailler dans des notebooks Jupyter.

Décrivez ici les étapes de traitement, les hypothèses, les paramètres et les critères de validation retenus une fois l'analyse développée.

## Résultats

Aucun résultat n'est disponible dans le dépôt. Ajoutez ici les résultats de l'analyse, accompagnés des tableaux, cartes ou graphiques pertinents, une fois les données et le code ajoutés.

## Limites

L'absence de données et de code d'analyse ne permet pas encore d'évaluer les résultats, leur reproductibilité ou leurs limites. La version de Python requise n'est pas non plus précisée dans le dépôt.

## Comment reproduire

Les dépendances sont épinglées dans `requirements.txt`. Avec Python et `pip` installés, créez un environnement virtuel et installez-les :

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Sous Windows, activez l'environnement avec `.venv\Scripts\activate` à la place de `source .venv/bin/activate`.

Le dépôt ne contient pas encore de notebook ni de commande d'analyse à exécuter. Ajoutez votre code et vos notebooks avant de présenter cette procédure comme une reproduction complète des résultats.

## Structure actuelle

```text
.
├── requirements.txt   # Dépendances Python épinglées
└── src/
    └── __init__.py    # Package Python, sans code d'analyse pour l'instant
```

La licence du projet est la licence MIT (voir [`LICENSE`](LICENSE)).
