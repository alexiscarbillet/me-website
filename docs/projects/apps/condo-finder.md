---
title: Condo Finder
description: A Python geospatial pipeline that scores Canadian condos on transit, groceries, parks, safety, noise and flood risk, using open data and real walking routes.
---

# Condo Finder

![Condo Finder icon: a building in a map pin](../../assets/app-icons/condo-finder.svg){ .platform-logo }

A geospatial pipeline that ranks Canadian condos by what is around them, using open data.

`Python` `GeoPandas` `Shapely` `OSMnx` `OpenStreetMap` `GTFS` `Leaflet`

## Project overview

**Condo Finder** gives each condo a livability score from 0 to 100, then a value index: livability points per $100,000. It reads the public property data of ten cities: Calgary, Edmonton, Winnipeg, Vancouver, Montreal, Quebec City, Halifax, Moncton, Saint John and Fredericton. The result is a single HTML report with a map, filters and a breakdown of each score.

Prices are mostly municipal assessments, not current listings. Exports of listings can be added as CSV files.

## What counts in the score

| Criterion | Weight |
| --- | --- |
| Transit: rail or frequent bus | 30% |
| Groceries | 25% |
| Parks | 15% |
| Safety services | 15% |
| Nightlife | 10% |
| Work hubs | 5% |

Noise from highways, railways and main roads takes points off, and so does flood risk. Homes too close to a highway, a railway or a known flood zone are excluded.

## Key features

<div class="grid cards" markdown>

-   :fontawesome-solid-person-walking:{ .lg .middle } __Real walking routes__

    ---

    Distances follow streets and paths from OpenStreetMap, so a river or a motorway counts as the detour it is.

-   :fontawesome-solid-bus:{ .lg .middle } __Frequent buses only__

    ---

    A stop counts when buses leave every 15 minutes or better on weekdays, worked out from the transit schedules.

-   :fontawesome-solid-circle-question:{ .lg .middle } __Honest about missing data__

    ---

    Each score shows how much data is behind it, and a home whose hazards could not be checked is marked "Unverified".

-   :fontawesome-solid-calendar-check:{ .lg .middle } __Comparable prices__

    ---

    Prices from different years are brought to one date with Statistics Canada indexes.

</div>

## System architecture

```text
[Open data: city portals, assessment rolls, transit schedules, OpenStreetMap]
  ├── 1. Collect and normalize the condos of each city
  ├── 2. Bring prices to one date
  ├── 3. Measure walks to transit, shops, parks and services
  ├── 4. Check highways, railways and flood zones
  ├── 5. Score and rank
  └── 6. Write the HTML report and a CSV file
```

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

!!! info "Private repository"

    The code and the report are in a private repository.
