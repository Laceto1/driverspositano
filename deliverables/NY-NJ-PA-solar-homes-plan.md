# NY, NJ, PA homes with solar: counts and how to pull them (records + maps)

Prepared Dec 4, 2026. Labels: **measured** = counted from a dataset in this session; **snippet** = read in search results only, page not opened; **estimate** = my arithmetic on stated assumptions.

## 1. The number: homes that went solar in the last 5 years (Dec 2021 – Dec 2026)

**About 160,000–230,000 homes across the three states.** Part of that is measured; the rest is an estimate.

**Measured part:** LBNL Tracking the Sun, 2024 edition, read straight from the public OEDI S3 bucket. It counts residential systems by install year and runs through Jan 2024 for NY and Dec 2023 for NJ.

| | 2021 | 2022 | 2023 | Jan 2024 |
|---|---|---|---|---|
| NY residential (source: NYSERDA) | 11,056 | 12,375 | 18,174 | 1,714 (partial) |
| NJ residential (source: NJ BPU) | 14,697 | 17,951 | 20,411 | – |
| PA | Tracking the Sun's PA data stops in 2014, so it can't be used | | | |

**Arithmetic per state:**

| State | Measured, Dec 2021 to end of data | Estimate, from there to Dec 2026 | 5-year total |
|---|---|---|---|
| NY | 900 (Dec 2021, about 1/12 of 2021) + 12,375 + 18,174 + 1,714 = **33,163** | rest of 2024: 13–18k; 2025: 15–20k; 2026: 5–12k = **33–50k** | **66,000–83,000** |
| NJ | 1,200 + 17,951 + 20,411 = **39,562** | 2024: 15–21k; 2025: 15–21k; 2026: 5–12k = **35–54k** | **75,000–94,000** |
| PA | No usable measured series. PA utility commission (PUC) counts of net-metered customers: 38,428 in 2020 and 45,987 in May 2022, which is about 3.8k a year (snippet) | Low: 4k/yr × 5. High: about 13k/yr, *if* a Post-Gazette claim (unverified) of 36k (Aug 2022) to 80k (end of 2025) is right | **20,000–50,000** |

- The 2024–2026 per-year figures are assumptions based on the 2022–2023 pace.
- 2026 is set lower because the federal residential solar tax credit is reported to have ended Dec 31, 2025 (snippet).

**Total homes with solar today.** Rough, built from two sources:
- **2022 baseline:** DeepSolar-3M satellite counts of residential systems, summed from the public CSVs: NY 147,349, NJ 139,835, PA 40,771.
- **Cross-check:** Tracking the Sun all-time residential counts through the end of its data: NY 151,656, NJ 182,883.
- **Adding 2023–2026:** the yearly figures above put today at roughly NY 190–210k, NJ 200–230k, PA 60–90k. These are estimates.

**Owned vs leased** (measured, Tracking the Sun residential, 2019 onward):
- NY: 29.6% are third-party owned (leases and PPAs).
- NJ: 54.5% are third-party owned.
- If you only want homeowners who own their system, use the `third_party_owned` field to cut accordingly. In NJ the property-tax exemption is filed only for owned systems.

## 2. How many of the 5-year homes you can actually pull for free

| State | Free route | 5-year addresses you could pull (estimate) | Basis |
|---|---|---|---|
| NY | NYC building permits (DOB NOW: Build, Solar work type, filed since Dec 2021) | **10,000–15,000** | NYC is 17.6% of NY's residential solar (DeepSolar: 25,879 of 147,349), applied to the 66–83k above |
| NY | Long Island and Westchester: compare aerial photos from two years | partial | Long Island's latest state photos are 2023 (unverified) and 2020; Westchester/Rockland 2025 and 2021 |
| NJ | Compare 2020 and 2025 statewide aerial photos (verified, see §4) | **37,000–54,000** | About 59–67k NJ installs fall between the two photo dates. × 0.85–0.90 that the scan finds (DeepSolar reports 0.88–0.91) × 0.93–0.94 precision × 0.8–0.95 address match (guess) |
| PA | Your sheet already has **3,011** PA rows issued since Dec 2021, plus 400–3,000 more from Philadelphia, Pittsburgh and other cities | **3,400–6,000** | Your sheet; the earlier PA source breakdown |

