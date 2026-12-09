# Microsoft Three-Statement Financial Model

An independent financial modeling project focused on Microsoft Corporation (NASDAQ: MSFT), developed to demonstrate intermediate-to-advanced Excel modeling, Corporate Finance and FP&A capabilities.

The model integrates five fiscal years of historical financial statements (FY2022–FY2026) with a five-year forward-looking forecast (FY2027–FY2031), incorporating:

- Integrated income statement, balance sheet and cash flow statement.
- Segment-level revenue forecasting.
- Working capital, PP&E, debt, interest and tax supporting schedules.
- Bear, Base and Bull scenario analysis.
- Financial performance dashboard and executive summary.
- Automated financial statement reconciliation and model-integrity checks.

All historical financial information is sourced from Microsoft's public SEC filings. Forecast assumptions represent independent analytical judgments and are not Microsoft guidance.

This is a self-directed educational and portfolio project. It is not affiliated with, endorsed by, or reviewed by Microsoft Corporation.

## What's inside

| Folder | Contents |
|---|---|
| `01_Final_Model/` | The finished workbook, `Microsoft_3_Statement_Model.xlsx` — 12 tabs, from cover page through model checks |
| `02_Financial_Analysis/` | Narrative financial analysis of the historicals and forecast |
| `03_Presentation/` | Portfolio-style slide deck summarizing the project (PowerPoint + PDF) |
| `04_Documentation/` | User guide, assumptions & methodology writeup, and validation guide |
| `05_Sources/` | Full citation list — every historical figure traces to a specific 10-K, filing year, and page |
| `06_Screenshots/` | PNG captures of the model's key tabs, for quick browsing without opening Excel |

## The model's structure (12 tabs)

`00 - Cover` · `01 - Historical Financials` · `02 - Assumptions` · `03 - Revenue Build` · `04 - Income Statement` · `05 - Balance Sheet` · `06 - Cash Flow` · `07 - Supporting Schedules` · `08 - Scenarios` · `09 - Dashboard` · `10 - Executive Summary` · `11 - Model Checks`

## How to open it

The workbook is a standard `.xlsx` file — open it in Excel, LibreOffice Calc, or Google Sheets (File → Import). No macros, add-ins, or external data connections are required; every historical figure is hardcoded from the cited 10-K and every forecast figure is a live formula, so the whole model recalculates if you change an assumption.

Start with `00 - Cover` and `10 - Executive Summary` for the big picture, then `02 - Assumptions` and `08 - Scenarios` to see what drives the forecast, and `11 - Model Checks` to see the model's own internal reconciliation checks (all passing).

## Scope and disclaimers

- Historical figures (FY2022–FY2026) are taken directly from Microsoft's Form 10-K filings on SEC EDGAR — see `05_Sources/Sources_and_References.md` for the full, line-by-line citation list.
- Forecast assumptions (FY2027–FY2031) are the author's own analytical judgment, not Microsoft guidance or a third-party forecast. They're clearly marked (blue font, yellow fill) throughout the workbook and explained in `04_Documentation/Microsoft_Assumptions_and_Methodology.pdf`.
- This project is for demonstration of financial modeling technique. It is not investment advice.
