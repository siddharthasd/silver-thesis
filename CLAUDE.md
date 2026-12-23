# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal investment research project tracking a **silver (precious metal) investment thesis** built around a "Nine Driver Framework" (documented in `references/Silver Nine Driver Framework August 2026.pdf`). The primary artefact is a single self-contained HTML dashboard file.

## Files

- `silver-thesis-key-milestones.html` — the full research dashboard; no build step, open directly in a browser
- `references/Silver Nine Driver Framework August 2026.pdf` — the underlying framework document this dashboard tracks
- `update-prompt.md` — the phased fortnightly update procedure (Phases 0–8 + Final Step), source rules, colour and table-integrity rules
- `run-audit.md` — independent audit protocol: Part A blind data re-check before edits, Part B section-by-section audit after edits, Part C verification checks
- `check_tables.py` — table validator (`python -I check_tables.py`)

## The Nine Driver Framework

The thesis holds that silver is in a structural multi-year bull market driven by nine simultaneous demand/supply/monetary forces. The framework document is updated periodically; the timeline dashboard tracks events as they confirm, project, or stress-test each driver. **Exit discipline: hold to 2034 or $300/oz.**

| # | Driver | Status (as of Dec 22, 2026) | Dashboard categories |
|---|--------|------------------------------|---------------------|
| 1 | COMEX Registered & Eligible Drain | **Active — alarm** — registered 72.2 moz (Dec 21–22, goldsilver.ai/metalcharts; 88.2 Dec 2, 97.4 end-Nov) — below 80 moz alarm, −29 moz in 30 days; eligible 210.5; Reg/Eligible 0.34x; Reg/OI ~0.13x (CFTC OI 112,728, Dec 16; formula Registered ÷ (OI × 5,000 oz), history recomputed Dec 23); Dec deliveries ~48 moz (disputed: one tracker far lower); 1M lease eased 11.3% → ~5.2%, 3M ~1.4% (Dec 18); spot–3M +30¢ contango (Dec 17). Next threshold 60 moz | `price`, `macro` |
| 2 | SHFE Critically Low Deliverable Stocks | **Softening (stale)** — ~1,277t (41.1 moz, Nov 19; no Dec print); SGE +11.7% gross vs US spot = ~−$0.5/oz net of 13% VAT (Dec 22); 14-month backwardation ended | `price`, `macro` |
| 3 | RBI Silver Collateral Monetisation Policy | Operative since 1 Apr 2026; repo 6.00% (+50bp Dec 4); Nov CPI 6.17%; no collateral measures; duty 15%; silver tariff value $1,398/kg (Notif. 107/2026, eff. Dec 16; $1,442 eff. Dec 1); FX reserves $702.0bn (wk Dec 11); USD/INR 92.3; Nov silver imports $2.83bn (+163% y/y; ~2,000t dashboard arithmetic, not official) | `india`, `duty` |
| 4 | ALMM-2 Solar Module Mandate | Operative since 1 Jun 2026; **MNRE O.M. 283/80/2026-GRID SOLAR (Dec 16): Dec 31 net-metering/open-access exemption end confirmed, no blanket extension** (case-by-case relief, claims by Jan 15 2027); capacity ~37.4–37.8 GW at 12th rev (trade press ~49 GW, unverified); newer enrolments skew TOPCon (PERC is lower silver/W than standard TOPCon — caveat added) | `almm` |
| 5 | Chinese VAT Rebate Removal on PV Exports | **Fading** — front-loading complete; no new Dec data; China silver-nitrate output −17.6% YTD (SMM) | `macro` |
| 6 | Mexican Supply Frictions | No Dec cartel/mine news; Fresnillo Q3 10.3 moz (−11.6% y/y); interim review Mexico 174 Moz 2026, mine supply 834 (−1%) | `macro` |
| 7 | SEBI ETF/MF Valuation Circulars | **Active — strengthening** — AMFI Nov silver ETF inflows ₹9,278 cr (3× Oct ₹3,092 cr); MCX ~₹147,000/kg (Dec 22) | `india` |
| 8 | Geopolitical Risk Premium (Hormuz) | **Mixed** — EIA spot WTI $77.73 / Brent $83.33 (Dec 15), then tanker strikes near Hormuz (UKMTO Dec 12–17) lifted futures to WTI $84.34 / Brent $93.90 (Dec 22, press); OPEC+ deferred 2027 decision; DXY ~106.2 dominates | `macro`, `catalyst` |
| 9 | Stagflation / Monetary-System Stress | **Most active** — Fed +25bp to 4.00–4.25% Dec 9 (12–0; SEP 2027 median 4.6%; Jan hike ~85% odds); Dec 22: UST 3Y 4.85 / 10Y 5.02 / 30Y 5.41, TIPS 2.86 (Treasury.gov); JGB 10Y 2.75 (MOF); RFI 0.47 (no bonus, 30Y−10Y 39bp); Nov CPI 3.7% / core 2.9%; Nov PPI 5.7%; BOJ 1.50% (Dec 18), ECB +25bp, BoE hold; HY OAS 357 (Dec 21; peak 391 Dec 15); LSTA distress ~8.5% Nov (snippet); BDC non-accruals ~3.6%; M2 $23.62tn (Nov, ATH) | `fed`, `boj`, `credit`, `macro`, `cb` |

