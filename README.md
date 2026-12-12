# Coworking spaces per 100,000 residents, mapped in OpenStreetMap (December 2026)

How many coworking spaces does OpenStreetMap know about in ten cities that remote workers pick often, and how does that compare with population? Mostly: far fewer than exist. Porto has 13.2 mapped spaces per 100,000 residents; Mexico City has 0.02 and Tucson none. The gap says more about mapping than about the market, which is the point of publishing it: these are the cities where a few edits would change the picture most.

![Bar chart of mapped coworking spaces per 100,000 residents](chart.svg)

| City | Mapped spaces | Population | Per 100k |
|---|---:|---:|---:|
| Porto | 36 | 273,476 | 13.16 |
| Barcelona | 11 | 1,717,247 | 0.64 |
| Lisbon | 3 | 545,796 | 0.55 |
| Buenos Aires | 8 | 3,121,707 | 0.26 |
| New York City | 17 | 8,804,190 | 0.19 |
| Chicago | 2 | 2,746,388 | 0.07 |
| Mexico City | 2 | 9,209,944 | 0.02 |
| Tucson | 0 | 542,629 | 0.00 |
| Chiang Mai | 9 | n/a | n/a |
| Athens | n/a | 643,452 | n/a |

Full rows, population sources and the OSM relation used per city: [data/osm-coworking-2026-12.csv](data/osm-coworking-2026-12.csv).

## Method
- Count: `nwr["amenity"="coworking_space"]` inside the area of the city's OSM administrative relation, found by its Wikidata ID (no bounding boxes), via the Overpass API on 2026-12-11 (Porto) and 2026-12-12 (the rest).
- Population: the figure Wikidata holds for the same entity, citing the national or city statistics office (URL per row).
- Not counted: spaces tagged `office=coworking` or only as a business name.
- Athens: no boundary relation carries its Wikidata ID (Q1524), so it has no count. Chiang Mai: no official population for the same boundary was found.
- Boundaries differ in kind (Porto and Lisbon are municipalities, New York City is five boroughs, Mexico City a federal entity) and population years differ (2020 to 2025).

## Reuse
Data © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright). The CSV in this repository is a derived database under the ODbL. To embed the chart, keep the credit:

```html
<img src="https://raw.githubusercontent.com/sbgeorgi/coworking-density-osm/main/chart.svg" alt="Coworking spaces mapped in OpenStreetMap per 100,000 residents, December 2026" width="640">
<p>Data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a> (ODbL). Chart: <a href="https://github.com/sbgeorgi/coworking-density-osm">coworking-density-osm</a>.</p>
```

## Who made this
Compiled by the team behind [NomadSwipe](https://play.google.com/store/apps/details?id=com.gchertkov.SwipeNomad&utm_source=github&utm_medium=readme&utm_campaign=coworking-density-osm), a swipe-based trip planner for Android. Corrections and new cities are welcome as issues or pull requests; better still, add the missing spaces to OpenStreetMap.
