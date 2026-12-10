# Washington Data Center Site Screening

Where in central Washington could a new data center go? I screened 3,298 areas around Quincy, Wenatchee, East Wenatchee and Malaga for power, fiber and flood risk, then turned the best areas into 8 site leads and tracked them through a due diligence pipeline.

**[Interactive Tableau dashboard](https://public.tableau.com/app/profile/shae.limtiaco/viz/WashingtonDataCenterSiteScreening/Dashboard)** · **[Executive summary (Google Slides)](https://docs.google.com/presentation/d/18Ogzqt2eeHslGbGBQVtCFIeaWsI6izbdnsCBpiKM0uk/edit?usp=sharing)** · **[Site lead tracker (Google Sheets)](https://docs.google.com/spreadsheets/d/15VG0RAOnTyMum5wYI-teGyqwqq7UnNUMVcDtOoHu_xE/edit?usp=sharing)**

![Dashboard](dashboard.png)

## Key findings

- **Quincy (SL-03) is the strongest site, scoring 99.6 out of 100.** It sits next to a 230 kV substation, has 5 fiber providers including backbone fiber (Zayo and NoaNet), and has no mapped flood risk. The model ranked Quincy first without being told about the data centers already there.
- **8 site leads cover 59 km².** Chelan County has the most leads (5); Grant County has the best.
- **Chelan and Douglas counties have no digital FEMA flood maps,** so 6 of the 8 leads are flagged for a flood map check instead of being treated as flood-free.

| Lead | County | Best score | Area (km²) | Fiber providers | Backbone fiber | Flood map |
|---|---|---|---|---|---|---|
| SL-03 | Grant | 99.6 | 20.0 | 5 | Yes | Digital FIRM |
| SL-08 | Douglas | 89.5 | 0.7 | 4 | Yes | Not available – verify |
| SL-01 | Chelan | 89.2 | 22.2 | 4 | No | Not available – verify |
| SL-07 | Chelan | 88.8 | 1.5 | 3 | No | Not available – verify |
| SL-06 | Chelan | 88.5 | 10.4 | 4 | No | Not available – verify |
| SL-04 | Chelan | 86.6 | 2.2 | 3 | No | Not available – verify |
| SL-05 | Chelan | 83.3 | 1.5 | 3 | No | Not available – verify |
| SL-02 | Grant | 81.1 | 0.7 | 2 | No | Digital FIRM |

## How the site score works (0–100)

| Factor | Points | Scoring |
|---|---|---|
| Distance to a 230 kV+ substation | 30 | Full at 0 km, zero at 15 km+ |
| Distance to a 115 kV+ transmission line | 15 | Full at 0 km, zero at 5 km+ |
| Fiber providers | 25 | Full at 3+ providers |
| Backbone fiber (Zayo or NoaNet) | 10 | Yes or no |
| Outside the 100-year flood zone | 20 | Minus the share of the area in Zone A |

The study area is divided into H3 hexagons (about 0.7 km² each). Neighboring hexagons scoring 80 or higher are grouped into site leads.

## Data quality work

- **Missing substation voltages:** OpenStreetMap had a voltage for only 8 of 45 substations (18%). I inferred the rest from the transmission lines within 300 m and recorded the source of every value, raising coverage to 34 of 45 (76%). The other 11 are marked unknown, not guessed.
- **Speed outliers:** two fiber records reported 100–500 Gbps. Instead of deleting them, I researched the providers, found they were real backbone carriers, and turned them into a separate backbone flag so one record couldn't skew the score.
- **Missing flood maps:** a query error first made it look like no county had flood maps. I checked the method, re-queried, and confirmed that only Grant and Kittitas have digital FEMA maps in the study area.
- **Reconciliation:** I compared the Google Sheets tracker against the source data and corrected a backbone fiber value that changed during import.

## Site lead pipeline (Google Sheets)

The [tracker](https://docs.google.com/spreadsheets/d/15VG0RAOnTyMum5wYI-teGyqwqq7UnNUMVcDtOoHu_xE/edit?usp=sharing) uses status and due diligence dropdowns (data validation), date validation, a formula that assigns each lead's first due diligence task, row colors by status (conditional formatting with a custom formula), a lead lookup tab built with both XLOOKUP and VLOOKUP, and a pivot table summarizing leads and land area by county.

## Data sources

- **Power:** OpenStreetMap substations and transmission lines, pulled with OSMnx (the federal HIFLD Open portal was retired in August 2025)
- **Fiber:** FCC National Broadband Map, fiber to the premises, as of June 2026
- **Flood:** FEMA National Flood Hazard Layer, pulled from its ArcGIS REST service
- **Counties:** U.S. Census Bureau cartographic boundaries

## Tools

Python (GeoPandas, pandas, OSMnx, H3, Shapely, folium, requests), GeoPackage, Tableau Public, Google Sheets, Google Slides, Git/GitHub

## Limitations and next steps

This is a first-pass screen using public data. Next steps for any lead would be a parcel and zoning review, county floodplain maps for Chelan and Douglas, confirming substation capacity with the utility (Grant, Chelan or Douglas County PUD), and water availability.

## Files

- `site_screening.ipynb`: the full analysis
- `site_leads.csv`: the 8 site leads
- `data/site_screening.gpkg`: substations, power lines and fiber hexagons
- `data/site_scores.geojson` and `data/site_leads_for_tableau.csv`: the Tableau inputs
- The FCC fiber CSV (113 MB) isn't included because of GitHub's size limit. Download it from [broadbandmap.fcc.gov](https://broadbandmap.fcc.gov) (Washington, Fiber to the Premises).