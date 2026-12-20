# Prévision de recettes quotidiennes avec ARIMA, SARIMA et SARIMAX

Prévision de recettes quotidiennes d'un magasin de chocolaterie (janvier 2018 à novembre 2022) : de l'ARIMA au SARIMAX avec variables promotionnelles et indicateur Black Friday, validation croisée temporelle et limites.

Projet d'apprentissage : il illustre une méthode, ce n'est pas un outil de décision. Réalisé dans le cadre du cours « Master Time Series Analysis and Forecasting with Python 2026 ».

## Résultat en bref

- Sur novembre 2022 (30 jours de test), l'erreur absolue moyenne (MAE) passe de 7,39 M (ARIMA) à 5,47 M (SARIMAX avec remises, coupons et indicateur Black Friday), soit environ −26 %.
- L'indicateur Black Friday réduit le RMSE d'environ 30 % et le MAE d'environ 13 % par rapport au SARIMAX sans événement. Le modèle capte le pic, mais pas la montée de la mi-novembre ni les jours qui le suivent.
- Sur ce mois, la saisonnalité hebdomadaire seule n'améliore pas la prévision (7,54 M pour SARIMA contre 7,39 M pour ARIMA) : le gain vient des variables externes.

<img width="1389" height="490" alt="image" src="https://github.com/user-attachments/assets/24c58445-dbcc-4c55-be28-3f46f29bd4e5" />

## Données

Recettes quotidiennes d'un magasin, du 1er janvier 2018 au 30 novembre 2022 (1 795 jours), avec un taux de remise et un taux de coupons. Les données viennent du cours et ne sont pas redistribuées ici.

Les variables externes sont supposées connues à l'avance (promotions planifiées). Le cours fournit un fichier de valeurs futures pour décembre 2022.

## Méthode

1. **Exploration** : tendance (de 7,7 M à 15,5 M entre mi-2018 et mi-2021, puis plateau), cycle de 7 jours, un pic chaque année au Black Friday (de 43 M en 2018 à 77 M en 2021, environ 66 M en 2022).
2. **Stationnarité** : la série brute est non stationnaire (ADF p = 0,10 ; KPSS rejeté). Avec une différenciation (d = 1), les deux tests concordent.
3. **Découpage chronologique** : 1 765 jours d'entraînement, 30 jours de test (novembre 2022).
4. **Quatre modèles** : ARIMA(1,1,1) ; SARIMA(1,1,1)x(1,1,1,7) ; SARIMAX(3,1,1)x(2,0,1,7) avec remise et coupons ; SARIMAX(1,1,1)x(2,0,1,7) avec remise, coupons et Black Friday.
5. **Validation croisée temporelle** : 5 plis de 30 jours (juillet à novembre 2022), MAPE moyenne de 18,30 % (de 6 % à 25 % selon le pli).
6. **Recherche de paramètres** : 8 combinaisons comparées à l'AIC. (1,1,1)x(2,0,1,7) et (3,1,1)x(2,0,1,7) sont équivalents (57 209,9 contre 57 210,1).
7. **Prévision de décembre 2022** avec les valeurs futures des régresseurs, intervalle à 95 %.

## Résultats sur novembre 2022

| Modèle | MAE | RMSE | MAPE |
|---|---|---|---|
| ARIMA(1,1,1) | 7,39 M | 12,57 M | 24,38 % |
| SARIMA(1,1,1)x(1,1,1,7) | 7,54 M | 12,82 M | 24,87 % |
| SARIMAX + remise et coupons | 6,31 M | 10,96 M | 21,71 % |
| SARIMAX + remise, coupons et Black Friday | **5,47 M** | **7,64 M** | **20,96 %** |

## Ce que j'en retiens

- Une variable d'événement bien choisie apporte plus que le réglage des ordres : sans elle, deux jeux d'ordres différents ont un AIC quasi identique.
- Un mois de test dominé par un événement exceptionnel juge mal la saisonnalité hebdomadaire.
- Prévoir un événement suppose de connaître à l'avance les variables qui le décrivent.

## Limites

- Un seul mois de test, contenant un événement extrême. Les 5 plis de validation croisée ne couvrent que juillet à novembre 2022, avec un seul Black Friday, et un avertissement de convergence est apparu pendant la validation.
- L'indicateur Black Friday repose sur 4 occurrences dans l'entraînement et suppose un effet constant, alors que le pic grossit avec le niveau.
- Les intervalles de confiance supposent des résidus normaux, ce qui n'est pas le cas (Jarque-Bera très élevé) : je les lis comme indicatifs.
- Les erreurs standard du résumé statsmodels sont numériquement instables à cause de l'échelle des données : je n'interprète pas la significativité des coefficients des variables externes.
- Les ordres ont été choisis avec l'AIC sur 8 combinaisons seulement.
- La prévision de décembre 2022 ne peut pas être évaluée : les valeurs réelles ne sont pas disponibles.

## Technologies

Python, pandas, numpy, statsmodels, scikit-learn et matplotlib. Exécuté dans Google Colab.

## Contenu du dépôt

- `chocolate-revenue-forecaster.ipynb` : analyse complète
- `sarimax_black_friday.png` : figure de la prévision avec Black Friday
- Les données (`daily_revenue.csv`, `future_regressors.csv`) viennent du cours et ne sont pas redistribuées ici.

Pour reproduire : placer ces deux fichiers dans le même dossier que le notebook et adapter le chemin de la commande `%cd`.

## Auteur

Yassh AGORO : économiste (master en analyse des politiques publiques), en formation en prévision de séries temporelles.
