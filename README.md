#  Modélisation prédictive du risque de diabète de type 2 avec apprentissage automatique

##  Description
Ce projet a pour objectif de développer un modèle prédictif capable d’estimer la probabilité pour un patient de développer un diabète de type 2, à partir de données cliniques et biométriques.  
L’étude utilise le jeu de données **Pima Indians Diabetes Database** et applique des techniques de **machine learning** afin d’optimiser la précision du diagnostic précoce.

## 🎯 Objectifs du projet
- Construire et évaluer différents modèles de classification supervisée  
- Identifier les variables les plus influentes dans le risque de diabète  
- Comparer les performances de plusieurs algorithmes (Régression Logistique, Random Forest, SVM, etc.)  
- Fournir un pipeline reproductible pour l’analyse et la prédiction

## 📊 Jeu de données
- **Source** : [Pima Indians Diabetes Dataset - Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)  
- **Taille** : 768 observations  
- **Variables** :  
  - `Pregnancies` : nombre de grossesses  
  - `Glucose` : taux de glucose plasmatique  
  - `BloodPressure` : pression artérielle  
  - `SkinThickness` : épaisseur du pli cutané tricipital  
  - `Insulin` : taux d’insuline  
  - `BMI` : indice de masse corporelle  
  - `DiabetesPedigreeFunction` : fonction héréditaire du diabète  
  - `Age` : âge du patient  
  - `Outcome` : présence (1) ou absence (0) du diabète

##  Méthodologie
1. **Prétraitement des données**  
   - Gestion des valeurs manquantes et aberrantes  
   - Normalisation et standardisation  
   - Séparation des données en *train* et *test*  

2. **Modélisation**  
   - Algorithmes testés :  
     - Régression Logistique  
     - Random Forest  
     - Support Vector Machine (SVM)  
     - Gradient Boosting  
   - Validation croisée  
   - Optimisation des hyperparamètres (GridSearchCV)  

3. **Évaluation**  
   - Matrice de confusion  
   - Accuracy, Précision, Recall, F1-score  
   - Courbe ROC et AUC  

##  Résultats

##  Conclusion
- Un dépistage précoce du diabète de type 2 peut être amélioré grâce à l’apprentissage automatique.  
- Les modèles peuvent être intégrés dans un système d’aide à la décision médicale.  
- Perspectives : élargir l’étude à des jeux de données plus variés et utiliser des techniques de deep learning.

## Technologies utilisées
| Domaine | Outils |
|---------|--------|
| **Langages** | Python |
| **Bibliothèques ML** | scikit-learn, xgboost |
| **Data Viz** | Matplotlib, Seaborn |
| **Gestion des données** | Pandas, NumPy |
| **Environnement** | Jupyter Notebook |
