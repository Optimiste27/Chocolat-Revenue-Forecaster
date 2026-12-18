# 📊 Prévision du chiffre d'affaires d'une chocolaterie : modélisation de séries temporelles avec SARIMAX

## 1. Présentation du projet

Ce projet consiste à développer un modèle de prévision du chiffre d'affaires quotidien d'une chocolaterie à partir de données historiques couvrant la période 2018–2022.

L'objectif est de comparer plusieurs approches de modélisation des séries temporelles, en partant d'un modèle ARIMA classique jusqu'à une approche SARIMAX intégrant la saisonnalité hebdomadaire et des variables exogènes liées aux promotions commerciales.

Une attention particulière est portée à la modélisation des événements promotionnels exceptionnels, notamment le **Black Friday**, afin d'améliorer la précision des prévisions.

<img width="1389" height="490" alt="image" src="https://github.com/user-attachments/assets/24c58445-dbcc-4c55-be28-3f46f29bd4e5" />



### Objectifs principaux

- Analyser les propriétés statistiques de la série temporelle.
- Évaluer et corriger la non-stationnarité.
- Modéliser les dépendances temporelles et la saisonnalité hebdomadaire.
- Intégrer des variables exogènes pour expliquer les variations du chiffre d'affaires.
- Comparer les performances de plusieurs modèles à l'aide de métriques de prévision.
- Évaluer la robustesse du modèle retenu par validation croisée temporelle.

---

## 2. Approche méthodologique

### 2.1. Prévention du Data Leakage

Une séparation chronologique stricte des données a été mise en place avant la phase de modélisation :

| Jeu de données | Période |
|---|---|
| Entraînement (Train) | 2018 – 31 octobre 2022 |
| Test (Test) | Novembre 2022 |

Cette séparation permet d'évaluer les performances du modèle sur des observations futures, sans utiliser d'informations provenant du jeu de test pendant l'entraînement.

Les transformations et l'ingénierie des variables ont été pensées pour respecter cette contrainte temporelle.

### 2.2. Diagnostic de stationnarité

L'analyse initiale de la série a révélé des résultats différents selon les tests statistiques employés.

| Test statistique | Hypothèse nulle (H₀) | Résultat initial |
|---|---|---|
| ADF (Augmented Dickey-Fuller) | Présence d'une racine unitaire | p-value ≈ 0,018 |
| KPSS | Stationnarité de la série | p-value = 0,01 |

Ces résultats suggèrent que la série brute présente une non-stationnarité, malgré un résultat ADF qui rejette déjà l'hypothèse de racine unitaire au seuil de 5 %.

Une différenciation de premier ordre (d = 1) a ensuite été appliquée afin de stabiliser la moyenne de la série.

Les nouveaux résultats sont :

- **ADF** : p-value ≈ 1,58 × 10⁻²⁴.
- **KPSS** : p-value > 0,10.

Les deux tests fournissent alors des résultats compatibles avec une série stationnaire, sous réserve de la spécification retenue pour chaque test.

### 2.3. Ingénierie des variables exogènes

Afin de mieux représenter les facteurs commerciaux susceptibles d'influencer le chiffre d'affaires, plusieurs variables exogènes ont été intégrées :

- `discount_rate` : taux de remise appliqué.
- `coupon_rate` : taux d'utilisation ou d'application des coupons, selon la définition du jeu de données.
- `black_friday` : indicateur binaire identifiant la période du Black Friday.

La variable `black_friday` permet de représenter explicitement un événement promotionnel exceptionnel dont l'effet ne peut pas nécessairement être expliqué par les seules dépendances temporelles habituelles.

---

## 3. Modélisation et comparaison des performances

Quatre configurations ont été évaluées afin de mesurer l'apport progressif de la saisonnalité et des variables exogènes.

### 3.1. Comparaison des modèles

**Période d'évaluation : novembre 2022**

