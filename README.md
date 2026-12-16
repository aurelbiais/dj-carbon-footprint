# What is the carbon footprint of DJs travelling to gigs?

A personal data engineering and analytics project: an end-to-end ETL pipeline in Databricks (PySpark + Spark SQL) that models the travel of the world's top 1000 DJs to their gigs and estimates the CO₂ it emits, from 2000 to 2019.

> As a musician, electronic music fan and occasional party tourist, I wanted a more objective look at three questions: how much CO₂ does DJ travel actually emit, is it getting worse, and who bears the largest share?

## Key findings

- **~10,000 tonnes of CO₂ in 2019 alone** from the top 1000 DJs travelling to gigs. That is about the yearly electricity use of 1,500 US homes, or what 260,000 tree saplings capture over 10 years.
- **36× growth between 2004 and 2019.**
- **Each trip got longer, not just more frequent.** Events spread to more countries, and the share of international travel rose from 60% (2004) to 77% (2019).
- **US-based DJs punch above their weight.** Most events are in Europe, so transatlantic trips dominate the emissions flows.
- **No 80/20 rule.** Emissions are only slightly skewed across DJs: almost everyone contributes.

![Travels and emissions over time](docs/charts/01_travels_and_emissions_over_time.png)

## Pipeline

![ETL chain](docs/etl.png)

| Layer | What happens |
|---|---|
| **Sources** | Three inputs: the DJ dataset (JSON), capital-city coordinates from the OpenStreetMap Overpass API, and a country → capital mapping (CSV). Country and capital names are cleaned so the three join. |
| **Staging** | Events are exploded out of each DJ record (`LATERAL VIEW EXPLODE`) into typed `stg_*` tables, then checked for duplicates. |
| **Star schema** | `fact_events` sits at the centre, with `dim_djs`, `dim_countries` and `dim_aliases` around it. `bridge_events_djs` resolves the many-to-many between events and DJs. A DJ with no home country is given the country they play in most. |
| **Data mart** | `dm_travels` holds one row per DJ trip: origin, destination, haversine distance (km) and CO₂ (g). |

### Data model

![Star schema](docs/schema.png)

A star schema fits this analytical, read-heavy workload. The source has no change history, so a Data Vault would add complexity for nothing.

## Method and simplifications

To keep the scope to a weekend:

- Only the trip **to** an event counts, not the trip back.
- Every trip is a **commercial flight**, using the 2019 average emissions per passenger-km from the International Council on Clean Transportation (ICCT).
- Distance runs **capital to capital**, so domestic travel counts as zero.
- One capital per country (sorry, Bolivia).
- If two events are **less than 3 days apart**, the DJ flies straight from one to the next. Otherwise they go home first.

## More charts

| Where DJs travel from and to (trips) | Where DJs travel from and to (CO₂) |
|---|---|
| ![Sankey trips](docs/charts/02_sankey_travels.png) | ![Sankey CO2](docs/charts/03_sankey_co2.png) |

| Event countries and international share | Cumulative CO₂ share by DJ rank |
|---|---|
| ![Countries](docs/charts/04_countries_and_international_share.png) | ![Cumulative](docs/charts/05_cumulative_co2_by_dj.png) |

The full write-up is in [`docs/dj_carbon_footprint_case_study.pdf`](docs/dj_carbon_footprint_case_study.pdf).

## Data sources

- **Resident Advisor top 1000 DJs (Kaggle)**: name, followers, aliases, home country and events for the top 1000 DJs on Resident Advisor in 2019, scraped with BeautifulSoup. File: `data/ra_top_1000_data_set.json`.
- **[OpenStreetMap Overpass API](https://overpass-api.de/)**: every capital city with its latitude and longitude, queried live.
- **Countries and capitals (CSV)**: maps each country to its capital. File: `data/countries.csv`.
- **ICCT**: average CO₂ per passenger-km on commercial flights in 2019.

## How to run it

Built on **Databricks Community Edition** (free).

1. Import `dj_carbon_footprint.ipynb` into your workspace.
2. Upload the data through **+ New → Table**: `data/ra_top_1000_data_set.json` and `data/countries.csv`. They land in `/FileStore/tables/`.
3. Upload the diagrams through **File → Upload data to DBFS**: `docs/etl.png` and `docs/schema.png`. They land in `/FileStore/shared_uploads/<your-email>/`.
4. Attach a cluster and **Run all**. The first cell clears the default Hive warehouse, so use a workspace you don't mind wiping.

## Repository layout

```
.
├── dj_carbon_footprint.ipynb   # ETL + analysis notebook (Databricks)
├── data/                       # raw inputs (JSON, CSV)
└── docs/
    ├── etl.png                 # pipeline diagram
    ├── schema.png              # star schema
    ├── charts/                 # result charts
    └── dj_carbon_footprint_case_study.pdf
```

## Tech stack

Databricks · PySpark · Spark SQL · Delta tables · pandas · OpenStreetMap Overpass API
