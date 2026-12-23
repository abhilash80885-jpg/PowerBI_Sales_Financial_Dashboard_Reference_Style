# Sales & Financial Performance Dashboard — Power BI

## Project objective
Create an interactive stakeholder dashboard to monitor revenue, profit, margin, order volume, customer reach, product mix and sales growth.

## Dataset and provenance
The included `data/Sales_Financial_Practice_Data.csv` and `.xlsx` are **synthetic educational practice data generated for this project** (9,994 order-line records, 2014–2017). They are shaped like a retail Superstore dataset but are **not** the original Kaggle file. This avoids misrepresenting generated data as downloaded source data.

To satisfy a strict Kaggle-source requirement, download the original Sample Superstore CSV from:
https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
Then replace the practice CSV while keeping the column names listed below. The DAX measures and model design are intended for the standard Sample Superstore schema.

A public project describing this Kaggle dataset's 9,994-row, 21-column structure is available here:
https://github.com/MohdAmaan-dataAnalytics/Superstore-Sales

## Included files
- `data/`: CSV and Excel practice data
- `powerbi/DAX_Measures.txt`: ready-to-create DAX measures
- `powerbi/Date_Table_DAX.txt`: calendar table formula
- `powerbi/Power_Query_M_Code.txt`: Power Query transformation example
- `powerbi/Executive_Navy_Teal_Theme.json`: importable report theme
- `documentation/Build_Guide.md`: report page-by-page instructions
- `presentation/`: PPT summary and dashboard preview image

## Quick start in Power BI Desktop
1. Open Power BI Desktop.
2. Home → Get data → Text/CSV → select `data/Sales_Financial_Practice_Data.csv`.
3. Select Transform Data; inspect data types and blanks. Apply the M transformations if desired (update the file path in the M code).
4. Rename the query to `Orders`.
5. Create the Date table using `Date_Table_DAX.txt`; mark it as the Date table.
6. Create relationship `Date[Date]` (one) to `Orders[Order Date]` (many), single direction.
7. Create measures from `DAX_Measures.txt`.
8. View → Themes → Browse for themes → import the JSON theme.
9. Build the three report pages using the Build Guide.
10. Save as `Sales_Financial_Performance_Dashboard.pbix`.

## Dashboard KPI snapshot (included practice data)
- Total Sales: $2,938,518
- Total Profit: $272,379
- Profit Margin: 9.3%
- Orders: 8,758
- Customers: 792
- Average Order Value: $336

These are practice-data values, not company results. Refresh/recalculate after substituting the Kaggle source.

## Important limitation
A `.pbix` file is a native Power BI Desktop artifact and must be created/saved in Power BI Desktop. This package contains the complete data, model formulas, theme, build specification and PPT summary, but does not falsely label a non-PBIX file as a PBIX.


## Reference-inspired design update
The dashboard preview and build guide now follow the uploaded dark executive layout: left KPI rail, top navigation and slicers, revenue trend and composition, regional profitability scatter, top market table, and bottom monthly summary. See `presentation/Dark_Executive_Dashboard_Preview.png` and `documentation/Build_Guide.md`.