| Modèle | Structure | Variables exogènes | MAPE (Test) |
|---|---|---|---:|
| ARIMA(1,1,1) | Non saisonnière | Aucune | 24,38 % |
| SARIMA(1,1,1)(1,1,1,7) | Saisonnière | Aucune | 24,87 % |
| SARIMAX(1,1,1)(1,1,1,7) | Saisonnière + exogènes | `discount_rate`, `coupon_rate` | 24,06 % |
| **SARIMAX(1,1,1)(2,0,1,7)** | **Saisonnière + événementielle** | `discount_rate`, `coupon_rate`, `black_friday` | **20,96 %** |

### 3.2. Interprétation des résultats

**1. ARIMA(1,1,1) — Modèle de référence**

Le modèle constitue une première référence univariée. Il présente un MAPE de 24,38 %.

Son comportement prévisionnel tend vers une trajectoire relativement plate, ce qui traduit ses difficultés à reproduire les fluctuations hebdomadaires et les événements promotionnels exceptionnels.

**2. SARIMA(1,1,1)(1,1,1,7) — Prise en compte de la saisonnalité**

L'intégration d'une composante saisonnière de période 7 permet de représenter les dépendances hebdomadaires observées dans les données.

Le modèle restitue mieux les variations récurrentes au cours de la semaine, mais ne parvient pas à anticiper correctement le pic exceptionnel du Black Friday.

Son MAPE atteint 24,87 %.

**3. SARIMAX(1,1,1)(1,1,1,7) — Intégration des variables commerciales**

L'ajout des variables `discount_rate` et `coupon_rate` permet d'intégrer des informations relatives aux promotions commerciales.

Le MAPE diminue à 24,06 %. Toutefois, ces variables ne suffisent pas à représenter correctement l'ampleur du pic exceptionnel associé au Black Friday.

**4. SARIMAX(1,1,1)(2,0,1,7) — Modèle retenu**

Cette configuration intègre les variables commerciales ainsi qu'un indicateur événementiel spécifique au Black Friday.

Elle obtient le meilleur résultat sur le jeu de test, avec un MAPE de **20,96 %**.

L'indicateur événementiel améliore la capacité du modèle à représenter le pic promotionnel exceptionnel.

Le modèle est retenu comme meilleure configuration parmi celles évaluées, selon les résultats observés et le critère de sélection AIC mentionné dans l'expérimentation.

### 3.3. Validation croisée temporelle

Afin de vérifier que les performances ne reposent pas uniquement sur une période de test particulière, une validation croisée temporelle progressive (*Expanding Window*) a été réalisée sur cinq plis.

Cette méthode consiste à augmenter progressivement la fenêtre d'entraînement tout en conservant l'ordre chronologique des observations.

Le modèle final obtient un :

**MAPE moyen de 18,30 % sur les cinq plis.**

Ce résultat apporte un élément supplémentaire en faveur de la stabilité des performances du modèle sur les différentes périodes de validation.

---

## 4. Limites du modèle

Malgré l'amélioration obtenue, plusieurs limites doivent être prises en compte avant d'envisager une utilisation opérationnelle du modèle.

### 4.1. Limites des modèles statistiques linéaires

**Hypothèse de linéarité**

Le modèle SARIMAX repose sur une structure linéaire dans laquelle les variables exogènes contribuent à expliquer les variations de la série.

Or, l'effet des promotions sur le comportement des consommateurs peut être non linéaire : seuils psychologiques, saturation des remises ou interactions entre plusieurs offres commerciales.

**Sensibilité aux événements exceptionnels**

Les modèles ARIMA et SARIMAX ne détectent pas automatiquement tous les événements commerciaux inhabituels.

L'intégration d'indicateurs spécifiques, comme `black_friday`, nécessite une connaissance préalable du calendrier commercial et une ingénierie des variables adaptée.

### 4.2. Limites liées aux données

**Absence d'un calendrier commercial spécifique au chocolat**

Le secteur du chocolat est fortement influencé par des événements saisonniers et festifs :

