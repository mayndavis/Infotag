# Data directory — verification warning

**Status: QUARANTINED pending re-verification (29 November 2026).**

The current `initial_briefs.json` contains nine generated briefs. Seven records originate from hard-coded baseline source objects in `automation/sources.py`; the collector did not retrieve those source documents. The remaining two are RSS-derived summaries and were not opened and checked at claim level by the original pipeline.

Every record is therefore marked:
- `qualityStatus: QUARANTINED_PENDING_REVERIFICATION`
- `verificationStatus: UNVERIFIED`

Do not consume these briefs as verified investment research, stock rankings, valuation data or trading signals. The records are retained for audit history. Replace them only after the original documents have been retrieved, their dates and claims checked, and each material number independently reconciled where required.

The Python automation and scheduled publishing paths are suspended while this remediation is underway.
