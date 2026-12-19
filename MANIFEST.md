# Manifest

Generated 2026-12-19 00:55 UTC

| file | KB | rows | cols | first | last |
|---|---|---|---|---|---|
| data/_pull_log.csv | 4 | 72 | 4 |  |  |
| data/bond_credit_metrics.csv | 2 | 20 | 13 |  |  |
| data/bond_etf_metadata.csv | 0 | 14 | 2 |  |  |
| data/bond_etf_prices.csv | 1363 | 7041 | 15 | 1998-12-22 | 2026-12-18 |
| data/bond_leadlag_raw.csv | 7079 | 139200 | 8 |  |  |
| data/bond_leadlag_summary.csv | 6 | 144 | 8 |  |  |
| data/cboe_putcall.csv | 487 | 9759 | 8 | 2006-11-01 | 2019-10-04 |
| data/crash_dates.csv | 0 | 7 | 9 |  |  |
| data/earnings_estimates.csv | 4 | 80 | 10 |  |  |
| data/edgar_facts_long.csv | 5906 | 48795 | 12 | 2006-12-30 | 2026-11-22 |
| data/edgar_quarterly.csv | 218 | 1406 | 19 | 2006-12-30 | 2026-11-22 |
| data/financials_annual.csv | 50 | 95 | 78 |  |  |
| data/fred_macro.csv | 5591 | 122967 | 4 | 1980-01-01 | 2026-12-17 |
| data/french_49ind_monthly.csv | 956 | 2248 | 50 | 1970-01-01 | 1970-01-01 |
| data/french_ff3_monthly.csv | 0 | 0 | 2 |  |  |
| data/french_ff5_monthly.csv | 0 | 0 | 2 |  |  |
| data/french_momentum.csv | 0 | 0 | 2 |  |  |
| data/fundamentals_snapshot.csv | 5 | 20 | 29 |  |  |
| data/options_snapshot.csv | 67 | 440 | 12 | 2026-11-20 | 2026-12-19 |
| data/prices_daily.csv | 6172 | 11841 | 41 | 1980-01-02 | 2026-12-18 |
| data/sentiment_fred.csv | 466 | 16419 | 7 | 1952-11-01 | 2026-12-16 |
| data/tech_exposure_manual_TEMPLATE.csv | 0 | 20 | 7 |  |  |
| data/tech_exposure_text.csv | 10 | 60 | 10 |  |  |
| data/vol_indices.csv | 790 | 9313 | 7 | 1990-01-02 | 2026-12-18 |

## papers (10)
- ang_chen_xing_2005_w11824.pdf (346 KB)
- bernanke_kuttner_2004_w10402.pdf (720 KB)
- blau_et_al_2016_jir.pdf (1373 KB)
- carlson_2007_feds200713.pdf (209 KB)
- cotton_2022_bostonfed.pdf (523 KB)
- frazzini_pedersen_2014_bab.pdf (1358 KB)
- kwan_mertens_2020_frbsf.pdf (252 KB)
- nagel_xu_2024_w32884.pdf (731 KB)
- novy_marx_2014_w20591.pdf (326 KB)
- yardeni_bear_tables.pdf (369 KB)

## inbox (0)

## failures in data/_pull_log.csv (7)
- fred:UMCSENT | fail | 403 | 2026-12-19T00:55:03+00:00
- fred:NFCI | fail | 403 | 2026-12-19T00:55:04+00:00
- fred:STLFSI4 | fail | 403 | 2026-12-19T00:55:04+00:00
- fred:USEPUINDXD | fail | 403 | 2026-12-19T00:55:04+00:00
- fred:VIXCLS | fail | 403 | 2026-12-19T00:55:05+00:00
- fred:BAA10Y | fail | 403 | 2026-12-19T00:55:05+00:00
- aaii | fail | blocked or HTML; download sentiment.xls manually while logged in | 2026-12-19T00:55:06+00:00

## failures in papers/_papers_log.csv (2)
- brady_report_1988 | fail 404 text/html
- vanguard_defensive_equity | fail HTTPConnectionPool(host='stat.wharton.upenn.edu', port=80): Max retries exceeded with url: /~steele/Courses/434/434Context/Momentum/VanguardDontDuck.pdf (Caused by ConnectTimeoutError(<HTTPConnection(host='stat.wharton.upenn.edu', port=80) at 0x72c8b475edb0>, 'Connection to stat.wharton.upenn.edu timed out. (connect timeout=60)'))
