---
title: US Flight Delays
layout: page
---

# When do US domestic flights run late?

**Project 2 of 3** · Status: **complete** · [Repository folder](https://github.com/mc652723/data-science-project/tree/main/projects/flight-delays)

## Research question

During the scheduled day, when do departure delays concentrate, and how much do they vary
by carrier and by origin airport?

## Data

27,000 flight records from the US Department of Transportation *Airline On-Time
Performance* tables (public record; no passenger or booking information), sampled from 1987
to 2020 and covering 33 reporting carriers and 316 origin airports. 447 cancellations are
counted separately, leaving **26,349 operated departures** in the analysis.

`CRSDepTime` is an `HHMM` integer, so the scheduled hour is `// 100 % 24`. The hours before
05:00 hold only a handful of flights each — two late aircraft there read as a 50 per cent
delay rate — so every hourly result is restricted to **05:00–23:00**.

## Findings

[![Delay by scheduled hour](assets/flight_delays_by_hour.png)](assets/flight_delays_by_hour.png)

**Delay builds through the day.** 5.3 per cent of departures at 06:00 leave at least
fifteen minutes late, against **26.3 per cent at 20:00**. Evening flights (18:00–20:59) are
late 25.5 per cent of the time; early-morning flights (06:00–07:59) 5.9 per cent.

[![Delay rate by month and hour](assets/flight_delays_month_hour.png)](assets/flight_delays_month_hour.png)

**The gradient repeats in every month.** Because the morning-to-evening build-up appears in
January and in July alike, it follows the daily schedule rather than the season — what a
schedule that reuses the same aircraft all day would produce.

| Finding | Evidence |
|---|---|
| Network baseline | 17.2% of departures delayed ≥ 15 min; mean delay 10.4 min |
| The day matters most | 5.3% at 06:00 → 26.3% at 20:00; 5.9% vs 25.5% for the two windows |
| Carriers differ | 13.0% to 25.3% late across carriers with 300+ flights |
| Airports differ, less | JFK tops the ranking at 23.4%, against the 17.2% average |

## Limitation

The extract pools flights from 1987 to 2020, so airline mergers, reporting changes and the
2020 collapse in traffic are mixed together; the carrier ranking describes this sample
rather than rating service. Cancellations are excluded from the delay statistics, the
sample is a small fraction of all US departures, and the file carries no weather,
air-traffic-control or aircraft-rotation data — so the evening build-up is an **association
with the schedule, not a demonstrated cause**.

## Run it

```bash
pip install -r requirements.txt
jupyter lab notebooks/flight_delay_analysis.ipynb   # Run All
```

The notebook is executed in the repository and regenerates all four figures; it needs no
network access.
