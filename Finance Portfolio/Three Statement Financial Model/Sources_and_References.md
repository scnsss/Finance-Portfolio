# Sources and References

All historical figures in this model are taken from Microsoft Corporation's public SEC filings. No third-party data vendor, paid database, or non-public information was used.

## Primary source

- **Issuer:** Microsoft Corporation
- **Filing type:** Form 10-K (Annual Report)
- **Filer:** SEC EDGAR, CIK 0000789019
- **EDGAR filing index:** https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000789019&type=10-K
- **Fiscal year end:** June 30
- **Years used:** FY2022–FY2026 (as filed; FY2024 and FY2025 cash-flow figures use the FY2026 10-K's recast presentation — see note below)
- **Units:** USD millions, as reported (no conversion applied)

## What was sourced from the 10-Ks

| Statement | 10-K location |
|---|---|
| Income statement | Form 10-K, Part II, Item 8 |
| Balance sheet | Form 10-K, Part II, Item 8 |
| Cash flow statement | Form 10-K, Part II, Item 8 |
| Segment revenue & operating income | Note 18/19, "Segment Information" (note number varies by filing year) |
| Debt maturity schedule | Note 10, "Debt," FY2026 10-K, p.72 |
| PP&E / depreciation detail | PP&E note, respective filing year |

The exact filing year and page used for every individual line are recorded in the model itself, in `01 - Historical Financials` (columns I–K) and `07 - Supporting Schedules` (column M). Those in-model citations are the authoritative, row-level source record; this document is a summary.

## FY2026 primary-source verification (closes prior audit gaps)

The Independent QA Audit Report (`model/Independent_QA_Audit_Report.md`) flagged two FY2026 figures as corroborated via secondary sources only, not independently re-derived from the primary 10-K page-by-page: segment-level revenue/operating income, and the Note 10 debt-maturity schedule. Both are now verified directly against the official FY2026 Form 10-K:

- **Official filing:** Microsoft Corporation, Form 10-K for the fiscal year ended June 30, 2026, SEC EDGAR accession 0001193125-26-323660 — https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm

- **Note 18, "Segment Information and Geographic Data"** (USD millions):
  | Segment | Revenue | Operating income |
  |---|---:|---:|
  | Productivity and Business Processes | 139,996 | 83,879 |
  | Intelligent Cloud | 137,791 | 56,972 |
  | More Personal Computing | 54,052 | 14,386 |
  | **Total** | **331,839** | **155,237** |

  These match the model's `03 - Revenue Build` and `01 - Historical Financials` FY2026A segment figures exactly (verified by direct recalculation of the workbook; see `model/Dashboard_Chart_Validation_Report.md`).

- **Note 10, "Debt," maturities of long-term debt (face value, USD millions):**
  | FY2027 | FY2028 | FY2029 | FY2030 | FY2031 | Thereafter | Total face value |
  |---:|---:|---:|---:|---:|---:|---:|
  | 9,250 | 0 | 2,001 | 0 | 500 | 34,385 | 46,136 |

  This matches the maturity schedule already built into the model's debt schedule (fixed in an earlier "Fix debt maturity schedule" round — see `model/Final_Debt_Maturity_and_Formula_Audit_Report.md`). This citation closes the sourcing gap for that schedule; it does not change any model calculation.

**Scope of this verification:** only the two FY2026 figures above — segment revenue/operating income (Note 18) and the debt-maturity schedule (Note 10) — have been checked line-by-line against the primary FY2026 10-K text as provided. Historical figures for FY2022–FY2025, and every other line item in the FY2026 10-K not listed above (e.g., PP&E detail, full income statement, full balance sheet), have **not** been independently rechecked page-by-page in this pass; they carry the same provenance as described elsewhere in this document (sourced from the respective filing year's 10-K, per the in-model citations), but are not freshly re-verified here.

## Known restatements (disclosed, not an error)

- Microsoft reorganized its reportable segments effective FY2025. Segment figures for FY2022 in this model are shown on the **prior** segment structure where noted, and are not directly comparable to FY2023–FY2026. A memo block in `01 - Historical Financials` (rows 46–54) preserves the as-originally-reported figures for reference.
- The FY2026 10-K recast certain prior-period cash-flow lines (D&A, investment gains/losses) for FY2024 and FY2025, with no change to the net cash flow subtotals. This model uses the recast figures for FY2024–FY2025 and the original figures for FY2022–FY2023, consistent with what each filing year actually reports. See `01 - Historical Financials`, rows 94/96/138 for the exact dollar amounts under both presentations.

## What is *not* sourced externally

Forecast assumptions (FY2027–FY2031: revenue growth drivers, margin assumptions, working-capital days, capex %, tax rate, scenario deltas, etc.) are **analyst assumptions**, not sourced from any filing, guidance, or third party. They are built by the author as a modeling exercise and are clearly marked in blue font / yellow fill in `02 - Assumptions` and `07 - Supporting Schedules`, and documented in `04_Documentation/Microsoft_Assumptions_and_Methodology.pdf`.

## Internal validation

This model's internal consistency (formula integrity, reconciliation checks, liquidity checks) was independently audited; see `04_Documentation/Microsoft_Model_Validation_Guide.pdf` for methodology and results. The audit is a check of the model's internal math, not a verification of the underlying 10-K data itself.

## Disclaimer

This is an independent, self-directed analytical exercise. It is not affiliated with, endorsed by, or reviewed by Microsoft Corporation, and should not be relied on as investment advice or as a substitute for Microsoft's own filings.