**Free total for the last 5 years: about 50,000–75,000 addresses**, out of roughly 160,000–230,000 homes. NJ's photo comparison is the biggest single piece.

## 3. Records plus Google Maps: a manual check workflow

File: `deliverables/ny-nj-pa-solar-check-links.csv`. It is kept out of git because it holds home addresses and the repo is public.

- It has all 4,753 NY/NJ/PA rows from your sheet. Each row has a Google Maps search link, a zoom-20 satellite link and a Street View link, all built from the sheet's lat/lon. Each row also has an empty `check_status` and `panels_seen` column for you to fill in.
- `installed_last_5y`:
  - PA: 3,011 rows are "yes" (issued since Dec 4, 2021).
  - NJ: all 1,399 are "unknown". Those rows come from OpenStreetMap and have no install date.
- **Prioritize** rows marked `installed_last_5y = yes`, then the counties in §5.
- **Allowed:** a person opening these links and noting what they see.
- **Not allowed:** automating it. See §7.

**Records to add, per state, with a 5-year filter:**

| State | Source | Filter |
|---|---|---|
| NY | NYC Open Data, DOB NOW: Build – Job Application Filings | Solar work type; filing date ≥ 2021-12-04; 1–2 family buildings |
| NY | NYSERDA Statewide Distributed Solar Projects (data.ny.gov, `wgsj-jt5f`) | Interconnection date ≥ 2021-12-04. Only city, county and ZIP, no street address (unverified). The dataset ID comes from a search snippet; the CSV link given earlier was never tested. |
| NJ | NJ Clean Energy Program solar installation reports | Installation date ≥ 2021-12-04. Only town and ZIP; a street address column is unverified. |
| NJ | NJ statewide tax list (MOD-IV) on NJGIN | Exemption code `Y`, exemption year ≥ 2022. Unverified (snippet); owner names are redacted. |
| PA | Philadelphia building permits | Approved scope of work contains SOLAR; issue date ≥ 2021-12-04; count distinct addresses |
| PA | Pittsburgh electrical permits on WPRDC | Description contains SOLAR/PV; since 2021-12-04 |
| NJ/PA | PJM-GATS public renewable generator report | In-service date. County only, no address (snippet). Usable for counts, not addresses. |
| PA | PA's AEPS qualified facilities list | Name, county and size only (PennAEPS FAQ, snippet). Counts only. |

**Also free:** OpenStreetMap solar features, from Geofabrik state extracts or Overpass. Coverage is patchy and most features have no address. That's how your 1,399 NJ rows were sourced. I couldn't refresh it here because Geofabrik and Overpass are blocked.

## 4. Aerial photo comparison: what's there and how to run it

**Imagery by area:**

| Area | Before → after | Resolution | Access | Status |
|---|---|---|---|---|
| **NJ, statewide** | 2020 → 2025 | 1 ft → 6 in | `s3://njogis-imagery/2020/cog/` (9,202 tiles, 2.37 TB) and `s3://njogis-imagery/2025/cog/` (36,808 tiles, 7.72 TB), public, `aws s3 ls --no-sign-request` | **Verified by listing the bucket in this session** |
| NY: Westchester, Rockland, Putnam | 2021 → 2025 | 6–12 in | `orthos.its.ny.gov/arcgis/rest/services/wms/2025/MapServer` | snippet |
| NY: Long Island | 2020 → 2023 | 6 in | `orthos.its.ny.gov` services | the 2023 date is unverified |
| NY: Orange, Dutchess, Ulster | 2021 → 2025 (not released yet) | 6–12 in | same | snippet |
| NYC | year unconfirmed | – | NYC Open Data orthos | unverified |
| Philadelphia | 2024 (3 in), 2025 | 3 in | PASDA | no earlier photo matched yet |
| Bucks, Chester, Delaware, Montgomery | 2025 | 1 ft | `imagery.pasda.psu.edu/.../DVRPC2025` | **"Planning purposes only", derived from Nearmap.** Don't use for lead lists without written permission. |
| Rest of PA | 2021–2022 statewide (PA emergency management agency imagery) | 6 in | PASDA | too old for recent installs |
| Anywhere | USDA NAIP | 30–60 cm | – | too coarse for reliable detection on houses |

