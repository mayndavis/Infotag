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

The Git Trees API was used to obtain a complete recursive inventory of the current main branch. It returned 245 tree entries, comprising 137 files (91 Markdown, 22 JSON, 18 Python and 6 other text/configuration files), with no truncation. The current audit has inspected the automation engine, tests, workflow, execution logs, management controls and selected recent reports. The inventory is complete; the content-level claim audit of all 137 files is still in progress.

## Repository inventory

- Recursive tree entries: 245 (not truncated)
- Files (blobs): 137
- Directories (trees): 108
- File extensions: 91 Markdown, 22 JSON, 18 Python, 2 TXT, 1 YAML, 1 editorconfig, 1 example and 1 gitignore.
- Total reported blob size: 759,986 bytes.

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

## Additional critical automation findings — 29 November 2026

### F-009 — Hard-coded synthetic baseline records are injected as research sources
**Severity:** Critical

**Evidence:** `automation/sources.py`, method `get_verified_baseline_sources()`, defines seven fixed records in source code. Each record contains a title, publisher, date, URL, tier, ticker list, summary and raw research text. `collect_all_sources()` inserts these records into the source set before fetching live feeds. The record text is not downloaded from the cited URL or parsed from the original source during collection.

Several URLs are generic, inaccessible or do not match the claimed publication. For example, the TSMC record points to a URL that returned 404 when opened; the Amazon baseline URL did not resolve, while the official Amazon page located for Trainium2 is dated 3 December 2024 and states 30–40% better price performance, not the claimed 14 November 2026 deployment story. The Vertiv IR site shows a real 28 October 2026 Q3 release with 61% net-sales growth and organic orders growth over 100%, not the hard-coded 34% backlog-growth claim attributed to a different non-resolving URL.

**Impact:** The pipeline can publish invented or misattributed figures while presenting them as source-backed facts. This is a direct root cause of false information in Infotag.

**Disposition:** Critical release blocker. Hard-coded baseline records must be removed. Research facts must be constructed only from successfully retrieved, dated source documents whose content is retained and checked. Synthetic fixtures may exist only inside tests and must be visibly labelled as fixtures.

### F-010 — Source tier is incorrectly treated as proof of verification
**Severity:** Critical

**Evidence:** `automation/fact_checker.py` sets every claim from `source_tier == 1` to `VERIFIED` and labels it a confirmed fact without validating that the URL exists, that the document was opened, that the publisher is authentic, or that the claim appears in the document. The test `test_tier1_source_is_verified` explicitly encodes this faulty assumption using an arbitrary SEC-looking URL and made-up content.

**Impact:** The status `VERIFIED` is a label derived from a numeric source-tier field, not an evidence review. The resulting fact-check report overstates certainty.

**Disposition:** Remove tier-only verification. Verification must be claim-level and depend on retrieved source text, exact claim support, source identity, date and any required independent corroboration. Default to `UNVERIFIED` when those checks have not run.

### F-011 — Corroboration logic can produce false positives
**Severity:** Critical

**Evidence:** `FactChecker.evaluate_source_claim()` treats matching numbers from any source with a shared ticker or broad pillar as corroboration. It does not establish that both sources refer to the same event, metric definition, period, geography, unit or independent publisher. The `contradictions` collection is initialized but not used to detect conflicting values.

**Impact:** Unrelated values can be counted as independent corroboration, and contradictions are not surfaced.

**Disposition:** Replace numeric-overlap matching with claim/entity/metric/period matching and publisher independence checks. Implement explicit contradiction handling and tests for unrelated same-number records.

### F-012 — Research pipeline is structurally technology-only
**Severity:** Critical

**Evidence:** `automation/config.py` defines only technology verticals (semiconductors, cloud, data centres, power/cooling, software/AI and capital efficiency), a technology-company watchlist, and feeds from SEC, arXiv AI, Hacker News and Ars Technica. `detect_pillars()` defaults unmatched text to `semiconductors`. `automation/run_pipeline.py` prints and describes itself as a technology investment intelligence pipeline. `ReportGenerator` writes a Technology Market report and hard-codes technology-specific industry narratives.

