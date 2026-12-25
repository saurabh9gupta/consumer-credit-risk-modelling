# Model Card: Consumer Credit Default Classification

## 1. Model overview

**Model:** Logistic Regression B  
**Model type:** Binary classification  
**Model status:** Independent research / portfolio prototype  
**Selected features:** Origination and borrower characteristics,
excluding the original lender-assigned credit grade.

The model ranks originated loans according to their likelihood of
subsequently receiving an observed Charged Off or Default status.

It is not a 12-month probability-of-default model.

## 2. Intended use

Appropriate uses:
- Educational demonstration of credit risk modelling.
- Comparing statistical and machine-learning classifiers.
- Historical risk ranking and model validation exercises.
- Demonstrating feature engineering, temporal validation,
  calibration and model interpretation.

Inappropriate uses:
- Live credit approval or rejection decisions.
- Setting customer interest rates or credit limits.
- IFRS 9 expected credit loss calculations.
- Basel IRB capital calculations.
- Regulatory reporting or production credit-risk decisions.

## 3. Dataset and target

**Source:** LendingClub accepted loan historical dataset.

The modelling population contains 227,957 resolved loans originated
between 2007 and 2013.

Target:
- Fully Paid: 0
- Charged Off: 1
- Default: 1

Current, late, grace-period and credit-policy exception records
were excluded.

The observed default prevalence in the selected population was
approximately 15.50%.

The target represents eventual observed loan status. It does not
represent default within a fixed 12-month horizon.

## 4. Temporal data split

| Dataset | Origination years | Loans | Defaults | Default rate |
|---|---|---:|---:|---:|
| Training | 2007-2011 | 39,786 | 5,670 | 14.25% |
| Validation | 2012 | 53,367 | 8,644 | 16.20% |
| Out-of-time test | 2013 | 134,804 | 21,024 | 15.60% |

The 2013 sample was kept separate from model fitting and model
selection, and was used for final out-of-time assessment.

## 5. Features and preprocessing

The selected model excludes LendingClub's assigned `grade`.

Inputs include:
- Loan amount, interest rate, instalment and term.
- Annual income, debt-to-income ratio and employment tenure.
- FICO score derived from the reported FICO range.
- Credit history length and credit bureau indicators.
- Revolving utilisation and balance.
- Loan purpose, home ownership, verification status and
  initial listing status.

Feature engineering:
- Log transformation of annual income and revolving balance.
- Credit history length derived from origination date and
  earliest credit line.
- Employment length converted to years.
- Missing-value indicators for employment length and
  months since last delinquency.

Preprocessing:
- Median imputation for numeric variables.
- Robust scaling for numeric variables.
- Most-frequent imputation for categorical variables.
- One-hot encoding of categorical variables.

Preprocessing was fitted on the training dataset.

## 6. Model development

Models compared:
- Logistic Regression.
- Random Forest.
- XGBoost.

The selected model was Logistic Regression B, excluding the
original credit grade, with balanced class weights.

2012 validation performance:

| Metric | Result |
|---|---:|
| ROC-AUC | 0.682 |
| PR-AUC | 0.290 |
| Precision at 0.5 | 23.9% |
| Recall at 0.5 | 68.0% |
| F1 at 0.5 | 0.354 |

Model selection was based on validation performance and the
trade-off between predictive performance and interpretability.

## 7. Probability calibration

Platt scaling was fitted using the 2012 validation predictions
and observed outcomes.

Calibration parameters:
- Intercept: -1.7431
- Slope: 0.8974

2013 test results:

| Metric | Raw model | Calibrated model |
|---|---:|---:|
| ROC-AUC | 0.680 | 0.680 |
| PR-AUC | 0.267 | 0.267 |
| Brier score | 0.262 | 0.125 |
| Log loss | 0.726 | 0.408 |
| Mean predicted score | 51.6% | 17.8% |

The constant validation-rate baseline had a Brier score of 0.132
and log loss of 0.433.

Calibration improved these aggregate metrics. Nevertheless,
the calibrated model overestimated the actual default rate
in every test risk decile.

The mean calibrated score was 17.8%, against an observed
test default rate of 15.6%.

## 8. Out-of-time risk ranking

The calibrated model's 2013 risk decile results showed a
monotonically increasing observed default rate.

- Lowest-risk decile: 3.82% observed default rate.
- Highest-risk decile: 32.42% observed default rate.

At a hypothetical 10% review capacity:
- Loans prioritised: 13,481.
- Defaults identified: 4,370.
- Precision: 32.42%.
- Recall: 20.79%.
- Lift: 2.08x.

These are retrospective ranking statistics, not realised
business outcomes.

## 9. Feature interpretation

Permutation importance identified the strongest contributors
to validation PR-AUC as:
1. Interest rate.
2. Loan term.
3. Annual income.
4. Loan purpose.
5. Loan amount.

The logistic regression coefficients also showed negative
conditional associations for FICO score and log-transformed
annual income, and positive conditional associations for
interest rate and revolving utilisation.

These are model associations, not causal effects.
Correlated predictors can affect coefficient interpretation.

## 10. Limitations and risks

### Outcome definition and censoring
The target is eventual observed loan status rather than a
fixed-horizon default event. Restricting the sample to
resolved loans can create selection and right-censoring bias.

### Population coverage
The dataset contains accepted/originated loans only.
Rejected applicants are not represented.

### Vintage effects
The model was developed using historical 2007-2013 US loan
vintages. Lending standards, borrower characteristics and
macroeconomic conditions can change over time.

### Calibration
Although aggregate Brier score and log loss improved,
the calibrated model continued to overestimate risk
across all ten test deciles.

### Fairness and governance
No formal fairness, protected-group impact, explainability
governance or regulatory validation assessment has been
completed.

### External validity
The results have not been independently replicated on
another lender's portfolio or a more recent dataset.

## 11. Monitoring considerations

A future production-grade study should assess:
- Changes in borrower and loan feature distributions.
- Changes in observed default rates by origination vintage.
- Discrimination and calibration drift.
- Stability of risk ranking across relevant segments.
- Missing-value and data-quality trends.
- Fairness and potential proxy effects.
- Outcome maturity and censoring.
- The impact of alternative target horizons.

## 12. Overall assessment

The selected logistic regression provides a reasonably stable
historical risk ranking across the 2012 validation and 2013
out-of-time samples.

Its probabilities improved after calibration, but residual
overestimation remains.

The model is suitable as an educational portfolio demonstration
of consumer credit classification and validation. It is not
approved or suitable for production underwriting, regulatory
PD estimation or capital calculations.
