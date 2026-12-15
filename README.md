# Predicting When Countries Go Green

How far along is each country's electricity transition, and when — on its current trajectory —
will it get there? This project builds a **Green Electricity Index (GEI)** from Our World in Data's
energy dataset, groups countries by the shape of their transition, and extrapolates each one
forward to estimate the year it crosses a 75% threshold.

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
| Preparation | Filter to the ten countries and to 2002 onward, forward- and back-fill missing generation values within each country, then compute GEI per country-year. |
| Clustering | K-Means over each country's standardised GEI time series, so countries group by the *shape* of their trajectory rather than by their current level. |
| Forecasting | A linear trend is fitted to each country's GEI history and extended forward to find the year it reaches 0.75. |

![Green Electricity Index from 2002 onward for the ten countries](docs/images/gei_over_time.png)

## Results

**Three transition profiles.** The clusters separate cleanly by starting level and slope:

| Cluster | Countries | GEI around 2002 | Trajectory |
|---|---|---|---|
| Already green | Brazil, Canada, Norway | ~0.93 | Flat and high |
| Late transitioning | China, Germany, Japan, UK, US | ~0.45 | Steady climb |
| Fossil-heavy | Australia, India | ~0.21 | Low, slowly rising |

![K-Means clustering of countries by the shape of their GEI trajectory](docs/images/country_clusters.png)

**Projected year of crossing GEI 0.75**, from each country's fitted trend:

| Country | Projected year |
|---|---|
| United Kingdom | 2023 |
| Germany | 2029 |
| Australia | 2041 |
| China | 2042 |
| United States | 2046 |

![Linear GEI projections toward the 0.75 threshold](docs/images/gei_forecast_2030.png)

The global GEI across these ten countries in the most recent year of the data came out at
**0.5862**, subject to the counting issue noted below.

## Known issues

Recorded here because the numbers above depend on them, and each is a contained fix.

- **Green generation is double-counted.** `low_carbon_electricity` is OWID's own total for
  renewables plus nuclear, and the feature list sums it alongside each of those components. Green
  generation is therefore counted roughly twice while fossil is counted once, which pushes every
  GEI value upward. Dropping `low_carbon_electricity` from the list, or using it on its own instead
  of the components, resolves it.
- **The forecast extrapolates in both directions.** Canada comes back as 1966, because a line
  fitted to a country that was already above the threshold crosses it in the past. Brazil, Norway
  and Japan return no year at all and are reported as "unlikely to turn green by 2050" — but Brazil
  and Norway are the two greenest countries here. A country already above 0.75 needs to be marked
  as such before the trend is extended.
- **A linear trend is a thin model for an S-shaped transition.** Technology adoption tends to be
  slow, then steep, then saturating; a straight line will be optimistic early and pessimistic late.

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
