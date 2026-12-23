# Silver Thesis Dashboard — Fortnightly Update Prompt
# Run this prompt in a single Claude Code session approximately every two weeks.
# File: silver-thesis-key-milestones.html
# Path: C:\Users\siddhartha.dhamankar\OneDrive - Accenture\Documents\Personal\content\personal\silver\
# Git remote: https://github.com/siddharthasd/silver-thesis (branch: main)
# CLAUDE.md in the project directory contains full architecture reference — read it first.

---

You are updating a personal silver investment research dashboard (single-file HTML, no build step).
Work through each phase below in order, one section at a time. After completing each phase,
commit and push to git before moving to the next phase. Do not batch phases.

CONVENTIONS:
- The MDS table is reversed: newest month is the FIRST data column (class="col-current"), oldest is last.
- ~ prefix = estimated/unconfirmed. No prefix = confirmed from official source.
- Always prefer official sources (central bank, exchange, government statistics) over aggregators.
- For "last trading day" references: if the target date falls on a weekend, use the prior Friday.
- Today's date is [INSERT DATE]. The reference date for this update is [INSERT LAST TRADING DAY].

SOURCE & DATA-QUALITY RULES (added Nov 2026 after the Nov 16 run):
- Fed H.15 / H.10 publish with a ~1 trading-day lag. If the reference date is not yet on the release,
  use the latest published date, say so in the MDS note, and do NOT mark ~ (it is still official).
- Veterans Day (Nov 11) and other bond-market holidays have no H.15 values — never fabricate them.
- Daily gold/silver closes: Kitco (kitco.com/news) and usagold.com daily reports are usable for spot,
  but are NOT CME settlements — keep ~. usagold.com returns HTTP 403 to WebFetch; use WebSearch snippets.
- COMEX inventories: goldsilver.ai/metal-prices/comex-silver (registered/eligible, dated). metalcharts.org
  is an acceptable cross-check only.
- COT — TWO DIFFERENT SERIES, never mix them:
    (1) CFTC LEGACY non-commercial net (cftc.gov/dea/futures/deacmxlf.htm, silver block code 084691):
        long minus short, excludes spreading. Official.
    (2) CFTC DISAGGREGATED managed-money net (the series the dashboard's "COT managed money" row and
        thresholds use: <5k capitulation, >45k crowded). cftc.gov's disaggregated page (deacmxsf) may
        return legacy format; cross-check with metalcharts.org/cot/silver or tradingster.com/cot
        (also lists producer/merchant and swap-dealer nets). Always state which series and the report date.
  The report is "as of Tuesday", released Friday 3:30pm ET — but after the Oct–Nov 2026 shutdown, releases
  ran late (Nov 10 data scheduled Nov 16). If the newest week isn't out, use the last confirmed week and say so.
  NEVER carry forward an older estimate (e.g. "~8,000") over a newer confirmed print — replace it.
  COT reading checklist: net managed-money change w/w, whether price and positioning moved together
  (capitulation vs. rebuilding), OI change, commercial/swap net (the other side), and short-covering risk.
- Silver Institute / Metals Focus: besides the April World Silver Survey there is a mid-November INTERIM
  review (published ~Nov 12 2026). Search "Silver Institute interim review" / "Metals Focus silver interim"
  and read silverinstitute.org first; Kitco and FXStreet summarise. It reports the balance BEFORE fund flows
  and "market balance less ETPs" — record both, never one alone.
- Private credit: the big-four BDC Q3 10-Qs (ARCC, FSK, OBDC, GBDC) land ~Nov 5–15; fetch them from SEC EDGAR
  (sec.gov/cgi-bin/browse-edgar). If unavailable, carry forward with ~ and say so; do not infer worsening from
  headlines alone. Qualitative evidence (Goldman credit notes, UBS BDC software exposure, KBDC/BBDC prints)
  goes in a Watch timeline event, not the numeric rows.
- Treasury auctions: results at treasurydirect.gov/auctions/announcements-data-results/; trade-press mirrors
  (helious.io/auctions, thevaultreport.com/treasury-auctions, investinglive.com) give bid-to-cover, tail,
  indirect and dealer shares. Cross-check at least two sources; the tail is vs when-issued yield.
- Equity/tech context (Nov 2026): Kitco PM reports give S&P/Nasdaq/Nvidia moves and Fed-hike odds
  (CME FedWatch). Treat user-supplied market narratives ("Nvidia debacle", "private credit worse") as
  hypotheses to verify, and report where evidence is thin.
- If a requested fact cannot be sourced, say so in the final report rather than filling the cell.

SOURCE & DATA-QUALITY RULES (added Dec 2026 after the Dec 22 run):
- JGB 10Y: fetch the MOF CSV directly — curl https://www.mof.go.jp/english/policy/jgbs/reference/interest_rate/jgbcme.csv
  (current month; historical file jgbcm_all.csv). Read the column by its HEADER ("10Y"), never by position: a
  research agent once reported 1.989% (wrong column) when the true 10Y was 2.754%.
- curl to FRED and home.treasury.gov can hang or return nothing from this machine. Use WebFetch / a web-fetch agent
  for those, and always run curl with a timeout (curl -m 30). Never let a hung background fetch block the run.
- Treasury par yields: home.treasury.gov TextView (daily_treasury_yield_curve, field_tdr_date_value_month=YYYYMM)
  is the primary source for 3Y/10Y/30Y and the real-yield (TIPS) curve.
- If the user declines a WebFetch (e.g. pv-magazine, Barchart), do not retry it. Use a search snippet only if it
  is labelled "(search snippet only — not opened)" in the cell note, keep ~, and list it in the final report.
- When two trackers disagree (e.g. Dec 2026 COMEX deliveries: goldsilver.ai 9,657 contracts vs thevaultreport
  3,252), show the better-sourced figure with ~, name BOTH sources in the note, and flag the conflict in the
  final report. Do not average them or silently pick one.
- NEVER invent dates. Release dates for payrolls, CPI, BOJ meetings and similar must come from the issuer's
  published calendar (BLS, BEA, BOJ). If the calendar was not opened, write "(BLS schedule)" instead of a day.
- Trade-press superlatives ("largest since June", "record") need a source you have actually read. If you can't
  verify one against the table history, drop it.
- Spot vs settlement: CME settlements are rarely fetchable. A Kitco/press spot close is acceptable with ~ and the
  note "spot; not CME-verified". WTI: state the basis (EIA spot vs NYMEX front-month) in the cell note and keep it
  consistent month to month.
- Distinguish official from derived numbers in every note. Example: India Nov imports $2.83bn is official (trade
  release); "~2,000t" is dashboard arithmetic (value ÷ average price) and must be labelled so.
- Before any edits, run the INDEPENDENT DATA AUDIT in run-audit.md (Part A). After all phases, run the
  SECTION-BY-SECTION AUDIT (Part B) before the Final Step.

