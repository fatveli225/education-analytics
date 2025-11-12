# Projet 1 — Analyse des données des systèmes éducatifs

Dans ce projet, nous avons collaboré avec une **StartUp de l’EdTech**, appelée *Academy*, spécialisée dans les formations en ligne pour un public de niveau lycée et université.  
Souhaitant **développer son activité à l’international**, elle cherche à identifier les pays où le niveau d’éducation est élevé afin d’y proposer ses formations.  

Pour l’aider dans cette démarche stratégique, nous avons **analysé les données des systèmes éducatifs issues de la Banque Mondiale**, afin de :
- comprendre les facteurs qui influencent le niveau d’éducation des pays,  
- prédire le niveau d’éducation d’un pays à partir de ces facteurs,  
- et recommander les zones géographiques à fort potentiel pour son expansion.

---

## 🏢 Contexte

### La StartUp
*Academy* est une jeune entreprise du secteur EdTech qui conçoit des contenus de formation en ligne pour les lycéens et les étudiants.  
Elle souhaite s’étendre à l’international et cibler les pays où la demande pour la formation numérique est forte et où le niveau d’éducation est élevé.

Afficher le logo de la StartUp à partir du fichier `academy-logo.png` :

![academy-logo](academy-logo.png)

---

## 📊 Jeu de données

Les données utilisées proviennent de la **Banque Mondiale** :  
[Education Statistics Dataset](https://datacatalog.worldbank.org/dataset/education-statistics)  

Elles sont regroupées dans des fichiers CSV accessibles dans le dossier `data/` du projet.  
Ces données couvrent divers indicateurs socio-économiques liés à l’éducation :  
- taux de scolarisation,  
- dépenses publiques en éducation,  
- taux d’alphabétisation,  
- PIB par habitant, etc.

---

## 🎯 Objectifs

### Objectif 1 : Identifier les facteurs clés influençant le niveau d’éducation
- Quels pays affichent les plus hauts et les plus faibles niveaux d’éducation ?  
- Quels indicateurs économiques ou sociaux expliquent ces écarts ?  
- Quelles variables sont les plus corrélées au niveau d’éducation ?

### Objectif 2 : Construire un modèle prédictif du niveau d’éducation
- Déterminer les variables les plus pertinentes pour la prédiction.  
- Tester différents modèles de régression et évaluer leur performance.  

### Objectif 3 : Identifier les pays à fort potentiel de développement pour la StartUp
- Quels pays présentent une forte demande potentielle pour la formation en ligne ?  
- Quelle évolution attendre de ce potentiel sur les prochaines années ?  
- Dans quels pays *Academy* devrait-elle investir en priorité ?

---

## 🧩 Méthodologie

Pour atteindre ces objectifs, la démarche analytique a suivi les étapes suivantes :
1. **Nettoyage des données** (traitement des valeurs manquantes, uniformisation des formats, etc.)
2. **Analyse exploratoire (EDA)** pour dégager les tendances et corrélations principales.
3. **Modélisation** afin de prédire le niveau d’éducation à partir de variables explicatives.
4. **Interprétation des résultats** et recommandations pour l’expansion internationale.
5. **Rédaction d’un rapport** et d’une **présentation synthétique** pour l’équipe dirigeante.

---

## 📚 Livrables

- `P1_01_notebook_nettoyage.ipynb` — Nettoyage et préparation des données  
- `P1_02_notebook_exploratoire.ipynb` — Analyse exploratoire et visualisations  
- (optionnel) `P1_03_modele_prediction.ipynb` — Modélisation et prédiction du niveau d’éducation  
- Rapport final (`rapport_academy.pdf`) et présentation PowerPoint (`presentation_academy.pptx`)

---

## ⚙️ Environnement de développement

Ce projet a été développé dans un environnement **Conda**.  
Pour installer et exécuter le projet localement :

```bash
conda env create -f environment.yml
conda activate projet1
jupyter notebook
