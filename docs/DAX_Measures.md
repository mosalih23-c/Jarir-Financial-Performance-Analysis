# DAX Measures & Power Query

All measures live in the `_Measures` table, grouped in display folders. Amounts are SAR million.

## Design pattern

Every base measure returns the value of the **latest fiscal year in the current filter context**, so a KPI card with no year filter shows FY2025, and a chart with years on the axis shows each year. Prior-year measures shift the year by one:

```dax
Sales =
VAR y = MAX ( Dim_Year[Fiscal_Year] )
RETURN
    CALCULATE ( SUM ( Fact_Annual[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )

Sales PY =
VAR y = MAX ( Dim_Year[Fiscal_Year] )
RETURN
    CALCULATE ( SUM ( Fact_Annual[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )
```

Because of this pattern, table **totals are switched off** — a sum across years would not match the measure logic.


## Context

| Measure | Format | DAX |
|---|---|---|
| Selected Year | `0` | `MAX ( Dim_Year[Fiscal_Year] )` |

## Revenue

| Measure | Format | DAX |
|---|---|---|
| Sales | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Sales PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Sales YoY % | `0.0%` | `VAR cur = [Sales] VAR prev = [Sales PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Sales Original Reported | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Sales_Original_Reported] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Revenue CAGR | `0.0%` | `VAR y1 = CALCULATE ( MIN ( Fact_Annual[Fiscal_Year] ), REMOVEFILTERS ( Dim_Year ) ) VAR y2 = MAX ( Dim_Year[Fiscal_Year] ) VAR v1 = CALCULATE ( SUM ( Fact_Annual[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y1 ) VAR v2 = [Sales] RETURN IF ( y2 > y1, ( v2 / v1 ) ^ ( 1 / ( y2 - y1 ) ) - 1 )` |

## Profitability

| Measure | Format | DAX |
|---|---|---|
| Gross Profit | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Gross_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Operating Profit | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Operating_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Profit Before Zakat | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Profit_Before_Zakat_Tax] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Net Profit | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Net_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Gross Profit PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Gross_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Gross Profit YoY % | `0.0%` | `VAR cur = [Gross Profit] VAR prev = [Gross Profit PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Operating Profit PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Operating_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Operating Profit YoY % | `0.0%` | `VAR cur = [Operating Profit] VAR prev = [Operating Profit PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Net Profit PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Net_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Net Profit YoY % | `0.0%` | `VAR cur = [Net Profit] VAR prev = [Net Profit PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Gross Margin % | `0.0%` | `DIVIDE ( [Gross Profit], [Sales] )` |
| Operating Margin % | `0.0%` | `DIVIDE ( [Operating Profit], [Sales] )` |
| Pre-tax Margin % | `0.0%` | `DIVIDE ( [Profit Before Zakat], [Sales] )` |
| Net Margin % | `0.0%` | `DIVIDE ( [Net Profit], [Sales] )` |
| Net Profit CAGR | `0.0%` | `VAR y1 = CALCULATE ( MIN ( Fact_Annual[Fiscal_Year] ), REMOVEFILTERS ( Dim_Year ) ) VAR y2 = MAX ( Dim_Year[Fiscal_Year] ) VAR v1 = CALCULATE ( SUM ( Fact_Annual[Net_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y1 ) VAR v2 = [Net Profit] RETURN IF ( y2 > y1, ( v2 / v1 ) ^ ( 1 / ( y2 - y1 ) ) - 1 )` |
| Profit Growth Gap (pp) | `0.0%` | `IF ( NOT ISBLANK ( [Net Profit YoY %] ) && NOT ISBLANK ( [Sales YoY %] ), [Net Profit YoY %] - [Sales YoY %] )` |

## Cost & Efficiency

| Measure | Format | DAX |
|---|---|---|
| Cost of Sales | `#,##0` | `IF ( NOT ISBLANK ( [Gross Profit] ), [Sales] - [Gross Profit] )` |
| Operating Expenses | `#,##0` | `IF ( NOT ISBLANK ( [Gross Profit] ) && NOT ISBLANK ( [Operating Profit] ), [Gross Profit] - [Operating Profit] )` |
| Non-Operating Items | `#,##0` | `IF ( NOT ISBLANK ( [Operating Profit] ) && NOT ISBLANK ( [Profit Before Zakat] ), [Operating Profit] - [Profit Before Zakat] )` |
| Zakat & Tax | `#,##0` | `IF ( NOT ISBLANK ( [Profit Before Zakat] ) && NOT ISBLANK ( [Net Profit] ), [Profit Before Zakat] - [Net Profit] )` |
| Total Costs | `#,##0` | `[Sales] - [Net Profit]` |
| Cost of Sales % | `0.0%` | `DIVIDE ( [Cost of Sales], [Sales] )` |
| Opex % of Sales | `0.0%` | `DIVIDE ( [Operating Expenses], [Sales] )` |
| Total Cost % | `0.0%` | `DIVIDE ( [Total Costs], [Sales] )` |
| Effective Zakat Rate | `0.0%` | `DIVIDE ( [Zakat & Tax], [Profit Before Zakat] )` |
| Opex PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( [Operating Expenses], REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Opex YoY % | `0.0%` | `VAR cur = [Operating Expenses] VAR prev = [Opex PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Asset Turnover | `0.00` | `DIVIDE ( [Sales], [Total Assets] )` |

## Financial Position

| Measure | Format | DAX |
|---|---|---|
| Total Assets | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Total_Assets] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Current Assets | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Current_Assets] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Non-Current Assets | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Non_Current_Assets] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Shareholders Equity | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Shareholders_Equity] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Current Liabilities | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Current_Liabilities] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Long-Term Liabilities | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Long_Term_Liabilities] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Total Liabilities | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Total_Liabilities] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Working Capital | `#,##0` | `[Current Assets] - [Current Liabilities]` |
| Current Ratio | `0.00` | `DIVIDE ( [Current Assets], [Current Liabilities] )` |
| Liabilities to Equity | `0.00` | `DIVIDE ( [Total Liabilities], [Shareholders Equity] )` |
| Equity Ratio | `0.0%` | `DIVIDE ( [Shareholders Equity], [Total Assets] )` |
| ROE | `0.0%` | `DIVIDE ( [Net Profit], [Shareholders Equity] )` |
| ROA | `0.0%` | `DIVIDE ( [Net Profit], [Total Assets] )` |

## Cash Flow

| Measure | Format | DAX |
|---|---|---|
| Operating Cash Flow | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Operating_Cash_Flow] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Operating Cash Flow PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Operating_Cash_Flow] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Operating Cash Flow YoY % | `0.0%` | `VAR cur = [Operating Cash Flow] VAR prev = [Operating Cash Flow PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Dividends | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Annual[Dividends_Distributed] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Cash Conversion | `0.00` | `DIVIDE ( [Operating Cash Flow], [Net Profit] )` |
| OCF Margin % | `0.0%` | `DIVIDE ( [Operating Cash Flow], [Sales] )` |
| Dividend Payout % | `0.0%` | `DIVIDE ( [Dividends], [Net Profit] )` |
| OCF After Dividends | `#,##0` | `[Operating Cash Flow] - [Dividends]` |

## Geography

| Measure | Format | DAX |
|---|---|---|
| Region Sales | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Geography[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Region Sales PY | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Geography[Sales] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y - 1 )` |
| Region Sales YoY % | `0.0%` | `VAR cur = [Region Sales] VAR prev = [Region Sales PY] RETURN IF ( NOT ISBLANK ( cur ) && NOT ISBLANK ( prev ), DIVIDE ( cur - prev, prev ) )` |
| Region Net Profit | `#,##0` | `VAR y = MAX ( Dim_Year[Fiscal_Year] ) RETURN CALCULATE ( SUM ( Fact_Geography[Net_Profit] ), REMOVEFILTERS ( Dim_Year ), Dim_Year[Fiscal_Year] = y )` |
| Region Sales Share % | `0.0%` | `DIVIDE ( [Region Sales], CALCULATE ( [Region Sales], REMOVEFILTERS ( Fact_Geography[Region] ) ) )` |
| Region Profit Share % | `0.0%` | `DIVIDE ( [Region Net Profit], CALCULATE ( [Region Net Profit], REMOVEFILTERS ( Fact_Geography[Region] ) ) )` |
| Region Net Margin % | `0.0%` | `DIVIDE ( [Region Net Profit], [Region Sales] )` |
| Intl Sales Share % | `0.0%` | `CALCULATE ( [Region Sales Share %], Fact_Geography[Region] = "Egypt and Other GCC" )` |

## Power Query (M)

Source path is the parameter `ExcelPath`. Change it in *Transform data → Manage parameters* if the project folder moves.

### Fact_Annual

```powerquery-m
let
    Source = Excel.Workbook(File.Contents(ExcelPath), null, true),
    Annual = Source{[Item="tbl_Annual",Kind="Table"]}[Data],
    RemovedBlankRows = Table.SelectRows(Annual, each [Fiscal_Year] <> null),
    ChangedTypes = Table.TransformColumnTypes(RemovedBlankRows, {{"Fiscal_Year", Int64.Type}, {"Sales", type number}, {"Sales_Original_Reported", type number}, {"Gross_Profit", type number}, {"Operating_Profit", type number}, {"Profit_Before_Zakat_Tax", type number}, {"Net_Profit", type number}, {"Total_Assets", type number}, {"Non_Current_Assets", type number}, {"Current_Assets", type number}, {"Shareholders_Equity", type number}, {"Current_Liabilities", type number}, {"Long_Term_Liabilities", type number}, {"Operating_Cash_Flow", type number}, {"Dividends_Distributed", type number}}),
    AddedTotalLiabilities = Table.AddColumn(ChangedTypes, "Total_Liabilities", each [Current_Liabilities] + [Long_Term_Liabilities], type number),
    Sorted = Table.Sort(AddedTotalLiabilities, {{"Fiscal_Year", Order.Ascending}})
in
    Sorted
```

### Fact_Geography

```powerquery-m
let
    Source = Excel.Workbook(File.Contents(ExcelPath), null, true),
    Geo = Source{[Item="tbl_Geography",Kind="Table"]}[Data],
    RemovedBlankRows = Table.SelectRows(Geo, each [Fiscal_Year] <> null),
    ChangedTypes = Table.TransformColumnTypes(RemovedBlankRows, {{"Fiscal_Year", Int64.Type}, {"Region", type text}, {"Sales", type number}, {"Net_Profit", type number}}),
    CleanRegion = Table.TransformColumns(ChangedTypes, {{"Region", each Text.Trim(Text.Clean(_)), type text}})
in
    CleanRegion
```

### Dim_Year

```powerquery-m
let
    Source = Excel.Workbook(File.Contents(ExcelPath), null, true),
    Years = Source{[Item="tbl_Year",Kind="Table"]}[Data],
    ChangedTypes = Table.TransformColumnTypes(Years, {{"Fiscal_Year", Int64.Type}, {"Year_Label", type text}, {"Has_Income_Detail", type text}, {"Has_Geography", type text}})
in
    ChangedTypes
```

## Model

- `Fact_Annual[Fiscal_Year]` → `Dim_Year[Fiscal_Year]` (many-to-one, single direction)
- `Fact_Geography[Fiscal_Year]` → `Dim_Year[Fiscal_Year]` (many-to-one, single direction)
- `Dim_Year[Year_Label]` is sorted by `Dim_Year[Fiscal_Year]`; fact-table year keys are hidden.
- `Fact_Annual[Total_Liabilities]` is added in Power Query (current + long-term liabilities).