TABLE INTEGRITY RULES (added Nov 2026 — a dropped Sep cell shifted history one month in 5 DS rows):
- NEW MONTH = INSERT, NEVER OVERWRITE. Add a new first data cell and leave every existing cell in place.
  The old col-current cell becomes the previous month's cell and keeps its value (drop only its col-current class).
  If a value looks wrong, fix it in place; do not reuse the cell for the new month.
- Every <table> with month columns must keep identical cell counts per row. After ANY edit to a month table
  (MDS, UST, DS inventory/curve/positioning/premiums/demand, CB), run the validator and fix every FAIL before committing:
    python -I check_tables.py
  (check_tables.py in the project root: per-row <td> count vs header count for the DS tables and MDS, plus the
  Registered ÷ Eligible = Reg/Eligible cross-check. Exit code 1 = problems.) It does not yet cover the UST and CB
  tables — for those, count <td> per data row against <th> manually. Also eyeball the header month list against the
  first three data cells of each row after adding a column.
  RESOLVED (Nov 16 2026): 7 MDS rows were missing the Feb 26 cell; restored, and check_tables.py passes. Official
  month-end UST 3Y/10Y/30Y (Jan–Aug 26) are now in the MDS from home.treasury.gov (TextView?type=daily_treasury_yield_curve
  &field_tdr_date_value_month=YYYYMM) — a fetchable primary source for any month; use it for H.15 months the Fed page
  hides. REMAINING DATA RISK: USD/JPY and JGB 10Y history (and Gold net premium) were not re-verified and look off vs
  official month-ends (e.g. USD/JPY Mar 26 official ~158.7 vs 154.3 shown; JGB Jan 26 ~2.24 vs 1.92 shown). Verify
  against H.10 (Data Download Program) and MOF jgbcm.csv before relying on them.
- Cross-check overlapping rows: MDS and DS must agree month-for-month on COMEX Registered, SHFE, Reg/OI.
  Reg/Eligible must equal Registered ÷ Eligible (±0.02) in every column; if not, a cell has shifted.
- Never delete a month's cell because its data is unavailable: use "~&#8212;" as a placeholder.
- Use git history to recover lost values: git show <commit>:silver-thesis-key-milestones.html.

COLOUR RULES FOR DS TABLES (hi-v = red, mid-v = amber, lo-v = green, none = OK). Apply to EVERY month cell, not just
the current one, using the thresholds printed in each row label — never colour by hand or by feel:
- COMEX Registered: <120 moz mid-v; <80 hi-v.     - Reg/Eligible: <0.40x mid-v.
- Reg/OI coverage: <0.35x mid-v; <0.25x hi-v.     - SHFE deliverable: <35 moz mid-v; <28 moz hi-v.
- Lease rates: >1.5% mid-v; >3% hi-v.              - Spot–3M backwardation <0: hi-v (mild -1 to -15¢: mid-v).
- COT managed money: <5k lo-v (capitulation = contrarian buy); >45k hi-v.
Stage tiles in the Physical Stress Signal chain follow the WORST dot inside them (ok → watch → warn). A dot may
not be green if its value is a carry-forward more than ~4 weeks old, was restated, or has no new print: set it to
watch and label it "(stale)" / "(carried)". Re-evaluate all dots and the stage badge every update (Phase 4b).
If a series is restated or its basis changes (e.g. SHFE 868t → 1,407t, Reg/OI formula), recalibrate the thresholds or
flag the series break in the row note — never leave thresholds set on the old basis.
- Other DS rows use the thresholds in their row labels: Shanghai premium >+$2 mid-v (≥+$10 hi-v); India premium
  >+$2 mid-v, >+$5 hi-v; PSLV premium >5% mid-v; US Mint ≥2 mid / ≥4 hi Moz; SGE withdrawals ≥12 mid / ≥18 hi Moz;
  China HS-7106 ≥500 mid / ≥700 hi t; COMEX delivery ≥10 mid / ≥20 hi Moz; India total imports ≥300 mid / ≥500 hi t;
  ETF holdings >720 Moz hi-v.

COLOUR RULES — GENERAL (added Dec 2026; the audit found dozens of hand-coloured cells contradicting their thresholds):
- Same principle for UST (watch-v / warn-v) and MDS private credit (pc-watch / pc-warn / pc-stress / pc-crisis):
  colour comes from the row-label threshold, on every column.
- "Above X" / "below X" are STRICT. A value equal to the threshold is not breached (Debt maturing ~9.5 with
  "above $9.5T = warn" is watch, not warn; 30Y tail +1.0 with "above +1.0" is uncoloured).
- Recolour by script, not by hand: parse each row's thresholds, then reclassify all 24 cells, keeping col-current /
  col-divider. Strip HTML entities BEFORE parsing numbers. The placeholder "~&#8212;" contains the digits 8212, and
  a naive parser coloured seven empty cells hi-v in the Dec run. Placeholders never carry a colour class.
- When a dot or value says "(carried)" or "(stale)", its chain dot is watch, never ok. Stage badges follow the
  worst dot: this applies to the UST chain (badge text OK/WATCH/WARNING — not "AMBER") as well as the DS chain.
- If row-label thresholds and this prompt disagree, align the row label to this prompt in the same commit and say so.
  Dec 2026 alignments: COMEX Registered <120 mid / <80 hi; Reg/OI <0.35 mid / <0.25 hi.

---

## PHASE 0 — PREPARATION

1. Read the file to understand its current state.
2. Find the current col-current header: grep for `col-current th-current` or `th-current col-current`
   in the thead rows of the Market Data table. Note which month/year it shows (e.g. "Sep 26").
3. Determine update mode:
   - SAME MONTH: If [INSERT LAST TRADING DAY] falls in the same month as col-current → update
     existing col-current cells with more accurate data. Remove ~ from confirmed values.
   - NEW MONTH: If [INSERT LAST TRADING DAY] is in a new month → add a new column as follows:

   ADDING A NEW MONTH COLUMN (do this if new month):
   a. In every <tr class="row-group"> row: increment colspan from 22 to 23.
   b. In every thead <tr> that has the month headers:
      - Remove class="col-current th-current" (or "th-current col-current") from the old Sep 26 <th>.
      - Prepend a new <th class="col-current th-current">MMM YY†</th> as the first data header.
   c. In every data row (<tr class="row-*">):
      - Remove class="col-current" from the old col-current <td>.
      - Prepend a new <td class="col-current">~</td> (placeholder) as the first data cell,
        immediately after the label <td>. Fill with ~ until confirmed.
   d. The col-divider column stays on Jan 26 (no change to its class or position).
   e. After adding the new column structure, proceed to update the new col-current cells below.

---

## PHASE 1 — MARKET DATA TAB (tab id: marketdata)

