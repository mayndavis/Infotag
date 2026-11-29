# Infotag Repository Data-Integrity Audit — 29 November 2026

Repository: mayndavis/Infotag
Branch: main
Audit type: Initial evidence, market-data, metadata and governance audit
Status: PARTIAL — full repository inventory and claim-level audit not completed.
This document does not certify the repository as accurate or complete.

## Executive finding

The repository has a sound stated mandate—global, evidence-led investment research—but the inspected publication and data controls have not yet caught up with that mandate.

1. The November 29 stock-performance report is a narrow secondary-source snapshot, not a synchronized global stock database or exchange-verified leaderboard.
2. Its files were initially omitted from the November 29 update metadata and README index. The index omission has now been corrected.
3. The NVIDIA correction notice relies on secondary market-data providers. It must not be described as fully primary-source verified until observations are reconciled to Nasdaq or a licensed exchange-origin feed.
4. The quality-control README referred to a publication checklist that did not exist at the inspected path. A mandatory checklist has now been added.
5. The Operations README is only a stub in the inspected management area; detailed publication and correction procedures were not found at the expected paths.
6. Recent dated reports remain heavily technology-centred despite the broadened global mandate. A global mandate is not evidence that all regions, sectors and asset classes were researched.

## Scope and audit limitation

The GitHub connection allowed direct reads of known file paths and repository metadata. The repository code-search index was unavailable/unindexed, and the available connector actions did not expose a recursive repository-tree listing. A complete inventory of every file and every claim could therefore not be established in this execution.

The files below were fetched directly from GitHub. This is a targeted sample audit, not a claim that every repository file has been examined.

## Files inspected

Repository and governance:
- README.md
- Management/README.md
- Management/Architecture/README.md
- Management/Architecture/UPDATE-METADATA-SCHEMA.md
- Management/Standards/README.md
- Management/Operations/README.md
- Management/Quality-Control/README.md
- Management/Automation/README.md
- Management/Change-Log/README.md
- Management/Change-Log/2026-11-29-global-research-scope.md
- Management/Indexes/README.md
- Updates/README.md
- Updates/Provider/README.md

Recent publications and data:
- Updates/Provider/2026-11-29/README.md
- Updates/Provider/2026-11-29/metadata.json
- Updates/Provider/2026-11-29/Data/02-Master-Reports/Technology-Market/Technology-Market-Research-Report-2026-11-29.md
- Updates/Provider/2026-11-29/Data/07-Global-Markets/Global-Equity-and-Stock-Performance-Snapshot-2026-11-29.md
- Updates/Provider/2026-11-29/Data/06-Sources-and-References/Market-Performance-Source-Register-2026-11-29.md
- Corrections/2026-11-29/NVIDIA-Market-Data-Correction-2026-11-29.md
- Updates/Provider/2026-11-28/README.md
- Updates/Provider/2026-11-27/README.md
- Updates/Provider/2026-11-26/README.md
- Updates/Provider/2026-11-26/Data/03-Company-Research/NVIDIA/NVIDIA-Update-2026-11-26.md
- Updates/Provider/2026-11-26/Data/02-Master-Reports/Technology-Market/Technology-Market-Research-Report-2026-11-26.md
- Updates/Provider/2026-11-25/README.md

## Findings

### F-001 — Stock-performance snapshot is not a global stock leaderboard
Severity: High.
The November 29 snapshot explicitly covers selected regional benchmark closes and S&P 500 constituent movers. It states that no complete global all-exchange leaderboard, synchronized live quote feed, dividend-adjusted total-return ranking or Kenyan NSE single-stock leaderboard was assembled.
Impact: It cannot support claims about the best- and worst-performing stocks worldwide.
Disposition: Keep it clearly scoped. Do not present it on the website as comprehensive or live.

### F-002 — Market data is secondary-source reported, not exchange-reconciled
Severity: High.
The source register says no exchange-origin market-data API or consolidated tape was queried. It identifies a market-close compilation and specialist ranking sites among the sources.
Impact: These figures may be useful as indicative historical observations, but they are not a production-grade market-data feed.
Disposition: Label as secondary-source checked only. Reconcile against primary exchange or licensed feed data before promoting to verified/live status.

### F-003 — November 29 metadata and README omitted the stock snapshot
Severity: High.
The stock snapshot and source register existed in GitHub but were absent from the dated README and metadata report arrays.
Impact: Website or automation consumers using metadata could silently miss published content.
Disposition: Fixed in this audit: both report paths were added to metadata and README; metadata version was incremented to 3.

