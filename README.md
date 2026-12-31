
# Ensemble Feature Ranking for Explainable Machine Learning in Metabolomics

## Overview

Feature importance rankings obtained from machine learning models can vary depending on the selected model and explainable artificial intelligence (XAI) method. This project investigates how multiple explanation techniques can be combined to support model interpretation and feature prioritization in high-dimensional data.

The study uses tear metabolomics data from cataract patients with and without dry eye disease, combining classical machine learning, explainable AI, ensemble feature ranking, and statistical modeling.

**[Technical Report (PDF)](docs/ensemble-feature-ranking.pdf)**

## Methodology

- **Dataset:** 81 observations and 2,861 metabolite features, combining positive and negative ionization metabolomics data.
- **Model evaluation:** Comparative analysis of seven machine learning algorithms and two baseline classifiers using nested stratified cross-validation and hyperparameter optimization.
- **Explainable AI:** Application of SHAP, permutation importance, and Accumulated Local Effects (ALE) across Logistic Regression, Random Forest, and AdaBoost.
- **Ensemble feature ranking:** A proposed Borda count-based approach for aggregating feature importance rankings across nine model–explanation combinations.
- **Statistical analysis:** Linear mixed-effects modeling to investigate sources of variability in feature importance scores.
- **Feature selection:** Evaluation framework for investigating classification performance using reduced-dimensionality feature sets.

## Key Findings

The explainability experiments produced 25,749 feature importance scores across nine combinations of machine learning models and XAI methods.

Exploratory mixed-effects analysis identified the following variance components:

| Component | Estimated Variance |
|---|---:|
| Machine learning model | 0.002427 |
| XAI method | 0.001086 |
| Residual | 0.004466 |

Within the evaluated combinations, the estimated variability associated with machine learning model selection was approximately 2.23 times greater than that associated with XAI method selection.

These findings highlight the importance of considering both model selection and explanation methodology when investigating feature importance.

## Implementation

| Notebooks | Description |
|---|---|
| `main_best_tuning_classification.ipynb`, `tuning_train_set.ipynb` | Classification and hyperparameter optimization |
| `rf_shap.ipynb`, `adaboost_shap.ipynb` | SHAP experiments |
| `lr_permu.ipynb` | Permutation importance |
| `models_ale.ipynb`, `rf_ale.ipynb` | Explainability experiments |
| `prepare_data.ipynb` | Importance score normalization and rank aggregation preparation |
| `mixed_effect_r.ipynb` | Statistical mixed-effects analysis |
| `ev_test_classification_union_cut_offs.ipynb` | Feature subset evaluation |
| `lr_ce.ipynb` | Counterfactual explanation experiments |

## Technologies

Python · R · scikit-learn · XGBoost · SHAP · Alibi · Pandas · NumPy · lme4 · lmerTest · Jupyter Notebook

## Related Research and Documentation

- [Technical research report](docs/ensemble-feature-ranking.pdf)
- [Original dataset and classification implementation](https://github.com/sajadamouei/classification-metabolomics)
- [Published metabolomics classification study](https://doi.org/10.3390/diagnostics14232696)

## License

This repository is available under the MIT License.
