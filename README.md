# Predicting When Countries Go Green

How far along is each country's electricity transition, and when — on its current trajectory —
will it get there? This project builds a **Green Electricity Index (GEI)** from Our World in Data's
energy dataset, groups countries by the level and path of their transition, and extrapolates
each one forward to estimate the year it crosses a 75% threshold.

```
GEI = green electricity generation / total electricity generation
```

Green covers solar, wind, hydro, nuclear, biofuel and other renewables; fossil covers coal, oil and
gas. The analysis runs from 2002 onward, since coverage before then is too sparse to trend.

## Scope

Ten countries, chosen to span the range of transition stages: **Australia, Brazil, Canada, China,
Germany, India, Japan, Norway, the United Kingdom and the United States.**

## Method

| Step | What happens |
|---|---|
| Preparation | Filter to the ten countries and to 2002 onward, forward- and back-fill missing generation values within each country, then compute GEI per country-year. The result is checked against OWID's own low-carbon share. |
| Clustering | K-Means over the countries' GEI time series, standardised within each year, so countries group by how green they are relative to each other across the period. |
| Forecasting | A linear trend is fitted to each country's GEI history and extended forward to find the first year it is at or above 0.75. Countries already there are reported as such. |

![Green Electricity Index from 2002 onward for the ten countries](docs/images/gei_over_time.png)

## Results

Figures below use OWID data up to 2025.

**Three transition profiles.** The clusters separate mainly by level:

| Cluster | Countries | Mean GEI in 2002 | Trajectory |
|---|---|---|---|
| Already green | Brazil, Canada, Norway | ~0.87 | Flat and high |
| Transitioning | Germany, UK, US | ~0.30 | Steady climb |
| Fossil-heavy | Australia, China, India, Japan | ~0.20 | Low; rising except in Japan, which fell sharply after 2011 and is still recovering |

![K-Means clustering of countries by GEI trajectory](docs/images/country_clusters.png)

**When each country reaches GEI 0.75**, from its fitted trend:

| Country | GEI in 2025 | Projected year |
|---|---|---|
| Norway | 0.99 | Already there |
| Brazil | 0.89 | Already there |
| Canada | 0.77 | Already there |
| United Kingdom | 0.64 | 2031 |
| Germany | 0.59 | 2044 |
| Australia | 0.39 | After 2050 (2059) |
| China | 0.42 | After 2050 (2063) |
| United States | 0.43 | After 2050 (2074) |
| India | 0.27 | After 2050 (2210) |
| Japan | 0.33 | No upward trend over 2002–2025 |

Years far beyond 2050 only show that the current pace is too slow; they are not forecasts.

![Predicted GEI in 2030 from each country's linear trend](docs/images/gei_forecast_2030.png)

Taking the ten countries together, GEI in 2025 was **0.4394**.

## Running it

```bash
pip install -r requirements.txt
```

Download `owid-energy-data.csv` from [Our World in Data's energy
repository](https://github.com/owid/energy-data) and place it beside the notebook, then run
`notebooks/gei_analysis.ipynb`.

## Next steps

- Weight the index by emissions intensity rather than treating every green source as equivalent.
- Replace the linear trend with a logistic fit, which matches how adoption curves actually behave.
- Extend beyond ten countries now that the pipeline is in place.
- Bring in economic and demographic variables to explain *why* trajectories differ.

## Data

Our World in Data, *Energy dataset*. Licensed under CC BY by OWID; not redistributed here.
