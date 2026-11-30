---
title: Jinan Taxi Demand
layout: page
---

# Mapping taxi demand in Jinan

**Project 4 of 4** · **Team project** · Status: complete (course submission) ·
[Repository folder](https://github.com/mc652723/data-science-project/tree/main/projects/team-taxi-dashboard)

A six-person CISC7204 project that turns 243 million raw taxi GPS fixes into a trip table,
a map of boarding hotspots and an interactive dashboard. The team was ZENG ZHAORONG,
XIE AN, ZHANG HAOYIN, YING LINGLIN, XI YUHANG and SUN YUANJIAO.

**My contribution:** team scribe from week 2 (coordinator in week 1) — meeting agendas and
records, the task board and four-week milestones, the risk log, and the repository structure
that held the scripts, data products and documents. The pipeline and the dashboard were
built jointly; this page documents the project, it does not claim the whole application.

## Research question

Which temporal and spatial regularities shape Jinan taxi travel between 12 and 18 September
2013, and how can they be shown to a non-technical audience? Three sub-questions follow:
weekday versus weekend demand, the concentration and rhythm of boarding hotspots, and
whether absolute counts and per-kilometre intensity agree after map matching.

## Data

~243 million GPS fixes from ~7,400 licensed taxis over seven consecutive days, served as
seven daily CSV files totalling 13.5 GB, plus hourly weather for the same week. Vehicle
identifiers are de-identified by the provider, there is no driver, passenger or fare
information, and every result is reported in aggregate at grid-cell, road-segment or
district level.

Four defects had to be handled before any analysis: the field description **swaps the
latitude and longitude labels**; coordinates are integers **scaled by 100,000** and speed
is in cm/s; occupancy is **bit 28 of `TFLAG`**, not a 0/1 column; and every record for
12–14 September **appears twice**.

## Method

Streaming cleaning and trip extraction (de-duplicate on vehicle and timestamp, restore
decimal degrees, bounding box and speed bound, cut trips at changes of the occupancy bit,
then trip-level quality control), a 100 m grid with the top 1 per cent of cells merged into
hotspots, geometric map matching of boarding and alighting points, dual ranking by count and
by intensity per kilometre, and an hourly series correlated with weather only after the
within-day cycle is removed. The interface is a Django application with the Baidu Maps API
and ECharts, designed to run offline.

## Findings

[![Dashboard](assets/taxi_dashboard.png)](assets/taxi_dashboard.png)

**The dashboard.** A Baidu Maps base map of Jinan, with UTC, time-range and vehicle query
panels around it and an analysis panel on the left (Chinese interface, as built).

[![Pickup density](assets/taxi_pickup_density.png)](assets/taxi_pickup_density.png)

**Demand is extremely uneven.** Pickup density on a 100 m grid, log colour scale: the
central districts carry two orders of magnitude more pickups than the edges. This is why the
analysis grids before it clusters — raw DBSCAN chained about **93 per cent of all points
into one cluster**, which is equivalent to no clustering at all.

[![Weekday and weekend profile](assets/taxi_weekday_weekend.png)](assets/taxi_weekday_weekend.png)

**The 17:00 dip — cause untested.** Weekday trips fall to 7,567 at 17:00 against 9,512 at
the weekend, so the dip is sharper on a working day. The usual explanation is the driver
shift change, but **this file counts recorded trips only** and carries no measure of how many
taxis were in service, so the explanation stays a hypothesis rather than a finding.

One more methodological point is worth stating: correlating hourly demand with humidity
gives a strong negative coefficient, but **the sign reverses once the within-day cycle is
removed** — the first coefficient was measuring the diurnal rhythm, not the weather. And the
study week was effectively dry (0 mm in the station file, 1.8 mm in ERA5), so no claim about
rain is made.

## Limitation

The map shows **where people got into a taxi, not where they tried and failed**: unmet
demand is invisible in recorded trips, so a sparse area is not evidence that nobody wanted a
ride there. Map matching is point-level rather than trajectory-level, so per-segment speeds
are not estimated and the travel-speed analysis was dropped as unsupportable. Street names
come from today's road network while the travel data are from 2013, so places rebuilt since
then can be mislabelled. The dashboard reads pre-computed CSVs, so it demonstrates the
pipeline's output rather than running it live; the 1.4 GB of processed data is not in the
repository, and `data/README.md` records what each file is and where it comes from.

## Peer review

A classmate reviewed this page and the summary on the home page. They read the research
question the same way it is stated above, found the 100 m grid map the clearest piece, and
pointed out the unmet-demand limitation we had under-stated. Their suggested change was to
relabel the "shift change" annotation as **"17:00 dip — cause untested"** and use the same
wording on the home page, because testing it would need driver schedules or another measure
of taxis in service.

All three points were accepted. The chart is now regenerated from
`data/hourly_trips_week.csv` by `analysis/weekly_profile.py` instead of being pasted from the
team deck, and the limitation above was added in the same pass.

**Commit that addresses it:**
[`8760a14`](https://github.com/mc652723/data-science-project/commit/8760a14)

## Run it

Place `data/` under `code/Jntaxi/static/`, put `code/dc/` on the Python path, then:

```bash
cd code/Jntaxi
python manage.py runserver     # open http://127.0.0.1:8000/
```
