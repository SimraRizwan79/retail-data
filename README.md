# Retail Data Mining: Segmentation, Market Basket Analysis and Churn Prediction

Data mining project on the **UCI Online Retail II** dataset (1,067,371 transactions of a UK online gift-ware retailer, Dec 2009 – Dec 2011).

**Goal:** find actionable knowledge that helps the company grow revenue:
1. **Who are our customers?** RFM features + K-Means clustering into 4 segments.
2. **What do they buy together?** FP-Growth association rules, validated on the following year.
3. **Who is about to leave?** Churn classification (Logistic Regression, Random Forest, Gradient Boosting) with out-of-time validation.

## Key results

| Question | Result |
|---|---|
| Segmentation | 4 stable segments (bootstrap ARI 0.98). **Champions** = 20 % of customers but **74 % of revenue**. |
| Market basket | 254 rules mined on Year 1. Of rules whose products were still sold in Year 2, **97 %** stayed positively associated and **77 %** still met the quality bar. |
| Churn | Random Forest test ROC-AUC **0.773**, F1 **0.732** (vs 0.706 / 0.679 for a "no order in 90 days" rule). Ranking by *expected revenue at risk* captures **48 %** of churners' revenue in the top 20 % of customers. |

## Repository structure

```
retail-data-mining/
├── data/                       # raw + generated data (not committed, see below)
├── notebooks/
│   ├── 01_preprocessing.ipynb    # loading, cleaning log, cancellation netting
│   ├── 02_eda.ipynb              # trends, seasonality, countries, products, Pareto, statistics
│   ├── 03_segmentation.ipynb     # RFM, choice of k, K-Means vs GMM vs Ward, segment profiles
│   ├── 04_market_basket.ipynb    # FP-Growth, rules, temporal hold-out evaluation
│   └── 05_churn_prediction.ipynb # label definition, features, models, evaluation, business value
├── figures/                    # all figures used in the report
├── requirements.txt
└── README.md
```

## How to reproduce

1. Download `online_retail_II.xlsx` from the UCI Machine Learning Repository (https://archive.ics.uci.edu/dataset/502/online+retail+ii) and place it in `data/`.
2. Install dependencies (Python 3.10+):
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebooks **in order** (01 → 05). Each notebook writes the files the next one needs into `data/`.
   ```bash
   cd notebooks
   jupyter nbconvert --to notebook --execute --inplace 0*.ipynb
   ```
   Total run time is about 3 minutes on a laptop. The first run of notebook 01 is slower because it converts the Excel file to CSV.

All random processes use `random_state=42`, so results are reproducible.

## Data source

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D (CC BY 4.0).
