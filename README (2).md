# Task 04 – Validate KPIs and Present Findings (Power BI Internship, Swynex)

**Author:** Sharika Anjum F
**Project:** Management reporting (simulated)
**Date:** 22 December 2026

> All data in this repository is synthetic or supplied practice data. No real customer, student or company records are used.

## 1. Purpose

Cross-check the KPIs shown in Power BI against an independent calculation from the CSV, document how the dashboard filters behave, and present the findings in a short summary.

## 2. Tools

- Power BI Desktop, version 2.160.1233.0 (64-bit, November 2026)
- Microsoft Excel (independent calculation from the CSV, reconciliation report, validation sheet)

## 3. Inputs

| File | Description |
|---|---|
| `practice-data.csv` | Supplied practice input, 160 rows, 7 fields (identical to Tasks 1 to 3) |
| `data-dictionary.csv` | Supplied field descriptions |
| `validation-template.csv` | Supplied validation template |

The starting point is `ExecutiveDashboard.pbix` from Task 3, saved as `KPIValidation.pbix`, with an added page **KPI Validation**.

## 4. Original-to-output workflow

```
practice-data.csv
   -> Excel (Data sheet): sales = units x price, cost = units x cost, profit = sales - cost
   -> SUM / SUMIFS formulas = "CSV value" for each check
Power BI (KPIValidation.pbix)
   -> measures from Task 2 on the KPI Validation page (tables by product, region, month, all KPIs, date slicer)
   -> "Power BI value" for each check
kpi-reconciliation-report.xlsx
   -> difference = Power BI value - CSV value; status = Match when within tolerance
   -> filter behavior cases documented
findings.md
   -> what the verified numbers say
```

## 5. KPI definitions

| KPI | Definition |
|---|---|
| Total Units | Sum of `units` |
| Total Sales | Sum of units x price, row by row |
| Total Cost | Sum of units x cost, row by row |
| Profit | Total Sales - Total Cost |
| Profit Margin % | Profit / Total Sales |

The Power BI measures are the DAX measures from Task 2 (`SUM`, `SUMX`, `DIVIDE`).

## 6. Reconciliation method

`kpi-reconciliation-report.xlsx` holds 58 checks:

| Level | Checks |
|---|---|
| Overall (full range) | Units, sales, cost, profit, margin |
| Product | Sales and profit for each of the 5 products |
| Region | Sales and profit for each of the 4 regions |
| Month | Sales for each of the 5 months |
| Filter: date slicer 01-02-2026 to 31-03-2026 | Units, sales, cost, profit, margin |
| Filter: East selected | Units, sales, cost, profit, margin |
| Filter: February selected | Units, sales, cost, profit, margin |
| Filter: East by product | Sales and profit for each product within East |
| Filter: single day (30-05-2026) | Units, sales, cost, profit, margin |

The CSV values are calculated by Excel formulas from the Data sheet, independently of Power BI. The status is **Match** when the difference is within 0.5 (0.0001 for margin).

**Result:** 57 of 58 checks match and none needs review. One check is still pending: Total Cost for the date slicer 01-02-2026 to 31-03-2026 (expected 35,417).

## 7. Filter behavior

Details and screenshots are in the "Filter behavior" sheet.

- The date slicer filters the cards, the trend chart and the regional chart together.
- Clicking a row (for example East or February) filters the **other** visuals on the page; the visual that was clicked keeps all its rows, with the selected row highlighted and the others dimmed, and its Total row does not change.
- A slicer on a single day with sales (30-05-2026) shows exactly that record (SALE-0150: sales 4,590, cost 702, profit 3,888, margin 84.71%).
- Clearing the filters returns every table to the full totals.
- When the slicer limits the data, the trend chart's vertical axis rescales, so small differences look steep (the February to March rise of about 8K looks sharp).
- A day with no sales (31 May 2026, slicer built on `DimDate[Date]`) gives blank cards (shown as --) and empty charts, with no error message. A slicer built on `FactSales[date]` only offers dates up to 30 May 2026.

## 8. Key findings

