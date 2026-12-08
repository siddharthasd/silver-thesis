# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal investment research project tracking a **silver (precious metal) investment thesis** built around a "Nine Driver Framework" (documented in `references/Silver Nine Driver Framework August 2026.pdf`). The primary artefact is a single self-contained HTML dashboard file.

## Files

- `silver-thesis-key-milestones.html` — the full research dashboard; no build step, open directly in a browser
- `references/Silver Nine Driver Framework August 2026.pdf` — the underlying framework document this dashboard tracks

## The Nine Driver Framework

The thesis holds that silver is in a structural multi-year bull market driven by nine simultaneous demand/supply/monetary forces. The framework document is updated periodically; the timeline dashboard tracks events as they confirm, project, or stress-test each driver. **Exit discipline: hold to 2034 or $300/oz.**

| # | Driver | Status (as of Dec 3–4, 2026) | Dashboard categories |
|---|--------|------------------------------|---------------------|
| 1 | COMEX Registered & Eligible Drain | **Re-activating** — registered 88.2 moz (Dec 2, goldsilver.ai; 97.4 Nov 27, 101.7 Nov 12) — back below 100 moz warn, −15.5 moz in 30 days; eligible 226.0; Reg/Eligible 0.39x; Reg/OI ~0.16x (OI ~112k); Dec deliveries 5.95 moz MTD Dec 3; implied 1M lease 11.3% / 3M 3.9% | `price`, `macro` |
| 2 | SHFE Critically Low Deliverable Stocks | **Softening** — ~1,277t (41.1 moz, Nov 19, single source; from 1,407t Sep 11); spot–3M now ~flat (+1¢) though 1M backwardated −29¢; Shanghai at small ex-VAT discount (~−$0.9/oz) | `price`, `macro` |
| 3 | RBI Silver Collateral Monetisation Policy | Operative since 1 Apr 2026; **RBI hiked repo 50bp to 6.00% Dec 4** (Oct CPI 6.1%); no collateral measures; duty still 15% (silver tariff value cut to $1,293/kg Nov 27, valuation only); India FX reserves $699.4bn (week ended Nov 27); USD/INR ~93.0; Oct silver import value ₹18,634 cr (~1,000–1,100t est.); IIBX Oct–Nov not found | `india`, `duty` |
| 4 | ALMM-2 Solar Module Mandate | Operative since 1 Jun 2026; List II Revisions 14 (Nov 6, incl. Reliance) and 15 (Nov 26, Gopin Semicon) posted — capacity not quantified (~37.4–37.8 GW at 12th rev); net-metering exemption expires Dec 31 2026 (no extension reported as of Dec 4) | `almm` |
| 5 | Chinese VAT Rebate Removal on PV Exports | Operative since 1 Apr 2026; front-loading complete; China silver-nitrate output −17.6% YTD (SMM) — PV thrifting continues | `macro` |
| 6 | Mexican Supply Frictions | No new major-mine cartel incident in Nov; Fresnillo Q3 10.3 moz (−11.6% y/y, grades); interim review Mexico 174 Moz 2026 | `macro` |
| 7 | SEBI ETF/MF Valuation Circulars | Operative since 1 Apr 2026; AMFI Oct silver ETF inflows ₹3,092 cr (+57% m/m); MCX ~₹155,200/kg Nov 30, ~163k Dec 3 parity est. | `india` |
| 8 | Geopolitical Risk Premium (Hormuz) | **Easing** — Nov Brent −19%, WTI −21% (WTI ~$82 Nov 30, ~$84 Dec 3) despite Hormuz incidents rising 4→7/week; record US output; DXY ~105 dominates | `macro`, `catalyst` |
| 9 | Stagflation / Monetary-System Stress | **Most active** — Dec 3: UST 3Y 4.89 / 10Y 5.08 / 30Y 5.42, TIPS 10Y 2.95 (2026 high) (Treasury.gov); JGB 10Y 2.81; RFI 0.48 (Nov 30 0.45); Dec 9 hike ~91–98% priced; hawkish Oct minutes; Oct core PCE 3.26% y/y; Q3 GDP 4.3%; **Nov payrolls −6k (Dec 4; Sep–Oct −78k; U-rate 4.0%)**; 7Y tail +1.0bp; thin long-end buybacks; BDC non-accruals ~3.6% at cost (GBDC 3.3%); LSTA distress 8.0% (Oct); KBRA MM default 3.9%; HY OAS 348 (Dec 2); Nvidia −25.5% in Nov | `fed`, `boj`, `credit`, `macro`, `cb` |

