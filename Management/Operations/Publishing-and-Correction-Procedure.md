# Publishing and Correction Procedure

## Before research
1. Read the root README, management standards, metadata schema, quality checklist and this procedure.
2. Identify the reporting window, timezone, geography, sector and asset classes.
3. Define the data universe before ranking or comparing instruments.
4. Record what was not searched or could not be verified.
5. Prefer primary sources for official figures; use secondary reporting for leads, context and corroboration.

## Evidence capture
For each material claim, retain:
- stable claim ID and exact claim text;
- source ID and canonical URL;
- publisher and original data producer;
- publication and retrieval timestamps;
- observation date and timezone;
- geography, entity, instrument, unit and currency;
- source class and verification status;
- limitations and conflicting observations.

A search snippet, search-engine summary, AI-generated answer or URL title is not a verified source.

## Market data
1. Record exchange, instrument identifier, currency, units, session, observation timestamp and retrieval timestamp.
2. Store raw observations separately from derived returns and rankings.
3. Use a primary exchange or licensed feed for production price and volume data where available.
4. Label secondary-only observations as secondary-source reported or provisional.
5. Calculate returns from matching raw observations. Never copy an unexplained percentage into a report.
6. Distinguish price return, total return, market-cap change and FX-adjusted return.
7. Handle splits, dividends, spin-offs, ticker changes and non-trading days.
8. Do not rank instruments across incompatible universes or windows.
9. Never substitute a prior close for a live quote without labelling it as the last close.

## Draft and review
1. Write the scope and as-of statement before the findings.
2. Cite quantitative claims directly and link each source ID to the source register.
3. Include counter-evidence and uncertainty.
4. Run the full Publication and Data-Integrity Checklist.
5. Check every relative link, metadata path, date, source count and report index.
6. If a high-impact figure cannot be verified, omit it or mark it provisional. Do not invent a replacement.

## Publish
1. Check whether the destination file exists.
2. For a new file, create it; for an existing file, fetch its current blob SHA and update using that SHA.
3. Commit the report, source register, dated README and metadata changes.
4. Fetch every changed file again from GitHub.
5. Validate JSON and all links after read-back.
6. Report the publication commit and exact verification status only after these checks.

A successful commit proves that GitHub accepted the content. It does not prove factual accuracy.

## Corrections
1. Preserve the original publication and its commit history.
2. Create a correction notice identifying the affected claim, original value, corrected value, unit, period, as-of date, source and calculation.
3. Explain whether the correction is primary-source verified, independently corroborated or secondary-source provisional.
4. Link the correction from the affected report README and metadata.
5. Update the website to prefer the correction for current display while retaining correction history.
6. Do not silently replace an old value or relabel a figure to a different measurement period.
7. If the cause is unknown, say so. Do not invent a root cause.

## Status reporting
Report separate states for:
- research scan completed;
- source verification completed;
- calculations validated;
- GitHub commit completed;
- GitHub read-back completed;
- website/index updated.

Never compress these into one unsupported claim that the entire task is complete.