Full text in `findings.md`.

1. East is the largest region: 3,21,048 (34.4% of sales), driven by volume (52 of 160 transactions).
2. Product 1 leads with 2,22,705 (23.8%); Product 2 is weakest with 1,63,564 (17.5%).
3. January is the strongest month (2,10,584); February to May are in a narrow band of 1,75,469 to 1,83,907.
4. West is the most volatile region (9,907 in February to 88,270 in May); East's May sales were its lowest.
5. Margins are about 90% everywhere, so profit follows sales.

## 9. Assumptions

- `price` and `cost` are per unit and in the same currency.
- Sales = units x price; Cost = units x cost; Profit = Sales - Cost.
- The CSV, read in Excel, is the reference ("source of truth") for the cross-check.
- Numbers on screen use Indian digit grouping (for example 9,33,826 = 933,826).

## 10. Decisions

- The independent calculation is done in Excel from the raw CSV, not from the Power BI model, so the check is truly independent.
- Differences are judged with a tolerance (0.5 for amounts, 0.0001 for margin) because on-screen values are rounded.
- Filter cases are tested on the real dashboard and recorded as observed, including surprising behavior.

## 11. Validation summary

Details are in `task4-validation-completed.xlsx`; screenshots are in `03_evidence/`.

| Test | Case | Expected | Result | Evidence |
|---|---|---|---|---|
| T01 | Normal input: full-range KPIs reconcile to the CSV (overall, product, region, month) | All 28 checks Match | Pass: all 28 checks match | `01_kpi_validation_page.png` |
| T02 | Empty input: slicer on `DimDate[Date]` set to 31-05-2026 only | Blank cards, no error | Pass: cards showed -- (blank), charts empty, no error | `f06_empty_day_31_may.png` |
| T03 | Filter case: February selected | 544 units; sales 1,75,469; cost 15,686; profit 1,59,783; margin 91.06% | Pass: all values match | `f03_click_february.png` |
| T04 | Filter case: East selected | 1,140 units; sales 3,21,048; cost 32,157; profit 2,88,891; margin 89.98% | Pass: all values match, including East by product and by month | `03_click_east.png` |
| T05 | Filter case: dashboard date slicer 01-02-2026 to 31-03-2026 | Cards 3,59,124 / 3,23,707 / 90.14% / 1,259; trend and regional charts match | Pass: cards and charts match (Total Cost for this period still to be read) | `f01_slicer_feb_mar.png` |
| T06 | Filter case: single day with sales, 30-05-2026 | One record: sales 4,590; cost 702; profit 3,888; margin 84.71% | Pass: matches SALE-0150 | `f04_empty_day.png` (shows 30-05-2026) |

## 12. How to reproduce

1. Open `02_working/KPIValidation.pbix` in Power BI Desktop.
2. If a `DataSource.NotFound` error appears, open **Transform data**, click the gear icon next to **Source** for `Clean_Sales` and browse to `practice-data.csv` in `01_original/`.
3. Open the **KPI Validation** page, read the values, and compare them with `kpi-reconciliation-report.xlsx`.
4. Repeat the filter cases listed in the Filter behavior sheet.

## 13. Limitations

- The data is synthetic and small (160 rows, 5 products, 4 regions, 5 months); the findings describe this dataset only.
- The findings show what happened, not why.
- Cost values are far below prices, so the margin (about 90%) is unrealistic.
- The slicer on the KPI Validation page is built on `FactSales[date]`, so it offers only dates that have sales (up to 30 May 2026); an empty-day test needs a slicer on `DimDate[Date]`.
- The independent check uses the same formulas (units x price, units x cost), so it confirms the calculation and the model, not the business definitions.
- File paths in Power Query are absolute; if the folder moves, update the Source step.

## 14. Repository structure

```
01_original/    practice-data.csv, data-dictionary.csv, validation-template.csv
02_working/     KPIValidation.pbix, kpi-reconciliation-report.xlsx
03_evidence/    screenshots, task4-validation-completed.xlsx, findings.md
README.md
```
