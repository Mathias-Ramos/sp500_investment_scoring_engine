<p align="center">
  <img src="https://img.shields.io/badge/Python-yfinance-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/AWS%20S3-Storage-569A31?logo=amazonaws&logoColor=white" alt="AWS S3">
  <img src="https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8?logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/dbt-Data%20Transformation-FF694B?logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/Power%20BI-Visualization-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Git%2FGitHub-181717?logo=github&logoColor=white" alt="Git/GitHub">
</p>

# 📈 S&P 500 : moteur de scoring d'investissement et analyse des entreprises

<img src="img/lineage.png">

## 🎯 Contexte & objectif

Évaluer ~500 entreprises cotées à la main n'est ni fiable ni reproductible : chaque investisseur regarde quelques ratios isolés, sans cadre de comparaison homogène au sein d'une même industrie.

Ce projet construit un **pipeline d'analytics engineering de bout en bout** qui :

- **Collecte** les données fondamentales, boursières et d'estimations analystes des ~500 sociétés du S&P 500.
- **Industrialise** les transformations avec dbt dans Snowflake, suivant une architecture en médaillon : nettoyage, KPIs normalisés par industrie, scoring.
- **Restitue** un **score d'investissement (0–100)** par entreprise, décliné par catégorie, via un tableau de bord Power BI interactif.

Objectif métier : répondre à *« où se situe cette entreprise par rapport à ses pairs, et sur quels leviers est-elle sous- ou sur-évaluée ? »*

## ⚡ Résultats clés

Un score d'investissement unique sur 100 pour évaluer, comparer et classer les entreprises du S&P 500 selon leur valorisation, leur momentum, leur solidité financière, leur rentabilité et leur croissance.

- **Scoring multi-facteurs** : agrégation de KPIs financiers et techniques via des percentiles pondérés.
- **Comparabilité sectorielle** : valorisations normalisées par rapport à la médiane de chaque industrie.
- **Aide à la décision** : score global et décomposition par catégorie pour identifier les forces et faiblesses de chaque entreprise.

<img src="img/power_bi_dashboard.png">

## 🧰 Stack technique

| Catégorie | Technologie | Rôle |
|---|---|---|
| Langage | **Python** (pandas, yfinance) | Collecte des données : scrape Wikipedia + API Yahoo Finance |
| Stockage brut | **AWS S3** | Zone de landing des fichiers CSV |
| Entrepôt de données | **Snowflake** | Environnement analytique (staging → transformations) |
| Transformation | **dbt** (Fusion) | Modélisation SQL, tests, documentation |
| BI / visualisation | **Power BI** | Tableau de bord interactif de scoring |
| Contrôle de version | **Git / GitHub** | Gestion du code source et documentation |

## 🏗️ Architecture du pipeline

```text
WIKIPEDIA (S&P 500)   YAHOO FINANCE API
        │                    │
        ▼                    ▼
┌─────────────────────────────────────┐
│ EXTRACT · Scripts Python            │
│ companies.csv + 7 jeux de données   │
│ (income, balance, cashflow, prices, │
│  metrics, EPS TTM, estimations)     │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ LOAD · AWS S3 → Snowflake STAGING   │
│ COPY INTO depuis un stage S3        │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ BRONZE · dbt staging : 8 modèles    │
│ Standardisation des données brutes  │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ SILVER · dbt intermediate : 3       │
│   - int_kpis    : ratios financiers │
│   - int_score   : scoring 0–100     │
│   - int_trend   : SMA 50 semaines    │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ GOLD · dbt marts : 4 modèles        │
│ score · score_detailed · peers ·    │
│ financials                          │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ POWER BI · Dashboard interactif     │
└─────────────────────────────────────┘
```

## 🛠️ Approche analytique

1. **Extraire** : scraper la liste des constituants S&P 500 (Wikipedia), puis collecter via yfinance les états financiers, le bilan, les cash-flows, les prix quotidiens, les métriques de valorisation, l'EPS TTM et les estimations analystes.
2. **Charger** : déposer les CSV dans un bucket S3, puis les ingérer dans Snowflake (`COPY INTO` sur un stage S3, schéma `STAGING`).
3. **Transformer** (dbt) :
   - calculer les KPIs par entreprise : P/E trailing & forward, Net Debt / EBITDA, ROIC *(NOPAT / capital investi)*, FCF / Net Income, EPS CAGR 3 ans ;
   - construire un **trend score** technique : position vs moyenne mobile 50 semaines, bonus si tendance à la hausse, pénalité par clôture baissière consécutive, bonus de proximité à la SMA ;
   - scorer chaque KPI de 0 à 100 via `PERCENT_RANK()`, en normalisant les P/E par la médiane de l'industrie avant scoring.