**Steps for NJ, the first test:**
1. Building outlines: Microsoft US Building Footprints or Overture buildings for NJ. Keep 1–2 family homes by joining to NJGIN parcels and the MOD-IV property class.
2. For each home, read a small window from the 2025 and 2020 photo files. The files are cloud-optimized (COGs), so there's no need to download whole 200 MB tiles.
3. Run a panel detector on both years; the DeepSolar-3M model is downloadable from its repo. Keep homes that show panels in 2025 but not in 2020.
4. Attach the address by matching to NJ's statewide address points (NJOGIS Address Points, free). Drop any address that's already in your sheet.

**Compute (estimate):**
- About 2–3 million NJ homes × 2 years ≈ 5 million image chips.
- About 8–20 GPU-hours, plus 1–3 TB of reads.
- Run it in AWS next to the bucket so there are no download charges. Roughly **$50–$300**.
- I couldn't run it here: there's no GPU, and NJ's building and address services are blocked.

**Accuracy limits:**
- Published precision for these models is about 0.93–0.94; solar water heaters and skylights cause most false positives.
- 1 ft (the 2020 photos) is marginal for small rooftop arrays.
- Spot-check about 200 results by hand before using the list.

## 5. County order (DeepSolar residential solar homes, 2022)

Full list: `deliverables/ny-nj-pa-county-solar-rank.csv`.

| Phase | Counties | Cumulative share |
|---|---|---|
| 1 | Suffolk, Nassau, Ocean, Middlesex, Monmouth | 33.1% |
| 2 | + Burlington, Queens, Camden, Atlantic, Gloucester | 49.4% |
| 3 | + Westchester, Staten Island, Bergen, Orange, Union | 60.9% |
| 4 | next 15 counties | 80.3% |

- **NJ counties:** the 2020 → 2025 photo comparison works now.
- **Long Island:** the photos go only to 2023, so the comparison misses 2024–2026 installs. Use town records for those (see §7 for limits).
- **PA counties first appear at #24 (Allegheny).** PA is small, so build it from permits.

## 6. Address and owner data

| State | Addresses | Parcels with property class and owner |
|---|---|---|
| NJ | NJOGIS Address Points, free | NJGIN parcels + MOD-IV: property class included, **owner names redacted** under Daniel's Law |
| NY | NYS SAM Address Points, free | NYS tax parcels (public only for counties that allow it); property class 210 = one family, 220 = two family. Nassau: no free download (resellers charge about $250) |
| PA | No open statewide file. County files via PASDA (Montgomery and others), Overture/OpenAddresses as fill-in | Philadelphia property records (free, category code); Allegheny assessments (free, owner fields excluded) |

## 7. Legal limits

- **Google Maps Platform Terms §3.2.3:**
  - (a) no scraping;
  - (b) no caching;
  - (c) no creating content from Google Maps Content. Their example (v) is building an index of tree locations from Street View, which is the same kind of thing as indexing homes with solar.
  - So: manual viewing is fine; bulk or automated detection on Google imagery is not.
- **Google Solar API:**
  - It can now flag existing panels (`DETECTED_ARRAYS`, May 2026, snippet).
  - §21.1 limits use to energy-system feasibility, design, or proposals the homeowner opted in to.
  - §21.2 requires deleting cached results after 30 days.
  - You can't build a lead list from it.
- **NY FOIL:** Public Officers Law §89(2)(b)(iii) lets agencies refuse requests for lists of names and addresses wanted for commercial use.
- **NJ Daniel's Law (P.L. 2020, c.125):** covered people (judges, police and others) can demand that their home address not be disclosed, with $1,000 per violation in liquidated damages. Any NJ list you compile or share needs a process to remove those addresses.
- **TCPA and do-not-call rules** apply to any phone or text outreach.
