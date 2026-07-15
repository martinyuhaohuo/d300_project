# LASSO Regularization for Multi-Period Difference-in-Differences

The project evaluates the finite-sample performance of LASSO-regularized nuisance-function estimation in a multi-period Difference-in-Differences (DiD) framework with staggered treatment adoption.

The analysis focuses on settings in which parallel trends hold only after conditioning on a sparse set of covariates and the number of available covariates is large relative to the sample size.

This repository contains the code for the simulation study.

## Research Question

Can LASSO regularization improve the performance of multi-period DiD estimators when the nuisance functions are estimated using high-dimensional covariates?

The project compares regression adjustment, inverse probability weighting, and augmented inverse probability weighting estimators under different levels of covariate dimensionality and overlap.

## Estimators

The simulation evaluates the following group-time average treatment effect on the treated, or group-time ATT, estimators:

- **RA LASSO**: regression adjustment with a LASSO outcome model
- **IPW LASSO**: inverse probability weighting with a logistic LASSO propensity-score model
- **AIPW LASSO**: augmented inverse probability weighting with LASSO nuisance models, without cross-fitting
- **AIPW CF**: AIPW with LASSO nuisance models and cross-fitting
- **AIPW OLS**: AIPW with unregularized OLS and logistic regression
- **IPW ORACLE**: IPW using the true generalized propensity scores

The LASSO penalty parameters are selected using five-fold cross-validation.

## Simulation Design

The data-generating process contains:

| Parameter | Value |
|---|---|
| Number of units | 1,000 |
| Number of periods | 5 |
| Treatment cohorts | 2, 3, 4, and 5 |
| Covariate dimensions | 100, 200, and 500 |
| Relevant covariates | 20 |
| Monte Carlo repetitions | 500 |
| Cross-validation folds | 5 |

The generated data form a balanced panel with 5,000 observations in each simulation repetition.

Treatment timing is assigned using a multinomial logistic model. Earlier-treated cohorts systematically differ from later-treated cohorts in their relevant pretreatment covariates. Because these covariates affect untreated outcome trends, unconditional parallel trends do not hold, while conditional parallel trends hold by construction.

There is no never-treated cohort. Not-yet-treated units are therefore used as the comparison group.

## Main Findings

The simulation produces four main findings:

1. **RA LASSO and IPW LASSO exhibit noticeable regularization bias.**

   Shrinkage in the nuisance-function estimates enters these estimators directly and can generate substantial bias.

2. **AIPW estimators are considerably less sensitive to regularization bias.**

   Both AIPW LASSO and AIPW CF generally exhibit limited finite-sample bias because the AIPW score satisfies Neyman orthogonality.

3. **LASSO improves precision in high-dimensional settings.**

   When the covariate dimension increases, AIPW LASSO and AIPW CF are more stable than AIPW with unregularized nuisance estimation. The advantage is especially clear when the number of covariates is large.

4. **LASSO does not solve weak-overlap problems.**

   Estimates become more biased and dispersed at later horizons for early-treated cohorts because fewer comparable not-yet-treated observations remain. Extreme propensity-score weights reduce the stability of IPW-based estimators.

In this simulation, cross-fitting does not substantially improve the finite-sample performance of AIPW LASSO. However, cross-fitting remains theoretically preferable in applications with more flexible nuisance estimators or weaker sparsity conditions.

## Installation

Create the Conda environment:

conda env create -f environment.yml

Activate the environment:

conda activate d300

Open the script.ipynb and execute the code in order.