IMPORTANT — INLINE COMMENTS ARE THE AUTHORITATIVE GUIDE FOR EACH METRIC:
Each metric row in the HTML is preceded by a <!-- METRIC: ... --> comment block containing:
  Source : the exact official source URL and publication to use
  Format : units, decimal places, and ~ convention
  Dir    : what direction is bullish/bearish and what the warn/alarm thresholds are
  Notes  : critical caveats (conversion formulas, what NOT to use, etc.)

Before updating each metric, read its inline comment. The instructions below are a summary;
the inline comment wins if there is any discrepancy. Grep for "<!-- METRIC:" to navigate to them.

Work through each group in the Market Data Snapshot table. For each metric:
- Read the inline <!-- METRIC: --> comment immediately above that metric's <tr>.
- Search the specified official source for the value as of [INSERT LAST TRADING DAY].
- Update the col-current <td> cell. Remove ~ if confirmed; keep ~ if estimated.
- Do NOT change any other column's values unless you spot a clear error.

### Group 1: FX & Rates

**Rate Fragility Index (RFI)**
NEVER search externally. Formula: RFI = −0.6816 + (0.0549 × JGB_10Y) + (0.1852 × UST_30Y).
Bear-steepener bonus: add +0.04–0.06 ONLY when BOTH (UST_30Y > 5.0%) AND (30Y − 10Y > 1.0%).
Use the JGB 10Y and UST 30Y values confirmed in this same update. Round to 2 decimal places.

**USD/JPY** — Fed H.10 (federalreserve.gov/releases/h10). Daily rate for [INSERT LAST TRADING DAY]. 1 decimal.
**JGB 10Y (%)** — Bank of Japan (stat-search.boj.or.jp) or MOF Japan. 2 decimal. Confirm BEFORE computing RFI.
**UST 30Y / 10Y / 3Y (%)** — Fed H.15 (federalreserve.gov/releases/h15). 2 decimal.

**Fed Funds Rate (%)**
Read the inline <!-- METRIC: Fed Funds Rate --> comment for full sourcing details.
Source: FOMC press release (federalreserve.gov/monetarypolicy/openmarket.htm) — issued same day as each decision.
Report the UPPER BOUND of the FOMC target range (e.g., 3.50–3.75% → enter 3.75). Do NOT use EFFR.
No ~ if sourced from a confirmed FOMC press release. Carry forward UNCHANGED between meetings.
KNOWN ANCHORS: Jan 2025 = 4.50 | Jan 2026 = 3.75 (after 3 cuts: May/Sep 2025, Jan 2026) | Sep 2026 = 4.00 (hike Sep 17) | Oct 28 2026 = hold 3.75–4.00 (10–2) | Dec 9 2026 = 4.25 (hike to 4.00–4.25, 12–0) | next FOMC Jan 26–27 2027.
Dec 2026 SEP median: 4.1 (2026) / 4.6 (2027) / 4.1 (2028), longer run 3.4. When a new SEP is published, also
update the "Current:" and dot-plot lines in the Fed Funds METRIC comment.
WARN ≥ 4.50%. ALARM ≥ 5.00%.
!! NEVER interpolate between FOMC meetings — rate is a step function, not a ramp !!
Note: this row appears in BOTH the MDS table (row-fx) AND the UST tab Funding Pressure group.
Update both cells from the same confirmed FOMC source.

### Group 2: Silver & Gold

**Silver COMEX ($/oz)** — CME Group front-month SI settlement. Round to 1 decimal.
**Silver Shanghai ($/oz)** — SHFE CNY/kg ÷ 32.15 ÷ USD/CNY. Always mark ~.
**Gold COMEX ($/oz)** — CME Group front-month GC settlement. Round to nearest integer.
**Gold Shanghai ($/oz)** — SGE Au9999 CNY/g × 31.1035 ÷ USD/CNY. Always mark ~.
**Gold/Silver Ratio** — CALCULATED: Gold COMEX ÷ Silver COMEX. Round to nearest integer. Mark ~ if either input is ~.

**Silver net premium (%)** — CALCULATED NET OF VAT: ((Shanghai − COMEX) ÷ COMEX) × 100 − 13. Always mark ~.
  The row label says "above 0% = demand above VAT floor", so a gross figure (e.g. +12%) is WRONG here: it reads as a
  strong bid when it is really a ~−1% discount. Historical cells before Nov 2026 are on a mixed basis, as noted in the
  MDS note. The DS "Shanghai vs LBMA ($/oz) — net of 13% VAT" row must agree in sign with this cell.
**Gold net premium (%)** — ((Shanghai − COMEX) ÷ COMEX) × 100 (gold has no 13% VAT adjustment in this row). Mark ~.
**Silver backwardation / Gold backwardation** — CME front-month minus 3-month settlement.
  Values: "yes" (>15¢), "mild" (1–15¢), "—" (contango). Classes: sig-stress / sig-mild / sig-none.

### Group 3: Inventories

**COMEX Registered (moz)**
Source: goldsilver.ai or thevaultreport.com (daily CME warehouse report). Round to 1 decimal.
WARN < 120 moz. ALARM < 80 moz (aligned with the DS colour rules, Dec 2026). Also update this value in the DS
tab Exchange Inventories table independently.

**SHFE Silver (moz)**
Source: SHFE daily warrant stock report (shfe.com.cn) or CEIC.
Convert: moz = tonnes × 0.03215 (= tonnes × 1000 × 32.15 ÷ 1,000,000). Round to 1 decimal.
WARN < 35 moz. ALARM < 28 moz. Also update in DS tab independently.

### Group 4: Macro & Monetary

**WTI Crude ($/bbl)** — CME/NYMEX CL front-month settlement or EIA. Round to nearest integer.
**DXY (USD Index)** — ICE US Dollar Index via Investing.com or TradingView. Round to 1 decimal.
**US 10Y Real (TIPS %)** — FRED DFII10 or Fed H.15. Round to 2 decimal.
**US M2 ($tn)** — Fed H.6 / FRED M2SL. Round to 2 decimal. Mark ~ if reference month not yet published.

### Group 5: India

**USD/INR** — RBI Reference Rate (rbi.org.in/scripts/ReferenceRateArchive.aspx) or Fed H.10. Round to 1 decimal.
**India FX Reserves ($bn)** — RBI Weekly Statistical Supplement Table 1 (total: FCA + gold + SDR + IMF tranche). Round to 1 decimal.
**MCX Silver (₹000/kg)** — MCX front-month settlement (mcxindia.com) or Goodreturns.in. ₹/kg ÷ 1000. Round to nearest integer.

### Group 6: Private Credit Stress — Early Warning Indicators

