> **Data-integrity notice — 29 November 2026:** The 31 October 2026 market fact-check and 21 November 2026 automated research package are quarantined pending source and claim re-verification. The `data/initial_briefs.json` records are also quarantined. Do not treat them as verified investment information. Automated publication is suspended while the underlying research pipeline is repaired. See the [audit report](Management/Audits/2026-11-29-Repository-Data-Integrity-Audit.md).

# Infotag

Infotag is a structured, source-backed research archive for the global investment universe. It studies public markets, companies, sectors, economies, asset classes, trading conditions, policy, commodities, regulation and material geopolitical developments.

Technology is one sector among many. Infotag is not a technology-only stock research project and must not systematically privilege US-listed technology companies.

## Research coverage

Infotag may cover, when supported by material evidence:

- **Regions:** North America, Latin America, Europe, Africa, the Middle East, South Asia, East Asia and Southeast Asia, including Kenya and other African markets where reliable information exists.
- **Sectors:** financials, healthcare, industrials, energy, materials, consumer discretionary, consumer staples, utilities, real estate, communication services and information technology.
- **Asset classes:** equities, ETFs, sovereign and corporate bonds, credit, foreign exchange, interest rates, commodities, futures, REITs, infrastructure, private credit and digital assets where relevant and source quality permits.
- **Drivers:** inflation, employment, economic growth, central-bank and fiscal policy, trade, regulation, elections, geopolitics, supply chains, earnings, corporate actions, governance, liquidity, leverage and market structure.

Coverage is evidence-led. A category is not automatically included in every update, and omission from one update does not mean it was researched and found inactive.

## Repository structure

- [Updates](Updates/README.md): chronological research publications.
  - [Provider](Updates/Provider/README.md): stable provider directory; provider identity is recorded in metadata.
  - [29 November 2026 update](Updates/Provider/2026-11-29/README.md): original technology report, global cross-asset addendum, and a limited equity-performance snapshot with explicit data-quality limitations.
- [Management](Management/README.md): architecture, research standards, publishing operations, quality control, automation records, change log and indexes.
- [Initial Data-Integrity Audit](Management/Audits/2026-11-29-Repository-Data-Integrity-Audit.md): current audit findings and limitations; not a full-repository certification.

## Dynamic update model

Every update follows:

`Updates/Provider/YYYY-MM-DD/Data/`

The date is the publication date. Each `Data` directory is dynamic and contains only topics supported by material findings from that reporting period. Company, region, sector and asset-class folders are not pre-created as empty templates. New companies and themes can be added whenever evidence makes them relevant.

Routine research is scanned daily. Routine GitHub publications follow the repository's documented three-day cadence; genuinely material time-sensitive developments may justify separately identified interim updates or addenda.

## Research integrity and neutrality

- Prefer primary evidence: regulatory filings, official statistics, central banks, exchanges, company investor-relations releases, audited reports and official commodity bodies.
- Use reputable independent reporting for corroboration, investigation and context.
- Distinguish verified facts, official policy, company guidance, analyst estimates, forecasts, rumours, attributed statements and provider interpretation.
- Seek confirming and disconfirming evidence. Do not build reports to support a predetermined bullish or bearish narrative.
- Include positive and negative implications, uncertainty, counter-evidence and alternative scenarios.
- Align time zones, market sessions, currencies, index definitions and measurement windows before comparing data.
- Do not infer global market direction from one country, region, sector, index or asset class.
- Record publication dates and measurement dates. Do not present old information as new.
- Never invent figures, sources, URLs, filings, valuations, probabilities or price targets.
- Do not provide personalised financial advice.
- Preserve historical updates; publish corrections and supplements rather than silently rewriting prior research.

## Publication status

A research brief is not considered published until the GitHub commit succeeds and the resulting files are fetched and verified. A completed research scan and a successful repository publication are separate statuses.
