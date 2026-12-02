# Causal AI: Effect of Low Birth Weight on Infant Mortality
 
**Question:** Does low birth weight (under 2,500 g) *cause* higher infant mortality, or is much of the observed gap explained by other factors such as gestational age, maternal health and prenatal care?
 
**Answer:** After adjusting for 24 confounders, low birth weight increased infant mortality by **2.44 percentage points** (95% CI: 2.23 to 2.65, p < 0.0001), about **60% smaller** than the naive 6.11-point gap. The result held up across seven robustness checks.
 
*IS 790 Causal Artificial Intelligence, UMBC. Team project by Pavithra Gottipati and Sukhada Deshpande.*
 
---
 
## Data
 
- **Source:** CEVAE Twins benchmark (AMLab-Amsterdam), built from U.S. twin birth records, 1989 to 1991
- **Size:** 71,345 same-sex twin pairs, reshaped into **142,690 infants**
- **Treatment:** low birth weight (< 2,500 g), 73,610 infants (51.6%)
- **Outcome:** infant mortality within the first year
- **Why twins:** twins share the same mother and prenatal environment, so they are close natural counterfactuals of each other
## Approach
 
1. **Data cleaning:** imputed 262,836 missing values (mean for numeric, mode for categorical) and dropped high-missingness variables from the main analysis
2. **Confounder selection:** tested four adjustment sets (12, 19, 24 and 29 variables); estimates stayed within 1.12 to 1.28 pp, so a balanced 24-variable set was chosen
3. **Causal graph:** started from a DoWhy common-cause graph, then built a **literature-informed DAG** (26 nodes, 59 edges) covering prematurity, maternal health, prenatal care and socioeconomic pathways
4. **Estimation:** naive difference, linear regression, propensity score matching (PSM), inverse probability weighting (IPW), stabilized IPW, and **doubly robust AIPW** as the primary estimator
5. **Overlap correction:** trimmed propensity scores below 0.05 and above 0.95 (4,272 infants); stabilized weights cut the maximum IPW weight from 124.3 to 12.4
6. **Robustness:** DoWhy refutation tests and E-value sensitivity analysis
## Results
 
| Method | Effect on mortality (pp) | Sample | Status |
|---|---|---|---|
| Naive (unadjusted) | 6.11 | 142,690 | Confounded |
| Linear regression (24 confounders) | 1.26 | 142,690 | Valid |
| Linear regression (literature DAG) | 1.27 | 142,690 | Valid |
| PSM (trimmed) | 3.50 | 138,418 | Improved |
| IPW (original) | 4.15 | 142,690 | Unstable |
| IPW (stabilized) | 3.07 | 138,418 | Improved |
| **AIPW (primary)** | **2.44** [2.23, 2.65] | 138,418 | Best |
 
## Robustness checks
 
| Test | Result | Status |
|---|---|---|
| Random common cause | 0.0006 pp change (p = 0.94) | Pass |
| Placebo treatment | -0.02 pp (p = 0.68) | Pass |
| Data subset | 0.02 pp change (p = 0.19) | Pass |
| E-value | 3.49 | Strong |
| Literature DAG vs. baseline graph | 0.01 pp difference | Validated |
 
An unmeasured confounder would need a risk ratio of **3.49 or more** with both low birth weight and mortality to explain away the effect.
 
## Key takeaways
 
- The naive comparison heavily overstates the effect; most of the raw gap is confounding
- Every adjusted method still finds a **positive effect**, so low birth weight does increase mortality risk
- Comparing several estimators, and fixing overlap and extreme weights, mattered as much as the final number
## Limitations
 
Observational data (strong causal evidence under the stated assumptions, not proof); twins may differ from single births; data from 1989 to 1991 predates modern neonatal care; only first-year mortality; the 2,500 g cutoff hides dose-response effects.
 
## Tech
 
Python, Pandas, NumPy, Scikit-learn (logistic regression propensity model), DoWhy, Matplotlib, Google Colab
 
## Run it
 
Open the notebook in Google Colab and run all cells. The data loads from the CEVAE Twins benchmark CSV files.
 
## References
 
- Almond, Chay and Lee (2005). The Costs of Low Birth Weight. *Quarterly Journal of Economics*
- Louizos et al. (2017). Causal Effect Inference with Deep Latent-Variable Models (CEVAE)
- Sharma and Kiciman (2020). DoWhy: An End-to-End Library for Causal Inference
 