Read each metric's inline <!-- METRIC: --> comment for exact source, thresholds, and critical notes.
!! THRESHOLDS: the 5-band calibration printed in each ROW LABEL (Sep 21 2026) is authoritative. The 3-band
   WARN/ALARM figures listed below are LEGACY and kept only for context. Where they differ, the row label wins. !!
Classes: pc-watch / pc-warn / pc-stress / pc-crisis. Row-label bands (Dec 2026):
  BDC P/NAV OK ≥0.88 / watch 0.78–0.88 / warning 0.70–0.78 / alarm <0.70 · LSTA distress 3.5 / 5 / 10 / 18% ·
  HY OAS 300 / 400 / 600 / 900bp · non-accruals 2 / 3 / 5% · dual-track 3 / 4.5 / 6 / 10% · HY distress 8 / 12% ·
  loan bid 97 / 94 / 87 / 76¢ · CLO equity 10 / 5 / 0 / −16% · refi % of T12M avg 80 / 50 / 30 / 15 · PIK % of mkt/yr 4 / 6 / 8.
The metrics reference modal must show the same bands. Check this whenever a row label changes.
Quarterly series (non-accruals) are a STEP function by quarter: all three months of a quarter carry the quarter's
value, and later months carry it until the next 10-Q/10-K. Do not drift ±0.1 month to month.

**BDC sector Price/NAV (x)** — VanEck BIZD ETF vs reported NAV (vaneck.com). WARN < 0.85x. ALARM < 0.80x. Round to 2 decimal.
**LSTA distress ratio (% loans <80¢)** — PitchBook LCD (pitchbook.com). WARN > 5%. ALARM > 7%.
**HY OAS — ICE BofA (bps)** — FRED BAMLH0A0HYM2. WARN > 400bps. ALARM > 600bps. Round to nearest integer.
**Private-credit non-accruals (% at cost)**
Read the inline <!-- METRIC: Private-credit non-accruals --> comment for full step-by-step instructions.
Calculation: weighted average of quarterly 10-Q non-accrual disclosures across four BDCs:
  ARCC (38% weight) + FSK (25%) + OBDC (24%) + GBDC (13%)
  = Σ(BDC_i non-accrual% at cost × weight_i). Round to 1 decimal.
!! NEVER estimate from ARCC alone — FSK runs ~6–8% at cost and pulls the weighted average above 2% !!
Filing lookup: SEC EDGAR → company name → 10-Q → search text for "non-accrual" → extract % at cost.
Filing schedule: Q1 ~May 15 | Q2 ~Aug 15 | Q3 ~Nov 15 | Q4 ~Feb 15.
Between filings: carry forward the prior quarter's value UNCHANGED (no linear interpolation).
Alternative: PitchBook LCD BDC Monitor or Lincoln International Semi-Annual BDC Report.
WARN > 2%. ALARM > 3%. Always mark ~.

**Leveraged-loan dual-track default rate (%, T12M)**
Source: PitchBook LCD Monthly Default Report — DUAL-TRACK methodology only.
!! DO NOT use Fitch all-inclusive rate (reports ~6% for 2025 — different, broader LME definition) !!
Three measures exist: (1) payment-only ~0.87% Aug 2026; (2) dual-track ~2.87% Aug 2026 ← USE THIS;
(3) Fitch all-inclusive ~6% ← DO NOT USE. WARN > 3%. ALARM > 5%. Always mark ~.

**HY distress ratio (% bonds >1000bps OAS)** — S&P HY Distressed Bond Index or LCD. WARN > 8%. ALARM > 12%.
**Avg leveraged loan bid (cents on $)** — PitchBook LCD / Morningstar LSTA index. WARN < 96¢. ALARM < 93¢. Round to 1 decimal.
**CLO equity trailing 12M return (%)** — Palmer Square / Intex CLO data. WARN < 5%. ALARM < 0%. Always mark ~. Round to nearest integer.
**Lev-loan refinancing volumes ($bn, monthly)** — PitchBook LCD monthly issuance report (refi-only). WARN < $20bn. ALARM < $10bn. Mark ~.
**PIK toggle + amend-and-extend ($bn, monthly est.)**
Read the inline <!-- METRIC: PIK toggle --> comment for full sourcing and construction methodology.
No single authoritative public source — construct the estimate using this priority order:
  (1) Octus (octus.com) — "Distressed A&E / LME Volume" tables (paywalled; most comprehensive)
  (2) PitchBook LCD Default Monitor (pitchbook.com/lcd) — "LME Volume" section
  (3) SEC EDGAR BDC 10-Q filings — manual tally of PIK elections + maturity extension $ amounts
  (4) If none available: use the structured CONSTRUCT method in the inline comment.
DISTRESSED transactions only — exclude routine repricings done by healthy borrowers.
CONSTRUCT (fallback, when sources 1–3 unavailable):
  - Start from prior month's value
  - LSTA distress ratio rose >0.5pp → add ~$1–2bn; fell >0.5pp → subtract ~$1bn
  - Major credit event (shock, market seizure) → add $3–5bn that month; decay over 2–3 months
  - LSTA distress sustained >6% → floor at $10bn+
  - Cross-check against dual-track default rate direction; flag divergences
KNOWN ANCHORS (calibrate estimates near these months):
  Apr 2025: ~$9bn (Liberation Day tariff shock) | Mar 2026: ~$13bn (LSTA peak 7.23%)
!! NEVER build as a linear ramp — real A&E is event-driven and lumpy !!
WARN > $5bn. ALARM > $8bn. Always mark ~.

Commit and push: "data([MMM-YY]): update Market Data Snapshot with [date] data"

---

## PHASE 2 — US TREASURY DATA TAB (tab id: ust)

Read the current content of the US Treasury Data tab panel (id="ust").
Identify all tables, charts, or data sections within it.
For each table or section:
1. Identify the metrics tracked (likely: UST yield curve, bid-to-cover ratios, auction demand, primary dealer share, foreign holdings, debt/GDP).
2. Search official sources: TreasuryDirect.gov auction results, Fed H.15, FRED, Office of Debt Management Quarterly Refunding.
3. Update the most recent data points. Add new rows or columns for months/quarters since last update.
4. Update any narrative text describing the current state of treasury market conditions.

The UST tab Monthly Treasury Stress Metrics table has five row groups:
  Debt Structure | Funding Pressure | Auction Stress 10Y | Auction Stress 30Y | Fiscal Consequence

**Funding Pressure — Fed Funds Rate (upper bound %)**: first row in the Funding Pressure group.
Source: FOMC press release (same as Phase 1). Upper bound of target range. No ~ if confirmed.
Thresholds: watch-v class ≥ 4.50%; warn-v class ≥ 5.00%. Carry forward between meetings.
Current anchor: 4.25% (Dec 8–9, 2026 FOMC: +25bps to 4.00–4.25%, 12–0; next FOMC Jan 26–27 2027).

