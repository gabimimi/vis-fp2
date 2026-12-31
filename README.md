# Affordable Housing Near Transit

**A scrollytelling data story + interactive explorer about who can actually afford to live near the MBTA — and what Massachusetts policy could do about it.**

The closer you live to a T stop in Greater Boston, the more you pay. This piece walks a reader from *why* station access matters for working renters, through the income gap and the two state laws that shape what gets built near stations, to a personal explorer where you drop yourself on the map with your own income and workplace and see — side by side — the homes priced for you under today's pipeline versus under a stronger affordability policy.

> Built with guidance and feedback from the [Metropolitan Area Planning Commission (MAPC)](https://www.mapc.org/).
> By Gabriela Miranda, Arnav Verma & Hyemin (Helen) Bang · MIT Interactive Data Visualization, Spring 2026 <!-- TODO: confirm course name/number -->

🔗 **Live:** https://hyeminbang.com/vis-fp2/

<!-- TODO: a hero screenshot/GIF — the explorer with an isochrone + recolored housing dots is the money shot -->

## Two halves

### 1 · The story (scroll)

| Section | What the reader does |
|---|---|
| **Why your T stop matters** | A four-stop "T line" you must hover through — cost savings ($910/mo car vs. pass), job centers reachable, 150+ daily-need destinations within a 10-min walk (OSM), −53% CO₂ vs. driving. Gated: all four before the story continues. |
| **The affordability gap** | 2,520 figures per side drawn from ACS income distribution; ~4 in 10 Greater Boston households earn under the ~$92k needed to afford the average station-adjacent apartment. Click a waving figure to read real resident quotes from WBUR/GBH. |
| **Of every 100 new homes** | Waffle chart of the MassBuilds pipeline by affordability tier. |
| **Wage & housing ledger** | Occupations that keep Boston running vs. AMI tiers; pick a worker and see what they can rent. |
| **Two landmark laws** | Interactive Venn of the MBTA Communities Act and Chapter 40B — what each controls, where they don't meet. |
| **Policy levers** | A "lever rack": a 20% inclusionary floor and a deep-affordability target (≥ half of affordable units at ≤ 50% AMI), modeled against the real pipeline. |
| **See it on your block** | Hand-off to the explorer. |

### 2 · The explorer (click)

Enter a monthly income and a work address (geocoded with autocomplete), then click anywhere on the map:

- **Isochrones** — 10/20/30-minute reach by transit, walking or driving, drawn around the clicked point.
- **Commute route** — routed to your workplace, with minutes.
- **Housing dots** — every completed / under-construction MassBuilds project inside your reach, colored by whether ≥ 20% of its units sit in *your* AMI tier.
- **Charts** — income and rent histograms for the census tracts your isochrone touches, a transit-vs-car budget comparison, and an affordability slider (default: the 30% rule).
- **Policy toggle** — flip on the lever-rack package and the dots recolor and the "homes priced for you" count updates. Same model as the story, applied project by project, so story and explorer never disagree.

## Data

| Dataset | Source | Used for |
|---|---|---|
| MBTA stops & route geometry | [MBTA GTFS](https://www.mbta.com/developers/gtfs) (Mar 2026) | transit layer, story map |
| Housing pipeline | [MassBuilds](https://www.massbuilds.com/) snapshot 2026-03-15, completed + under construction | housing dots, waffle, policy model |
| Household income by tract | ACS 2019–2023 5-yr, DP03 | affordability gap, income histogram |
| Median gross rent by tract | ACS 2019–2023 5-yr, DP04 (live from the Census API) | rent histogram, avg rent in reach |
| Tract boundaries | `boston_tracts.geojson` | isochrone ∩ tract matching |
| Daily-need amenities | OpenStreetMap via Overpass (`scripts/fetch-osm.mjs`) | 800 m amenity counts per station |

Boston AMI is taken as $140,200; tiers at <30%, 30–50%, 50–80%, ≥80%.

## Stack

React 19 · Vite · Leaflet / react-leaflet · D3 · Turf.js · PapaParse. Deployed to GitHub Pages by Actions on every push to `main`.

**External services, all with graceful fallbacks** so the site works with zero API keys:

| Need | With keys | Without keys |
|---|---|---|
| Transit isochrones | [TravelTime](https://traveltime.com) | circular reach rings (10 km/h) |
| Walk/drive isochrones | [OpenRouteService](https://openrouteservice.org) | circular rings (5 / 32 km/h) |
| Directions | OpenRouteService → OSRM | straight line |
| Geocoding | OpenRouteService | [Photon](https://photon.komoot.io) (bbox-limited to Greater Boston) |

## Run it

```bash
git clone https://github.com/gabimimi/vis-fp2.git
cd vis-fp2
npm install
npm run dev        # http://localhost:5173
```

Optional `.env.local` for real isochrones and routing:

```
VITE_OPENROUTE_KEY=...
VITE_TRAVELTIME_APP_ID=...
VITE_TRAVELTIME_API_KEY=...
```

Deploy: push to `main`. The workflow reads `OPENROUTE_KEY`, `TRAVELTIME_APP_ID`, `TRAVELTIME_API_KEY` from repository secrets and sets the Vite `base` to the repo name automatically. A second workflow pings TravelTime on a schedule so the free-tier key doesn't lapse.

Regenerating data:

```bash
node scripts/process-gtfs.mjs   # MBTA GTFS → mbta_routes.json, mbta_stop_colors.json
node scripts/fetch-osm.mjs      # Overpass → osm_daily_needs.json
```

## Layout

```
src/
  App.jsx                    story → onboarding → explorer state machine
  components/
    ScrollyStory.jsx         the narrative (hero, T-line gate, people grid, sections)
    MotivationPanels.jsx     waffle + occupations
    PolicyGapPanels.jsx      worker picker + lever rack
    PolicyVenn.jsx           MBTA Communities Act × 40B
    OnboardingModal.jsx      income + workplace (with address autocomplete)
    MapPanel.jsx             Leaflet map: isochrones, route, housing dots
    ChartsPanel.jsx          charts/ IncomeHistogram, RentHistogram, BudgetComparison, TransitCostChart
    Toolbar.jsx              mode / layer switches, commute readout
  utils/
    api.js                   isochrones, routing, geocoding + all fallbacks
    policyPackage.js         the counterfactual model (floor + deep target, AMI tiers)
    geo.js                   point-in-polygon, tract ∩ isochrone
    dataLoaders.js           CSV/GeoJSON loading
public/data/                 GTFS, MassBuilds, ACS, tracts, OSM amenities
scripts/                     data preprocessing
```

## Caveats

- The policy package is **stylized**: it tops every project up to a 20% affordable share and rebalances toward ≤ 50% AMI using the project's existing band mix. It's a what-if, not a forecast.
- Without API keys, reach areas are circles, not network isochrones — fine for the story, rough for the explorer.
- Single snapshot of MassBuilds; projects without coordinates or not marked completed/under construction are dropped.

## Credits

Forked from [hhybang/vis-fp2](https://github.com/hhybang/vis-fp2) (team repo). Full sources, image credits and library list are in the *Sources & Acknowledgements* section at the end of the story.
