# PROJETS-MACHINE-LEARNING-DATA-SCIENCE
Projet de Machine Learning : analyse de données énergétiques, préparation des données, Feature Engineering et modélisation prédictive (Régression, Random Forest, XGBoost, SVR), avec optimisation et interprétation des modèles (SHAP).
# P3 – Anticiper les besoins en consommation énergétique des bâtiments

## Présentation du projet

Projet réalisé dans le cadre du Master 2 Machine Learning Engineering chez OpenClassrooms.

L'objectif est d'analyser les données énergétiques des bâtiments non résidentiels de Seattle afin de développer des modèles de Machine Learning capables de prédire :

- La consommation totale d'énergie (`SiteEnergyUse(kBtu)`)
- L'intensité des émissions de CO₂ (`GHGEmissionsIntensity`)

L'étude s'appuie sur les données structurelles et énergétiques des bâtiments de 2016, avec une perspective d'analyse de leur évolution à l'horizon 2050.

## Méthodologie

Le projet suit plusieurs étapes :

### 1. Exploration et analyse des données (EDA)
- Exploration des variables et analyse descriptive
- Étude des distributions et des valeurs aberrantes
- Analyse des corrélations entre variables
- Visualisations statistiques

### 2. Nettoyage et préparation des données
- Détection et traitement des valeurs manquantes
- Suppression des valeurs nulles ou négatives sur les variables cibles
- Sélection des variables pertinentes
- Encodage des variables catégorielles

### 3. Feature Engineering
- Création de la variable `BuildingAge`
- Calcul des proportions des différentes sources d'énergie
- Regroupement de variables numériques (binning)
- Transformation logarithmique des variables cibles

### 4. Modélisation prédictive

Comparaison de plusieurs algorithmes de régression :

- Linear Regression
- Lasso et Ridge
- Random Forest
- Extra Trees
- XGBoost
- Support Vector Regression (SVR)

### 5. Évaluation et optimisation
- Séparation des données en ensembles d'entraînement et de test
- Évaluation avec R² et MSE
- Validation croisée
- Optimisation des hyperparamètres avec GridSearchCV
- Comparaison des performances des modèles

### 6. Interprétabilité des modèles
Utilisation de SHAP pour analyser la contribution des variables aux prédictions et identifier les facteurs influençant la consommation énergétique et les émissions de CO₂.

## Résultats

Les comparaisons réalisées dans les notebooks identifient XGBoost comme le modèle le plus performant parmi les modèles testés pour les deux objectifs de prédiction.

L'analyse SHAP met notamment en évidence l'importance du score ENERGY STAR dans la prédiction de la consommation énergétique.

## Organisation des fichiers

| Fichier | Description |
|---|---|
| `01_Exploratory_Data_Analysis.ipynb` | Exploration et analyse des données |
| `02_Data_Preparation_and_Feature_Engineering.ipynb` | Préparation des données et création de variables |
| `03_Predictive_Modeling_and_Evaluation.ipynb` | Modélisation, optimisation et évaluation |
| `04_Project_Presentation.pptx` | Présentation finale du projet |

## Technologies et bibliothèques

- **Langage :** Python
- **Manipulation des données :** Pandas, NumPy
- **Visualisation :** Matplotlib, Seaborn
- **Machine Learning :** Scikit-learn, XGBoost
- **Interprétabilité :** SHAP
- **Environnement :** Jupyter Notebook, Google Colab

## Compétences mobilisées

Data Analysis · Data Cleaning · Exploratory Data Analysis · Feature Engineering · Regression · Machine Learning · Model Evaluation · Hyperparameter Tuning · Cross-Validation · Model Interpretability

---

**Projet académique – Master 2 Machine Learning Engineering**  
**OpenClassrooms – 2024**