UST-specific rules (Dec 2026):
- Recolour every column of the Monthly Treasury Stress Metrics table from the row thresholds (see COLOUR RULES — GENERAL).
- The UST table is NOT covered by check_tables.py. Verify 25 cells per data row by script. Count <td> only:
  counting "<th" also matches "<thead" and gives a false 26.
- Debt maturing ≤12M, WAM and net interest/revenue usually have no new print in a fortnight. If carried, say so in
  the snote ("Carried forward, not re-sourced this update"). A partial-month figure (e.g. net bill issuance from the
  Dec 1–7 DTS only) must say which days it covers.
- Buyback wording: report offered vs accepted vs cap for each thin operation, and give the reason if Treasury states
  one (e.g. "offers rejected on price").

Key sources:
- Fed Funds Rate: federalreserve.gov/monetarypolicy/openmarket.htm (same source as Phase 1)
- Auction results: treasurydirect.gov/auctions/upcoming/ and /announcements-data-results/
- Foreign holdings: Treasury International Capital (TIC) data: ticdata.treasury.gov
- Bid-to-cover and primary dealer data: NY Fed (newyorkfed.org/markets/primarydealers)
- Debt service math: CBO Monthly Budget Review (cbo.gov)
- Buyback program: treasurydirect.gov/auctions/announcements-data-results/announcement-results-press-releases/

Commit and push: "data([MMM-YY]): update US Treasury Data tab"

---

## PHASE 3 — INDIA POLICIES TAB (tab id: india)

Read the current India Policies tab. It contains tabbed policy cards covering:
1. Import duty structure (BCD + AIDC on silver)
2. IIBX licensing and import quota
3. ALMM-2 solar module mandate (operative Jun 2026)
4. RBI Silver Collateral Monetisation Policy (operative Apr 2026)
5. SEBI ETF/MF Valuation Circulars (operative Apr 2026)

For each policy card, check for updates since the last dashboard update:

**Import Duty (CBIC)**
Source: Central Board of Indirect Taxes and Customs (cbic.gov.in). Search for recent notifications
on customs duty rates for silver (HS code 7106). Check if BCD (currently 10%) or AIDC (currently 5%)
have changed. Check effective date and gazette notification number.

**IIBX Import Licensing**
Source: India International Bullion Exchange (iibx.co.in) or DGFT notifications (dgft.gov.in).
Track: volume of import licenses issued (tonnes per month), current domestic premium ($/oz),
any new licensing circulars.

**ALMM-2 Solar Mandate**
Source: Ministry of New and Renewable Energy (mnre.gov.in), ALMM order notifications.
Track: any updates to the approved list, exemption status for net-metering/open-access projects,
progress toward Dec 31 2026 deadline for exemption expiry. Search for "ALMM List II" notifications.

**RBI Silver Collateral Policy**
Source: Reserve Bank of India (rbi.org.in). Search for circulars on silver as eligible collateral,
any updates to loan-to-value ratios or implementation guidance.

**SEBI ETF/MF Valuation**
Source: SEBI (sebi.gov.in) circulars. Search for any amendments to the silver ETF/MF valuation
circular from Apr 2026. Track AUM growth in silver ETFs/MFs (AMFI monthly data: amfiindia.com).

For each policy: update the "Last Updated" date, current status badge (Active / Watch / Suspended),
and any new detail text. Add a new event entry if a material change occurred.

India-tab rules (Dec 2026):
- Price-dependent figures go stale when silver moves. Recompute every run: duty arbitrage (15% × current COMEX $/oz),
  INR→USD conversions (₹2.5 lakh at the current USD/INR), and "$X below record" for FX reserves.
- When appending a new dated update to a card value, delete the superseded clause it replaces (e.g. an older
  "no rate change found through 4 Dec"). Do not let two "as of" statements contradict each other.
- Sweep narrative paragraphs (not just data rows) for "As of <old month>" / "currently" / "now" phrases.
  Rewrite them as dated history or update them.
- When a new official document is issued (e.g. MNRE O.M. 283/80/2026-GRID SOLAR, Dec 16), add it to the card's
  "Government sources" links and to the "Key implementation history" paragraph, not only to a data row.
- Link labels must name the latest revision (e.g. "ALMM List II — Revision 15"), not an old one.
- Technical claims need a caveat when the evidence is mixed. Example: PERC uses less silver per watt than
  standard TOPCon, so "Indian cells are more silver-intensive" holds for HJT and thrifted TOPCon only.

Commit and push: "data([MMM-YY]): update India Policies tab"

---

## PHASE 4 — SILVER DEMAND SUPPLY TAB (tab id: ds)

Read the current Silver Demand Supply tab (id="tab-ds"). It has SEVEN distinct sections, each
with its own data that must be updated independently. Work through them in order.

IMPORTANT: The DS tab tracks the same COMEX/SHFE inventory figures as the MDS table in Phase 1,
but in separate HTML cells — update BOTH when inventory data changes.

### 4a. "As of" date
Update the ds-signal-asof div: change the date to [INSERT LAST TRADING DAY].

### 4b. Physical Stress Signal chain (ds-chain)
(Follow TABLE INTEGRITY RULES and COLOUR RULES above. Re-grade every dot and every stage badge each update.)
Each ds-mrow shows a current value in ds-mval and a signal dot (ds-mdot class: ok / watch / warn).
Update the ds-mval text for COMEX Registered, Reg/OI coverage, LBMA vault holdings, and SHFE
deliverable to match Phase 1 confirmed values. Then update each ds-mdot class:
- COMEX Registered: warn class if <80 moz (alarm), watch if 80–120, ok if ≥120
- Reg/OI coverage: warn class if <0.25x, watch if 0.25–0.35x, ok if ≥0.35x
- Lease rates: warn class if >3%, watch if >1.5%; spot–3M: warn if <−15¢, watch if −1 to −15¢, ok if contango
- SHFE deliverable: alarm (warn class) if <28 moz, warn if <35 moz, ok if ≥35 moz
- Update Stage badges (s-ok / s-watch / s-warn) on each ds-stage div based on the worst dot within it.

### 4c. Exchange Inventories table (ds-table, id="ds-inventory")
Monthly col-current update. Sources: CME Group, LBMA, SHFE (same as Phase 1 Group 3).
Update col-current cells for:
- COMEX Registered (moz): same value as Phase 1
- COMEX Eligible (moz): goldsilver.ai total inventory minus COMEX registered
- Registered / Eligible ratio: COMEX Registered ÷ COMEX Eligible (round to 2 dp); mark ~ if estimated
- Reg / Open-Interest coverage (x): COMEX Registered ÷ (Open Interest × 5,000 oz ÷ 1,000,000)
- LBMA vault holdings (moz): LBMA Monthly Statistics (lbma.org.uk); mark — if not yet published
- SHFE deliverable silver (moz): same value as Phase 1; apply hi-v class if <28 moz, remove if ≥35 moz

