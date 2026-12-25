# Consumer Credit Risk & Default Modelling

An independent portfolio project exploring historical consumer credit
risk modelling using LendingClub loan performance data.

The project covers data preparation, binary default classification,
model comparison, temporal validation, probability calibration,
feature interpretation and out-of-time testing.

## Project objective

Develop and evaluate a statistical model that ranks originated loans
according to their likelihood of subsequently experiencing an observed
default outcome.

This is a historical classification exercise. It is not a production
underwriting model or a regulatory 12-month probability-of-default model.

## Dataset

LendingClub accepted loan data covering historical loan originations.

Source:
- https://www.kaggle.com/datasets/wordsforthewise/lending-club
- https://huggingface.co/datasets/codesignal/lending-club-loan-accepted

The raw dataset is not included in this repository.

The modelling population consists of 227,957 resolved loans originated
between 2007 and 2013.

Target definition:
- Fully Paid = 0
- Charged Off / Default = 1

Current, late, grace-period and credit-policy exception records were
excluded from the initial modelling cohort.

## Methodology

Three classification approaches were evaluated:

1. Logistic Regression
2. Random Forest
3. XGBoost

The selected benchmark was Logistic Regression without the original
LendingClub-assigned credit grade.

The models were assessed using chronological data splits:

| Dataset | Origination years | Loans |
|---|---|---:|
| Training | 2007-2011 | 39,786 |
| Validation | 2012 | 53,367 |
| Out-of-time test | 2013 | 134,804 |

The training period was used for fitting. The validation period was
used for model comparison and calibration. The 2013 vintage was
reserved for final out-of-time evaluation.

## Selected model results

2012 validation:
- ROC-AUC: 0.682
- PR-AUC: 0.290
- Precision at 0.5: 23.9%
- Recall at 0.5: 68.0%

2013 out-of-time test:
- ROC-AUC: 0.680
- PR-AUC: 0.267
- Calibrated Brier score: 0.125
- Calibrated log loss: 0.408
- Observed default rate: 15.60%

Platt scaling was fitted using 2012 validation predictions and outcomes.
The calibrated model improved Brier score and log loss compared with
both the raw model and a constant validation-rate benchmark.

However, the calibrated model still overestimated the observed default
rate across all ten test risk deciles.

## Operational capacity analysis

At a hypothetical 10% review capacity in the 2013 test sample:

- Loans prioritised: 13,481
- Historical defaults identified: 4,370
- Precision: 32.42%
- Recall: 20.79%
- Lift over the overall default rate: 2.08x

These results are retrospective ranking scenarios, not evidence of
actual operational or lending-policy outcomes.

## Repository contents

- `notebooks/`: analysis notebook
- `outputs/`: model comparisons, calibration, coefficients,
  feature importance and review-capacity results
- `models/`: serialised selected model and calibration mapping
- `documentation/`: model card and supporting documentation

## Important limitations

- The target is eventual observed loan status, not a fixed-horizon
  default event.
- Only originated loans with resolved outcomes were included.
- Excluding unresolved loans may introduce selection and
  right-censoring bias.
- Rejected applicants are not represented.
- The dataset reflects historical US lending vintages.
- Calibration transfer from 2012 to 2013 was imperfect.
- No regulatory validation, fairness assessment or independent
  external validation has been performed.

The model must not be used to make real lending, credit approval,
capital adequacy or regulatory reporting decisions.

## Reproducibility

Install the packages listed in `requirements.txt`.

Obtain the source dataset separately, subject to its source terms,
and configure the notebook's dataset path before running the analysis.

The saved model artefact is provided for research and reproducibility,
not production deployment.