**Interim review (Nov 12 2026, Metals Focus / Silver Institute) — full table retrieved Dec 4 and DS tab 2025/2026E restated:** 2026E supply 1,045 (mine 834, recycling 210, hedging 0, official 1), demand 1,081 (industrial 640, photography 23, jewellery 148, silverware 35, bar & coin 215, net hedging demand 20) → deficit 35 before funds; ETP −45 → balance less ETPs +10. 2025: supply 1,078, demand 1,132, deficit 54, ETP +278, less ETPs −332. PV ~148 (640 − ex-PV 492). Cumulative 2021–26E on dashboard basis ~−525. 2027 "closer to balance, possible small surplus" — no figure; +37.3 Moz remains an interview number. 2021–2024 columns are still WSS-2026 basis (ETF inside total demand).

**Core pillar (added Nov 11 2026) — sustained & growing industrial deficit: IMPAIRED.** Previously assumed, not listed as a driver. Metals Focus (Oct 19 interview): 2026 deficit 35.4 Moz (WSS Apr: 46.3) turning to a theoretical **+37.3 Moz surplus in 2027**, industrial demand 618.2 Moz; Deutsche Bank (Oct 7): surplus as early as 2027, solar silver demand >20% lower in 2026, silver per cell −17%. Only 2027 is sourced; the Silver Demand Supply tab now carries 2027P–2030P projections (dashboard model: balance +37.3 / +38 / +45 / +50.5 Moz) plus scenarios A (deficit persists) / B (base) / C (accelerated substitution) and a critical evaluation (surplus is partly a fund-flow call; 2026 deficit may be overstated by ETF outflows; industrial sub-rows no longer sum to the total from 2024 — shown as an Unallocated row). **Scenario D (hard landing / depression, premise not forecast) added Nov 11 2026:** balance +163 / +205 / +138 / +84 Moz 2027P–2030P; cumulative 2021–26E deficit refilled by ~2029P. **Exit discipline rewritten:** hold to 2034 or $300/oz rule unchanged, but $300 is explicitly conditional on the monetary leg alone (needs gold ~$9,000–15,000 at gold/silver 30–50, or ~$23,100 at today’s ~77, plus fund inflows and silver outperforming gold). $60 monthly-close invalidation is breached and under review. Next: mid-Nov Metals Focus / Silver Institute interim review.

**Driver 9 sub-threads:**
- **9a** Fed policy — funds 3.75–4.00% (Oct 28 hold, 10–2). Oct minutes (Nov 18) hawkish: almost all see further hikes; >25bp floated. Oct PCE core 3.26% y/y, PPI 6.5% y/y, Q3 GDP 4.3%. Dec 9 hike ~91–98% priced into Dec 3; **Nov payrolls −6k vs +86k (Dec 4)** is the first data point against it. Nov CPI Dec 10.
- **9b** Treasury buyback — Nov total ~$12B accepted; Nov 17 20–30Y op ($4.55B offered vs $6B cap) and Nov 19 7–10Y op ($254M of $4B) thin; Dec 2–3 ops fully taken. 3M bill ~35bp over SOFR (warn). Net bill issuance ~+$227B in Nov (DTS calc). Bill share 23.0% of marketable (MSPD Oct; dashboard history ~27% was overstated — Sep/Oct corrected).
- **9c** Auction demand — Nov 12 30Y B/C 2.36; 20Y (Nov 18) dealers 13.1%; 5Y tail +0.3bp; 7Y tail +1.0bp (largest since May 2024). Next: 10Y reopening $39B Dec 8, 30Y reopening $22B Dec 10.
- **9d** Buyer-base shift — TIC Sep: foreign official $3,674.7B (~11.5% of marketable); China $563.9B (18-year low); Japan $1,063.1B (5th monthly fall). Next TIC Dec 15.
- **9e** Debt-service math — Oct FY27 deficit $409B (+$125B y/y); rolling 12M ~$2.1T (6.5% GDP); net interest $1.0T FY2026 → $2.1T by 2036; debt/GDP 101% → 120%.
- **9f** Fiscal off-ramps all constrained — unchanged.
- **9g** Reserve diversification — WGC Sep 61t (2026 monthly high); Q3 321t (+42% y/y, YTD 675t); PBoC +26t Oct (24th month; Nov due ~Dec 7); RBI no buying Apr–Sep (880.52t), ~60t repatriated; Turkey −82t YTD; G/S ~85 (Nov 30) → ~81 (Dec 3).

**COT positioning watch:** Disaggregated managed money: Nov 10 +3,615 → Nov 17 +1,280 → **Nov 24 −915 (first net short; long 15,575 / short 16,490)**; producer/merchant −10,671, swap −16,755. Legacy non-commercial net long 15,839 (Nov 24; from 21,251 Nov 3); OI 116,578. Price and positioning fell together = liquidation/capitulation; maximum short-covering fuel. Dec 1 report not found as of Dec 6.

