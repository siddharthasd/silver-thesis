# Silver Thesis Dashboard — Independent Audit Protocol
# File audited: silver-thesis-key-milestones.html
# Companion to update-prompt.md. Read CLAUDE.md first for architecture.
# Written Dec 2026 from the Dec 22 update, where the audit found ~150 issues the update phases had missed.

---

## WHEN TO RUN

| Part | When | Purpose |
|------|------|---------|
| A. Independent data audit | After research, BEFORE editing the HTML (update-prompt.md Phase 0 → 1) | Catch wrong numbers before they enter the dashboard |
| B. Section-by-section audit | After Phases 1–7, BEFORE the Final Step (= update-prompt.md Phase 8) | Catch inconsistency, gaps and stale text across all tabs |
| C. Verification checks | After every fix batch | Catch structural damage from the edits themselves |

Part B can also be run on its own when asked ("audit the dashboard"). In that case skip Part A and use the
dashboard's current values.

---

## PRINCIPLES

1. **Independence.** An auditor must not see the value being checked. Give it the metric, the reference date
   and the source rules, never the dashboard's number or your own hypothesis. A checker that is handed the answer
   tends to confirm it.
2. **Authoritative sources only.** Use the same source hierarchy as update-prompt.md: issuer or regulator first
   (Fed, Treasury, BEA, BLS, CFTC, MOF, RBI, CBIC, MNRE, SEC EDGAR, WGC, LBMA, Silver Institute), then exchange
   data, then named aggregators with ~. Search snippets count only when labelled "snippet only — not opened".
3. **Evidence per finding.** Every finding names the location (tab, section, row or element, line number), what
   is there, what it should be, and the source or arithmetic. Findings without evidence are dropped.
4. **Rank, then batch.** Rank findings: wrong data > wrong colour/status > internal contradiction > stale text >
   cosmetic. Fix one tab per batch, verify, commit, push.
5. **Report what was not fixed.** Every finding is either fixed, deliberately deferred (with a reason), or
   rejected (with evidence). Nothing is silently dropped.

---

## PART A — INDEPENDENT DATA AUDIT (blind re-check)

### A1. Build the canonical list
Before editing, write a scratch file (e.g. canon.md in the scratchpad) listing every value the update will
write: metric, value, date, source URL. One line per metric, grouped as the MDS groups are.

### A2. Brief the blind checkers
Split the metrics into 3–4 independent groups and run one agent per group in parallel:
  (1) US rates and Fed: FOMC decision and SEP, UST 3Y/10Y/30Y, TIPS, M2, CPI/PPI/payrolls, auctions,
      buybacks, MSPD, TIC, CBO
  (2) Metals and positioning: silver/gold, COMEX registered/eligible/OI/deliveries, lease and curve, CFTC COT
      (disaggregated AND legacy, labelled), SLV/PSLV, LBMA, SHFE, SGE
  (3) International: USD/JPY, JGB 10Y (MOF CSV), BOJ/ECB/BoE, USD/INR, RBI reserves/repo, India duty/tariff
      value, India trade, AMFI, MNRE/ALMM, PBoC, WGC
  (4) Credit: HY OAS, LSTA distress, dual-track defaults, BDC non-accruals (10-Q), loan bid, CLO

Each brief contains ONLY:
- the reference date (last trading day) and today's date
- the metric names, units, rounding and the series definition (e.g. "CFTC DISAGGREGATED managed-money net, not legacy")
- the source rules from update-prompt.md
- the output format: metric | value | as-of date | source URL | primary/aggregator/snippet | confidence
- "If you cannot find an authoritative value, say NOT FOUND. Do not estimate."

Never include the dashboard's value or your own value in a brief.

### A3. Reconcile
Compare the checker output with canon.md, metric by metric:
| Result | Action |
|--------|--------|
| Match (within rounding) | Keep. Drop ~ if the checker found a primary source. |
| Checker newer | Use the newer value if its source is authoritative; update canon.md. |
| Mismatch | Fetch the primary source yourself and read the exact field (column header, date row). Never pick by majority. |
| Two credible sources disagree | Keep the better-sourced figure with ~, name both sources in the note, list it in the final report. |
| NOT FOUND by checker, found by you | Re-verify your source; if it is an aggregator or snippet, keep ~ and label it. |
| NOT FOUND by both | Carry forward with ~ and "(carried)", or use "~&#8212;". Never invent. |

Known traps (Dec 2026 run):
- JGB CSV: a checker read the wrong column (1.989 vs true 10Y 2.754). Read by header.
- Release dates (BLS/BOJ) inserted from memory were wrong. Every date needs a calendar source.
- COT legacy vs disaggregated were mixed in earlier runs.
- Delivery counts differ by tracker (9,657 vs 3,252 contracts).

### A4. Output
Update canon.md with the final values and a per-metric status (confirmed / ~ aggregator / snippet / carried /
conflict). Only then begin editing. canon.md is the reference for Part B consistency checks.

---

## PART B — SECTION-BY-SECTION AUDIT

### B1. Split the work
Run four independent auditors in parallel, each owning tabs end to end:
  1. Thesis + Timeline
  2. Market Data Snapshot (incl. METRIC comments, mds-note) + US Treasury tab + Metrics Reference modal
  3. India Policies + Central Bank Bullion Holdings
  4. Silver Demand Supply (chain, all ds tables, annual balance, scenarios, critical evaluation, snotes)

