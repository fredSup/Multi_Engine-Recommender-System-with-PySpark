# 🚀 Lemat-Factor : Système de Recommandation Multi-Modèles

Ce projet implémente et compare plusieurs approches de recommandation basées sur les données Amazon, en utilisant **PySpark** sur Google Colab. L'objectif est de prédire les préférences des utilisateurs et de proposer des produits pertinents.

## 📊 Comparaison des Performances
Nous avons testé quatre approches pour évaluer la précision (RMSE) et la pertinence des recommandations.

| Modèle | RMSE | Type d'Approche |
| :--- | :--- | :--- |
| **Baseline** | 1.42 | Moyenne globale (Biais) |
| **ALS (Matrix Factorization)** | 2.59 | Apprentissage supervisé |
| **K-Means Clustering** | **1.13** | Apprentissage non-supervisé (Social) |
| **Item-Item Collaborative** | N/A | Similarité Cosinus (ADN Produit) |

---

## 🛠️ Méthodologie

### 1. Préparation des données (Spark)
- Nettoyage des données massives d'Amazon.
- Gestion de la "Sparsity" (matrice creuse).
- Sélection des 100 produits les plus populaires pour stabiliser les modèles.

### 2. Le Modèle Gagnant : Clustering K-Means
Le clustering a obtenu le meilleur score (**RMSE: 1.13**). 
- **Principe :** Regrouper les utilisateurs ayant des goûts similaires.
- **Résultat :** Une recommandation basée sur la "Sagesse de la Foule" au sein d'une tribu spécifique.

### 3. Approche Item-Item (Cosinus Similarity)
- Calcul de la ressemblance entre les produits eux-mêmes.
- Utilisation de la **Similarité Cosinus** pour trouver des produits complémentaires.
- Score de similarité moyen pour l'utilisateur test (Frédéric) : **0.02** (indique une découverte de niche).

## 💡 Conclusion
Le projet démontre qu'un système **Hybride** est idéal : 
- Le **Clustering** pour la précision et la confiance.
- L'**Item-Item** pour la découverte et la diversité du catalogue.

---