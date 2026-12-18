Modélisation Temporelle & Élastique

### **1. Approche Méthodologique & Prévention des Biais**
* **Zéro Data Leakage** : Séparation stricte entre le jeu d'entraînement (données de 2018 au 31 octobre 2022) et le jeu de test (novembre 2022) avant toute phase d'ingénierie des caractéristiques exogènes.
* **Diagnostic de Stationnarité** :
  * La série temporelle brute présentait une stationnarité ambiguë selon le test **ADF** ($p\text{-value} \approx 0.018$) et non stationnaire selon le test **KPSS** ($p\text{-value} = 0.01$).
  * L'application d'une différenciation de premier ordre ($d=1$) a permis de stabiliser la moyenne de la série, co-validée de manière convergente par les deux tests (ADF $p\text{-value} \approx 1.58 \times 10^{-24}$ et KPSS $p\text{-value} > 0.10$).
* **Ingénierie de Caractéristiques (Feature Engineering)** : Création d'un indicateur événementiel binaire ciblé pour modéliser précisément le choc annuel du **Black Friday**.

---

### **2. Tableau Comparatif des Performances (Jeu de test : Novembre 2022)**

| Modèle | Composantes | Variables Exogènes | MAPE (Test) | Diagnostic & Comportement |
| :--- | :--- | :--- | :---: | :--- |
| **ARIMA(1,1,1)** | Univarié standard | Aucune | **24.38%** | Modèle de référence. Converge rapidement vers une droite horizontale plate, ignorant totalement la saisonnalité hebdomadaire et les pics promotionnels. |
| **SARIMA(1,1,1)x(1,1,1)₇** | Univarié saisonnier | Aucune | **24.87%** | Capte parfaitement le rythme hebdomadaire (pics du dimanche, creux du samedi), mais rate complètement le pic promotionnel de fin novembre. |
| **SARIMAX(1,1,1)x(1,1,1)₇** | Saisonnier + Exogène | `discount_rate`, `coupon_rate` | **24.06%** | Intègre l'élasticité-prix de la demande mais sous-estime largement l'ampleur unique du pic de ventes du Black Friday. |
| **SARIMAX(1,1,1)x(2,0,1)₇** *(Optimal)* | Saisonnier + Événementiel | `discount_rate`, `coupon_rate`, `black_friday` | **20.96%** | **Modèle retenu (AIC minimal)**. L'ajout de l'indicateur binaire permet de capturer efficacement le pic exceptionnel de ventes. |

* **Robustesse (Validation Croisée)** : Une validation croisée temporelle progressive (*Expanding Window*) sur 5 plis a confirmé la stabilité du modèle final avec un **MAPE moyen de 18.30%**.

---

### **3. Limites du Projet & Pistes d'Amélioration**

Bien que le modèle optimal SARIMAX apporte une amélioration significative, plusieurs limites intrinsèques à l'approche statistique linéaire doivent être soulignées :

#### **A. Limites Intrinsèques des Modèles Linéaires (SARIMAX)**
* **Hypothèse de Linéarité** : Le modèle SARIMAX assume une relation linéaire et additive entre les variables exogènes (remises, coupons) et le volume des ventes. En réalité, le comportement des consommateurs face aux promotions est souvent non linéaire (effets de seuil, saturation des remises).
* **Sensibilité aux Événements Uniques** : Les modèles ARIMA/SARIMAX peinent à modéliser des chocs ponctuels et extrêmes sans l'utilisation d'indicateurs binaires spécifiques créés manuellement, ce qui limite leur capacité d'adaptation automatique face à de nouveaux types de promotions.

#### **B. Limites liées aux Données et Variables Exogènes**
* **Absence du Calendrier Festif Spécifique au Chocolat** : L'industrie du chocolat est fortement dictée par des fêtes mobiles majeures (Pâques, Saint-Valentin, préparatifs de Noël, Fête des Mères) non incluses dans ce jeu de données. Ces événements génèrent des pics de ventes bien plus critiques et étalés que le Black Friday.
* **Effet de Rupture de Stock non Mesuré** : Les données de recettes modélisent la demande *satisfaite* et non la demande *réelle*. Les ruptures de stocks fréquentes sur les produits phares en période de fêtes ne sont pas capturées par le modèle, ce qui biaise les prévisions de demande maximale.
* **Effets de Décalage (Lag Effects)** : L'impact d'une campagne promotionnelle ou de l'utilisation de coupons s'étend souvent sur plusieurs jours après l'événement (effet de traîne), une dynamique complexe à paramétrer manuellement dans une structure ARMA.

#### **C. Perspectives pour Dépasser ces Limites**
1. **Approches Non-Linéaires (Machine Learning)** : Transitionner vers des algorithmes de régression basés sur des arbres de décision (**XGBoost**, **LightGBM**) ou des réseaux de neurones temporels (**Temporal Fusion Transformers**) capables de capter nativement les interactions complexes et non linéaires entre taux de remise et saisonnalité.
2. **Enrichissement des Données** : Intégrer des indicateurs de jours fériés mobiles, de météo locale (la consommation de chocolat baisse significativement lors des vagues de chaleur) et des données d'inventaire.
