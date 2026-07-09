# SCT_DA_1 — Excel Sales Dashboard

## Task Objective
Analyze the provided sales dataset and create an Excel dashboard with PivotTables, charts, and conditional formatting.

## Dataset
- Records: 9,800
- Columns: 18
- Source: `data/train.csv`

## Dashboard KPIs
- Total Sales: $2,261,536.78
- Unique Orders: 4,922
- Average Sales: $230.77

## Workbook Sheets
- `Dashboard` — KPI cards and four charts
- `Raw Data` — source dataset
- `Chart Data` — summarized chart-support data with conditional formatting
- `Pivot_Category` — native spreadsheet pivot table: Sales by Category
- `Pivot_Region` — native spreadsheet pivot table: Sales by Region
- `Pivot_SubCategory` — native spreadsheet pivot table: Sales by Sub-Category
- `Pivot_Month` — native spreadsheet pivot table: Sales by Order Date

## Dataset Limitation
The supplied dataset does not contain a `Profit` field. Profit by Category was not fabricated. The dashboard uses valid sales metrics available in the provided data.

## Tool
Excel-compatible `.xlsx` workbook.
