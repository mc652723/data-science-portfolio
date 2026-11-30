---
title: Portfolio
layout: page
---

## About me

I am **XIE AN** (MC652723), a postgraduate student at the **University of Macau**
taking CISC7204 Data Science. I work in Python with pandas, NumPy and Matplotlib,
and I care about analyses that another person can run from the README without asking
me a single question.

Each project below has its own page, a repository folder with the notebook that
produces every figure, and a README that states what the data cannot support.

## Technical skills

- **Languages:** Python, SQL, Markdown
- **Data analysis:** pandas, NumPy — cleaning, group comparisons, exploratory analysis
- **Visualisation:** Matplotlib — scatter, grouped bar, heat map, diagnostic plots
- **Modelling:** linear regression in log space, interaction terms, train/test evaluation
- **Workflow:** Git, GitHub, JupyterLab, reproducible project structure

## Projects

### 1. What Drives Medical Insurance Charges?

*Which policyholder attributes are associated with annual charges, and how does smoking
change the effect of BMI?*

[![Charges versus BMI, split by smoking status](assets/charges_vs_bmi_by_smoker.png)](medical-insurance.html)

Smoking is the dominant factor — a 4.7× gap in median charges — and BMI only raises cost
for smokers: each BMI point adds $1,471 for a smoker and $76 for a non-smoker.

**[Read the full project →](medical-insurance.html)**

---

### 2. When Do US Domestic Flights Run Late?

*When do departure delays concentrate during the day, and how much do they vary by
carrier and airport?*

[![Delay by scheduled hour](assets/flight_delays_by_hour.png)](flight-delays.html)

Delay builds from 5.3% at 06:00 to 26.3% at 20:00, and the same gradient appears in
every month of the sample — the schedule, not the season.

**[Read the full project →](flight-delays.html)**

---

### 3. Did US Car Sales Fall in Recessions?

*How do car sales behave in recessions, and do the usual macro indicators track them?*

[![Monthly car sales with recessions shaded](assets/car_sales_recessions.png)](auto-sales.html)

Recession months average 5,458 units against 14,774 in normal months, and sports and
executive cars fall furthest (−76% and −75%) while super-minis fall least (−46%).

**[Read the full project →](auto-sales.html)**

---

### 4. Mapping Taxi Demand in Jinan *(team project)*

*Which temporal and spatial regularities shape taxi travel in Jinan, and how can they be
shown to a non-technical audience?*

[![Dashboard](assets/taxi_dashboard.png)](taxi-dashboard.html)

243 million GPS fixes from about 7,400 taxis became a trip table, a hotspot map and an
offline dashboard. Boarding demand is two orders of magnitude denser in the centre, and the
17:00 dip is sharper on weekdays — cause untested, since the data carry no count of taxis
in service.

Six-person coursework project; I was the team scribe from week 2.

**[Read the full project →](taxi-dashboard.html)**

## What I will improve next

1. Validate the flight-delay gradient on a single year, because the 1987–2020 pool mixes
   carriers that no longer exist.
2. Test a gradient-boosted model against the insurance regression under the same 10-fold
   protocol, so the comparison is like for like.
3. Detrend the car-sales series before correlating it with the macro indicators, so the
   coefficients describe a relationship rather than a shared drift.
4. Test the taxi project's 17:00 dip against a measure of taxis in service, because the
   current data cannot separate supply from demand — the point a classmate raised in review.