### 4d. Forward Curve & Lease Rates table (ds-table, id="ds-curve")
Monthly col-current update.
- 1M silver lease rate (%): jensendavid.substack.com, cruxinvestor.com, or CME implied. hi-v if >3%.
- 3M silver lease rate (%): estimate as 1M minus 0.5–1.5% if not directly available. hi-v if >3%.
- Spot–3M structure (¢/oz): CME COMEX front-month minus 3M contract settlement. Negative = backwardation.
- EFP — COMEX minus LBMA spot (¢/oz): from CME EFP daily data or LBMA. Negative = London at premium.

### 4e. Annual supply/demand balance table (ds-annual)

NOTE (updated Dec 2026): the 2025 and 2026E columns were RESTATED on Dec 4 2026 to the Nov 12 interim review
(2026E: supply 1,045, demand 1,081, deficit 35, ETP −45 memo, balance less ETPs +10). 2021–2024 remain on the
WSS-2026 basis (ETF inside total demand). The 2027P–2030P SUB-ROWS (solar, electronics, brazing, jewellery,
photography) are still built on the old WSS basis, so they need a full rebuild to the interim-review basis.
This is open work: do it when the April 2027 WSS lands, or earlier if asked. Keep these consistent every run:
cumulative deficit (~−525), the Unallocated gap row values vs the snote text, solar y/y % vs the solar row,
and the critical-evaluation bullets (prices in them, e.g. "$52", go stale fast).
Snippet-only figures (e.g. Metals Focus 38.8 Moz, Dec 18, pv-magazine) go in the ds-balance ds-snote, labelled
unverified, and never restate the table.

!! NEVER use your own estimates or prior-year extrapolations for this table. ALWAYS use WSS-published figures. !!

**Step 1 — Determine which WSS is current.**
WSS is published each April/May by Metals Focus for the Silver Institute (silverinstitute.org).
- WSS YYYY covers: (YYYY−1) actuals AND YYYY forecasts.
- Example: WSS 2026 (published Apr 2026) → 2025 actuals + 2026E forecasts.
- Check silverinstitute.org/world-silver-survey for the latest edition. Note the publication date.

**Step 2 — Fetch the WSS press release and headline table.**
Primary fetch targets (in order of reliability):
  1. silverinstitute.org press release page for the latest WSS (search "World Silver Survey [YYYY]")
     URL pattern: silverinstitute.org/global-silver-investment-to-remain-strong-in-[YYYY]-against...
  2. WSS press release PDF: edrsilver.com/site/assets/files/... or the Silver Institute direct PDF link
     (search "World Silver Survey [YYYY] press release PDF")
  3. Secondary summaries: miningvisuals.com, cruxinvestor.com, goldinvest.de, investingnews.com
     Use these only to cross-check; never as the sole source.
  4. PV Magazine (pv-magazine.com) for solar PV silver demand specifically.

**Step 3 — Extract confirmed figures. Mark only these without ~.**
Confirmed (no ~) = explicitly stated in the WSS press release or PDF with a specific Moz number:
  - Total demand, total supply, market deficit (the three headline figures)
  - Industrial fabrication total (usually stated: "X Moz, down/up Y%")
  - Solar PV demand (usually stated separately)
  - Mine production (usually stated)
  - Recycled silver (usually stated)
  - Physical bar & coin investment (usually stated)

Estimated (mark ~) = inferred, back-calculated, or from secondary sources only:
  - Electronics & electrical (sub-component of industrial)
  - Brazing & other industrial (sub-component of industrial)
  - Jewellery (may be stated; silverware often stated separately — combine as "Jewellery & silverware")
  - ETF net demand (back-calculate as residual: total demand − all other confirmed demand rows)
  - Net government & producer hedging (back-calculate as residual: total supply − mine − recycled)
  - Country-level mine production breakdown (Mexico, China, Peru, Chile+other)

!! The residual rows (ETF net demand, net hedging) will NOT match historical ranges if they are large. !!
   This is expected when WSS comprehensive methodology includes above-ground stock drawdowns or
   large producer forward-hedging. Document the back-calculation in the snote. Do NOT adjust other
   rows to force the residuals to look "normal" — trust the confirmed totals.

**Step 4 — Column management.**
- When WSS YYYY is published: change prior "YYYYE" column header to "YYYY" (actuals; remove ~ from
  confirmed cells in that column). Update the "YYYYE" column with new WSS forecasts.
- Remove "col-est" CSS class from cells in the column that is now actuals (it was the old E column).
- Keep "col-est" class on the new E column cells.
- Update the snote to name the new WSS edition as the source.

**Step 5 — Cumulative deficit milestone row.**
Cumulative = sum of all annual deficits from 2021 onward (using confirmed WSS figures where available).
Do NOT use WSS "comprehensive cumulative drawdown" figures (these include implied net investment flows
from unallocated OTC accounts and are not directly comparable to the physical balance rows above).
Update both "through [prior year]" and "through [current year E]" spans.

**Step 6 — Validity check before saving.**
For each column: (total supply) + (deficit) must equal (total demand).
Example: 1,066.4 + 46.3 ≠ 1,112.6... actually 1,066.4 + 46.3 = 1,112.7 ≈ 1,112.6 (rounding OK).
If off by more than 1 Moz: recheck your source; do NOT adjust figures to force the sum.

### 4f. COT & ETF Positioning table (ds-table, id="ds-positioning")
Monthly col-current update.
- COT managed money net long (k contracts): DISAGGREGATED managed-money series — see SOURCE & DATA-QUALITY
  RULES above (cftc.gov legacy page is NOT this series). Use the most recent confirmed report week. lo-v class if <5k (capitulation); hi-v if >45k (crowded).
- COMEX silver open interest (k contracts): CME Group daily bulletin.
- Total silver ETF holdings (Moz): iShares SLV + Sprott PSLV + Aberdeen ETFS combined.
  Source: ETF provider daily holdings pages. hi-v if >720 Moz (near Jan 2026 rally peak).
- PSLV premium / (discount) to NAV (%): sprott.com/investment-strategies/physical-silver/

### 4g. Physical Demand Flow table (ds-table, id="ds-demand")
Monthly col-current update.
- US Mint silver coin sales (Moz): mint.gov monthly production figures (released ~10th of following month).
- SGE silver delivery withdrawals (Moz): sge.com.cn monthly statistical report.
- China silver imports HS-7106 (tonnes): China General Administration of Customs via OEC or tradingeconomics.com.
- COMEX silver physical delivery (Moz): CME Group delivery notices for current active month.
  Active delivery months are Mar, May, Jul, Sep, Dec — others will be low.
- India total silver imports DGCI&S HS-7106 (tonnes): commerce.gov.in (~45–60 day publication lag).
- IIBX channel (tonnes): iibx.co.in monthly volume data.
- Non-IIBX channel: India total minus IIBX.

