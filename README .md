# Telco Customer Churn Analysis

## Business Question
Which customers are most likely to cancel their service, and what can the company do to keep them?

## Data
IBM Telco Customer Churn dataset (Kaggle): 7,043 customers with account details, services, billing and whether they churned. Overall churn rate: **26.5%**.

## Tools
Python (pandas, SciPy, scikit-learn, Matplotlib), Jupyter Notebook

## Approach
1. **Cleaned the data:** converted `TotalCharges` from text to numbers (blank values were new customers with zero tenure), encoded the churn target, and merged "No internet/phone service" labels into "No" for add-on services.
2. **Explored churn** by contract type, tenure, internet service, payment method and tech support.
3. **Tested the differences** with chi-square tests (using Cramer's V for effect size) and a Mann-Whitney U test.
4. **Built a logistic regression model** (class-weighted, 80/20 stratified split) and judged it with recall and ROC AUC, not just accuracy.
5. **Explained the drivers** with odds ratios and bootstrap 95% confidence intervals.

## Key Findings

**1. Churn is concentrated among month-to-month, electronic check and fiber optic customers.**
- Month-to-month contracts: **42.7%**, versus 11.3% on one-year and 2.8% on two-year contracts
- Electronic check payers: **45.3%**
- Fiber optic customers: **41.9%**, versus 19.0% for DSL and 7.4% for customers with no internet

![Churn by contract](outputs/churn_by_contract.png)

**2. Contract length and tenure are the strongest protective factors; fiber optic and electronic check billing raise churn odds the most.** Holding other features constant (odds ratios with bootstrap 95% confidence intervals):
- Two-year contracts: odds ratio **0.25** (0.16-0.33); one-year contracts: **0.49** (0.38-0.61)
- Longer tenure: **0.47** per standard deviation (about 2 years), CI 0.41-0.53
- Fiber optic: **3.06** (1.67-4.97); electronic check: **1.49** (1.21-1.85)
- Tech support: churn is 41.6% without it versus 15.2% with it among customers with internet (unadjusted); the adjusted odds ratio is 0.76 (0.62-0.95)
- Gender has no relationship with churn (Cramer's V = 0.008, p = 0.49)

![Strongest drivers](outputs/odds_ratios.png)

**3. The model catches most churners, but about half of its alerts are false alarms.**

| Metric | Value |
|---|---|
| Baseline accuracy (always predict "stays") | 73.5% |
| Model accuracy | 74.1% |
| Recall (share of churners caught) | 77.5% |
| Precision (share of alerts that are correct) | 50.8% |
| ROC AUC | 0.839 |

Accuracy alone is misleading because most customers stay, so recall and ROC AUC are the better measures.

![ROC curve](outputs/roc_curve.png)

## Recommendations
1. Prioritize retention on month-to-month customers and on high-churn segments such as electronic check payers and fiber optic customers, rather than on long-term contract holders.
2. Pair contract-conversion incentives and early-tenure check-ins with a closer review of fiber optic pricing and billing friction.
3. Rank customers by predicted risk, using low-cost outreach broadly and saving expensive offers for the highest-risk accounts.

## Limitations
- The dataset is a single snapshot with no dates, so seasonal patterns and changes over time cannot be studied.
- Odds ratios show relationships, not causes. Overlapping features (fiber optic tends to come with higher bills and streaming add-ons) widen the confidence intervals.
- Precision is 50.8%, so sending expensive discounts to everyone flagged would waste budget.
- Results come from one 80/20 train/test split on a public benchmark dataset and should be validated on real company data before rollout.

## Repo Structure
```
churn_analysis.ipynb   full analysis with outputs
outputs/               charts
requirements.txt       Python libraries
```

## How to Reproduce
1. Download "WA_Fn-UseC_-Telco-Customer-Churn.csv" from Kaggle (Telco Customer Churn) into a `data/` folder.
2. `py -m pip install -r requirements.txt`
3. `py -m notebook` and open `churn_analysis.ipynb`.
4. Run all cells.