4. **Agréger** : combiner les scores par catégorie avec des pondérations fixes en un score d'investissement global.
5. **Restituer** : alimenter un dashboard Power BI orienté décision.

### 🧮 Méthodologie de scoring

Chaque catégorie est un rang centile sur l'univers S&P 500 (100 = meilleur), les valeurs manquantes étant pénalisées :

| Catégorie | KPI normalisé | Pondération |
|---|---|---|
| P/E | Trailing P/E et Forward P/E relatifs à la médiane de l'industrie | 8 % + 8 % |
| Momentum | Trend score technique (SMA 50 semaines) | 14 % |
| Net debt | Net Debt / EBITDA | 14 % |
| ROIC | NOPAT / Capital investi | 14 % |
| Earnings | FCF / Net Income (qualité des bénéfices) | 14 % |
| Growth | EPS CAGR 3 ans | 14 % |

Le score final est la combinaison pondérée :

**score = 0.08·PE_trailing + 0.08·PE_forward + 0.14·(trend + net_debt + roic + earnings + growth)**, borné à 0–100.

*(pondérations ajustables dans `int_score.sql` ; les comparaisons de P/E sont relatives à l'industrie, pas en valeur absolue.)*


## 📖 Documentation

La structure, les tests et les descriptions des colonnes ont été rédigés au fur et à mesure. Le site de documentation reflète le travail déjà accompli :

→ https://mathias-ramos.github.io/sp500_investment_scoring_engine/

Le site indique :

- Le graphe complet de lineage (raw → staging → intermediate → marts)
- Les descriptions des modèles et des colonnes issues des fichiers YAML
- Les colonnes associées à des tests

Ces mêmes descriptions sont présentes dans l'entrepôt lui-même — persist_docs les transfère dans Unity Catalog, ce qui permet à Catalog Explorer de les afficher juste à côté des données.

Traduit avec DeepL.com (version gratuite)


## ⚙️ Reproduire le projet

```bash
# 1. Environnement Python
uv sync

# 2. Collecte des données
python scripts/get_companies.py
python scripts/financial_data.py

# 3. Chargement S3 → Snowflake (identifiants AWS dans .env)
#    Exécuter ddl/resources.sql puis ddl/ddl.sql

# 4. Transformations dbt
cd analytics && dbt build

# 5. Dashboard : connecter Power BI aux marts Snowflake
```

## 📁 Structure du répertoire

```text
4-sp500_companies_analysis/
│
├── scripts/
│   ├── get_companies.py            # Scrape la liste S&P 500 (Wikipedia)
│   └── financial_data.py           # Collecte yfinance → CSV dans data/raw/
│
├── data/
│   ├── raw/                        # CSV bruts (landing zone locale)
│   └── processed/
│
├── ddl/
│   ├── ddl.sql                     # Création des tables Snowflake (STAGING)
│   └── resources.sql               # Stage S3, file format, COPY INTO
│
├── analytics/                      # Projet dbt
│   ├── models/                     # staging → intermediate → marts
│   ├── tests/                      # singular + custom generic
│
└──  img/                           # Images du README
```

## ⏩ Prochaines étapes

- **Scoring** : faire évoluer les pondérations fixes vers une calibration backtestée, et étudier l'ajout de facteurs qualitatifs.
- **Orchestration** : industrialiser la chaîne complète (collecte → load → dbt → refresh Power BI) avec Airflow.

## 👋 À propos de moi

**Analytics Engineer**, je conçois des pipelines de données fiables et des modèles analytiques qui transforment des données brutes en décisions.

Vous pouvez retrouver d'autres projets dans mon **[Portfolio](https://github.com/Mathias-Ramos)**.

<p>
  <a href="https://www.linkedin.com/in/mathiasramos">LinkedIn</a> •
  <a href="mailto:mathias.ramos@outlook.fr">Email</a>
</p>

---

<div align="center">

> ⚠️ **Avertissement** : ce projet est un exercice à but éducatif et démonstratif. Il ne constitue **pas un conseil en investissement** et ne doit pas être utilisé comme base pour des décisions d'investissement réelles.