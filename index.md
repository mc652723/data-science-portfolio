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

**Repository:** [projects/medical-insurance](https://github.com/mc652723/data-science-project/tree/main/projects/medical-insurance)

### When Do US Domestic Flights Run Late?

**Research question:** During the scheduled day, when do departure delays concentrate,
and how much do they vary by carrier and by origin airport?

![Share of departures delayed by scheduled hour](assets/flight_delays_by_hour.png)

**What the visualization shows.** Delay is not spread evenly across the day — it builds.
At 06:00 only 5.2 per cent of departures leave at least fifteen minutes late; by 20:00
the figure is 26.3 per cent. Evening flights (18:00–20:59) are late 25.5 per cent of the
time against 5.8 per cent for the early morning, which is the signature of a schedule
that reuses the same aircraft from morning to night.

![Delay rate by month and scheduled hour](assets/flight_delays_month_hour.png)

**The pattern repeats in every month.** The month-by-hour map shows the same
morning-to-evening gradient in January and in July, so the build-up follows the daily
schedule rather than the season; summer simply sits a little higher on the same gradient.

Across 26,498 operated flights the network average is 17.1 per cent, with a mean delay of
10.4 minutes. Carriers differ by more than a factor of two — from 13.0 per cent to 25.3
per cent late — and origin airports differ as well (JFK 23.2 per cent), but neither
spread is as large as the spread across the hours of the day.

**Status:** Completed (November 2026)

**Repository:** [projects/flight-delays](https://github.com/mc652723/data-science-project/tree/main/projects/flight-delays)

### Did US Car Sales Fall in Recessions?

**Research question:** How do US automobile sales behave during recessions, and do the
usual macro indicators — unemployment, GDP growth and consumer confidence — track the
same swings?

![Monthly car sales with recessions shaded](assets/car_sales_recessions.png)

**What the visualization shows.** Recession months sit visibly below the rest of the
series, and the rebound afterwards is quick. Across 528 months from 1980 to 2023, normal
months average 14,774 units against 5,458 in recession months — a 2.7× gap.

![Mean sales by vehicle type in and out of recession](assets/car_sales_by_type.png)

**Not every category falls equally.** Sports cars (−76%) and executive cars (−75%) lose
the most in a recession, super-minis the least (−46%): the discretionary end of the range
goes first.

The individual macro indicators are weaker than the recession flag itself — the strongest
monthly correlation is unemployment at about −0.23, and GDP, growth and confidence all
sit below 0.1 in absolute value. That gap is the finding: the label captures the episode
while any single monthly indicator is a noisy proxy for it.

**Status:** Completed (November 2026)

**Repository:** [projects/auto-sales](https://github.com/mc652723/data-science-project/tree/main/projects/auto-sales)

## What I will improve next

1. Test a gradient-boosted model against the linear baseline under the same 10-fold
   protocol, so the comparison is like for like.
2. Report prediction error by charge decile, to quantify how far the model
   under-predicts the most expensive policies.
3. Add a sensitivity analysis for the eleven dropped records instead of discarding
   them silently.
