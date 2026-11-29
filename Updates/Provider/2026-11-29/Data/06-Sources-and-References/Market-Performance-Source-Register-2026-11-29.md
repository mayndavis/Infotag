# Market Performance Source Register — 29 November 2026

**Provider:** ChatGPT  
**Register date:** 2026-11-29  
**Timezone:** Africa/Nairobi (UTC+03:00)

| ID | Publisher | Publication / data date | Source class | URL | Claims used | Verification notes |
|---|---|---|---|---|---|---|
| S1 | Associated Press | 2026-11-27 | Independent news report | https://apnews.com/article/04dab6079cf7f3dfe7285a3cc1f240a2 | US index closes and daily changes; weekly and YTD context | Used for US benchmark close values. |
| S2 | PrimerIQ | 2026-11-27 | Market close data compilation | https://app.primeriq.com/market/2026-11-27/us_close | Reported Friday closes and session percentage moves for FTSE 100, Euro Stoxx 50, DAX, CAC 40, Nikkei 225, Hang Seng and Shanghai Composite; selected cross-asset values | Secondary data compilation, not an exchange-origin source. Regional session close times are shown by the provider. Values should be reconciled with primary exchange feeds before operational trading use. |
| S3 | Reuters | 2026-11-27 | Independent global markets reporting | https://www.reuters.com/world/china/global-markets-global-markets-2026-11-27/ | Broad regional Friday rebound and counter-context on November losses, technology valuations and macro risk | Used for qualitative global context; Reuters' intraday levels are not substituted for final closes. |
| S4 | Quant500 | 2026-11-27 | Specialist constituent market-data ranking | https://quant500.com/sp500-gainers-losers | S&P 500 top gainer SNDK +15.96%; top decliner VRTX -5.24%; selected other leaders; market breadth | Secondary vendor-style ranking. Universe is S&P 500 constituents. |
| S5 | Trefis | 2026-11-28 (reports 2026-11-27 session) | Independent market analysis / data | https://www.trefis.com/stock/spy/articles2/629560/sp-500-movers-winners-sndk-cohr-lite-losers-vrtx-podd-sjm/2026-11-28 | Corroboration of SNDK as leading gainer and VRTX as leading decliner; selected leading gainers | Independent corroboration of top and bottom extremes; not a primary exchange feed. |
| S6 | Altstation | 2026-11-27 | Specialist market-movers page | https://altstation.io/stock-movers-today/ | Reported breadth across its 518-stock S&P 500/Nasdaq 100 combined universe | Universe differs from S&P 500-only sources; not used to determine S&P 500 top/bottom ranking. |

## Source-quality and reconciliation notes

1. No exchange-origin market data API or consolidated tape was queried in this snapshot. The report therefore treats all listed closes as reported secondary-source observations.
2. The AP source corroborates the four US index closes and daily changes.
3. Reuters corroborates the broad global Friday rebound but its report contains intraday observations as well as qualitative context. Intraday values were not mixed into the close table.
4. Quant500 and Trefis agree on the S&P 500's top gainer (SNDK) and top decliner (VRTX) for 27 November. The table is restricted to this index universe.
5. Altstation covers a combined S&P 500/Nasdaq 100 universe, so its rankings and breadth counts must not be merged with the S&P 500-only universe.
6. PrimerIQ supplies regional index closes and reported daily percentage moves. These should be checked against the relevant exchange or licensed feed before use in a live trading system.
7. No source in this register establishes live Sunday cash-equity prices. Sunday is treated as a non-session for the major exchanges represented.
8. The report is a scoped snapshot, not an exhaustive or fully reconciled global stock database. No 100% verification claim is made.