DS-tab structural rules (Dec 2026):
- Notes go INSIDE <div class="ds-snote">, never inside the section header (.ds-section-header / .ds-sarrow). In the
  Dec run, a note pasted into <div class="ds-sarrow"> rendered as a rotated arrow box.
- Reg/OI formula: Registered (moz) ÷ (OI in k contracts × 5,000 oz ÷ 1,000) = Registered ÷ (OI_k × 5). Recompute
  any column whose OI or Registered changed. All history was recomputed on this formula Dec 23 2026.
- Months with no new print in demand rows (US Mint, SGE, China customs) get "~&#8212;", not a silent copy of the
  prior month.
- Row-label "Confirmed: …" anchor lists and "currently ~X" phrases must be extended or rewritten when the
  current value moves.

Before committing: run the cell-count check from TABLE INTEGRITY RULES on all DS tables and confirm the
Registered ÷ Eligible = Reg/Eligible cross-check passes for the new column and the previous two months.
Commit and push: "data([MMM-YY]): update Silver Demand Supply tab"

---

## PHASE 5 — CENTRAL BANK BULLION HOLDINGS TAB (tab id: cb)

Read the current Central Bank Bullion Holdings tab. It contains:
- A table of official gold holdings by country/entity (tonnes, quarterly data Q1'24–Q2'26)
- A separate silver holdings table (if present)

For each table:
1. Identify the most recent quarter shown (currently Q2 2026).
2. If a new quarter has been published (e.g. Q3 2026 IMF data), add the new quarter column.
3. Primary sources:
   - IMF COFER and IFS data: imf.org/en/Data (International Financial Statistics)
   - World Gold Council gold demand trends: gold.org/gold-supply-demand
   - Individual CB announcements: search "[Country] central bank gold reserves [quarter] [year]"
   - Key entities to check: China PBoC, Russia, India RBI, Turkey, Poland, Hungary, Singapore,
     Czech Republic, Saudi Arabia, ECB, United States (Fort Knox unchanged).
4. For each row: update the most recent quarter column with tonnes held. Mark ~ if preliminary.
5. Add new rows for any central banks that made notable purchases/sales not yet in the table.
6. Update the "Total (t)" column for each entity (this may be the most recent quarterly figure).
7. Check World Gold Council data for Q-o-Q changes of note (purchases >5t are significant).
8. (Dec 2026) Bars: each gold-table cell has data-v (net tonnes). Bar width = |v| ÷ max|v| in that ROW × 100,
   class buy (>0) / sell (<0) / neu (0). Recompute the whole row whenever any cell changes, by script.
9. Derived quarterly values (e.g. Turkey Q3 = WGC YTD − Q1 − Q2) are allowed with ~ and the derivation stated in the
   cb-note. Never leave "n/a" when the YTD arithmetic gives the figure.
10. A holdings level (e.g. "8,133.5t") must never sit in a quarterly-flow column. Flow cells show tonnes or "no change".
11. Remove forward-looking notes that have since happened (e.g. "Q4 column will be added…; Nov PBoC data due ~Dec 7").
    Rewrite superseded "reserves now 632t vs 700t target" style sentences as dated history.

Commit and push: "data([MMM-YY]): update Central Bank Bullion Holdings tab"

---

## PHASE 6 — TIMELINE TAB (tab id: timeline)

Read the Timeline tab. It contains month-blocks with event entries, each with a status pill:
- status-confirmed (green): event has occurred
- status-projected (amber): event is expected
- status-watch (blue): event being monitored

Work through the timeline from the most recent month-block backwards to 3 months prior:

### 6-pre. Month-level structural maintenance (ALWAYS do this first)

Before touching any event content, perform these four structural checks. Mistakes here break
the "jump to today" FAB and cause events to disappear when users apply status filters.

**A. `month-label current` class — MUST be on the current calendar month only.**
Find: grep for `month-label current` in the HTML. There must be exactly one match.
- If it's on a past month (e.g., Aug 2026 when today is Sep 17): REMOVE `current` from that month
  and ADD `current` to the current month's `<div class="month-label">`.
- Syntax: `<div class="month-label current">Sep 2026</div>` on the current month only.
- The FAB "jump to today" button uses `document.querySelector('.month-label.current')` — wrong
  placement makes it scroll to the wrong month.

**B. `month-dot completed` class — past months only, NOT the current month.**
Rule: `<div class="month-dot completed">` if the month is entirely in the past.
       `<div class="month-dot">` if the month is the current or a future month.
Check the last 2–3 month-blocks. Fix any that are missing `completed` (past month with bare dot),
or incorrectly have `completed` (current month with completed dot).

**C. Status pills on every event.**
Every `<div class="event event--{category}">` must contain a status pill in its event-title:
  `<span class="status-pill status-confirmed">Confirmed</span>`  — if event has occurred
  `<span class="status-pill status-projected">Projected</span>` — if expected
  `<span class="status-pill status-watch">Watch</span>`         — if uncertain/monitoring
If any event is missing a status pill, the event disappears when users activate a status filter.
Grep for `class="event-title"` lines that do NOT contain `status-pill` and add the correct pill.

**D. Update the MDS Metrics Reference Modal note.**
Find the div with text starting "All values are month-end closes unless noted."
The sentence beginning "[MONTH YY] is partially confirmed: ... confirmed as of [DATE]"
must be updated to reference the current update date and data state.
Example: "Sep 2026 updated to 17 Sep 2026 (post-FOMC hike to 4.00%)..."

### 6a. Update existing milestone statuses
For each event in the last 3 months with status-projected or status-watch:
1. Search for whether the event has now occurred or been confirmed.
2. If confirmed: change the status pill to status-confirmed, add class="completed" to the event div
   (e.g. <div class="event event--fed completed">), update the event-detail text with actual
   outcome and date.
   NOTE on the month-dot: the <div class="month-dot"> in the month-dot-col only gets class="completed"
   when the ENTIRE month is in the past. For events in the current or upcoming month, only add
   "completed" to the individual event div — leave the month-dot unchanged.
3. If the event was watch and nothing has changed: leave as-is.
4. If the event has been cancelled or superseded: update detail text accordingly.

Key projected events to check (search each):
- FOMC meetings: federalreserve.gov/monetarypolicy/fomccalendars.htm
- BOJ policy decisions: boj.or.jp
- Treasury quarterly refunding: treasurydirect.gov
- ALMM Dec 31 2026 exemption deadline: mnre.gov.in
- BDC Q3 2026 filings (expected Oct–Nov 2026): SEC EDGAR
- India duty review / IIBX licensing updates: cbic.gov.in, dgft.gov.in
- Any SEBI or RBI circulars: sebi.gov.in, rbi.org.in

