# 🏦 Prédiction d’Approbation de Crédit Bancaire & Déploiement Web

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![EILCO](https://img.shields.io/badge/EILCO-Calais-blue?style=for-the-badge)

## 📌 Présentation du Projet
Ce projet réalisé à l'**EILCO** vise à automatiser et sécuriser le processus décisionnel d'octroi de prêts bancaires. À partir de données clients historiques, l'objectif était de développer un modèle de classification supervisée capable de prédire si une demande de crédit doit être acceptée ou refusée, puis de rendre ce modèle accessible via une interface utilisateur.

---

## 🧪 Pipeline Data Science & Modélisation

Le projet suit un workflow complet de Data Science :
* **Préparation des données :** Nettoyage des valeurs manquantes, traitement des valeurs aberrantes et encodage des variables catégorielles (statut marital, historique de crédit, etc.).
* **Ingénierie des caractéristiques :** Normalisation et séparation du jeu de données en ensembles d'entraînement et de test (*Train/Test Split*).
* **Entraînement & Comparaison :** Implémentation et évaluation de trois algorithmes phares :
  * Régression Logistique
  * K-Nearest Neighbors (KNN)
  * Arbre de Décision (*Decision Tree*)

### 🏆 Performances
* Le modèle final a atteint une **précision globale (Accuracy) d'environ 85 %** sur les données de test, offrant un excellent équilibre entre la détection des profils à risque et l'approbation des clients fiables.
* Sauvegarde du modèle entraîné au format sérialisé **`.pkl`** (Pickle) pour son intégration en production.

---

## 🌐 Déploiement en Application Web

Pour rendre le modèle exploitable par des utilisateurs non techniques ou des agents de crédit, une application web interactive a été développée :
* **Backend :** Conçu avec le framework léger **Flask** sous l'environnement **PyCharm**.
* **Fonctionnement :** L'utilisateur saisit les informations du demandeur (revenus, montant du prêt, garanties, etc.) sur un formulaire web. L'application charge le fichier `modele.pkl`, effectue la prédiction en temps réel et renvoie instantanément la réponse ("Approuvé" ou "Refusé").

---

## 🛠️ Outils & Technologies Utilisés

* **Modélisation :** Python, Scikit-Learn, Pandas, NumPy
* **Déploiement Web :** Flask, HTML5 / CSS3 (Interface utilisateur)
* **IDE :** PyCharm / Jupyter Notebook

---

## 📂 Structure du Dépôt (Recommandée)
```text
├── app.py                    # Script principal de l'application Flask
├── template/                 # Pages HTML de l'interface web (formulaire et résultat)
├── static/                   # Fichiers CSS pour le design de la page
├── notebook_credit.ipynb     # Notebook contenant le nettoyage et la modélisation
├── decision_tree_model.pkl   # Modèle entraîné et sérialisé (Pickle)
└── README.md                 # Présentation du projet