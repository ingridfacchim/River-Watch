# River Watch: data sources and preliminary validation

Research date: 2026-11-26. **Update: the collected histories have passed structural checks; none of the eight model river identities has been verified.** Network access to the Flood API failed in this environment. The single direct test below returned no response; this is not evidence that the API or its historical data is unavailable. Do not use these results for flood response or thresholds.

## Source and method

[Open-Meteo Flood API](https://open-meteo.com/en/docs/flood-api) serves simulated daily discharge in m³/s using Copernicus Emergency Management Service GloFAS data. The documented GloFAS v4 grid is 0.05 degrees (about 5 km); its seamless product combines historical and forecast data. Crucially the service selects the largest river in a 5 km area and returns grid coordinates, not a river name. A station coordinate therefore does not establish the identity of the selected model reach. Modelled discharge is not a gauge observation. Lakes, regulation, tidal influence, catchment boundaries, upstream tributaries, grid routing and temporal differences complicate comparisons.

Publisher/service: Open-Meteo; underlying model/data: Copernicus Emergency Management Service / ECMWF GloFAS, using LISFLOOD ([ECMWF description](https://confluence.ecmwf.int/pages/viewpage.action?navigatingVersions=true&pageId=400501522)). Open-Meteo states that data served by the API is [CC BY 4.0 with attribution](https://open-meteo.com/); [pricing and conditions](https://open-meteo.com/en/pricing) distinguish free non-commercial and commercial API use. Check current service terms and source-specific attribution before deployment. Licence for individual third-party geographic documents or gauge datasets is not assumed to be CC BY; consult each publisher. OPW distributes [daily mean discharge estimates](https://data.gov.ie/dataset/hydrodata-discharge-complete-as-daily-data), and EPA describes [HydroNet](https://www.epa.ie/our-services/monitoring--assessment/freshwater--marine/rivers/water-level-and-flow-data/). Station listings may include level-only gauges; levels cannot substitute for flow.

Proposed API parameters: endpoint `https://flood-api.open-meteo.com/v1/flood`, `latitude`, `longitude`, `daily=river_discharge`, `models=glofas_v4`, `start_date=2016-01-01`, `end_date=2025-12-31`. The model parameter value was not verified against a successful response. Confirm it with the documentation/API before drawing conclusions. The inclusive interval has **3,653 days**; check exact dates, unique consecutive days, units, numeric/non-null values, returned grid coordinates and model selection for each response. Assess the historical and forecast selection separately if needed; the documentation's general historical coverage is not a test of completeness at any point.

Direct test attempted: `https://flood-api.open-meteo.com/v1/flood?latitude=52.35153&longitude=-7.69460&daily=river_discharge&models=glofas_v4&start_date=2025-01-01&end_date=2025-01-03`. PowerShell `Invoke-WebRequest` returned `Unable to connect to the remote server`; browser retrieval also returned an internal access error. No JSON, HTTP status, selected grid coordinate or flow was obtained. No individual historical requests succeeded or were checked.

## Town-by-town evidence

Coordinates below are latitude, longitude in decimal degrees. Station location is evidence for a point on or at the named river, not evidence for the identity of a GloFAS cell. RiverData describes the station metadata as sourced from OPW, but is a third-party presentation and should be checked against the OPW register. The table below records the initial research state; for measured API results and current status see DATA_VALIDATION.md. All river matches remain **unverified**.

| Town | Required river | Candidate requested point and geographic evidence | Returned grid / model typical flow / 2016–2025 completeness | Independent hydrometric evidence and assessment |
|---|---|---|---|---|
| Clonmel | Suir | 52.35153, -7.69460; OPW station 16011, [Tipperary council EIAR](https://consultations.tipperarycoco.ie/sites/default/files/2023-11/RPT-20_071-035%20EIAR%20Chapter%207%20Hydrology.pdf) gives 52.35152528, -7.694598056. | Unknown / unknown / not tested | [EPA-hosted assessment](https://leap.epa.ie/docs/e52d5a1a-446b-4dc0-904a-961c13834e79.pdf) reports OPW 2009 mean annual flow 45.277 m³/s at 16011. Period differs from proposed model sample; useful plausibility check only. Match unverified. |
| Fermoy | Munster Blackwater | 52.13857, -8.27663; [Fermoy Br U/S, station 18106](https://riverdata.org/en/stations/ie-18106). | Unknown / unknown / not tested | Gauge identifies river; no comparable observed mean flow retrieved. Match unverified. |
| Mallow | Munster Blackwater | 52.13222, -8.64104; [Mallow Town Br D/S, station 18057](https://riverdata.org/en/stations/ie-18057). | Unknown / unknown / not tested | [EPA document](https://epawebapp.epa.ie/licences/lic_eDMS/090151b280426acb.pdf) lists Blackwater station 18006 at Mallow and a low-flow statistic; it is not a mean or an observation at 18057. No comparable mean retrieved. Match unverified. |
| Bandon | Bandon | Town gauge is listed by [RiverData](https://riverdata.org/en/rivers/bandon), but its coordinates were not established. Nearby Curranure gauge 20002 (51.765, -8.682) is on the Bandon according to the [Irish Hydrometric Reference Network](https://rmets.onlinelibrary.wiley.com/doi/10.1002/gdj3.70075); it is not assumed to represent the town. | Unknown / unknown / not tested | The reference network identifies a flow gauge on the Bandon, but no comparable mean was retrieved. Choose and verify a town point before testing. Match unverified. |
| Enniscorthy | Slaney | The [EPA station register](https://epawebapp.epa.ie/licences/lic_eDMS/090151b2802c3b9f.pdf) identifies station 12002 at Enniscorthy as tidal, but the extracts contain inconsistent coordinates across copies. No defensible point selected. | Unknown / unknown / not tested | [EPA flow data](https://epawebapp.epa.ie/licences/lic_eDMS/090151b2802cde8c.pdf) identify upstream Scarawalsh station, but the extracted coordinate table also appears inconsistent. Verify against the OPW register and map; no comparable mean retrieved. Match unverified. |
| Ennis | Fergus | [Ennis Bridge station](https://riverdata.org/en/rivers/fergus-esty) is listed on Fergus Estuary; exact coordinates were not established. | Unknown / unknown / not tested | No comparable observed flow retrieved. Estuarine/tidal effects and proximity to the Shannon make cell identity especially important to check. Match unverified. |
| Athlone | Shannon | 53.42153, -7.94076; [Athlone station 26027](https://riverdata.org/en/stations/ie-26027). | Unknown / unknown / not tested | Gauge identifies Shannon, but no comparable observed mean retrieved. Lake and weir regulation complicate comparison. Match unverified. |
| Carrick-on-Shannon | Shannon | 53.94320, -8.09580; [station 26324](https://riverdata.org/en/stations/ie-26324). | Unknown / unknown / not tested | Gauge identifies Shannon, but no comparable observed mean retrieved. Match unverified. |

## Remaining validation work

1. Resolve and cite defensible town river coordinates for Bandon, Enniscorthy and Ennis from the OPW/EPA station register and a river map. Check the five third-party station coordinates against OPW metadata where possible.
2. Run the exact history request at all eight town points. Save raw JSON or a reproducible audit, record response status, selected grid coordinate, units, dates, count, missing values and distribution (at least the 2016–2025 median and mean). Record the retrieval date and API/model version.
3. Overlay returned grid cells and GloFAS drainage network on an independent named-river map; a cell centre can be away from the visible river, so its position alone does not prove or disprove routing. Compare modelled series with suitably located OPW/EPA daily flows over the same period, documenting gauge quality, distances, catchment area, flow statistics, timing and any systematic bias. Check especially tributary and estuary cases.
4. Report a supported match, incorrect match or unresolved match with explicit evidence for each town. Investigate neighbouring candidate points if a selection is wrong, retaining an audit trail. No final thresholds have been calculated.

## Browser observation and network diagnosis — 2026-11-26

The user reports successfully opening `https://flood-api.open-meteo.com/v1/flood?latitude=52.353&longitude=-7.703&daily=river_discharge&forecast_days=3` in their browser. Their reported response selected **52.375, -7.724991**, with daily discharge **25.92, 25.98, 26.48 m³/s** for 26–28 November 2026 respectively. This is a user-supplied observation; it was not independently fetched or inspected in this environment. The default documented model is GloFAS v4 seamless, but the request did not explicitly specify a model and the reported response does not independently establish its version. These three forecast values are not a long-term typical flow, and neither their size nor the returned coordinate proves which river the selected cell represents. The request point differs from the Clonmel gauge candidate in the table above, so results cannot be assumed identical. The user observation demonstrates browser access and a reported response for that request; it does not establish historical completeness or the other seven locations.

A repeat of the same URL via PowerShell here failed at the socket connection with `An attempt was made to access a socket in a way forbidden by its access permissions` for port 443. DNS had resolved a destination. This is consistent with the session's stated restricted network sandbox, though the error alone does not identify the exact enforcing component. Python could not be run: the `python.exe` executable was inaccessible, so it did not make a network request. This session's approval configuration automatically rejects sandbox approval requests; an unrestricted network retry cannot be requested through the available approval mechanism. No security settings were changed. At that time the API responses and histories remained unverified; the later user-run collection is analysed in DATA_VALIDATION.md.

## Collection candidates and local connectivity update

The user subsequently reports that PowerShell run outside the assistant's sandbox successfully returned the same coordinates and three values as the browser test above. This is a user-reported successful independent execution environment test; the assistant has not inspected its raw response. It confirms the prior sandbox failure should not be treated as an API outage.

The collector uses the following candidate request coordinates (latitude, longitude). These are inputs for investigation, not validated model river matches:

| Town | River | Candidate | Coordinate evidence and caveat |
|---|---|---|---|
| Clonmel | Suir | 52.35153, -7.69460 | OPW station 16011 as cited in the council EIAR above. |
| Fermoy | Blackwater | 52.13857, -8.27663 | Station 18106, third-party OPW-derived listing above; not independently checked against OPW register. |
| Mallow | Blackwater | 52.13222, -8.64104 | Station 18057, third-party OPW-derived listing above; not independently checked against OPW register. |
| Bandon | Bandon | 51.7469, -8.7425 | Approximate town-centre candidate only; its precise position on the river has **not** been independently verified. [Town map](https://latitude.to/map/ie/ireland/regions/munster/county-cork/cities/bandon/articles/page/7). |
| Enniscorthy | Slaney | 52.5008, -6.5578 | Approximate [town coordinate](https://latitude.to/map/ie/ireland/cities/enniscorthy); exact position on the river **not** independently verified. Conflicting station documents noted above. |
| Ennis | Fergus | 52.8436, -8.9807 | Approximate town-centre candidate; no coordinate source establishing this exact point on the Fergus has been verified. |
| Athlone | Shannon | 53.42153, -7.94076 | Station 26027, third-party OPW-derived listing above; not independently checked against OPW register. |
| Carrick-on-Shannon | Shannon | 53.94320, -8.09580 | Station 26324, third-party OPW-derived listing above; not independently checked against OPW register. |

`collect_river_data.ps1` requests `daily=river_discharge`, `timezone=GMT` and `cell_selection=nearest` consistently, using `forecast_days=3` or the inclusive historical dates. It omits the model parameter in both requests: the [documentation](https://open-meteo.com/en/docs/flood-api) describes the default as GloFAS v4 seamless, but this default can change and the responses do not establish which model was used. An explicit model selector should be verified before future reproducibility claims. The documentation also says the Flood API selects the largest river in a 5 km area, so `nearest` is not evidence of matching the named river. The script stores each run in a separate timestamped subfolder of `data/raw`, preserving successful response bodies and recording request and validation details in `audit.json`. Errors are recorded, and incomplete responses do not count as successful validation. No collection has been executed by the assistant.

## Collected data update

The user ran the collector on 2026-11-26. The latest collection is `data/raw/20261126T200053227Z`; its raw responses and audit were inspected. All eight histories have 3,653 consecutive daily values without null, nonnumeric or negative flows, and each forecast and history pair returns the same coordinates. See [DATA_VALIDATION.md](DATA_VALIDATION.md) for statistics, dates, comparisons and flags. These checks do not validate model river identity. Fermoy, Bandon and Athlone need priority investigation. The table above is retained as the initial research record and its unknown/not-tested entries are superseded by the validation report.


## Independent-validation source update

For the current workflow use the [OPW Hydro-Data portal](https://waterlevel.ie/hydro-data/#/overview/Waterlevel), the [OPW daily mean discharge dataset and CC BY 4.0 licence](https://data.gov.ie/dataset/hydrodata-discharge-complete-as-daily-data), [EPA HydroNet flow](https://www.epa.ie/hydronet/#Flow), and [GloFAS auxiliary data documentation](https://confluence.ecmwf.int/spaces/CEMS/pages/242067380/Auxiliary%2BData). The older `search.html` endpoint should not be used. These links were supplied for the workflow; current portal controls and raster downloads have not been inspected in this execution environment. See [FINAL_VALIDATION.md](FINAL_VALIDATION.md) for the corrected offline distances, station leads, current evidence and pending verification. Original downloads and earlier reports remain unchanged.

## Historical summary — completed 2026-11-27

The four original histories and four revised-coordinate histories were combined in `historical_summary.json`. All eight have 3,653 consecutive non-null daily values from 2016-01-01 to 2025-12-31 in m³/s; selected returned grids matched the prior candidate survey. An independent Node check reproduced the percentiles and all nine seasonal event counts from raw files; the 2025 portions also matched the earlier candidate survey. SHA-256 hashes, request URLs and retrieval times are retained in the summary and local run audit. These checks do not verify model river identity or the unconfirmed eastward offset.

| Town | P95 m³/s | P99 m³/s | 2016/17–2024/25 events | First four | Last four |
|---|---:|---:|---:|---:|---:|
| Clonmel | 77.700 | 127.6572 | 11 | 2 | 6 |
| Fermoy | 77.232 | 127.8200 | 10 | 1 | 6 |
| Mallow | 44.600 | 71.3300 | 13 | 2 | 8 |
| Bandon | 23.914 | 41.4572 | 11 | 1 | 8 |
| Enniscorthy | 29.858 | 52.3924 | 7 | 2 | 4 |
| Ennis | 31.092 | 45.3936 | 17 | 7 | 9 |
| Athlone | 142.352 | 186.7064 | 1 | 1 | 0 |
| Carrick-on-Shannon | 62.240 | 88.8408 | 12 | 4 | 3 |

Thresholds are type-7 interpolated percentiles; these model-based values and event counts are provisional and for academic demonstration only. Events are consecutive days >= P99 within October 1–March 31, counted separately per season, and the middle winter 2020/21 is excluded from the first-four/last-four comparison. Events touching seasonal boundaries may be clipped. A high-flow count does not establish actual flooding, damage, duration, defences or the economic case for a wall.
