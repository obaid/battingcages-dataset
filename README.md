# Batting Cages in the US and Canada — open dataset

**1,173 batting cages** across 56 US states, Canadian provinces and territories (DC included), exported from the live directory **[BattingCages.fyi](https://battingcages.fyi)**. Free to download as CSV and GeoJSON under the [ODbL 1.0](LICENSE). Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

- 🌐 Browse it on the site: **[battingcages.fyi](https://battingcages.fyi)**, with a page for every listing and a city page for every city with 3+ listings
- 📄 [`battingcages.csv`](battingcages.csv): one row per place (1,173 rows)
- 🗺️ [`battingcages.geojson`](battingcages.geojson): the same rows as GeoJSON points (WGS84)
- 🔄 Snapshot date: 2026-12-14

## What's in it

This dataset lists baseball and softball batting cages, including cages at parks, sports complexes and family entertainment centers in the United States (1,038 rows) and Canada (135 rows). Every row links to its page on [BattingCages.fyi](https://battingcages.fyi) (`listing_url`), its city page where one exists (`city_url`), and its source element on OpenStreetMap (`osm_url`).

### Categories

| category | meaning | rows |
|---|---|---|
| `batting_cage` | batting cage | 1,173 |

### Columns

| column | description | non-empty rows |
|---|---|---|
| `id` | Stable identifier: the OpenStreetMap element (`node/123`, `way/123`, `relation/123`) | 1,173 |
| `name` | Place name as tagged in OpenStreetMap | 1,173 |
| `category` | Type of place (see categories below) | 1,173 |
| `parent_facility` | Park or sports complex the cage belongs to, when known | 922 |
| `address` | Formatted street address, when tagged | 49 |
| `postcode` | ZIP or postal code, when tagged | 39 |
| `city` | City or town the listing is filed under on the site | 1,173 |
| `state` | US state or Canadian province/territory | 1,173 |
| `state_code` | Two-letter state/province code | 1,173 |
| `country` | `US` or `CA` | 1,173 |
| `lat` | Latitude (WGS84) | 1,173 |
| `lon` | Longitude (WGS84) | 1,173 |
| `website` | Website, when tagged | 25 |
| `phone` | Phone number, when tagged | 20 |
| `opening_hours` | Opening hours in OSM `opening_hours` syntax, when tagged | 12 |
| `operator` | Operator, when tagged | 22 |
| `fee` | OSM `fee` tag | 22 |
| `access` | OpenStreetMap `access` tag (public, customers, permit, ...) | 58 |
| `indoor` | Indoor (yes/no), when tagged | 9 |
| `lit` | Lit at night (yes/no), when tagged | 59 |
| `wheelchair` | OSM `wheelchair` tag | 1 |
| `sports` | Sports tagged (semicolon-separated) | 312 |
| `osm_ids` | All OpenStreetMap elements merged into this listing (semicolon-separated) | 1,173 |
| `osm_type` | OSM element type | 1,173 |
| `osm_id` | OSM element id | 1,173 |
| `osm_url` | Link to the element on openstreetmap.org | 1,173 |
| `listing_url` | The listing's page on the directory site | 1,173 |
| `city_url` | The city page on the directory site (cities with 3+ listings have their own page) | 340 |

Empty cells mean the tag isn't present in OpenStreetMap yet. Multi-value fields are semicolon-separated in the CSV and plain values in the GeoJSON.

## Top cities

- [Tucson, Arizona](https://battingcages.fyi/arizona/tucson/) (44 listings)
- [Pittsburgh, Pennsylvania](https://battingcages.fyi/pennsylvania/pittsburgh/) (12 listings)
- [Quebec, Quebec](https://battingcages.fyi/quebec/quebec/) (11 listings)
- [Los Angeles, California](https://battingcages.fyi/california/los-angeles/) (11 listings)
- [Montreal, Quebec](https://battingcages.fyi/quebec/montreal/) (9 listings)
- [Mechanicsburg, Pennsylvania](https://battingcages.fyi/pennsylvania/mechanicsburg/) (9 listings)
- [Levis, Quebec](https://battingcages.fyi/quebec/levis/) (7 listings)
- [Cumming, Georgia](https://battingcages.fyi/georgia/cumming/) (7 listings)
- [Champaign, Illinois](https://battingcages.fyi/illinois/champaign/) (7 listings)
- [San Diego, California](https://battingcages.fyi/california/san-diego/) (6 listings)

See every state and province at [battingcages.fyi/states/](https://battingcages.fyi/states/).

## Source and method

1. **Source:** [OpenStreetMap](https://www.openstreetmap.org/), queried through the Overpass API or, when it is unavailable, the QLever or Sophox OSM SPARQL endpoints.
2. **Selection:** features tagged `sport=batting_cage`, `leisure=batting_cage`, `amenity=batting_cage` or `baseball=batting_cage`, or whose name or description mentions a batting cage. Adjacent cage polygons belonging to the same facility are merged into one listing (see `osm_ids`), and unnamed cages take the name of the park or facility they sit in. Cages tagged `access=private` are excluded from this release.
3. **Cleaning:** names, addresses and contact fields are normalized from OSM tags. Each place is assigned to a US state or Canadian province using accurate boundary polygons (with an `addr:state` tie-break near borders) and to a city from its address or official place boundaries. Places outside the US and Canada are dropped.
4. **Privacy:** only places are included. Email addresses and raw OSM tags are left out of this export; cages tagged `access=private` are excluded.
5. **Export:** the same snapshot that powers [BattingCages.fyi](https://battingcages.fyi) is written to CSV and GeoJSON.

## Update cadence

BattingCages.fyi refreshes its OpenStreetMap snapshot weekly. This repository is re-exported from the site's snapshot periodically, and each commit records the snapshot date. For the most current view of any place, use its `listing_url` or the [live directory](https://battingcages.fyi).

## Corrections

The data comes from OpenStreetMap, so the best fix is to edit the place directly on [openstreetmap.org](https://www.openstreetmap.org/) (follow the row's `osm_url`). You can also report a problem or add a place through [battingcages.fyi/add-a-listing/](https://battingcages.fyi/add-a-listing/) or [battingcages.fyi/contact/](https://battingcages.fyi/contact/).

## License and attribution

This dataset is made available under the **[Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/)**; see [LICENSE](LICENSE). It is derived from OpenStreetMap data, **© OpenStreetMap contributors**, <https://www.openstreetmap.org/copyright>.

If you use or redistribute it, you must:
- credit "© OpenStreetMap contributors" with a link to <https://www.openstreetmap.org/copyright>,
- keep any adapted database you share under the ODbL (share-alike),
- keep it open (you may not apply technical restrictions that limit the rights above).

We'd also appreciate a link to [BattingCages.fyi](https://battingcages.fyi).

## Citation

> BattingCages.fyi (2026). *Batting Cages in the US and Canada* [Data set]. Snapshot 2026-12-14. https://battingcages.fyi — https://github.com/obaid/battingcages-dataset. Data © OpenStreetMap contributors, ODbL 1.0.

```bibtex
@misc{battingcages_dataset_2026,
  title        = {Batting Cages in the US and Canada},
  author       = {BattingCages.fyi},
  year         = {2026},
  howpublished = {\url{https://github.com/obaid/battingcages-dataset}},
  note         = {Snapshot 2026-12-14. Derived from OpenStreetMap, © OpenStreetMap contributors, ODbL 1.0. https://battingcages.fyi}
}
```
