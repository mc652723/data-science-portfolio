---
title: Medical Insurance Charges
layout: page
---

# What drives annual medical insurance charges?

**Project 1 of 3** · Status: **complete** · [Repository folder](https://github.com/mc652723/data-science-project/tree/main/projects/medical-insurance)

## Research question

Which policyholder attributes — age, body mass index, smoking status, number of children,
sex and region — are associated with annual medical insurance charges, and how does
smoking status change the relationship between BMI and cost?

## Data

2,772 source records from the IBM Skills Network teaching dataset for *Data Analysis with
Python* (DA0101EN), carrying seven fields with no names, identifiers or dates of birth.
After removing the header-less import problems, `?` missing values and **1,435 exact
duplicate rows**, 2,761 policyholder records remain.

## Method

Cleaning and group comparisons first, then a compact model in log space: age, BMI, smoker
status, an explicit **BMI × smoker interaction**, children, gender and region, evaluated
with 10-fold cross-validation and a held-out fifth.

## Findings

[![Charges versus BMI, split by smoking status](assets/charges_vs_bmi_by_smoker.png)](assets/charges_vs_bmi_by_smoker.png)

**The same BMI increase costs almost nothing for a non-smoker and a great deal for a
smoker.** Fitted slopes are **+$76 per BMI point** for non-smokers against **+$1,471** for
smokers, and the correlation between BMI and charges is **0.08 versus 0.81**.

[![Median charges by age band and smoking status](assets/median_charges_by_age_and_smoker.png)](assets/median_charges_by_age_and_smoker.png)

**The smoking gap holds at every age.** The median smoker pays 4.7 times the median
non-smoker ($34,780 against $7,345), and the relative penalty narrows with age only because
non-smokers' costs climb faster.

[![Predicted versus actual charges](assets/predicted_vs_actual.png)](assets/predicted_vs_actual.png)

**A compact model generalises.** Mean R² = **0.78 (SD 0.04)** across 10-fold
cross-validation, with every fold between 0.69 and 0.84; the held-out fifth reaches 0.76,
with wider error for the most expensive policies.

| Finding | Evidence |
|---|---|
| Smoking dominates | 4.7× gap in median charges, present in every age band |
| BMI only matters for smokers | +$76 vs +$1,471 per BMI point; r = 0.08 vs 0.81 |
| Age raises cost for both | About +3.5% per year, never closing the smoking gap |
| Region and children are weak | Region medians span ~$1,300; no monotone pattern by children |

## Limitation

The data are observational and come from a single insurer's book of business, so the
coefficients describe association, not what would happen if a policyholder stopped smoking
or lost weight. With no diagnosis, provider or time fields, unmeasured case mix stays in
the residual, and the eleven dropped records are not analysed separately.

## Run it

```bash
pip install -r requirements.txt
jupyter lab notebooks/insurance_cost_analysis.ipynb   # Run All
```

The notebook is executed in the repository, so every figure above is reproduced by running
it; it needs no network access.
