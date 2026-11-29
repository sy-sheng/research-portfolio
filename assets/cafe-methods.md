# Taking a Seat in Tokyo

Mapping Café Use and Access · Draft 02 · Household chapter restored 28 November 2026

Open `index.html` for the offline interactive project. `taking-a-seat-v2.pdf` contains 14 vector figure groups (opening 00, then the existing 01–13); `figures/` contains individual editable SVG, PNG and PDF files. `taking-a-seat-v2-share.zip` is the portable viewing package. The earlier draft remains in `../20261127_mapping_draft/`.

## The story

Tokyo's café records are unevenly distributed across places to live, work and move through. Higher single-person household shares co-locate with denser café records; that pattern overlaps with employment and other food businesses. Higher apartment prices and café density also overlap, but employment differentiates café density more consistently than price within comparable employment bands. These city relationships locate three communities. Their local walking networks, opening times and venue-specific rhythms then reveal how a mapped café becomes a potential place to stop.

The project describes mapped opportunities and relative rhythms. It does not estimate actual seat capacity, numbers of customers, observed pedestrian flows or reasons for visiting.

## What this version adds

| Figures | Question and result |
|---|---|
| 00 | Who lives around these opportunities? Across 2,895 towns, single-person household share and café density correlate at ρ = 0.414; after population, location, jobs and other food, partial ρ = 0.030. The raw geography and the conditional sequence both remain visible. |
| 01 | Do higher apartment prices co-locate with more cafés? Across 417 common districts, Spearman ρ = 0.555. The map combines price fills with café-density circles; a compact fitted chart preserves all 91 zero-record districts. |
| 02 | What changes within similar population or employment levels? Higher employment thirds have higher median café density than lower thirds in all five population bands. Price thirds do not produce a consistent low–middle–high ordering within employment bands. |
| 03 | Where does dense residence coexist with few records? Among 724 towns in the top resident-density quarter, 383 have zero café records and 181 belong to the upper café-density quarter. The zero-count tie makes the lower group larger than a quarter. Examples are the six largest resident totals in each tail, selected by rule. |
| 04–05 | Why these three communities? Shibuya has high jobs, price and café density; Kamata combines dense residence with mixed activity; Horikiri has lower jobs, price and café density. Named districts and 2 × 2 km walking windows are drawn separately. |
| 06–08 | How do surroundings relate to rhythms? In the selected venues, local residents relate positively to weekend leaning (ρ = +0.629), local jobs negatively (−0.611), and market-district prices negatively (−0.400; n = 13). Neighborhood resampling is wide. Four Saint Marc examples show the contexts, curves and support directly. |
| 09–13 | What makes a nearby dot usable? Retained QGIS analyses connect buildings, compare resident walking choices, introduce weekly opening, measure station detours and inspect conditions for taking a seat. |

The website links the 417-district map, scatterplot and selector. Community, venue, opening-time and route filters remain interactive. Hypothetical route allocation is an optional exploration, outside the main PDF sequence.

## Household chapter restored on 28 November

The household result was omitted when the previous edition concentrated on prices and employment. This was an editorial omission, not a withdrawal of the original result. `restore_households.py` confirms identical 2,895-town keys and household/café values against the original focused living-alone study, recomputes the raw rank association, and reuses the audited five-stage estimates and 999-draw 2 km spatial intervals. No new model selection or re-estimation was performed. Source hashes are in `qa/households-source-check.json`; the original figures and wider amenity comparison remain available.

Raw ρ = 0.413690, pointwise 95% interval [0.359057, 0.460867]; the fully adjusted estimate is approximately 0.030, interval [−0.007, 0.064]. A weak conditional relationship does not erase the raw co-location question. Other food businesses may be part of the everyday environment of interest; adjustment does not identify confounding, mediation or causal direction. Single-person households are not a measure of marital status, loneliness or customer composition. The already-calculated 400 m household context now appears beside each venue profile, without claiming a new household-to-rhythm effect.

## City analysis

`protocol.json` records questions, units, transformations and sensitivity checks before this extension's estimates. This is an exploratory extension of the earlier broad feature screen, not an independent replication or confirmatory test.

The common frame has 417 named market districts, approximately 317.27 km² and 2,781 archived café records. It was selected for joint rental/sale and urban-context support. It is not all Tokyo: gray polygons are outside this comparison, not zero price or zero cafés. A separate 2,895-town frame supports the residential comparison. Main covariates use 2024 registered residents and 2021 non-food employment. OSM records are from the archived 2026 inventory; the earlier citywide inventory contains 4,315 records. The later community inventory/network is dated 27 November 2026.

Apartment prices are original transaction price divided by floor area, then the district median: 2023–2025, the source's 中古マンション等 category, valid layouts, 5–300 m², and residential/unspecified use. They are not asking rents, income, quality-adjusted prices or a current price index. The archived prepared rental frame has no verified monetary rent field, so this edition does not test rent.

Price fits use `ln(1 + café records/km²)` as outcome and `ln(price/m²)` as predictor, retaining zeros. All districts receive equal weight. The raw coefficient is 2.008, with a 2 km spatial block-bootstrap interval [1.589, 2.447]. It becomes 0.310 [−0.050, 0.711] after employment, 0.351 [−0.225, 1.020] after population, rail proximity, area and ward effects, and 0.087 [−0.348, 0.596] with other food businesses added. These are distinct descriptive specifications; controls are not a causal identification strategy. Fitted values exponentiated back from the log scale are not arithmetic expected café counts.

