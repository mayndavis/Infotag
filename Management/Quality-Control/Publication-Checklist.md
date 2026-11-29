# Publication and Data-Integrity Checklist

Applies to every research publication, correction, market snapshot and metadata update.
A report cannot be labelled verified or complete unless applicable checks pass.

## Evidence and claim integrity
- [ ] Every material factual or quantitative claim has a claim-level citation.
- [ ] Each source was opened and checked; search snippets alone are not evidence.
- [ ] The source supports the exact entity, claim, value, unit, date and context.
- [ ] Primary sources are preferred for filings, official decisions, statistics and exchange data.
- [ ] Secondary sources are labelled as secondary; aggregator copies are not independent corroboration.
- [ ] Allegations, anonymous-source claims, forecasts, estimates, rumours and attributed statements are labelled accurately.
- [ ] Source conflicts and differing definitions/timestamps are recorded.
- [ ] No source, URL, filing, quote, data point or source count is invented.
- [ ] Exhaustive coverage is not claimed unless the search universe and process support it.

## Market-data controls
For every stock, ETF, index, bond, currency, commodity or other market observation:
- [ ] Instrument name, ticker/identifier, exchange, country and asset class are recorded.
- [ ] Currency, unit and price basis are explicit.
- [ ] Observation timestamp, timezone, session date and retrieval timestamp are recorded.
- [ ] Market state is explicit: live, delayed, indicative, last close, stale, halted, closed or unavailable.
- [ ] Previous close and current observation exist for percentage calculations.
- [ ] Return window is explicit: session, 5 trading sessions, calendar month, YTD, trailing 1Y, etc.
- [ ] Price return is distinguished from total return and market-cap change.
- [ ] Corporate actions and adjusted/unadjusted price basis are documented.
- [ ] Cross-market comparisons account for trading sessions and time zones.
- [ ] FX translation is disclosed for common-currency comparisons.
- [ ] High-impact values are reconciled to exchange, issuer, regulator or licensed primary data where available.
- [ ] Secondary-only figures are labelled provisional/secondary-source reported, not exchange-verified.
- [ ] A closed-market price is never presented as a live quote.
- [ ] Rankings state universe, filters, date, calculation method and missing-data treatment.

## Calculation tests
- [ ] Simple return uses (current close / previous close - 1) * 100.
- [ ] Inputs match instrument, currency, unit and session dates.
- [ ] Return periods use correct start/end observations and trading-day conventions.
- [ ] Market capitalization is not confused with share price, enterprise value or volume.
- [ ] Market-cap change is not labelled share-price return.
- [ ] Rounding is consistent and occurs after calculation.
- [ ] Derived values are reproducible from stored raw observations.
- [ ] Tests cover missing, stale, split-adjusted and invalid inputs.

## Research balance
- [ ] Coverage is balanced across regions, sectors and asset classes according to evidence.
- [ ] Technology receives no automatic priority.
- [ ] Bullish and bearish evidence is considered.
- [ ] Facts, calculations, interpretations, forecasts and recommendations are separated.
- [ ] Risks, counterarguments, uncertainty and invalidation conditions are included.
- [ ] One-day performance is not presented as long-term investment quality.
- [ ] No personalised financial advice is given.

## Repository consistency
- [ ] Dated README lists every report and source register.
- [ ] metadata.json lists every report, parses as JSON and matches the README.
- [ ] Every relative link resolves.
- [ ] Coverage windows and publication timestamps agree across files.
- [ ] Source counts define whether they count entries, URLs, documents or independent publishers.
- [ ] Historical publications are preserved; corrections are additive and linked.
- [ ] Changelog is updated for material policy or structure changes.
- [ ] GitHub commit succeeds.
- [ ] Every changed file is fetched again and checked after commit.

## Publication status vocabulary
- Draft: not reviewed or published.
- Published, unverified: committed, but evidence checks remain incomplete.
- Secondary-source checked: checked against secondary providers; primary reconciliation outstanding.
- Primary-source checked: claims checked against original issuer, regulator, exchange or official records.
- Reconciled: high-impact values agree across appropriate independent sources and definitions.
- Corrected: a prior error has a traceable correction.
- Superseded: a newer record replaces the prior record for current use; history remains preserved.

A successful GitHub commit proves publication only. It does not prove factual accuracy.