**Impact:** The code cannot meet Infotag's intended global, cross-sector, cross-asset mandate. It will bias discovery and output toward technology even if the prompt says otherwise.

**Disposition:** Rebuild source taxonomy and discovery around regions, sectors, asset classes and macro indicators. Remove the semiconductors default fallback. Do not claim global coverage until the configured source universe can support it.

### F-013 — Report generator manufactures generic analysis and unsupported numerical scenarios
**Severity:** Critical

**Evidence:** `automation/investment_analyzer.py` generates fixed short-, medium- and long-term conclusions from templates rather than from evidence-backed financial models. `automation/report_generator.py` hard-codes multi-year scenarios including hyperscaler capex above 25% CAGR and inference TCO reduction of 35%, and hard-codes claims about cloud revenue growth exceeding 30% YoY. It also writes `Verification Status: 100% Traceable / Corroborated` and source-register text asserting every source was independently verified.

**Impact:** The pipeline can produce precise-looking forecasts and certainty claims that are not derived from the source set. This is synthetic analysis, not validated research.

**Disposition:** Remove hard-coded quantitative conclusions and blanket verification labels. Every number and inference must have traceable inputs, methodology, assumptions and uncertainty. Generate scenario values only from explicit model inputs and label them as scenarios.

### F-014 — Publication validator does not validate factual integrity
**Severity:** High

**Evidence:** `automation/publisher.py` validates JSON syntax, a subset of metadata fields, existence of one primary report path and minimum Markdown length. It does not validate citations, source URLs, claim-to-source support, README links, all metadata report paths, market-data timestamps or calculation reproducibility. Its `dry_run` returns success after these shallow checks.

**Impact:** A report with fabricated sources and unsupported claims can pass the so-called quality gate.

**Disposition:** Expand validation to all applicable checks in `Publication-Checklist.md`; block publication when evidence is missing or unresolved.

### F-015 — Pipeline can report publication success when push fails
**Severity:** High

**Evidence:** `GitHubPublisher.publish_update()` returns `success: True` when the local Git commit succeeds but `git push` fails, with `pushed: False`. `run_pipeline.py` then sets status to `SUCCESS` based only on `pub_result['success']`, logs files as published and prints a successful completion banner.

**Impact:** Execution logs can claim GitHub publication when the commit exists only locally.

**Disposition:** Make `pushed` and remote read-back mandatory for a published status. Use a separate local-commit or push-pending state; never report GitHub publication on push failure.

### F-016 — Unit tests validate the flawed design rather than evidence integrity
**Severity:** High

**Evidence:** `tests/test_sources.py` only checks that baseline records have HTTP-looking URLs, nonempty titles and an allowed source-tier number. `tests/test_fact_checker.py` asserts any tier-1 record becomes verified. `tests/test_report_generator.py` uses the hard-coded baseline records as its input. These tests encode the false-positive behavior rather than testing real source retrieval or claim support.

**Impact:** Passing tests create false confidence and do not protect against fabricated data.

**Disposition:** Replace these tests with fixtures that explicitly remain unverified, source retrieval failure cases, claim-support matching, source independence, contradiction, market return arithmetic, stale quote and metadata/link integrity tests.

### F-017 — Historical execution logs overstate the code pipeline's verification
**Severity:** High

**Evidence:** The 21 November execution log records an initial failure (`'set' object has no attribute 'extend'`) followed by a 6.54-second `SUCCESS` dry run with 9 sources, 17 claims and 17 reports generated, with commit SHA `dry-run-validated`. The tests for that run use the same hard-coded baseline. Later ChatGPT automation logs describe separate manually sourced publications and must not be conflated with successful operation of the Python/GitHub Actions pipeline.

**Impact:** Historical status summaries can blur a dry-run validation, a ChatGPT-authored GitHub publication and a real automated code-pipeline publication.

**Disposition:** Separate execution engines and status meanings in automation documentation and logs. Audit prior outputs generated from baseline records before trusting them.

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


## Automation containment — 29 November 2026

Because F-009 through F-016 are critical release blockers, both scheduled publication paths were suspended during the audit:

- GitHub Actions workflow `.github/workflows/infotag-autonomous-update.yml`: research-and-publish job now has `if: false` pending remediation.
- ChatGPT task automation `Infotag Research & Publish` (ID `6ae5a072b634819192df5dcd6fb212fd`): disabled successfully.
- `Management/Automation/README.md` and `AUTOMATION-STATUS.md` now record the suspension. Historical execution entries are retained as historical records, not current enabled-state evidence.

The recursive inventory is complete. The content-level audit remains partial until all 137 files, historical quantitative claims, source URLs and market-data calculations have been checked. No accuracy certification is made.


### F-018 — 21 November publication package contains unsupported claims labelled VERIFIED
**Severity:** Critical  
**Evidence:** The 21 November fact-check report labels 17 claims as VERIFIED or PARTIALLY VERIFIED and cites the hard-coded baseline records described in F-009. Examples include NVIDIA B300/HBM3e specifications, TSMC AP8 capacity, Microsoft capex allocation, AWS Trainium2 deployment, SK hynix HBM4 allocation, Vertiv backlog and Google TPUv7 telemetry. The source collector never retrieved the cited source documents. Multiple cited URLs were inaccessible or did not resolve to the claimed document.  
**Impact:** The 21 November package cannot be relied upon as verified research. The 100% Traceable / Corroborated label in its master report is false.  
**Disposition:** Quarantined the dated package in its README and metadata; added prominent notices to its master report, fact-check report and investment outlook. Company-specific files remain covered by the dated package quarantine. All claims require re-sourcing before re-publication.

### F-019 — 31 October historical market report contains unreconciled market data
**Severity:** High  
**Evidence:** The 31 October fact-check report explicitly says some market-return figures came from provider-specific snapshots and were not independently verified. It includes market-cap estimates such as NVIDIA $4.94T, Apple $5.03T and Microsoft $3.88T, annual return series, five-year return snapshots (including NVIDIA +1,010.5%) and 2026 YTD observations. The report's own caveats acknowledge inconsistent dates and methodologies. These figures were not reconciled in this audit to exchange-origin data or a consistent total-return methodology.  
**Impact:** The report's tables can be mistaken for a verified historical dataset even though the source basis and measurement definitions are inconsistent.  
**Disposition:** Quarantined the 31 October update metadata and README and added a warning to the report itself. Preserve as historical audit material only until all figures are re-sourced and recalculated.

### F-020 — Initial website brief dataset contains unverified generated records
**Severity:** Critical  
**Evidence:** `data/initial_briefs.json` contains nine generated briefs. Seven exactly correspond to the hard-coded baseline records in `automation/sources.py`; two are RSS-derived summaries that were not opened and checked at claim level by the original pipeline. Each brief has a single source URL, and the original records were not claim-verified.  
**Impact:** Any website or client that consumes this JSON as trusted investment data can display unsupported claims.  
**Disposition:** All nine records have been marked `qualityStatus: QUARANTINED_PENDING_REVERIFICATION` and `verificationStatus: UNVERIFIED`. Added `data/README.md` with the consumption warning. The website must explicitly filter quarantined records and must not promote them to verified rankings or investment signals.

## Quarantine and containment changes

- Marked `Updates/Provider/2026-10-31/metadata.json` as `quarantined` and added a visible warning to its README and historical fact-check report.
- Marked `Updates/Provider/2026-11-21/metadata.json` as `quarantined` and added a visible warning to its README, master report, fact-check report and investment outlook.
- Marked all nine records in `data/initial_briefs.json` as unverified and quarantined.
- Added a prominent repository-root data-integrity notice.
- Suspended both scheduled publication mechanisms: GitHub Actions workflow and the ChatGPT automation.

## Current audit progress

- Complete recursive inventory: **245 entries / 137 files**, tree response not truncated.
- Metadata JSON files: **10** parsed; metadata report paths checked against the recursive inventory and found to exist.
- Critical automation path: inspected, with multiple critical false-verification defects identified.
- Execution logs: inspected through 29 November; 21 November code-pipeline dry run distinguished from later ChatGPT-authored research publications.
- Content-level review: **partial**. All 137 files have not yet undergone line-by-line claim verification. Source URL checks and historical market-data recalculation remain outstanding.
