# Prédiction du rendement agricole sous contraintes climatiques

Projet académique de Machine Learning réalisé dans le cadre du Master 1 Intelligence Artificielle et Applications (IIAA), année universitaire 2026–2027, à l'Institut International d'Ingénierie de l'Eau et de l'Environnement (2iE).

## 1. Présentation du projet

Ce projet vise à étudier et à prédire le rendement agricole à partir de variables climatiques, agricoles et géographiques. Il s'appuie sur des données historiques couvrant la période 1990–2013, avec des observations provenant de 101 pays et portant sur 10 cultures.

La variable cible est `value_hg_ha`, qui représente le rendement agricole en hectogrammes par hectare (hg/ha).

## 2. Objectifs

- Explorer et comprendre les données agricoles et climatiques ;
- nettoyer et préparer les données pour la modélisation ;
- construire des variables climatiques historiques et des variables dérivées ;
- comparer plusieurs approches de régression ;
- évaluer la capacité de généralisation avec des validations temporelle, géographique et aléatoire ;
- analyser les erreurs par culture et par pays ;
- étudier l'importance des variables et interpréter le modèle ;
- illustrer la sensibilité des prédictions à un scénario de hausse de température.

## 3. Données

Le notebook utilise le fichier `df_yield_merged.csv`.

Les principales colonnes sont :

| Variable | Description |
|---|---|
| `area` | Pays |
| `year` | Année |
| `average_rain_fall_mm_per_year` | Précipitations moyennes annuelles (mm) |
| `pesticides_tonnes` | Quantité de pesticides (tonnes) |
| `avg_temp` | Température moyenne |
| `item` | Culture agricole |
| `value_hg_ha` | Rendement agricole (hg/ha), variable cible |

Le fichier de données n'est pas inclus dans ce dépôt. Il doit être obtenu depuis la source de données du projet, puis chargé dans l'environnement d'exécution sous le nom exact `df_yield_merged.csv`. Ne pas déposer de données sous licence ou de grande taille sans vérifier les conditions de redistribution.

## 4. Méthodologie

1. Exploration descriptive et visualisation des données ;
2. contrôle de qualité, nettoyage et préparation ;
3. création de variables climatiques historiques (moyennes glissantes décalées) et d'interactions ;
4. préparation des variables numériques et catégorielles ;
5. entraînement et comparaison de modèles de régression ;
6. validations temporelle, géographique et aléatoire ;
7. évaluation finale sur la période 2009–2013 ;
8. analyse des erreurs, importance des variables et interprétabilité SHAP ;
9. simulation exploratoire d'un scénario de hausse de température de +1 °C.

## 5. Modèles étudiés

Le notebook présente notamment :

- Régression linéaire ;
- Ridge et Lasso ;
- Random Forest ;
- Gradient Boosting ;
- XGBoost ;
- réseau de neurones MLP avec embeddings pour les variables catégorielles.

## 6. Résultat final du modèle retenu

Le Random Forest optimisé, entraîné sur les années 1990–2008 puis évalué sur les années 2009–2013, obtient les résultats suivants dans l'exécution conservée du notebook :

| Métrique | Résultat |
|---|---:|
| MAE | 11 439,01 hg/ha |
| RMSE | 23 408,40 hg/ha |
| R² | 0,9390 |

Ces résultats correspondent à l'évaluation temporelle finale enregistrée dans le notebook. Les performances obtenues avec une séparation aléatoire ou géographique répondent à des protocoles différents et ne doivent pas être confondues avec ce test final.

## 7. Organisation du dépôt

```text
Prediction-Rendement-Agricole/
├── README.md
├── requirements.txt
├── notebook/
│   └── Projet_ML_Prediction_Rendement_Agricole.ipynb
├── rapport/
│   └── Rapport_Projet_Prediction_Rendement_Agricole_IIAA.pdf
└── presentation/
    └── Presentation_Projet_Prediction_Rendement_Agricole_15min.pptx
```

## 8. Exécution du notebook avec Google Colab

1. Ouvrir le notebook depuis le dossier `notebook/` dans GitHub, puis sélectionner **Open in Colab** si le bouton est disponible, ou importer le fichier `.ipynb` dans Google Colab.
2. Ajouter le fichier `df_yield_merged.csv` dans la session Colab via le panneau **Fichiers → Importer**.
3. Vérifier que le fichier se trouve bien à `/content/df_yield_merged.csv`.
4. Installer au besoin les dépendances listées dans `requirements.txt`.
5. Exécuter les cellules dans l'ordre.

Exemple de vérification du fichier dans Colab :

```python
import os
assert os.path.exists('/content/df_yield_merged.csv'), \
    "Veuillez importer df_yield_merged.csv dans la session Colab."
```

**Important :** le notebook contient des sorties d'exécution conservées, mais une nouvelle session Colab ne conserve pas les variables en mémoire. Il faut donc recharger le jeu de données et exécuter les cellules nécessaires dans l'ordre pour reproduire les résultats.

## 9. Limites

Les données sont agrégées à l'échelle pays–année et ne décrivent pas toutes les différences locales entre parcelles. Des facteurs tels que les sols, l'irrigation, les variétés cultivées, les pratiques agricoles et les événements extrêmes ne sont pas tous représentés. La simulation climatique est une analyse de sensibilité exploratoire et ne constitue pas une estimation causale de l'effet du changement climatique.

## 10. Livrables

- Notebook Jupyter : démarche, visualisations, modélisations et interprétations ;
- rapport technique PDF ;
- présentation du projet.

---

**Cadre académique :** Master 1 IIAA – 2iE  
**Thème :** Prédiction du rendement agricole sous contraintes climatiques
