# Automation

## Scheduled research workflow

- **Task:** Infotag Research & Publish
- **Platform:** ChatGPT Automations
- **Cadence:** Daily research scan; routine GitHub publications follow the repository's normal three-day cadence, with interim publications reserved for material time-sensitive events.
- **Timezone:** Africa/Nairobi
- **Status:** SUSPENDED on 2026-11-29 pending critical data-integrity remediation. The scheduled ChatGPT automation is disabled; the GitHub Actions research-and-publish job is also disabled. Do not re-enable until the audit release gates pass.
- **Delivery target:** mayndavis/Infotag, default branch.
- **Research scope:** Global investment and markets research across regions, sectors and asset classes. Technology is one sector, not the project's centre.

## Global scope

The automation must consider North America, Latin America, Europe, Africa, the Middle East, South Asia, East Asia and Southeast Asia where material evidence exists.

Standing sector coverage includes financials, healthcare, industrials, energy, materials, consumer discretionary, consumer staples, utilities, real estate, communication services and information technology.

Standing asset-class coverage includes equities and ETFs, sovereign and corporate bonds, credit, FX, central-bank rates, commodities, futures, REITs, infrastructure, private credit and digital assets where relevant and supportable.

Monitor macroeconomic releases, monetary and fiscal policy, trade, regulation, elections, geopolitics, company earnings and guidance, M&A, IPOs, dividends, buybacks, governance, defaults, market structure and systemic financial risks. Include Kenya and African markets where reliable information supports coverage.

## Non-biased research standards

1. Do not select sources to support a preferred bullish or bearish narrative. Search for confirming and disconfirming evidence.
2. Prefer primary sources: regulatory filings, statistical agencies, central banks, exchanges, official company releases, audited reports and official commodity bodies.
3. Use reputable independent reporting and specialist research for corroboration and context.
4. Label facts, official policy, filed disclosures, company guidance, estimates, forecasts, market-implied expectations, attributed statements, rumours and provider interpretation separately.
5. Align timestamps, market sessions, currencies, index definitions and measurement periods before comparing returns.
6. Do not infer global market direction from one region, asset class or sector.
7. Include counter-evidence, risks, uncertainty and conditions that would invalidate the analysis.
8. Do not invent figures, source counts, prices, valuation multiples, probabilities, target prices or trade recommendations.
9. If a category was not researched or no material evidence was found, state the limitation precisely; do not imply exhaustive coverage.
10. Do not provide personalised financial advice.

## Publishing safeguards

1. Read repository README, management standards, operations, quality-control, architecture and metadata-schema documentation before publication.
2. Preserve historical update folders; do not silently rewrite prior research.
3. Check target paths before creating files and fetch blob SHAs before updating existing files.
4. If a publication already exists for the current date, add a clearly labeled supplement and source register, then transparently update its README and metadata. Preserve original reports and source registers.
5. Keep metadata, README links, report paths, coverage dates and source registers consistent.
6. Read back changed files after a successful commit.
7. If source verification or GitHub publishing fails, report the blocker and do not claim publication.

## Verification status

- **2026-11-22:** The automation was enabled and its instructions were updated to include GitHub publishing.
- **2026-11-22:** A manual interim publication was committed to GitHub and the changed files were read back successfully.
- **2026-11-23:** The first scheduled ChatGPT run completed a source-backed scan, published a material interim update, updated the chronological indexes, and read back the changed GitHub files.
- **2026-11-24:** The second scheduled ChatGPT run completed a source-backed scan and interim publication. Thirteen unique source documents were opened, seven new research files were published, three chronological files were updated, and all ten changed files were fetched again from GitHub. Publication commit: 7cbbede7283fcfb98036bc58eff4ca32c82a8954.
- **2026-11-25:** The third scheduled run completed the daily scan and due routine publication. Six unique source documents were opened (two primary Dell disclosures and four Reuters reports). Six new research files were published. Research publication commit: 01d01a159a5f204b7df9f5934d8547b88161b852.
- **2026-11-26:** The fourth consecutive daily run completed the scan and published an interim update before the next routine 72-hour interval was due. Research publication commit: a80449c11e66f01c95c192e79bfa3d573c7548a6.
- **2026-11-26 follow-up scan:** No new material developments were verified after the prior scan cutoff. A quality-control review identified an omitted Microsoft Code Red report from the previous coverage window; a separate retrospective supplement was added without rewriting the original report.
- **2026-11-27:** The daily scan covered 2026-11-26 08:54:41–2026-11-27 08:23:18 EAT. An interim publication covered US chip controls, Asia-Pacific data-centre financing, AI data handling and South Korean exports.
- **2026-11-28:** The daily scan covered 2026-11-27 08:23:18–2026-11-28 08:16:45 EAT. An interim publication covered a reported U.S. Air Force Cloud One security incident. The 72-hour routine interval was not yet due at the scan cutoff.
- **2026-11-29 original scan:** The daily scan covered 2026-11-28 08:16:45–2026-11-29 08:20:14 EAT. A routine technology-focused update covered a Reuters report about Google's reported interest in additional SpaceX compute and two SEC filings used as historical contract background.
- **2026-11-29 global-scope correction and supplemental scan:** The automation instructions were corrected so Infotag is explicitly global and cross-asset, rather than technology-centred. A separate scan covered 2026-11-29 08:20:14–16:49:00 EAT. Five unique documents were opened: two current-window Reuters reports and three dated institutional or Reuters background documents. A global markets addendum and source register were published. The addendum covered OPEC+ policy expectations, Gulf equity-session data, energy/shipping risk, World Bank macro context and IMF financial-stability risks. The OPEC+ expected outcome was not misrepresented as an official final decision. Original technology reports were preserved.
