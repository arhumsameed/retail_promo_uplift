# Retail Promotional Campaign Uplift Analysis
## Rossmann Store Sales — Post Campaign Analysis Pipeline

An end-to-end analytical pipeline measuring the commercial impact of retail 
promotions across 1,115 stores and 844,338 store-days. Built to mirror the 
structure of a real Post Campaign Analysis (PCA) report — the kind produced 
by retail media and data insight teams.

Motivated by the analytical challenges faced by large franchise grocery 
networks — where promotions are run across diverse store formats, competitive 
environments, and seasonal periods, and where the question is not just 
"did the promotion work?" but "for which stores, at what cost, and for how long?"

---

## Business Questions Answered

1. Do promotions increase sales — and by how much?
2. Does the effect vary by store type?
3. What other structural factors drive daily store sales?
4. Is a non-linear model justified over a simpler linear approach?
5. Does promotional effectiveness decay over consecutive promotion weeks?

---

## Dataset

**Rossmann Store Sales** — Kaggle competition dataset  
Source: [kaggle.com/c/rossmann-store-sales](https://www.kaggle.com/c/rossmann-store-sales)  
844,338 store-days | 1,115 stores | 2013–2015

Download `train.csv` and `store.csv` from Kaggle and place in the same 
directory as the notebook to run locally.

---

## Analytical Approach

Three-stage pipeline:

**Stage 1 — Difference in Differences (DiD)**  
Within-store comparison of promotion vs non-promotion days. Removes 
permanent store-level differences to isolate the pure promotional effect.

**Stage 2 — OLS Regression**  
Controlled uplift estimate holding store type, day of week, month, 
school holidays, and competition distance constant. Identifies which 
factors independently drive sales variation.

**Stage 3 — XGBoost + Permutation Importance**  
Non-linear model capturing interactions between promotion, store type, 
season, and competition. Permutation importance ranks features by their 
actual contribution to predictive accuracy.

**Comparison baseline:** Ridge and Lasso regression confirm the linear 
signal and justify the non-linear modelling choice.

---

## Key Results

| Finding | Result |
|---|---|
| DiD promotional uplift | +38.8% (+£2,299 per store per day) |
| OLS controlled uplift | +£2,339 per day (95% CI: £2,301–£2,376) |
| Strongest sales driver | Competition distance (not promotion) |
| XGBoost R² | 0.597 |
| XGBoost vs Ridge R² gap | +0.416 — confirms non-linear interactions |
| Best store type for promo | Type a (+43.0% uplift) |
| Weakest store type for promo | Type b (+18.2% uplift) |

**Critical finding:** Competition distance is the strongest predictor of 
daily store sales — ranking higher than the promotion flag itself. 
Stores with weak nearby competition generate structurally higher sales 
regardless of promotional activity. Store selection criteria should 
incorporate competition distance as a primary input, not an afterthought.

**Honest limitation:** The promotional fatigue analysis (week-by-week uplift) 
could not be concluded reliably — the dataset contained only 18 store-days 
of 14+ consecutive promotion activity, making the Week 2 figure statistically 
unreliable. This is documented in the notebook rather than suppressed.

---

## Visualisations

![EDA](01_eda.png)
*Sales distributions, store type uplift, monthly trend, day-of-week patterns.*

![OLS Coefficients](02_ols.png)
*Significant predictors of daily sales — promotion, store type, seasonality.*

![Feature Importance](03_importance.png)
*XGBoost permutation importance — competition distance dominates.*

![Promotional Fatigue](04_fatigue.png)
*Week-by-week uplift analysis with data reliability caveat.*

![Model Comparison](05_model_comparison.png)
*Ridge vs Lasso vs XGBoost — R² gap of 0.416 justifies non-linear approach.*

---

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost statsmodels
jupyter notebook retail_promo_uplift.ipynb
```

Place `train.csv` and `store.csv` in the same directory before running.

---

## Author

Arhum Sameed — MSc Business Analytics