Intervals use 1,500 resamples of centroid grid blocks with seed 20261127. The 4 km sensitivity retains a small positive jobs-adjusted price coefficient with interval [0.026, 0.637], whereas the fuller context interval still spans zero. Thus there is no claim of "no price relationship" based on a threshold crossing. Spatial blocks give stability summaries; they do not guarantee independence, correct coverage or representation of Tokyo.

The group comparisons use population/employment quintiles and within-band employment/price thirds. Actual ranges, n, medians, IQRs and zero counts are retained. A broad band does not equate districts on other variables. Continuous fits supplement the grouped comparison.

All valid extremes remain in the main analyses. The diagnostic report and residual plots are in `qa/`; the variance screen flags heteroscedasticity, so the displayed uncertainty uses the prespecified spatial pairs bootstrap rather than homoscedastic OLS standard errors. Dropping Cook's-distance >4/n records solely as a sensitivity leaves a positive raw price coefficient of 2.392 (n = 399). No observations were removed to improve a finding. Ordinary normality/variance screens do not test spatial independence. The raw OLS line is only drawn over its nonnegative fitted-density range. No p-value-based selection or family-wide significance claim is made.

## Venue context and prices

The unit is the venue, never each hour. There are 16 purposively selected venues in 10 pilot neighborhoods; 15 have complete common 09:00–17:00 comparison hours. Parisian is closed Monday and remains visible but outside the primary ratio analysis. The Google index is normalized within each café; cross-store customer volumes cannot be inferred.

The original common-frame polygon join covered only 10/16 venues. A documented coverage amendment uses the existing census-to-named-district crosswalk and all archived sale entities, retaining the earlier support rule of ≥10 valid transactions and ≥80% valid price fields. This gives 14 eligible venue prices in 11 market districts, and 13 common-hours venue/price pairs in 9 pilot neighborhoods. Nihonbashi has 7 transactions: its value is shown as sparse context, excluded from tests. Yaesu has no transaction support. The city comparison remains the same 417 districts.

Six context descriptors are compared with both weekend ratio and weekday common-hours weighted mean time. All 12 relationships, 1,500 neighborhood resampling intervals, leave-one-neighborhood-out ranges and neighborhood-equal sensitivities are supplied. For price/weekend ratio, ρ = −0.400, resampling interval [−0.909, +0.102]; removing each neighborhood in turn gives −0.594 to −0.192. This is a suggestive selected-sample pattern, not a Tokyo-wide or independent price effect.

Office and housing composition describe roof-edge footprint area within a 400 m straight-line buffer, using 2021 use surveys in PLATEAU's 2025 release. Population and jobs are area allocated from source statistical areas, not directly observed per building. Sale prices describe larger named districts. Station proximity is straight-line distance to a 2024 MLIT rail-station segment, not walking to a verified entrance. Do not mix these geographic supports.

Shibuya's community window contains two rhythm venues, Kamata one, and Horikiri none. The 16-venue study provides a separate cross-neighborhood lens; it does not supply a complete rhythm profile for each case community.

## Reused walking evidence

The existing QGIS calculations remain unchanged: directed pedestrian network, 4.8 km/h, incoming/outgoing direction as appropriate; 5/10 minutes include assumed endpoint connectors. Resident origins farther than 75 m from the network are separated; café/building connector threshold is 25 m. Search envelopes extend beyond the 2 km display windows. Opening hours unknown is not closed. Network disconnection is not zero availability.

The community environment page's price annotations were harmonized to the city analysis's transaction definition: Kamata ¥1.11m/m² (208 sales), Horikiri ¥0.65m/m² (86), Shibuya ¥2.14m/m² (44). The earlier page used a broader condominium filter; those older medians are not mixed into this edition. Population and walking calculations retain their original 2020 area-allocated basis, distinct from the city comparison's 2024 registered population.

At the five-minute spatial baseline, resident coverage is approximately 57% in Kamata, 29% in Horikiri and 92% in Shibuya. They count reachable recorded venues, not available seats. Building-path line widths count modeled connections; the optional origin-weighted scenario is uncalibrated and is not observed pedestrian flow. The earlier `qgis/taking-a-seat.qgz`, source manifests, full network geometries and routing scripts remain in the prior draft.

## Sources and reproducibility

- Official transaction source: [MLIT Real Estate Information Library](https://www.reinfolib.mlit.go.jp/realEstatePrices/about/). The actual input here is the frozen local archive; no claim is made that 2023–2025 transactions are current prices.
- Rail geometry: [MLIT National Land Numerical Information N02 2024](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N02-2024.html). Station segments are not entrances.
- Population and employment: archived census/registered population and economic-census frames documented by the parent research project. Input hashes are in `source_hashes.json`.
- Mapping design references and their application: `REFERENCES.md`.
- Software guidance: Kassis, T., Agarwal, V., He, Y., Patel, D., & Brueckner, A. M. (2026). [Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents](https://doi.org/10.48550/arXiv.2609.00065). The statistical-analysis guidance supported the prespecified descriptive comparisons, diagnostics and uncertainty review; it is not evidence about Tokyo.

Run `analyze.py`, `plot_project.py`, `restore_households.py`, `build_site.py`, then `verify_and_package.py` using the existing sibling `.venv-analysis` environment. Plot reuse needs the prior draft and parent source archives at their established workspace paths. The portable ZIP is self-contained for viewing and contains analysis tables/scripts and source hashes; it does not duplicate the large raw source archives. Rebuilding from the ZIP alone requires those archives.

The updated main claim is bounded: **recorded opportunities to stop are concentrated in particular urban activity settings; residents encounter different numbers and timing of accessible venues, and individual café rhythms remain distinct.** The next useful data would be targeted field checks of zero-record residential areas, comparable observed occupancy/seat counts, and consistent current entrance/opening/price-of-entry information—not more unstructured correlation tests.