**Interim review (Nov 12 2026, Metals Focus / Silver Institute) — full table retrieved Dec 4 and DS tab 2025/2026E restated:** 2026E supply 1,045 (mine 834, recycling 210, hedging 0, official 1), demand 1,081 (industrial 640, photography 23, jewellery 148, silverware 35, bar & coin 215, net hedging demand 20) → deficit 35 before funds; ETP −45 → balance less ETPs +10. 2025: supply 1,078, demand 1,132, deficit 54, ETP +278, less ETPs −332. PV ~148 (640 − ex-PV 492). Cumulative 2021–26E on dashboard basis ~−525. 2027 "closer to balance, possible small surplus" — no figure; +37.3 Moz remains an interview number. 2021–2024 columns are still WSS-2026 basis (ETF inside total demand).

**Core pillar (added Nov 11 2026) — sustained & growing industrial deficit: IMPAIRED.** Previously assumed, not listed as a driver. Metals Focus (Oct 19 interview): 2026 deficit 35.4 Moz (WSS Apr: 46.3) turning to a theoretical **+37.3 Moz surplus in 2027**, industrial demand 618.2 Moz; Deutsche Bank (Oct 7): surplus as early as 2027, solar silver demand >20% lower in 2026, silver per cell −17%. Only 2027 is sourced; the Silver Demand Supply tab now carries 2027P–2030P projections (dashboard model: balance +37.3 / +38 / +45 / +50.5 Moz) plus scenarios A (deficit persists) / B (base) / C (accelerated substitution) and a critical evaluation (surplus is partly a fund-flow call; 2026 deficit may be overstated by ETF outflows; industrial sub-rows no longer sum to the total from 2024 — shown as an Unallocated row). **Scenario D (hard landing / depression, premise not forecast) added Nov 11 2026:** balance +163 / +205 / +138 / +84 Moz 2027P–2030P; cumulative 2021–26E deficit refilled by ~2029P. **Exit discipline rewritten:** hold to 2034 or $300/oz rule unchanged, but $300 is explicitly conditional on the monetary leg alone (needs gold ~$9,000–15,000 at gold/silver 30–50, or ~$23,100 at today’s ~77, plus fund inflows and silver outperforming gold). $60 monthly-close invalidation is breached and under review. Next: mid-Nov Metals Focus / Silver Institute interim review.

