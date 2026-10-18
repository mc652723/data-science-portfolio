---
title: Data Science Portfolio
layout: page
---

## About me

I am **XIE AN** (MC652723), a postgraduate student at the **University of Macau**
taking CISC7204 Data Science. I work in Python with pandas, NumPy and Matplotlib,
and I care about analyses that another person can run from the README without asking
me a single question.

## Technical skills

- **Languages:** Python, SQL, Markdown
- **Data analysis:** pandas, NumPy — cleaning, group comparisons, exploratory analysis
- **Visualisation:** Matplotlib — scatter, grouped bar, diagnostic plots
- **Modelling:** linear regression in log space, interaction terms, train/test evaluation
- **Workflow:** Git, GitHub, JupyterLab, reproducible project structure

## Project showcase

### What Drives Medical Insurance Charges?

**Research question:** Which policyholder attributes are associated with annual
medical insurance charges, and how does smoking status change the relationship
between body mass index (BMI) and cost?

![Charges versus BMI, split by smoking status](assets/charges_vs_bmi_by_smoker.png)

**What the visualization shows.** The same BMI increase costs almost nothing for a
non-smoker and a great deal for a smoker. Fitted slopes are +$76 per BMI point for
non-smokers against +$1,471 for smokers, and the correlation between BMI and charges
is 0.08 versus 0.81. Smoking is not merely an additive risk factor — it multiplies
the cost of excess weight.

Across 2,761 cleaned records, the median smoker pays 4.7 times the median non-smoker
($34,780 vs $7,345), and the gap holds at every age. A compact log-linear model with
an explicit smoking × BMI interaction explains about three quarters of the variation
in charges: mean R² = 0.78 (SD 0.04) across 10-fold cross-validation, with every fold
between 0.69 and 0.84. Region and number of children add little.

**Status:** Completed (October 2026)

**Repository:** [mc652723/data-science-project](https://github.com/mc652723/data-science-project)

## What I will improve next

1. Test a gradient-boosted model against the linear baseline under the same 10-fold
   protocol, so the comparison is like for like.
2. Report prediction error by charge decile, to quantify how far the model
   under-predicts the most expensive policies.
3. Add a sensitivity analysis for the eleven dropped records instead of discarding
   them silently.
