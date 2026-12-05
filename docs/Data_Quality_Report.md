# Data Quality Report

Source file: `data/raw/Jarir_Financial_Data_Extracted.xlsx` (4 sheets, also provided as CSV). The originals are kept unchanged; all fixes are applied in `excel/Jarir_Financial_Analysis_Final.xlsx` (sheet `Data_Quality_Log`, corrected cells highlighted in yellow with a comment).

| # | Check | Finding | Action |
|---|---|---|---|
| 1 | Structure | 4 sheets open correctly; CSVs identical to sheets | – |
| 2 | Data types | Years integer, amounts numeric, no numbers stored as text | Types enforced again in Power Query |
| 3 | Duplicates | None | – |
| 4 | Missing growth (first year) | Expected – no prior year | Recalculated by formula |
| 5 | Missing PBT 2023 | `Net_Profit_Before_Zakat_and_Income_Tax` blank for 2023 | Filled with **1,002.2** from the 2024 Board Report |
| 6 | Column names | `Total_Profit` is gross profit; long, inconsistent names | Renamed to short, consistent names |
| 7 | **Balance-sheet identity** | 2022 total assets = 4,110 but components = 4,258 and equity + liabilities = 4,258. 2023 = 4,273 but components = 4,110. The two years were swapped | **Corrected: 2022 = 4,258, 2023 = 4,110** |
| 8 | **Sales mismatch between tables** | 2023: 10,385 vs 10,594.9; 2024: 10,619 vs 10,830.9 (about −2%). The 2025 report restated 2023–2024 sales; profit unchanged | Comparable (restated) basis used for trend, growth and margins; original kept as `Sales_Original_Reported` |
| 9 | Mixed-basis growth | Source shows 2025 sales growth of 4.93%, which compares the new basis with the old. Comparable growth is 7.0% | Growth recalculated |
| 10 | Geography totals | Regions sum to company totals on the original basis | Shares use the regional total |
| 11 | Stored margins | Match Net Profit ÷ Sales exactly | Recalculated anyway |
| 12 | Net profit across tables | Consistent | – |
| 13 | Operating cash flow | 2024 and 2025 confirmed in report text; 2021–2023 read from chart labels | Kept, flagged |
| 14 | Coverage | No cost lines, investing or financing cash flow | Costs derived from profit lines; cash-flow analysis limited to OCF and dividends |
| 15 | Unrealistic values | None | – |

**Added data:** dividends 2021–2025 (900 / 954 / 1,002 / 996 / 1,068) from the 2025 annual report. Cross-check: dividends ÷ net profit matches the payout % in the report (90.7%, 98.4%, 103%, 102.3%, 101.8%).
