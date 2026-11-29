# Change Log Entry — 29 November 2026: Data-Integrity Audit Controls

**Date:** 2026-11-29  
**Change type:** Data quality, publication indexing and repository governance  
**Status:** Implemented in part; full repository audit remains partial.

## Findings that triggered the change

The initial audit found that the November 29 equity-performance snapshot and source register were not listed in the dated update README or metadata. It also found that the stock snapshot relied on secondary market-data providers without exchange-origin reconciliation, that the quality-control README referred to a missing checklist, and that the Operations README did not document the publishing/correction workflow.

## Changes

- Added the November 29 equity-performance report and source register to the dated README and metadata.
- Incremented the November 29 metadata version to 3.
- Updated the root README to disclose the limited scope of the equity snapshot.
- Added a mandatory publication and data-integrity checklist.
- Added a publishing and correction procedure.
- Added an initial repository data-integrity audit with explicit scope limitations and unresolved work.
- Qualified the NVIDIA correction as a secondary-source notice pending primary exchange reconciliation.

## Preservation

Historical reports were not deleted or silently rewritten. The NVIDIA correction remains an additive notice, and the original research remains in place.

## Validation

GitHub accepted the changes. Changed files were fetched again for read-back verification. This entry does not certify the underlying market data or claim that every repository file has been audited.
