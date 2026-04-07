# Analyse-des-Sentiments-des-valuations-MOOC-sur-Coursera-avec-PySpark# Analyse des Sentiments des Évaluations MOOC sur Coursera avec PySpark

**Projet de Fin d'Études - Master Big Data & Intelligence Artificielle**

**Analyse de sentiment distribuée à grande échelle sur plus de 107 000 reviews Coursera**

---

## 📋 Présentation du Projet

Ce projet vise à **développer un système complet et scalable d'analyse des sentiments** des évaluations des cours en ligne (MOOC) publiés sur la plateforme **Coursera**, en utilisant **PySpark** pour le traitement distribué des Big Data.

Le système classe automatiquement chaque avis en trois polarités (**Positif / Neutre / Négatif**) tout en gérant le **déséquilibre sévère des classes** (plus de 90 % des avis sont positifs) grâce à la technique des **Class Weights**.

---

## 🎯 Objectifs du Projet

### Objectif Général
Développer un système automatique d’analyse des sentiments des reviews MOOC sur Coursera à l’aide de PySpark MLlib.

### Objectifs Spécifiques
- Construire une **pipeline NLP distribuée** complète
- Gérer le déséquilibre des classes via **Class Weights**
- Comparer trois modèles : Logistic Regression, Naive Bayes, Random Forest
- Déployer une interface de prédiction en temps réel (Streamlit)
- Fournir un dashboard interactif de visualisation (Power BI)

**Bénéfices pour Coursera** : Réduction du taux d’abandon (churn rate) + système de recommandation intelligent.

---

## 📊 Jeu de Données

- **Source** : Dataset public Coursera (`reviews.csv`)
- **Volume** : **107 018 évaluations**
- **Colonnes** : `Id`, `Review` (texte), `Label` (1★ à 5★)
- **Répartition originale** (très déséquilibrée) :
  - 5★ : 73,97 %
  - 4★ : 16,87 %
  - 3★ : 4,74 %
  - 2★ : 2,10 %
  - 1★ : 2,31 %
- **Transformation appliquée** :
  - 1-2 ★ → **Négatif**
  - 3 ★ → **Neutre**
  - 4-5 ★ → **Positif**

---

## 🛠️ Technologies Utilisées

- **Apache Spark** & **PySpark** (traitement distribué)
- **PySpark MLlib** (pipeline NLP + modèles de classification)
- **Tokenization, StopWordsRemover, NGram, HashingTF + IDF**
- **Class Weights** pour gérer l’imbalance
- **Streamlit** (interface prédictive en temps réel)
- **Power BI** (dashboards et visualisations)
- **Python 3.12**

---

## 🔄 Pipeline de Traitement

1. Lecture des données avec Spark DataFrame
2. **Prétraitement NLP distribué** :
   - Tokenization
   - Suppression des StopWords
   - Génération des N-grams (bi-gram + tri-gram)
   - Vectorisation TF-IDF
   - VectorAssembler
3. Gestion du déséquilibre → **Class Weights**
4. Split 80/20 + CrossValidator
5. Entraînement des modèles
6. Sauvegarde des modèles (dossier `mooc_models/`)

---

## 📈 Résultats

**Meilleur modèle** : **Random Forest** (avec Class Weights)

**Performances obtenues** (à compléter avec vos métriques finales du notebook) :
- Accuracy :
- F1-score (macro) : 
- Cross-validation (k=5) : 

Les modèles entraînés sont sauvegardés dans le dossier `mooc_models/` (Logistic Regression, Naive Bayes, Random Forest + Vectorizer).

---

## 🚀 Fonctionnalités du Projet

- Pipeline NLP complète et scalable sur Big Data
- Gestion intelligente du déséquilibre des classes
- Interface Streamlit pour tester un nouvel avis en temps réel
- Dashboard Power BI pour suivre les tendances des sentiments par cours
- Code reproductible et bien documenté

---

## 📁 Structure du Projet
├── reviews.csv                          # Dataset brut (107 018 lignes)
├── Project (1).ipynb                    # Notebook principal (PySpark)
├── mooc_models/                         # Modèles sauvegardés
│   ├── NB_Model/
│   ├── RF_Model/
│   ├── LR_Model/
│   └── vectorizer/
├── mooc_models.zip                      # Archive compressée des modèles
├── Analyse des Sentiments des Évaluations MOOC.pptx   # Présentation
├── README.md
└── requirements.txt
## 👥 Auteurs

- **Bousebsi Chahrazed**
- **djemili dounia**

**Projet réalisé dans le cadre du Master1 SDIA– Année universitaire 2025-2026**

---

## 📄 Références Bibliographiques

- Liu, B. (2012). *Sentiment Analysis and Opinion Mining*. Morgan & Claypool.
- Dalipi, F. et al. (2021). Sentiment Analysis of Students’ Feedback in MOOCs. *PMC*.
- Bhoi, D. et al. (2022). Education Data Mining, Visualization and Sentiment Analysis. *Journal of Engineering Education Transformations*.
- Sohel, A. et al. (2024). Sentiment Analysis Based on Online Course Feedback. *IEEE*.
- Banu, J. S. et al. (2024). Empowering Sentiment Analysis of Coursera Course Reviews. *Journal of Theoretical and Applied Information Technology*.

---

**⭐ Si ce projet vous a plu, n’hésitez pas à mettre une étoile !**

**Contact** : chahrazed.bousebsi@univ-constantine2.dz
douniadadi867@gmail.com

**Licence** : MIT

---
