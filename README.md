# When Should an Automated Admissions Classifier Abstain?
### Distribution-Free Uncertainty Quantification via Split Conformal Prediction

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25298652.svg)](https://doi.org/10.5281/zenodo.25298652)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MAPIE v1+](https://img.shields.io/badge/MAPIE-v1.0%2B-C84B31)](https://mapie.readthedocs.io/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

**Author:** Mohit Kumar · Independent Researcher (Kurukshetra, Haryana, India)  
**Preprint DOI:** [https://doi.org/10.5281/zenodo.25298652](https://doi.org/10.5281/zenodo.25298652)  
**Author Portfolio:** [https://mohittanvar57-cloud.github.io/](https://mohittanvar57-cloud.github.io/)

---

## Abstract

Automated undergraduate admissions and pathway-routing classifiers increasingly assist academic advisors in triaging applicants across direct-entry, math-upgrading, and foundation tracks. However, standard point-prediction classifiers output a single deterministic label even for borderline applicants whose academic metrics fall near decision thresholds, risking silent misclassification in high-stakes educational advising.

In this benchmark, we evaluate **Split Conformal Prediction (SCP)** as a model-agnostic, distribution-free uncertainty quantification wrapper across **Logistic Regression**, **Random Forest**, and **XGBoost** classifiers on a multi-track international Computer Science admissions dataset ($N = 3,000$). Comparing **Least Ambiguous Classifier (LAC)** and **Adaptive Prediction Sets (APS)** conformity scores across target confidence levels $1 - \alpha \in \{0.85, 0.90, 0.95\}$, we demonstrate:

1. **Finite-Sample Marginal Coverage:** SCP satisfies nominal coverage guarantees on in-distribution applicants ($90.67\%$–$92.67\%$ at $1 - \alpha = 0.90$ under LAC) while maintaining compact prediction sets ($1.11$–$1.46$ tracks out of $3$).
2. **Selective Classification Reliability Gains:** Abstaining on multi-track prediction sets ($\vert{}\hat{C}(X)\vert{} \ge 2$) and escalating borderline profiles to human advisor review lifts accuracy on confident singleton decisions from an **$81.07\%$** XGBoost baseline up to **$94.36\%$** under LAC ($1 - \alpha = 0.95$) and **$99.15\%$** under conservative APS calibration.
3. **Covariate Shift Guardrails:** Stress-testing against a simulated 2027 borderline cutoff shift reveals a $2.10$ to $7.10$ percentage-point coverage drop when exchangeability is violated, establishing concrete recalibration guidelines for deployed admissions tools.

---

## Benchmark Summary (Table I)

| Base Classifier | Base Acc. | Target ($1-\alpha$) | Emp. Cov. (ID) | Mean Set Size | Abstention Rate | Singleton Acc. | Emp. Cov. (Shift) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression (LAC)** | 82.40% | 85% | 86.27% | 1.113 | 11.33% | 84.51% | 80.20% |
| **Logistic Regression (LAC)** | 82.40% | 90% | 90.67% | 1.231 | 23.07% | 87.87% | 85.30% |
| **Logistic Regression (LAC)** | 82.40% | 95% | 95.87% | 1.451 | 45.07% | 92.48% | 93.40% |
| **Random Forest (LAC)** | 79.07% | 85% | 85.60% | 1.119 | 11.87% | 83.66% | 78.80% |
| **Random Forest (LAC)** | 79.07% | 90% | 92.67% | 1.300 | 30.00% | 89.52% | 84.80% |
| **Random Forest (LAC)** | 79.07% | 95% | 95.73% | 1.444 | 44.27% | 92.34% | 92.00% |
| **XGBoost (LAC)** | 81.07% | 85% | 86.80% | 1.123 | 12.27% | 84.95% | 78.90% |
| **XGBoost (LAC)** | 81.07% | 90% | 91.33% | 1.240 | 24.00% | 88.60% | 82.90% |
| **XGBoost (LAC)** | 81.07% | **95%** | **96.93%** | 1.456 | 45.60% | **94.36%** | 92.90% |
| **XGBoost (APS)** | 81.07% | 90% | 99.07% | **1.620** | **61.07%** | 97.60% | 9
