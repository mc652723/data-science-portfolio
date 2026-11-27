---
title: Car Sales and Recessions
layout: page
---

# Did US car sales fall in recessions?

**Project 3 of 3** · Status: **complete** · [Repository folder](https://github.com/mc652723/data-science-project/tree/main/projects/auto-sales)

## Research question

How do US automobile sales behave during recessions, and do the usual macro indicators —
unemployment, GDP growth and consumer confidence — track the same swings?

## Data

2,112 rows covering **528 months** from January 1980 to December 2023, with five vehicle
types across four cities per month, a recession flag and the macro indicators. Each month
has several rows and the macro columns repeat across them, so the analysis sums sales to
one row per month and keeps a single copy of each macro value.

## Findings

[![Monthly sales with recessions shaded](assets/car_sales_recessions.png)](assets/car_sales_recessions.png)

**Recession months are a different regime.** Mean sales are **14,774 units in normal
months against 5,458 in recession months** — a 2.7× gap — and the rebound after each
recession is quick.

[![Mean sales by vehicle type](assets/car_sales_by_type.png)](assets/car_sales_by_type.png)

**Not every category falls equally.** Sports cars (−76 per cent) and executive cars
(−75 per cent) lose the most; super-minis lose the least (−46 per cent). The discretionary
end of the range goes first.

| Finding | Evidence |
|---|---|
| Recessions cut the market by two-thirds | 14,774 vs 5,458 units per month (2.7×) |
| Discretionary models are most cyclical | Sports −76%, Executive −75%, SuperMini −46% |
| The label beats the indicators | Strongest monthly correlation is unemployment at −0.23; GDP, growth and confidence all below 0.1 |
| Seasonality is strong | December averages 8,508 units against roughly 1,100–2,500 in quiet months |

The gap between the recession flag and the individual indicators is itself the finding:
the label captures the episode, while any single monthly indicator is a noisy proxy for it.

## Limitation

Sales are nominal teaching units rather than real registrations, and the series changes
level over four decades, so every correlation here describes co-movement, not a causal
effect — a proper test would detrend or difference the series first. The macro columns
repeat across vehicle types and cities, so they carry no within-month variation, and the
recession flag is coarse: it says whether a month is in a recession, not how deep it was.

## Run it

```bash
pip install -r requirements.txt
jupyter lab notebooks/auto_sales_analysis.ipynb   # Run All
```

The notebook is executed in the repository and regenerates all four figures; it needs no
network access.