Give each auditor: the file path, its line range(s), canon.md, the threshold and colour rules from
update-prompt.md, today's date and the reference date, and the checklist below. Ask for findings only (no
edits) in the format of B3.

### B2. Checklist (apply to every section)

**Consistency**
- [ ] The same metric has the same value and date everywhere it appears: MDS ↔ UST ↔ DS ↔ Thesis ↔ Timeline ↔
      modal ↔ CLAUDE.md. Typical repeats: Registered, Reg/OI, silver/gold price, G/S, Fed funds, RFI, COT, MCX,
      FX reserves, PBoC tonnes.
- [ ] Derived values recompute correctly: RFI formula, G/S = gold ÷ silver, Reg/Eligible, Reg/OI = Reg ÷ (OI_k × 5),
      net premium net of 13% VAT, % drawdown from peak, $300 arithmetic (300 × G/S), duty arbitrage (15% × price),
      cumulative deficit, solar y/y, supply + deficit = demand, CB YTD sums.
- [ ] Colour classes match row-label thresholds in EVERY column (strict > / <). Placeholders carry no colour.
- [ ] Chain dots match their values; stage badges = worst dot; badge text is OK / WATCH / WARNING.
- [ ] The modal thresholds and definitions match the row labels.
- [ ] Timeline: event--{cat} matches badge--{cat}; the event sits in the right month-block; status pill matches the
      event date (past → completed and confirmed / "Not met"; future → projected/watch).
- [ ] Notes agree with their table (e.g. "gap ~87" in text = Unallocated 2026E cell).

**Completeness**
- [ ] Every month table row has 25 cells (label + 24). Every new-month cell is filled or "~&#8212;".
- [ ] Every ~ value has a stated source and basis. Every carried value says "(carried)" and from when.
- [ ] Every past-dated projected/watch event has an outcome.
- [ ] New official documents appear in the card's source links and history paragraph.
- [ ] Partial-period figures say which days they cover.
- [ ] Open work is disclosed in the UI (e.g. 2027P–2030P sub-rows on the old basis).

**Recency**
- [ ] Search every tab for stale markers: "currently", "now", "as of <month>", "Current:", "latest", "this
      month", "due ~<date already past>", "will be added", "Last updated", "worked example", "(current)".
      Each must be dated to the reference date or rewritten as history.
- [ ] Prices embedded in prose ($52, $64, ~$9–10/oz) match the current price or are dated as historical.
- [ ] METRIC comment "Current:" / "Notes:" lines and row-label anchor lists ("Confirmed: …") reach the latest print.
- [ ] Worked examples (RFI) use the current reference date.
- [ ] Forward-milestone lists contain no past dates except under "Done".
- [ ] Superlatives ("largest since…", "record") are sourced or removed.

**Structure**
- [ ] Text is not inside header/arrow/badge elements (.ds-sarrow, .ds-section-header, .thesis-driver-badge).
- [ ] Balanced divs; no stray </div>; no garbled entities (e.g. "&#8212; :").
- [ ] CB bar widths = |data-v| ÷ row max; holdings levels are not in flow columns.

### B3. Finding format
```
[ID] Tab › Section › Element (line N)
Found:    <exact current text/value/class>
Expected: <corrected text/value/class>
Evidence: <source URL / arithmetic / rule from update-prompt.md>
Severity: data | colour/status | contradiction | stale | cosmetic
Fix:      exact replacement, or "needs research" / "defer: <reason>"
```

### B4. Apply
1. Merge the four reports. De-duplicate, then spot-check every "data" severity finding yourself against its source
   (auditors can be wrong too). Reject any that fail, and note why.
2. Fix one tab group per batch with a script of exact-string replacements (each asserted unique) plus
   threshold-driven recolouring for tables. No hand-edits of colour classes.
3. After each batch: run Part C, then commit "fix([MMM-YY]): audit fixes to <tabs>" and push.
4. Keep a running list of deferred findings for the final report.

---

## PART C — VERIFICATION CHECKS (after every batch)

```
python -I check_tables.py                       # DS + MDS cell counts, Reg/Eligible cross-check
python -c "import re;t=open('silver-thesis-key-milestones.html',encoding='utf-8').read();print(len(re.findall(r'<div\b',t)),t.count('</div>'))"
                                                # div balance: the two numbers must be equal
```
Plus, by script:
- UST and CB tables: 25 <td> per data row (count <td>, not "<th" which also matches <thead>).
- Every .event has a status-pill; exactly one .month-label.current (current month).
- No colour class on "~&#8212;" cells: search for `(hi-v|mid-v|lo-v|watch-v|warn-v)">~&#8212;` → 0 hits.
- git diff --stat shows only the intended file(s). Never stage *.bak* or references/private-credit-thresholds.md.

---

## FINAL AUDIT REPORT (append to the update summary)

- Part A: metrics checked, matches, corrections made, conflicts (both sources), NOT FOUND items.
- Part B: findings by tab and severity: fixed / deferred (reason) / rejected (evidence).
- Commits made (hash + message).
- Open work carried to the next run.
