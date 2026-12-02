<h1 align="center">Prédiction des prix des voitures par Machine Learning</h1>

<p align="center">
  <b>Projet de fin d'études · Licence en Sciences Mathématiques et Informatique</b><br>
  Faculté des Sciences Ben M'Sik · Université Hassan II de Casablanca · 2023-2024
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-337AB7" alt="XGBoost">
  <img src="https://img.shields.io/badge/LightGBM-02A676" alt="LightGBM">
  <img src="https://img.shields.io/badge/CatBoost-FFCC00?logoColor=black" alt="CatBoost">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## 📌 Résumé

Le prix d'une voiture dépend de nombreux facteurs : caractéristiques techniques, année de fabrication, kilométrage, mais aussi demande du marché. Cette complexité crée des écarts de prix importants entre vendeurs et acheteurs.

Ce projet développe un **modèle de Machine Learning** capable de prédire le prix d'une voiture à partir de ses caractéristiques. Six modèles de régression sont comparés, et le meilleur est déployé dans une **application web interactive (Streamlit)** destinée aux concessionnaires, aux acheteurs et aux analystes du marché.

## 🏆 Résultats clés

Meilleur modèle : **Random Forest Regressor**

| Indicateur | Résultat |
|---|---|
| **R² (test)** | **99,56 %** |
| **R² (entraînement)** | 99,86 % |
| **MAE (test)** | **103,77** |

## 📊 Dataset

- **Source :** Kaggle, [Car Price Prediction Challenge](https://www.kaggle.com/datasets/deepcontractor/car-price-prediction-challenge)
- **Taille :** 19 237 lignes · 18 colonnes (439 Ko) · types int, float, object
- **Variable cible :** `Price`
- **Variables :** Levy, Manufacturer, Model, Prod. year, Category, Leather interior, Fuel type, Engine volume, Mileage, Cylinders, Gear box type, Drive wheels, Doors, Wheel, Color, Airbags.

## 🔬 Méthodologie

1. **Exploration** et analyse du dataset (distribution des variables numériques et des prix).
2. **Nettoyage des données** :
   - suppression des **doublons** ;
   - traitement des **valeurs manquantes** par la méthode **KNN** (colonne `Levy`) ;
   - traitement des **valeurs aberrantes** par la méthode de l'**IQR**.
3. **Analyse de corrélation** (matrice de corrélation).
4. **Encodage** des variables catégorielles avec **Leave-One-Out (LOO)**.
5. **Sélection des variables** : *feature importance* et **SelectKBest**.
6. **Séparation** des données : 70 % entraînement, 30 % test.
7. **Standardisation** des données.
8. **Entraînement et évaluation** de six modèles (R² et MAE).
9. **Déploiement** du meilleur modèle dans une interface Streamlit.

## 📈 Comparaison des modèles

| Modèle | R² (train) | R² (test) | MAE (train) | MAE (test) |
|---|:---:|:---:|:---:|:---:|
| 🥇 **Random Forest** | 99,86 % | **99,56 %** | **50,76** | **103,77** |
| Decision Tree | 100 % | 99,39 % | 103,96 | n/d |
| LightGBM | 98,74 % | 98,43 % | 467,86 | 415,96 |
| CatBoost | 99,50 % | 98,42 % | 401,08 | 503,81 |
| XGBoost | 99,89 % | 98,26 % | 187,05 | 405,22 |
| Gradient Boosting | 97,35 % | 97,36 % | 1 051,87 | 1 080,41 |

**Lecture des résultats**
- Le **Random Forest** offre le meilleur compromis : scores R² élevés en entraînement et en test, et les erreurs MAE les plus faibles.
- Le **Decision Tree** atteint 100 % en entraînement, ce qui indique un risque de **surapprentissage**.
- **XGBoost** est un bon choix, avec des erreurs un peu plus élevées que le Random Forest.
- **LightGBM** et **Gradient Boosting** sont légèrement en retrait.

## 🖥️ Application web (Streamlit)

Le modèle Random Forest, sauvegardé avec **Pickle**, est utilisé par une interface Streamlit :
- l'utilisateur renseigne les **5 caractéristiques** retenues par **SelectKBest** ;
- un bouton **« Prédire le prix »** lance la prédiction ;
- le **prix prédit** s'affiche immédiatement.

L'interface a été testée sur plusieurs véhicules (Lexus, Hyundai, Ford).

## 📁 Contenu du dépôt

| Fichier | Description |
|---|---|
| `car_price_prediction.ipynb` | Notebook Jupyter : exploration, prétraitement, sélection des variables, entraînement et évaluation des modèles |
| `.gitignore` | Fichiers ignorés par Git |

## 🚀 Installation et exécution

```bash
git clone https://github.com/MERIEM9994/car-price-prediction-ml.git
cd car-price-prediction-ml
pip install numpy pandas scikit-learn xgboost lightgbm catboost category_encoders matplotlib streamlit jupyter
jupyter notebook
```

1. Télécharge le dataset depuis [Kaggle](https://www.kaggle.com/datasets/deepcontractor/car-price-prediction-challenge).
2. Ouvre le notebook et ajuste le chemin du fichier CSV si nécessaire.
3. Exécute les cellules dans l'ordre.

## 🛠️ Technologies

Python · Pandas · NumPy · scikit-learn · XGBoost · LightGBM · CatBoost · Streamlit · Pickle · Visual Studio Code · Jupyter Notebook

## 🔭 Perspectives

- Enrichir les données avec des informations de marché plus récentes (demande, tendances).
- Améliorer l'interface et étendre le nombre de caractéristiques saisissables.
- Tester d'autres techniques de réglage d'hyperparamètres et de validation croisée.

## 👩‍💻 Équipe et encadrement

**Réalisé par :** Meriem Mahfoud · Salma Benssimou · Chaimaa Chahmai
**Encadrante :** Pr. Benabbou Faouzia · **Coencadrante :** Pr. Bouaine Chaimaa
**Présenté le :** 13 juin 2024 · Faculté des Sciences Ben M'Sik

[![GitHub](https://img.shields.io/badge/GitHub-MERIEM9994-181717?logo=github)](https://github.com/MERIEM9994)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Meriem_Mahfoud-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/meriem-mahfoud-26609a327)
