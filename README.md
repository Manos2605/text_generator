# Text Generator

Ce projet contient des notebooks pour expérimenter la génération de texte avec des chaînes de Markov et NLTK.

## Contenu du projet

- `article1.txt`, `article2.txt`, `article3.txt` : fichiers de textes sources utilisés comme corpus.
- `data.txt` : fichier de données additionnelles pour les tests ou la préparation de corpus.
- `Markov_NLTK.ipynb` : notebook principal utilisant NLTK pour créer un générateur de texte.
- `Markov_ordre1.ipynb` : génération de texte avec une chaîne de Markov d'ordre 1.
- `Markov_ordre2.ipynb` : génération de texte avec une chaîne de Markov d'ordre 2.
- `Markov_ordre3_condition.ipynb` : génération de texte avec une chaîne de Markov d'ordre 3 basée sur des conditions.
- `Markov_ordre3.ipynb` : génération de texte avec une chaîne de Markov d'ordre 3.

## Objectif

L'objectif est de comprendre et comparer différentes variantes de chaînes de Markov pour la génération de texte. Chaque notebook illustre une approche différente pour construire les états et produire du texte à partir d'un corpus.

## Utilisation

1. Ouvrir un notebook (`.ipynb`) dans Jupyter Notebook ou JupyterLab.
2. Exécuter les cellules dans l'ordre pour charger les données, construire le modèle et générer du texte.
3. Modifier les paramètres de génération ou le corpus pour expérimenter.

## Suggestions d'amélioration

- Ajouter des fonctions de prétraitement du texte (normalisation, suppression de la ponctuation, tokenisation).
- Tester des ordres plus élevés de chaînes de Markov.
- Ajouter une interface graphique simple ou un script Python exécutable.
- Comparer la qualité du texte généré selon le corpus utilisé.

## Licence

Aucune licence spécifiée.
