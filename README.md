# Jarir Financial Performance Analysis (2021–2025)

**Excel · Power Query · DAX · Power BI**

A five-year financial analysis of **Jarir Marketing Company** (Tadawul: 4190), a leading Saudi retailer of books, office supplies and electronics. It covers revenue, profitability, costs, financial position, cash flow and regional performance. The data comes from the company's Board of Directors annual reports.

![Cover](images/00_cover.png)

## Key findings

| | 2021 | 2025 | Change |
|---|---|---|---|
| Sales (SAR m) | 8,881 | 11,365 | +28% · CAGR 6.4% |
| Net profit (SAR m) | 992 | 1,049 | +6% · CAGR 1.4% |
| Net margin | 11.2% | 9.2% | −1.9 pp |
| Operating cash flow (SAR m) | 999 | 1,458 | +46% |
| Return on equity | 56.1% | 59.5% | +3.5 pp |

1. **Revenue grows every year, but profit lagged.** Net profit stayed flat at about 970 from 2022 to 2024 while sales grew. 2025 was the first year where profit growth (7.7%) was higher than sales growth (7.0%).
2. **Margins compressed, then stabilised.** Net margin fell from 11.2% to 9.2% and has held at 9.2% for two years. Gross margin is steady at about 12.5%.
3. **Cost control explains 2024.** Operating expenses grew 17.7% against 2.3% sales growth, so operating profit rose only 0.7%. In 2025, opex growth (7.2%) was back in line with sales.
4. **Cash backs profit, and almost all of it is paid out.** Five-year operating cash flow was 1.15x net profit, and 99% of profit went to dividends. 2023 was the exception: OCF fell 313 short of dividends.
5. **International growth, at lower margins.** Egypt and other GCC sales doubled (4.9% → 9.5% of sales), but their net margin is about 4% against about 10% in Saudi Arabia.

Full write-up: [`docs/Financial_Insights.md`](docs/Financial_Insights.md)

## Dashboard pages

Jarir brand colours (red `#ED1D24`, charcoal and greys), a cover page with navigation buttons, a red header band with page tabs on every page, and an icon on every KPI card.

| 00 — Cover | 01 — Executive Overview |
|---|---|
| ![](images/00_cover.png) | ![](images/01_executive_overview.png) |
| **02 — Revenue & Profitability** | **03 — Cost & Efficiency** |
| ![](images/02_revenue_profitability.png) | ![](images/03_cost_efficiency.png) |
| **04 — Financial Position & Cash Flow** | |
| ![](images/04_financial_position_cash_flow.png) | |

> In Power BI Desktop, hold **Ctrl** and click a button or tab to navigate (plain click in Power BI Service).

## Data quality: what I found and fixed

The raw extract had issues that would have produced wrong KPIs if used as-is:

- **Total assets for 2022 and 2023 were swapped.** Neither year passed *Assets = Current + Non-current* or *Assets = Equity + Liabilities*. Corrected values: 4,258 (2022) and 4,110 (2023).
- **Sales appeared on two different bases.** The 2025 report restated 2023–2024 sales (about −2%). Mixing the two bases turned 2025 growth of **7.0%** into 4.9%. All trends now use the comparable basis.
- **Missing profit before zakat for 2023.** Filled with 1,002.2 from the 2024 report.

Details: [`docs/Data_Quality_Report.md`](docs/Data_Quality_Report.md)

## Project structure

```
Jarir-Financial-Performance-Analysis/
├── data/raw/                      Original extract (xlsx + 4 CSVs), unchanged
├── excel/
│   └── Jarir_Financial_Analysis_Final.xlsx
├── dashboard/
│   ├── Jarir_Financial_Dashboard.pbix          Ready to open
│   ├── Jarir_Financial_Dashboard.pbip          Power BI Project (source-control friendly)
│   ├── Jarir_Financial_Dashboard.SemanticModel/  TMDL: tables, Power Query, relationships, DAX
│   └── Jarir_Financial_Dashboard.Report/         PBIR: cover + 4 pages, Jarir theme, logo & KPI icons
├── docs/
│   ├── Financial_Insights.md
│   ├── Data_Quality_Report.md
│   └── DAX_Measures.md
└── images/                        Dashboard screenshots
```

## Excel workbook

`Jarir_Financial_Analysis_Final.xlsx` has 17 sheets and 465 formulas, with zero errors:

- **Raw_*** – untouched copies of the four source sheets
- **Data_Quality_Log** – 15 checks, findings and actions
- **Fact_Annual / Fact_Geography / Dim_Year** – clean Excel tables that Power BI imports
- **Revenue_Analysis, Profitability, Cost_Efficiency, Financial_Position, Cash_Flow, Geographic_Analysis** – all calculations as live formulas
- **Summary** – KPI table and 6 charts
- **PowerBI_Validation** – 26 dashboard numbers checked against Excel: **26 of 26 match**

## Power BI model

- **Star schema:** `Fact_Annual` and `Fact_Geography` → `Dim_Year` (many-to-one)
- **Power Query:** typed columns, blank-row removal, text cleaning, a derived `Total_Liabilities` column, and a path parameter `ExcelPath`
- **63 DAX measures** in 6 display folders: revenue, profitability, cost and efficiency, financial position, cash flow, geography. The measures cover YoY growth, CAGR, margins, cost ratios, liquidity, leverage, ROE/ROA, cash conversion and payout
- Measures follow a *latest-year-in-context* pattern, so KPI cards show FY2025 while charts show every year

See [`docs/DAX_Measures.md`](docs/DAX_Measures.md).

## How to open

1. Open `dashboard/Jarir_Financial_Dashboard.pbix` (or the `.pbip` for the source version) in Power BI Desktop.
2. Start on the **Home** cover page and use the buttons or the tabs in the red header to move between pages.
3. If the project folder is in a different location, update the `ExcelPath` parameter (*Transform data → Manage parameters*) to point to `excel/Jarir_Financial_Analysis_Final.xlsx`, then select **Refresh**.

## Data sources

- Jarir Marketing Company, Board of Directors Annual Report 2025, 2024 and 2023 (official PDFs on jarir.com, Investor Relations).
- The data is a curated summary extract, not complete audited financial statements. The source has no cost breakdown or investing/financing cash flows. Operating cash flow for 2021–2023 is read from report charts.

---
Logo used for illustration in an independent portfolio analysis; not affiliated with Jarir Marketing Company. KPI icons: [Lucide](https://lucide.dev) (ISC licence).

Prepared by **Mohamed Salih**, Data Analyst · Riyadh
