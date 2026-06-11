# HR Analytics — Adoption Prediction & Segmentation

Predicting **HR-analytics adoption** from an employee survey and segmenting respondents,
using a Technology–Organization–Environment (TOE) feature framework.

🔗 **Repo:** https://github.com/TrietCao/hr-analytics-adoption-prediction

## Problem
Why do some organizations adopt HR-analytics systems and others don't? The project models
adoption from survey responses and groups respondents to surface distinct adoption profiles.

## Data
- `surveyresult.xlsx` — **42** labeled responses (model development)
- `validation_survey.xlsx` — **180** labeled responses (external validation only)

Features are Likert-scale (1–5) items grouped under TOE: perceived usefulness, compatibility,
ease of use, data quality, top-management support, IT infrastructure, financial readiness,
training & development, competitive pressure, and more. Target: adoption (yes/no).

## Approach
1. Schema validation — enforce the 1–5 scale and check for missing/duplicate responses
2. **Regularized Logistic Regression**, model selected by mean **ROC-AUC** with repeated CV
3. Report **balanced accuracy** (the external validation set is imbalanced)
4. Interpret **standardized coefficients** to rank which factors drive adoption
5. **K-Means** segmentation of respondents *without* using the adoption label

## Results
Logistic Regression reached ~**66.7%** holdout accuracy. Standardized coefficients showed that
**technological and individual factors** dominate the adoption decision, and the unsupervised
segmentation revealed interpretable respondent groups for targeted change-management.

A slide summary is in [`HR_Analytics_Project.pptx`](HR_Analytics_Project.pptx).

## Run it
```bash
pip install -r requirements.txt
jupyter notebook HR_Analytics.ipynb
```

## Stack
Python · pandas · scikit-learn (Logistic Regression, K-Means) · matplotlib / seaborn