### F-004 — NVIDIA correction needs a qualified verification label
Severity: High.
The correction notice reports approximately $3.63T market capitalization, $150.49 close and a -16.52% trailing one-year share-price return. Its source list consists of secondary market-data pages. It also distinguishes a -17.04% to -17.20% one-year market-cap change from share-price return.
Impact: The +156% one-year claim is not supported by the listed one-year sources, but the correction itself is not an exchange-origin reconciliation. Different return measures must not be conflated.
Disposition: Treat corrected values as secondary-source cross-checks pending Nasdaq-origin or licensed-feed reconciliation. Do not call the entire NVIDIA record fully verified.

### F-005 — Global research mandate and recent coverage are not yet aligned
Severity: Medium–High.
The root README and Management Standards define global cross-sector and cross-asset coverage. The inspected 25–29 November update folders are still titled and organized primarily as technology market updates. November 29 adds a global cross-asset supplement, but its equity data remains geographically and instrumentally limited.
Impact: A broad mandate can create a false impression of broad coverage if publication history remains narrow.
Disposition: Tie coverage claims to each actual reporting window. Build regional, sectoral and asset-class coverage over successive evidence-backed scans; never pad updates with unresearched categories.

### F-006 — Quality-control checklist was missing at the expected location
Severity: Medium–High.
The Quality-Control README required a publication checklist, but the expected checklist paths returned 404.
Impact: The documented control was not directly actionable.
Disposition: Added Management/Quality-Control/Publication-Checklist.md and linked it from the QC README.

### F-007 — Operations documentation is incomplete
Severity: Medium.
Management/Operations/README.md only describes the folder. Expected detailed publishing/correction procedure paths were not found.
Impact: Publication, correction and rollback practices are not fully documented in the inspected management area.
Disposition: Added Management/Operations/Publishing-and-Correction-Procedure.md and linked it from the Operations README.

### F-008 — Historical NVIDIA report is about credit/governance, not share-price performance
Severity: Medium.
The 26 November NVIDIA company report covers S&P CreditWatch, governance and export-control scrutiny. It does not substantiate a stock-price return or market-cap ranking.
Impact: Website consumers must not mistake a company risk report for a current valuation or price-performance dataset.
Disposition: Separate company research, valuation data and market-price observations into distinct data types.

## Changes made during this audit

- Added the November 29 equity snapshot and source register to the dated README.
- Added both files to metadata and incremented metadata version to 3.
- Updated the root README to describe the November 29 publication accurately.
- Added Management/Quality-Control/Publication-Checklist.md.
- Linked the checklist from Management/Quality-Control/README.md.

These changes correct repository discoverability and publication controls. They do not prove that every existing research claim is accurate.

## Remaining audit work — mandatory

1. Obtain a complete recursive inventory of the repository and enumerate every Markdown, JSON, CSV, spreadsheet, image and data file.
2. Parse every metadata file; verify JSON syntax, unique update IDs, valid dates, existing report paths and agreement with each update README.
3. Crawl every internal Markdown link and identify missing targets, wrong relative paths and stale references.
4. Extract every quantitative claim from every report into a claim ledger with exact source URL, publication date, measurement date, unit, currency, geography, period and statement type.
5. Open each source and verify that it supports the exact claim. A URL existing is not enough.
6. Reconcile company financials to original filings and audited statements.
7. Reconcile stock prices, market capitalizations, percentage returns and rankings to exchange-origin or licensed market-data sources.
8. Recalculate returns from raw observations; test splits, dividends, ticker changes, missing sessions, stale values and timezone boundaries.
9. Identify demo, placeholder, generated, unsupported or stale figures and quarantine them from production website views.
10. Audit source registers for duplicate publishers, duplicate articles, broken links, misdated sources and false independent-corroboration claims.
11. Audit scheduled automation instructions and historical automation claims against actual published artifacts.
12. Publish a final audit report with file counts, claim counts, pass/fail totals, unresolved items and commit references. Do not report percentages or completion badges unless the denominator is known.

## Website consumption rule

Until the remaining audit is complete, the website should distinguish:
- primary-source verified;
- independently corroborated;
- secondary-source reported;
- provisional/unreconciled;
- stale;
- unavailable.

Unreconciled records must not be displayed as live, verified investment data. Missing values must remain null/unknown; do not fill them with generated or estimated numbers.

## Audit conclusion

Infotag has a credible global research mandate and useful source-attribution practices, but the inspected evidence does not justify trusting every figure in the repository. The November 29 stock snapshot is explicitly incomplete and secondary-source based. Metadata discoverability and quality-control documentation had concrete gaps, now corrected in part.

Audit status remains PARTIAL. No claim is made that every repository file or every historical market figure has been verified.