**Driver 9 sub-threads:**
- **9a** Fed policy — funds 4.00–4.25% after Dec 9 hike (12–0); SEP median 4.1 (2026) / 4.6 (2027) / 4.1 (2028), longer run 3.4. Nov CPI 3.7% / core 2.9%; Nov PPI 5.7%; Nov payrolls −6k (Sep–Oct −78k). Nov PCE and Q3 GDP third estimate due Dec 23. Next FOMC Jan 26–27 (~85% hike odds).
- **9b** Treasury buyback — Dec ops ~$38.8B; Dec 8 20–30Y ($15.97B offered, $0.91B accepted of $6B, on price) and Dec 17 5–7Y thin. 3M bill vs SOFR ~28bp (watch, below 30 warn). Bill share 23.4% (MSPD Nov 30). Debt maturing ≤12M ~$9.5T (watch, carried).
- **9c** Auction demand — 10Y reopening (Dec 8) B/C 2.64, stop-through; 30Y reopening (Dec 10) B/C 2.57, dealers 8.1%, tail ~+1.1bp (trade press); 20Y (Dec 22) B/C 2.80, dealers 6.3%. UST chain stage 2 = WATCH. Next: 2Y/5Y/7Y Dec 28–29.
- **9d** Buyer-base shift — TIC Oct: foreign holdings $9,326.0B; official $3,700.7B; China $558.7B (new low); Japan $1,094.0B (+$30.9B). Next TIC mid-Jan.
- **9e** Debt-service math — CBO FY27 Oct–Nov deficit $588B (+$130B y/y); net interest +17% y/y; net interest/revenue ~18.7% (warn, carried).
- **9f** Fiscal off-ramps all constrained — unchanged.
- **9g** Reserve diversification — PBoC +0.64 moz (~20t) Nov to 78.94 moz (~2,455t; 25th month); WGC Oct +40t; Q3 321t (YTD 675t); Turkey Q3 ~−43t derived (YTD −82t); RBI no buying Apr–Sep (880.52t); G/S ~87 (Dec 22).

**COT positioning watch:** Disaggregated managed money net (CFTC primary): Nov 24 −915 (first net short) → Dec 1 −1,137 → Dec 8 −3,400 → Dec 16 −3,259 (dashboard Dec cell −3.3k, lo-v capitulation). Legacy non-commercial net long 13,527 (Dec 16). OI 112,728. The Dec 9 hike did not trigger short-covering; fuel remains at a series extreme. ETF: SLV 502.2 moz (Dec 22) + PSLV 204.6 (Nov 23, stale) ≈ 707 moz.

**Key price levels (as of Dec 22, 2026):** Silver ~$41.4 (spot; not CME-verified; Dec 9 FOMC spike ~$47 = December high; overnight low $40.60); Nov 30 month-end ~$42.9. Gold ~$3,600 (three-week low); G/S ~87 (Nov 30 ~85, Dec 3 ~81). Supports $40.6 / $40 / $38; resistance $43.5, $46.5–47, $50, $60. Structural support ~$60 — **breached on Oct and Nov monthly closes; Dec 22 ~31% below; a third sub-$60 close on Dec 31 is all but certain.** $300 arithmetic at G/S ~87 needs gold ~$26,100. WTI ~$78 EIA spot (Dec 15) / ~$84 futures; DXY ~106.2; USD/JPY 161.7.

**India import mechanics:** Duty 15% since May 13, 2026 (no change through Dec 22); tariff value $1,398/kg (Notif. 107/2026, eff. Dec 16). DGFT eased licensing Oct 9/13 (~6,500t permits over six months). Oct import value ₹18,634 cr (~1,000–1,100t est.); Nov $2.83bn (+163% y/y; ~2,000t at ~$43/oz, dashboard arithmetic). Record Nov merchandise deficit $49.6bn. IIBX Oct–Nov volumes not found. MCX ~₹147,000/kg (Dec 22). RBI repo 6.00%; FX reserves $702.0bn (Dec 11), ~$84bn below the Sep record. A duty cut to 6% would trigger ~500–800t surge, but a tightening RBI defending the rupee makes it unlikely near term. At ~$41.4 the 15% duty arbitrage is ~$6/oz.

**Forward milestones to watch:** **Dec 23** Nov PCE + Q3 GDP third estimate. **Dec 28–29** 2Y/5Y/7Y auctions. **Dec 31** ALMM exemption expiry (confirmed, no extension) and month-end close vs $60. **~Jan 7** PBoC Dec reserves, WGC Nov CB stats. **Early–mid Jan** Dec payrolls and CPI (BLS schedule). **Jan 15** ALMM case-by-case relief claims deadline. **Jan 21–22** BOJ. **Jan 26–27** FOMC (~85% hike odds). **Feb 2027** Q4 BDC 10-Ks.

---

## Dashboard Architecture

The HTML file is a single-file app (~5,400 lines): all CSS, HTML, and JavaScript in one file. No external dependencies beyond system fonts.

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