### 6b. Add new milestone events
Search for significant events since the last update date that fit any of these categories:
(Category classes: fed, boj, credit, cb, price, india, macro, catalyst, duty, almm)

Search queries to run (one at a time):
- "Federal Reserve FOMC [month year] decision rate"
- "Bank of Japan policy decision [month year]"
- "US Treasury auction [month year] bid-to-cover"
- "COMEX silver inventory [month year]"
- "India silver import duty [month year]"
- "ALMM solar mandate [month year] update"
- "RBI gold silver reserves [month year]"
- "China PBoC gold reserves [month year]"
- "Silver price [month year] technical level"
- "Private credit BDC nonaccrual [month year]"
- "Nvidia tech stock selloff [month year] S&P Nasdaq"  /  "Goldman credit spreads AI debt [month year]"
- "Silver Institute interim review [month year]"  /  "Metals Focus silver [month year]"
- "US CPI PCE inflation [month year]"
- "Treasury buyback program [month year]"

For each significant event found:
1. Find the correct month-block (or create one if it doesn't exist).
2. Add a new <div class="event event--{category}"> block following the template of existing events.
3. Set the appropriate status pill (confirmed if occurred, projected if upcoming, watch if uncertain).
4. Write a concise title (≤12 words), a detail paragraph (2–4 sentences with specific data),
   and a signal line describing what it means for the silver thesis (bull/bear/neutral).
5. If the event confirms or stress-tests one of the nine drivers, note which driver in the signal.
6. (Dec 2026) Event category must match the badge: event--{cat} and badge--{cat} use the SAME suffix (an ALMM
   event is event--almm / badge--almm, a yen intervention is boj, an import event is duty).
7. Put each event in the month it happened. Check the date in the title against the month-block.

### 6c. Past-event sweep (Dec 2026 — do every run)
Every projected/watch event whose date is now in the past must be resolved. Mark it completed and confirmed with an
"Outcome:" sentence, or, if a numeric target was missed, mark it completed with a "Not met" pill (class
status-confirmed) and a signal line. Future events (next 2–3 months) that rest on assumptions the data now
contradicts get a "Reality check (date):" sentence. Do not silently leave them as written. Phase-header notes
with prices or levels need the same check.

Commit and push: "timeline([MMM-YY]): update milestone statuses and add [N] new events"

---

## PHASE 7 — THESIS TAB (tab id: thesis)

Read the current Thesis tab content. It summarises the nine-driver silver bull case.
Based on all the updates made in Phases 1–6, assess which drivers have strengthened,
weakened, or changed character. Then update the Thesis tab as follows:

1. **Driver status bullets**: For each of the nine drivers, update the status descriptor
   (e.g. "Active — accelerating", "Active — plateauing", "Watch — risk of reversal").
   Base this strictly on data found in Phases 1–6; do not add opinion beyond what the data shows.

2. **Rate Fragility Index callout**: Update the RFI value and its interpretation
   (use the value calculated in Phase 1).

3. **Key price levels callout**: Update with the current Silver COMEX price (Phase 1),
   the most recent swing high/low, and any structural support/resistance levels from the Timeline.

4. **Gold/Silver ratio callout**: Update with current ratio (Phase 1).
   Note whether it is compressing (bullish) or expanding (bearish) vs the prior period.

5. **COT positioning note**: Search for the most recent CFTC Commitment of Traders report
   for COMEX silver (cftc.gov/MarketReports/CommitmentsofTraders/index.htm).
   Update managed-money net long position. Note if approaching the 40–50k caution threshold.

6. **Exit discipline**: Do not change "hold to 2034 or $300/oz" unless explicitly instructed.

7. **Thesis integrity check**: Re-read the full Thesis tab and confirm it is internally consistent
   with the Market Data and Timeline updates made in this session. Fix any stale numbers.
   Dec 2026 specifics: recompute the $300 arithmetic (gold needed = 300 × current G/S), drawdown-from-peak
   percentages, and any "$X absorbed at $Y" figures at the current price. Check that every driver badge
   (thesis-driver-badge) has balanced </div> tags: a stray </div> in D2 broke the layout before.

Commit and push: "thesis([MMM-YY]): update thesis tab with [MMM-YY] data"

---

## PHASE 8 — SECTION-BY-SECTION AUDIT (added Dec 2026)

Run Part B of run-audit.md: a page-by-page, section-by-section audit for consistency, completeness and recency.
Apply the findings in one batch per tab and commit each batch:
  "fix([MMM-YY]): audit fixes to <tab(s)>"
Then re-run all the verification checks in run-audit.md Part C.

---

## ENGINEERING NOTES (Dec 2026)

- Edit the HTML with small Python scripts. Every exact-string replacement asserts the old text occurs exactly
  once (assert t.count(old) == 1) so a stale or duplicated match fails loudly instead of editing the wrong place.
- Row labels are duplicated in the metrics modal. To target a table row, match "<td>Label<span" (the table cell
  carries a direction <span>; the modal cell does not).
- Read/write with encoding="utf-8" and newline="" (keep line endings). Set PYTHONIOENCODING=utf-8 for any script
  that prints ₹ or other non-ASCII text (Windows console UnicodeEncodeError).
- check_tables.py runs with python -I. Helper scripts that import a local module must run without -I (from the
  scratchpad directory, not the project).
- After every batch:
    python -I check_tables.py
    div balance: count of <div\b equals count of </div>
    UST / CB rows: 25 <td> per data row (MDS / UST / DS month tables)
- Commit only silver-thesis-key-milestones.html (plus CLAUDE.md / prompt docs in their own commits). Never commit
  *.bak* or references/private-credit-thresholds.md.

---

## FINAL STEP

### Update CLAUDE.md
Open CLAUDE.md in the project root. Update the Nine Driver Framework status table and all
sub-sections to reflect the latest data from this session:
- Update each driver's status column with current metric values and status descriptor
- Update Driver 9 sub-threads with latest confirmed data
- Update COT positioning note (latest confirmed CFTC week)
- Update key price levels section with current COMEX silver, gold, G/S ratio
- Update India import mechanics section with current IIBX volumes and premiums
Commit and push: "docs([MMM-YY]): update CLAUDE.md driver statuses"

### Verify all commits
Run: git log --oneline -10
Confirm all phase commits are present and pushed to origin/main.
Report a summary of:
- What month column was updated (or added)
- Which metrics moved materially (>5% change from prior period)
- Which driver statuses changed
- How many new timeline events were added
- Any data that could not be confirmed from official sources (still marked ~)
- Source conflicts found (both sources named), and the audit findings that were deliberately NOT fixed (with reason)

### Loop hygiene
If this prompt was started via /loop and the run is complete, stop the loop rather than re-running the full update
on each wakeup. A same-day re-fire should only check for releases due that day (e.g. BEA PCE/GDP) and report them.
