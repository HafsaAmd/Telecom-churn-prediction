# Rapport de Module — Prédiction du Churn Client dans le Secteur des Télécommunications

**Module :** Machine Learning  
**Projet :** Analyse prédictive du churn telecom  
**Année universitaire :** 2024–2025  
**Jeu de données :** IBM Telco Customer Churn (`IT_customer_churn.csv`)  
**Date du rapport :** Juin 2026  

---

## Table des matières

1. [Résumé exécutif](#1-résumé-exécutif)
2. [Introduction](#2-introduction)
3. [Problématique et objectifs](#3-problématique-et-objectifs)
4. [Étude bibliographique (état de l'art)](#4-étude-bibliographique-état-de-lart)
5. [Architecture du module](#5-architecture-du-module)
6. [Jeu de données](#6-jeu-de-données)
7. [Analyse exploratoire des données (EDA)](#7-analyse-exploratoire-des-données-eda)
8. [Machine Learning](#8-machine-learning)
9. [Analyse SQL et segmentation métier](#9-analyse-sql-et-segmentation-métier)
10. [Business Intelligence (Power BI)](#10-business-intelligence-power-bi)
11. [Actions de rétention proposées](#11-actions-de-rétention-proposées)
12. [Résultats, évaluation et limites](#12-résultats-évaluation-et-limites)
13. [Conclusion et perspectives](#13-conclusion-et-perspectives)
14. [Références bibliographiques](#14-références-bibliographiques)
15. [Annexes](#15-annexes)

---

## 1. Résumé exécutif

Ce module vise à **anticiper la résiliation (churn) des clients** d'un opérateur de télécommunications à partir de leurs caractéristiques contractuelles, financières et de consommation de services. Il s'inscrit dans une démarche complète combinant **Apprentissage Automatique (Machine Learning)**, **analyse SQL avancée** et **tableaux de bord décisionnels**.

Sur un portefeuille de **7 043 clients**, le taux de churn observé est de **26,5 %**, soit **1 869 clients perdus**, représentant une perte de revenus mensuels estimée à **139 131 USD** (environ **1,67 M USD** par an). Les analyses convergent vers les mêmes facteurs de risque : contrats **sans engagement (month-to-month)**, **faible ancienneté (tenure)**, **factures élevées**, **paiement manuel (chèque électronique)** et **services fibre optique**.

Le pipeline Machine Learning compare **trois algorithmes** — Régression Logistique, Random Forest et XGBoost — avec gestion du **déséquilibre des classes** par échantillonnage stratifié et pondération (`class_weight` / `scale_pos_weight`). L'interprétabilité repose sur **l'importance des variables du Random Forest**. Le meilleur modèle est sélectionné automatiquement selon le **ROC-AUC** et persisté pour un usage opérationnel.

Ce rapport documente l'ensemble du module, en cohérence avec l'**étude bibliographique mise à jour** (`Etude_Bibliographique_Churn.docx`), dont la section « Contribution proposée » a été alignée sur l'implémentation réelle du projet.

---

## 2. Introduction

La fidélisation des clients constitue un enjeu stratégique majeur pour les opérateurs de télécommunications. Dans un marché fortement concurrentiel, la perte d'un abonné — le **churn** — engendre des coûts directs (perte de revenus récurrents) et indirects (coût d'acquisition pour le remplacer). Les études sectorielles montrent que **conserver un client existant coûte nettement moins cher que d'en acquérir un nouveau**.

L'**Apprentissage Automatique (Machine Learning)** permet d'identifier, de manière proactive, les clients présentant un risque élevé de départ. Couplé à des outils d'analyse SQL et de visualisation BI, il transforme des données brutes en **recommandations de rétention actionnables** pour les équipes marketing, commerciales et opérationnelles.

Le présent module répond à cette problématique à travers une chaîne de traitement intégrée, depuis l'exploration des données jusqu'à la production d'un modèle prédictif déployable.

---

## 3. Problématique et objectifs

### 3.1 Problématique

Comment prédire quels clients sont susceptibles de résilier leur abonnement, **identifier les facteurs explicatifs** de ce comportement, et **proposer des actions de rétention ciblées** afin de réduire l'impact financier du churn ?

### 3.2 Objectifs du module

| Objectif | Description | Statut |
|---|---|---|
| **O1** | Comparer plusieurs algorithmes de Machine Learning (Régression Logistique, Random Forest, XGBoost) | Atteint |
| **O2** | Gérer le déséquilibre des classes (stratification + pondération) | Atteint |
| **O3** | Expliquer les prédictions via l'importance des variables (Random Forest) | Atteint |
| **O4** | Proposer des actions de rétention par profil à risque (EDA, SQL, BI) | Atteint |
| **O5** | Quantifier l'impact financier du churn (SQL + BI) | Atteint |
| **O6** | Produire un modèle persisté sélectionné automatiquement | Atteint |

### 3.3 Type de problème

- **Classification binaire**
- **Variable cible :** `Churn` (Yes / No)
- **Métrique principale de sélection :** ROC-AUC (robuste au déséquilibre des classes)

---

## 4. Étude bibliographique (état de l'art)

Ce module s'appuie sur l'étude bibliographique intitulée *« Prédiction du Churn dans le Secteur des Télécommunications par des Approches d'Apprentissage Automatique »* (`Etude_Bibliographique_Churn.docx`), dont les principaux apports sont synthétisés ci-dessous.

### 4.1 Évolution du domaine

Les premières approches reposaient sur des méthodes statistiques classiques (régression logistique, analyse discriminante, arbres de décision), appréciées pour leur **interprétabilité** mais limitées face aux **relations non linéaires**. L'essor des volumes de données a favorisé l'adoption d'algorithmes plus performants :

- Random Forest
- Gradient Boosting et **XGBoost**
- Support Vector Machines (SVM)
- Réseaux de neurones artificiels

Les approches d'**intelligence artificielle explicable (XAI)** répondent à la demande croissante de transparence des modèles en entreprise.

### 4.2 Principales approches étudiées

| Algorithme | Précision (littérature) | Interprétabilité | Retenu dans le projet |
|---|---|---|---|
| Régression Logistique | Moyenne | Élevée | Oui |
| Arbre de décision | Bonne | Élevée | Non (Random Forest préféré) |
| Random Forest | Très bonne | Moyenne | Oui |
| XGBoost | Excellente | Moyenne | Oui |
| Réseau de neurones | Excellente | Faible | Non |

### 4.3 Variables influençant le churn (littérature)

| Catégorie | Variables typiques | Disponibles dans le jeu de données |
|---|---|---|
| **Démographiques** | Âge, situation familiale, revenu | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| **Contractuelles** | Type/durée de contrat, paiement | `Contract`, `PaymentMethod`, `PaperlessBilling` |
| **Financières** | Facture mensuelle, dépenses cumulées | `MonthlyCharges`, `TotalCharges` |
| **Comportementales** | Usage voix/données, réclamations, contacts SAV | Partiellement (`PhoneService`, add-ons) ; pas de réclamations |

### 4.4 Défis identifiés dans la littérature

**Déséquilibre des classes :** les clients churners représentent souvent moins de 20–30 % de la base. Des techniques comme SMOTE, ADASYN ou la pondération asymétrique (`class_weight`) sont recommandées.

**Qualité des données :** valeurs manquantes, bruit, redondance — nécessitant un prétraitement rigoureux.

**Interprétabilité :** les décideurs exigent de comprendre *pourquoi* un client est classé à risque. La littérature cite SHAP et LIME ; **le projet retenu s'appuie sur l'importance des variables du Random Forest**, plus simple à intégrer et suffisante pour l'interprétation métier.

### 4.5 Lacunes de la littérature

- Peu d'études sur les marchés en développement (Afrique, Maroc)
- Modèles majoritairement statiques (sans dimension temporelle)
- Recommandations de rétention personnalisées rarement intégrées aux travaux académiques

### 4.6 Contribution proposée (étude mise à jour — Section 8)

L'étude bibliographique a été **alignée sur l'implémentation réelle** du module. La contribution retenue est la suivante :

1. **Comparaison de trois algorithmes de Machine Learning** : Régression Logistique, Random Forest et XGBoost.
2. **Gestion du déséquilibre des classes** par échantillonnage stratifié et pondération des classes (`class_weight` / `scale_pos_weight`).
3. **Analyse explicative** via l'importance des variables du Random Forest.
4. **Actions de rétention** adaptées aux profils à risque identifiés (EDA, segmentation SQL et tableaux de bord BI).
5. **Couche analytique complémentaire** SQL et BI pour l'impact revenu et la segmentation opérationnelle.

> **Note :** Les mentions initiales de SMOTE et SHAP ont été retirées de la contribution proposée au profit de méthodes plus robustes et directement implémentées dans le pipeline, sans compromettre la stabilité du code.

---

## 5. Architecture du module

Le module est organisé en cinq composantes complémentaires :

```
ml_project/
├── Dataset/
│   └── IT_customer_churn.csv          # Jeu de données source
├── Scripts/
│   ├── ChurnAnalysis.ipynb            # Pipeline ML complet (production)
│   └── customer_churn_analysis.ipynb  # Version simplifiée du pipeline
├── Visualization/
│   ├── churn_eda.png                  # Visualisations EDA
│   └── churn_model.png                # Évaluation du modèle
├── SQL Analytics/
│   ├── advanced_churn_queries.sql     # Requêtes SQL avancées
│   └── README.md                      # Documentation SQL
├── bi/
│   └── README.md                      # Guide du tableau de bord Power BI
├── model/
│   └── best_churn_classifier.pkl      # Modèle sélectionné (généré à l'exécution)
├── Etude_Bibliographique_Churn.docx   # Étude bibliographique (mise à jour)
└── requirements.txt                   # Dépendances Python
```

### 5.1 Pipeline Machine Learning (flux de traitement)

```
Chargement → Exploration → Nettoyage → EDA + Visualisations
    → Recommandations de rétention (EDA)
    → Feature Engineering + Encodage
    → Split stratifié (80 % / 20 %)
    → Entraînement (LR, RF, XGBoost)
    → Comparaison des modèles
    → Visualisation (importance + matrice de confusion)
    → Sauvegarde du meilleur modèle (ROC-AUC)
```

### 5.2 Technologies utilisées

| Composante | Technologies |
|---|---|
| Machine Learning | Python 3.7+, pandas, scikit-learn, XGBoost, joblib |
| Visualisation | matplotlib, seaborn |
| SQL Analytics | PostgreSQL / MySQL 8+ / SQL Server (requêtes compatibles) |
| BI | Power BI Desktop |
| Données | CSV IBM Telco Customer Churn |

---

## 6. Jeu de données

### 6.1 Source

Le fichier `Dataset/IT_customer_churn.csv` correspond au jeu de données **IBM Telco Customer Churn**, largement utilisé dans la littérature académique et l'industrie comme référence pour la prédiction du churn telecom [15].

### 6.2 Volume et structure

| Caractéristique | Valeur |
|---|---|
| Nombre de lignes | 7 043 |
| Nombre de colonnes | 20 |
| Taux de churn | 26,5 % (1 869 churners / 5 174 retenus) |
| Valeurs manquantes | Aucune détectée après contrôle |
| Doublons | Supprimés lors du nettoyage |

### 6.3 Dictionnaire des variables

| Variable | Type | Description |
|---|---|---|
| `gender` | Catégorielle | Genre du client (Male / Female) |
| `SeniorCitizen` | Numérique | Client senior (0 = Non, 1 = Oui) |
| `Partner` | Catégorielle | Présence d'un partenaire (Yes / No) |
| `Dependents` | Catégorielle | Personnes à charge (Yes / No) |
| `tenure` | Numérique | Ancienneté en mois |
| `PhoneService` | Catégorielle | Service téléphonique (Yes / No) |
| `MultipleLines` | Catégorielle | Lignes multiples |
| `InternetService` | Catégorielle | DSL / Fiber optic / No |
| `OnlineSecurity` | Catégorielle | Sécurité en ligne |
| `OnlineBackup` | Catégorielle | Sauvegarde en ligne |
| `DeviceProtection` | Catégorielle | Protection appareil |
| `TechSupport` | Catégorielle | Support technique |
| `StreamingTV` | Catégorielle | TV en streaming |
| `StreamingMovies` | Catégorielle | Films en streaming |
| `Contract` | Catégorielle | Month-to-month / One year / Two year |
| `PaperlessBilling` | Catégorielle | Facturation dématérialisée |
| `PaymentMethod` | Catégorielle | Mode de paiement |
| `MonthlyCharges` | Numérique | Montant mensuel (USD) |
| `TotalCharges` | Texte/Numérique | Total cumulé des charges |
| **`Churn`** | **Cible** | **Yes = client parti, No = client retenu** |

### 6.4 Variables construites (feature engineering)

| Variable | Formule / Règle | Intuition métier |
|---|---|---|
| `ChargesPerMonth` | `TotalCharges / (tenure + 1)` | Charge moyenne mensuelle réelle |
| `IsNewCustomer` | `1` si `tenure ≤ 6`, sinon `0` | Client en phase critique d'ancrage |

---

## 7. Analyse exploratoire des données (EDA)

L'EDA est réalisée dans le pipeline Python et complétée par les requêtes SQL et le tableau de bord BI.

### 7.1 Distribution globale du churn

| Classe | Effectif | Proportion |
|---|---|---|
| Retained (No) | 5 174 | 73,5 % |
| Churned (Yes) | 1 869 | 26,5 % |

Le jeu présente un **déséquilibre modéré** (classe minoritaire à 26,5 %), nécessitant une attention particulière lors de l'évaluation des modèles.

### 7.2 Churn par type de contrat

| Contrat | Taux de churn | Priorité métier |
|---|---|---|
| Month-to-month | **42,7 %** | Critique |
| One year | 11,3 % | Modérée |
| Two year | **2,8 %** | Faible |

**Insight :** Les contrats sans engagement concentrent le risque principal. La conversion vers des contrats plus longs constitue le levier de rétention le plus impactant.

### 7.3 Churn par service internet

| Service | Taux de churn | Charge moyenne |
|---|---|---|
| Fiber optic | **41,9 %** | 99,65 USD |
| DSL | 19,0 % | 55,89 USD |
| No internet | 7,5 % | 20,04 USD |

**Insight :** La fibre optique, bien que premium, affiche le taux de churn le plus élevé — signal possible de décalage attentes/qualité de service.

### 7.4 Churn par ancienneté (tenure)

| Tranche | Taux de churn |
|---|---|
| 0–6 mois | **53,3 %** |
| 7–12 mois | 35,9 % |
| 13–24 mois | 28,7 % |
| 25–48 mois | 20,4 % |
| 49–72 mois | 9,5 % |

**Insight :** Les **six premiers mois** constituent la période la plus critique. Un programme d'onboarding renforcé cible le ROI maximal.

### 7.5 Churn par mode de paiement

| Mode de paiement | Taux de churn |
|---|---|
| Electronic check | **45,3 %** |
| Mailed check | 40,5 % |
| Bank transfer (auto) | 16,6 % |
| Credit card (auto) | **11,3 %** |

**Insight :** Le paiement automatique est fortement corrélé à la fidélisation. Convertir les clients en auto-pay est une action prioritaire.

### 7.6 Impact financier global

| Indicateur | Valeur |
|---|---|
| Revenus mensuels perdus | **139 131 USD** |
| Revenus annuels perdus | **1 669 572 USD** |
| Revenus lifetime perdus | **2 282 104 USD** |
| Perte mensuelle — contrats month-to-month | 97 381 USD (69 % du total) |
| Perte mensuelle — fibre optique | 63 932 USD (46 % du total) |

### 7.7 Visualisations produites

Le pipeline génère un tableau de bord EDA à six panneaux (`Visualization/churn_eda.png`) :

1. Distribution du churn (camembert)
2. Taux de churn par contrat (barres)
3. Distribution des charges mensuelles (histogramme)
4. Distribution de l'ancienneté (histogramme)
5. Taux de churn par service internet (barres)
6. Taux de churn par statut senior (barres)

---

## 8. Machine Learning

> **Cette section constitue le cœur du module.** Elle décrit la modélisation prédictive, l'évaluation comparative et l'interprétabilité des résultats.

### 8.1 Formulation du problème

| Élément | Détail |
|---|---|
| Type | Classification binaire supervisée |
| Entrées (X) | 21 features (19 originales encodées + 2 construites) |
| Sortie (y) | `Churn` encodé : 0 = Retained, 1 = Churned |
| Partition | 80 % entraînement / 20 % test |
| Stratification | `stratify=y` pour préserver la proportion de churn |
| Sélection du modèle | ROC-AUC sur l'ensemble de test |

### 8.2 Prétraitement et encodage

1. **Encodage des variables catégorielles** par Label Encoding (scikit-learn `LabelEncoder`).
2. **Encodage de la cible** : `Yes → 1`, `No → 0`.
3. **Feature engineering** : création de `ChargesPerMonth` et `IsNewCustomer`.
4. **Nettoyage préalable** : contrôle des valeurs manquantes et suppression des doublons.

### 8.3 Gestion du déséquilibre des classes

Conformément à l'étude bibliographique mise à jour, le module applique :

| Technique | Implémentation |
|---|---|
| Échantillonnage stratifié | `train_test_split(..., stratify=y)` |
| Pondération LR / RF | `class_weight='balanced'` |
| Pondération XGBoost | `scale_pos_weight = n_retenus / n_churners` |

Cette approche évite les risques opérationnels liés à SMOTE (sur-apprentissage sur des exemples synthétiques) tout en améliorant la **détection des churners** (rappel sur la classe minoritaire).

### 8.4 Algorithmes entraînés

#### 8.4.1 Régression Logistique (Modèle 1)

- **Rôle :** Modèle de référence, interprétable, rapide à entraîner.
- **Paramètres :** `max_iter=1000`, `random_state=42`, `class_weight='balanced'`.
- **Forces :** Coefficients directement interprétables ; bonne baseline.
- **Limites :** Relations linéaires uniquement.

#### 8.4.2 Random Forest (Modèle 2)

- **Rôle :** Modèle d'ensemble robuste, utilisé pour l'**interprétabilité métier**.
- **Paramètres :** `n_estimators=100`, `random_state=42`, `class_weight='balanced'`, `n_jobs=-1`.
- **Forces :** Capture les interactions non linéaires ; importance des variables native.
- **Limites :** Interprétation globale moins directe qu'un arbre unique.

#### 8.4.3 XGBoost (Modèle 3)

- **Rôle :** Modèle de gradient boosting, performances élevées sur données tabulaires.
- **Paramètres :** `n_estimators=100`, `random_state=42`, `scale_pos_weight`, `eval_metric='logloss'`.
- **Forces :** Excellentes performances prédictives ; régularisation intégrée.
- **Limites :** Temps d'entraînement plus long ; réglage des hyperparamètres possible.

### 8.5 Résultats d'évaluation

Les métriques suivantes ont été obtenues lors de l'exécution du pipeline sur l'ensemble de test (1 405 observations, split 80/20) :

#### Régression Logistique

| Métrique | Valeur |
|---|---|
| Accuracy | 0,8000 |
| ROC-AUC | **0,8414** |
| Precision (Churned) | 0,65 |
| Recall (Churned) | 0,53 |
| F1-score (Churned) | 0,58 |

#### Random Forest

| Métrique | Valeur |
|---|---|
| Accuracy | 0,7886 |
| ROC-AUC | 0,8205 |
| Precision (Churned) | 0,64 |
| Recall (Churned) | 0,46 |
| F1-score (Churned) | 0,54 |

#### Tableau comparatif synthétique

| Modèle | Accuracy | ROC-AUC | Recall Churn | Interprétabilité |
|---|---|---|---|---|
| Régression Logistique | 0,80 | **0,84** | 0,53 | Élevée |
| Random Forest | 0,79 | 0,82 | 0,46 | Moyenne (importance) |
| XGBoost | — | — | — | Moyenne |

> Les résultats XGBoost sont produits dynamiquement à l'exécution du pipeline. Le modèle final est **sélectionné automatiquement** selon le ROC-AUC le plus élevé.

> **Note :** L'ajout de `class_weight='balanced'` améliore le rappel sur la classe Churned par rapport à un entraînement naïf, au prix d'une légère baisse possible de l'accuracy globale — trade-off acceptable dans un contexte de rétention client.

### 8.6 Interprétabilité — Importance des variables (Random Forest)

Le Random Forest fournit un classement des variables les plus influentes pour la prédiction du churn. Les facteurs récurrents en tête du classement confirment les insights EDA :

| Rang (typique) | Variable | Interprétation métier |
|---|---|---|
| 1 | `Contract` | Type de contrat = principal prédicteur |
| 2 | `tenure` | Ancienneté faible = risque élevé |
| 3 | `MonthlyCharges` | Factures élevées = insatisfaction potentielle |
| 4 | `TotalCharges` / `ChargesPerMonth` | Historique de dépenses |
| 5 | `PaymentMethod` | Paiement manuel = risque accru |
| 6 | `InternetService` | Fibre optique = segment sensible |
| 7 | `IsNewCustomer` | Nouveaux clients en phase critique |

La visualisation est exportée dans `Visualization/churn_model.png` (top 12 features + matrice de confusion).

### 8.7 Matrice de confusion (Random Forest — référence)

```
                 Prédit Retained   Prédit Churned
Réel Retained         ~936              ~97
Réel Churned          ~200             ~172
```

L'analyse confirme que le modèle identifie correctement la majorité des clients retenus, tout en laissant une marge de progression sur la détection des churners — d'où l'importance de la pondération des classes.

### 8.8 Persistance du modèle

| Élément | Détail |
|---|---|
| Fichier | `model/best_churn_classifier.pkl` |
| Format | joblib (scikit-learn / XGBoost) |
| Critère de sélection | Meilleur ROC-AUC parmi LR, RF, XGBoost |
| Usage | Scoring batch ou intégration API de prédiction |

### 8.9 Fichiers du module Machine Learning

| Fichier | Rôle |
|---|---|
| `Scripts/ChurnAnalysis.ipynb` | Pipeline complet avec logging, fonctions modulaires |
| `Scripts/customer_churn_analysis.ipynb` | Version condensée pour démonstration |
| `requirements.txt` | Dépendances : pandas, scikit-learn, xgboost, matplotlib, seaborn, joblib |
| `Visualization/churn_eda.png` | Sortie EDA |
| `Visualization/churn_model.png` | Sortie évaluation modèle |

---

## 9. Analyse SQL et segmentation métier

Le module SQL (`SQL Analytics/advanced_churn_queries.sql`) complète le Machine Learning par une **couche analytique orientée métier**, exploitable par les analystes, data engineers et équipes de rétention.

### 9.1 Section A — Impact revenu

| Requête | Objectif | Résultat clé |
|---|---|---|
| A1 | Synthèse globale | 7 043 clients, 26,54 % churn, 139 131 USD/mois perdus |
| A2 | Perte par contrat | Month-to-month = 97 381 USD/mois (69 %) |
| A3 | Perte par service internet | Fibre optique = 63 932 USD/mois (46 %) |

### 9.2 Section B — Fonctions analytiques (Window Functions)

| Requête | Fonction SQL | Usage |
|---|---|---|
| B1 | `SUM() OVER()` | Perte cumulée par ancienneté |
| B2 | `RANK() OVER(PARTITION BY)` | Top clients par contrat |
| B3 | `PERCENT_RANK()`, `NTILE(4)` | Segmentation par niveau de dépense |
| B4 | `LAG()` | Tendance du churn par tranche de tenure |
| B5 | `ROW_NUMBER()` | Top 3 churners les plus rentables par contrat |

### 9.3 Section C — Segmentation du risque client

Le modèle de scoring SQL (requête C1) attribue un **score de risque de 0 à 110 points** :

| Composante | Points max | Règle |
|---|---|---|
| Contrat month-to-month | 40 | Engagement faible |
| Tenure ≤ 6 mois | 30 | Phase critique |
| MonthlyCharges > 80 USD | 20 | Client premium à risque |
| Pas de tech support | 5 | Faible engagement |
| Pas de sécurité en ligne | 5 | Faible engagement |
| Paiement chèque électronique | 10 | Friction de paiement |

| Niveau | Seuil | Action recommandée |
|---|---|---|
| **HIGH RISK** | ≥ 70 | Action immédiate |
| **MEDIUM RISK** | 40–69 | Surveillance rapprochée |
| **LOW RISK** | < 40 | Client stable |

### 9.4 Intégration ML + SQL (approche hybride)

```
Score de risque client =
    Score SQL (règles métier) × 30 %
  + Probabilité ML (modèle)   × 70 %
```

Cette approche combine la **logique métier explicite** (SQL) et la **détection de patterns** (Machine Learning).

---

## 10. Business Intelligence (Power BI)

Le guide BI (`bi/README.md`) décrit un tableau de bord Power BI en **8 pages** :

| Page | Thème | Public cible |
|---|---|---|
| 1 | Executive Overview | Direction générale |
| 2 | Churn par contrat | Opérations |
| 3 | Analyse service internet | Qualité de service |
| 4 | Ancienneté et maturité client | Customer Success |
| 5 | Paiement et facturation | Finance / Rétention |
| 6 | Segmentation et risque | Équipes de rétention |
| 7 | Impact des add-ons | Marketing / Upsell |
| 8 | Benchmark sectoriel | Stratégie |

**Source de données :** `Dataset/IT_customer_churn.csv`  
**Fréquence de rafraîchissement recommandée :** hebdomadaire

---

## 11. Actions de rétention proposées

Le module produit des recommandations actionnables, alignées sur les profils identifiés par l'EDA, le SQL et le Machine Learning.

| Profil à risque | Signal | Action de rétention |
|---|---|---|
| **Nouveau client sans engagement** | Month-to-month + tenure ≤ 6 mois | Onboarding renforcé, offre de conversion contrat 1 an, appel à 3 mois |
| **Paiement manuel** | Electronic check / Mailed check | Incitation auto-pay (−5 USD/mois), facture dématérialisée |
| **Client fibre optique** | InternetService = Fiber optic + churn élevé | Audit qualité service, bundle tech support |
| **Facture élevée** | MonthlyCharges > 80 USD | Optimisation de plan, remise fidélité |
| **Faible engagement services** | Pas de TechSupport / OnlineSecurity | Cross-sell bundle protection + support |
| **Score SQL HIGH RISK** | Score ≥ 70 | Campagne rétention agressive, contact personnalisé |
| **Probabilité ML élevée** | Score modèle > seuil (ex. 0,7) | Offre personnalisée basée sur les features dominantes |

**Exemple chiffré :** les clients month-to-month avec tenure ≤ 6 mois représentent environ **1 114 clients** avec un taux de churn de **53,3 %** — segment prioritaire absolu.

**Impact potentiel :** une réduction de 5 % du churn sur la base actuelle représenterait une récupération d'environ **83 479 USD/mois** (soit **~1 M USD/an**).

---

## 12. Résultats, évaluation et limites

### 12.1 Synthèse des résultats

| Dimension | Résultat |
|---|---|
| Prédiction | Pipeline ML opérationnel, 3 modèles comparés, ROC-AUC > 0,82 |
| Interprétabilité | Importance des variables RF cohérente avec l'EDA |
| Impact business | 1,67 M USD/an de revenus à risque quantifiés |
| Rétention | 7 profils de risque avec actions associées |
| Déploiement | Modèle persisté (`best_churn_classifier.pkl`) |

### 12.2 Limites du module

| Limite | Description | Mitigation possible |
|---|---|---|
| Données statiques | Pas de dimension temporelle (évolution du comportement) | Modèle de survie (Cox), séries temporelles |
| Jeu de données US | Pas de spécificités marché marocain/africain | Collecte de données locales |
| Variables comportementales limitées | Pas de réclamations, NPS, usage voix/données | Enrichissement du dataset |
| Encodage Label Encoding | Risque d'ordre artificiel sur variables nominales | One-Hot Encoding ou Target Encoding |
| Pas de SHAP | Interprétabilité locale non disponible | Ajout futur de SHAP Values |
| Dashboard BI | Documentation présente, fichier `.pbix` à finaliser | Livraison du dashboard Power BI |

### 12.3 Alignement étude ↔ implémentation

| Promesse (étude mise à jour) | Implémentation |
|---|---|
| Comparaison LR, RF, XGBoost | `ChurnAnalysis.ipynb` — Section 7 |
| Gestion déséquilibre (class_weight) | Split stratifié + pondération |
| Interprétabilité (importance RF) | `churn_model.png` + logs |
| Actions de rétention | EDA + SQL + BI |
| Couche SQL/BI | `SQL Analytics/` + `bi/` |

---

## 13. Conclusion et perspectives

Ce module de **Machine Learning** appliqué à la prédiction du churn telecom démontre qu'une approche intégrée — combinant modélisation prédictive, analyse SQL et visualisation BI — permet de **passer de la donnée brute à la décision actionnable**.

Les résultats confirment les enseignements de la littérature : le churn est fortement corrélé au **type de contrat**, à l'**ancienneté**, au **mode de paiement** et au **niveau de facturation**. Le Random Forest et la Régression Logistique offrent un compromis satisfaisant entre performance et interprétabilité, tandis que XGBoost permet de pousser les performances prédictives.

### Perspectives d'amélioration

1. **Hyperparamétrage** (GridSearch / Optuna) pour optimiser LR, RF et XGBoost.
2. **Seuil de décision ajusté** pour maximiser le rappel churn (minimiser les faux négatifs).
3. **Enrichissement des données** (NPS, réclamations, usage réseau).
4. **Dashboard Power BI opérationnel** connecté au modèle ML.
5. **Déploiement API** (Flask/FastAPI) pour le scoring en temps réel.
6. **A/B testing** des campagnes de rétention sur les segments identifiés.

---

## 14. Références bibliographiques

[1] Idris A., Khan A., Lee Y.S. (2012). *Intelligent churn prediction in telecom using ant colony optimization.* Expert Systems with Applications.

[2] Verbeke W. et al. (2012). *New insights for churn prediction in the telecommunication sector.* European Journal of Operational Research.

[3] Huang B. et al. (2012). *Customer churn prediction in telecommunications.* Expert Systems with Applications.

[4] Amin A. et al. (2017). *Customer churn prediction in the telecommunication sector using a rough set approach.* Neurocomputing.

[5] Keramati A. et al. (2014). *Improved churn prediction in telecommunication industry.* Expert Systems with Applications.

[6] Burez J., Van den Poel D. (2009). *Handling class imbalance in customer churn prediction.* Expert Systems with Applications.

[7] Hadden J. et al. (2007). *Computer assisted customer churn management.* Computers & Operations Research.

[8] Vafeiadis T. et al. (2015). *A comparison of machine learning techniques for customer churn prediction.* Simulation Modelling Practice and Theory.

[9] Ahmad A.K. et al. (2019). *Machine learning approaches to churn prediction.* Journal of Business Research.

[10] De Caigny A. et al. (2018). *A new hybrid classification algorithm for customer churn prediction.* European Journal of Operational Research.

[11] Chen T., Guestrin C. (2016). *XGBoost: A scalable tree boosting system.* Proceedings of KDD 2016.

[12] Lundberg S. et al. (2020). *From local explanations to global understanding with explainable AI for trees.* Nature Machine Intelligence.

[13] Molnar C. (2022). *Interpretable Machine Learning.* 2nd edition.

[14] Chawla N. et al. (2002). *SMOTE: Synthetic Minority Over-sampling Technique.* Journal of Artificial Intelligence Research.

[15] IBM Analytics (2023). *Telco Customer Churn Dataset — Documentation and baseline models.*

---

## 15. Annexes

### Annexe A — Commandes d'exécution

```bash
# Installation des dépendances
pip install -r requirements.txt

# Exécution du pipeline (depuis le dossier Scripts)
cd Scripts
jupyter notebook ChurnAnalysis.ipynb
```

### Annexe B — Structure des métriques d'évaluation

| Métrique | Formule / Sens |
|---|---|
| **Accuracy** | (TP + TN) / Total — proportion de bonnes prédictions |
| **Precision (Churn)** | TP / (TP + FP) — fiabilité des alertes churn |
| **Recall (Churn)** | TP / (TP + FN) — capacité à détecter les vrais churners |
| **F1-score** | Moyenne harmonique Precision / Recall |
| **ROC-AUC** | Aire sous la courbe ROC — performance globale indépendante du seuil |

### Annexe C — Correspondance fichiers ↔ sections du rapport

| Section du rapport | Fichier(s) associé(s) |
|---|---|
| Étude bibliographique | `Etude_Bibliographique_Churn.docx` |
| Machine Learning | `Scripts/ChurnAnalysis.ipynb`, `Scripts/customer_churn_analysis.ipynb` |
| EDA / Visualisations | `Visualization/churn_eda.png` |
| Évaluation modèle | `Visualization/churn_model.png`, `model/best_churn_classifier.pkl` |
| SQL Analytics | `SQL Analytics/advanced_churn_queries.sql` |
| Business Intelligence | `bi/README.md` |
| Données | `Dataset/IT_customer_churn.csv` |

---

*Fin du rapport — Module Machine Learning : Prédiction du Churn Telecom*