- Pâques ;
- Saint-Valentin ;
- Noël ;
- Fête des Mères.

Ces événements peuvent générer des variations importantes du chiffre d'affaires et ne sont pas représentés explicitement dans le jeu de données utilisé.

**Absence de données sur les ruptures de stock**

Le chiffre d'affaires observé représente les ventes effectivement réalisées, et non nécessairement la demande réelle.

Les ruptures de stock peuvent donc entraîner une sous-estimation de la demande potentielle, notamment pendant les périodes de forte activité commerciale.

**Effets différés des promotions**

Une campagne promotionnelle peut avoir des conséquences qui dépassent sa période d'application.

Par exemple, une promotion peut entraîner des achats anticipés, un effet de report ou une augmentation des ventes dans les jours suivants.

Ces effets différés ne sont pas nécessairement capturés par la structure actuelle du modèle.

---

## 5. Perspectives d'amélioration

Plusieurs axes permettraient de prolonger ce travail et d'améliorer la qualité des prévisions.

### 5.1. Approches de Machine Learning

Comparer les performances du SARIMAX avec des modèles non linéaires, notamment :

- **XGBoost** : pour capturer les relations non linéaires et les interactions entre variables.
- **LightGBM** : pour construire des modèles de régression performants sur des données tabulaires.
- **Temporal Fusion Transformer (TFT)** : pour explorer une approche de Deep Learning adaptée aux séries temporelles multivariées.

L'objectif serait de déterminer si ces approches apportent une amélioration réelle par rapport au modèle statistique de référence.

### 5.2. Enrichissement des données

Intégrer de nouvelles variables explicatives :

- Calendrier des jours fériés et événements commerciaux mobiles.
- Conditions météorologiques locales.
- Historique des stocks et ruptures de stock.
- Intensité et durée des campagnes promotionnelles.
- Variables calendaires supplémentaires : jours de la semaine, mois, vacances scolaires.

### 5.3. Optimisation de la stratégie de prévision

Étendre l'évaluation à plusieurs horizons de prévision et comparer les modèles à l'aide de plusieurs indicateurs :

- MAE (Mean Absolute Error).
- RMSE (Root Mean Squared Error).
- MAPE (Mean Absolute Percentage Error).

Cela permettrait de mieux évaluer les erreurs de prévision selon les besoins opérationnels de l'entreprise.

---

## 6. Conclusion

Ce projet met en évidence l'intérêt d'une approche progressive de la modélisation des séries temporelles.

La comparaison entre ARIMA, SARIMA et SARIMAX montre que la prise en compte de la saisonnalité et des variables commerciales constitue un levier d'amélioration des prévisions.

L'intégration d'un indicateur événementiel spécifique au Black Friday permet d'obtenir le meilleur résultat parmi les configurations testées, avec un MAPE de **20,96 % sur novembre 2022** et un MAPE moyen de **18,30 % en validation croisée temporelle**.

Au-delà de la performance statistique, ce travail illustre une démarche complète de Data Science appliquée à un problème métier : préparation des données, prévention des biais, analyse statistique, modélisation, évaluation et identification des axes d'amélioration.

**Compétences mobilisées :** Time Series Forecasting · Python · Statistical Modeling · ARIMA · SARIMA · SARIMAX · Feature Engineering · Stationarity Testing · Cross-Validation · Model Evaluation.
1. **Approches Non-Linéaires (Machine Learning)** : Transitionner vers des algorithmes de régression basés sur des arbres de décision (**XGBoost**, **LightGBM**) ou des réseaux de neurones temporels (**Temporal Fusion Transformers**) capables de capter nativement les interactions complexes et non linéaires entre taux de remise et saisonnalité.
2. **Enrichissement des Données** : Intégrer des indicateurs de jours fériés mobiles, de météo locale (la consommation de chocolat baisse significativement lors des vagues de chaleur) et des données d'inventaire.