**Key price levels (as of Dec 3, 2026):** Silver ~$45.9 (COMEX Dec settle; Nov 30 month-end ~$42.9, −12.6% m/m, worst November since 2000; low below $40 Nov 25; Dec 4 ~$44.5→45+ around payrolls); Gold ~$3,734 (Nov 30 ~$3,666; below $3,500 Nov 25, 15-month low); G/S ~81 (Nov 30 ~85). CPM $45–48 floor failed; supports $40/$38, resistance $46.5/$48.65/$50. Structural support ~$60 — **breached on Oct and Nov monthly closes; Nov 30 ~29% below.** WTI ~$84, DXY ~105.0 (20-month high), USD/JPY ~161.

**India import mechanics:** Duty 15% since May 13, 2026; CBIC tariff value for silver cut to $1,293/kg (Notif. 97/2026, eff. Nov 27). DGFT eased licensing Oct 9/13 (~6,500t permits over six months). Oct import value ₹18,634 cr (~3× Sep; ~1,000–1,100t FXEmpire est.). IIBX Oct–Nov volumes not found (Aug ~90t). MCX ~₹155,200/kg (Nov 30). RBI repo 6.00% (+50bp Dec 4); FX reserves $699.4bn (Nov 27). A duty cut to 6% would trigger ~500–800t surge, but a tightening RBI defending the rupee makes it unlikely near term.

**Forward milestones to watch:** **Dec 8** 10Y reopening. **Dec 9** FOMC + SEP (hike ~priced before weak payrolls). **Dec 10** Nov CPI + 30Y reopening. **Dec 15** TIC (Oct), Nov PPI. **Dec 17–18** BOJ (hike to 1.50% ~93% priced). **~Dec 7** PBoC Nov reserves. **Dec 22** M2. **Dec 31** ALMM List II net-metering exemption expiry and month-end close vs $60. **Feb 2027** Q4 BDC 10-Ks.

---

## Dashboard Architecture

The HTML file is a single-file app (~2,700 lines): all CSS, HTML, and JavaScript in one file. No external dependencies beyond system fonts.

### Tab structure

Three top-level tabs (`.page-tab-btn` / `.page-tab-panel`):

1. **Timeline** — month-by-month event timeline with filter pills
2. **India Policies** — tabbed policy cards covering import duties and ALMM (solar PV cell mandate)
3. **Central Bank Bullion Holdings** — collapsible tables of CB gold/silver data

A **Market Data Snapshot (MDS)** section sits above the timeline with collapsible tables tracking FX rates, precious metals prices, credit stress indicators, India-specific metrics, and private credit.

### Event system (Timeline tab)

Each event is a `<div class="event event--{category}">` block. Category classes drive the left-border colour and background:

| Class suffix | Badge label | Covers |
|---|---|---|
| `fed` | FOMC | Federal Reserve decisions |
| `boj` | BOJ / Carry | Bank of Japan / yen carry trade |
| `credit` | Credit | Credit market stress |
| `cb` | Central bank | Central bank gold purchases |
| `price` | Silver / gold | Price action and technicals |
| `india` | India / RBI | RBI and India macro events |
| `macro` | Macro | Global macro |
| `catalyst` | Catalyst | Bull/bear catalysts |
| `duty` | Import Duty | India customs duty changes |
| `almm` | ALMM | India solar PV cell mandate events |

Status pills inside each event title: `status-confirmed`, `status-projected`, `status-watch`.

Phase headers (`<div class="phase-header">`) divide the timeline into named phases (e.g., "Phase 1 — Accumulation window Aug 2026 – Feb 2027").

### JavaScript (inline, IIFE at bottom of `<body>`)

- `init()` — runs on DOMContentLoaded; calls `initCollapsers()`, `buildSparkbars()`, `buildCounts()`, then syncs filter pills
- `updateVisibility()` — hides/shows `.event` and `.month-block` elements based on `activeCategories` (Set) and `activeStatuses` (Set)
- `buildSparkbars()` — reads numeric cell text in MDS table rows and injects a proportional bar under each value
- Collapsible MDS sections and CB sections use `.collapsed` class toggled on the wrapper element
- FAB "jump to today" button scrolls to the `.month-label.current` element

### Adding new events

1. Find the correct `<div class="month-block">` for the target month (or add a new one in date order).
2. Copy an existing `<div class="event event--{category}">` block.
3. Set the badge class (`badge--{category}`), title text, status pill, detail text, and signal text.
4. Mark `completed` class on the event and dot when the event has occurred.

### Updating the MDS table

The MDS table is a standard HTML `<table>` inside `.mds-table`. Columns represent months; add a new `<th>` and the corresponding `<td>` in each data row. The `th-current` class highlights the current month column. Sparkbars are rebuilt automatically by `buildSparkbars()` on page load — no manual update needed.
