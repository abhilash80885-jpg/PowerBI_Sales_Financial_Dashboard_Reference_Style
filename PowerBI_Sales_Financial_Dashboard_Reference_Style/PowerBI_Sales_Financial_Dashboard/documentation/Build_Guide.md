# Dark Executive Dashboard — Power BI Build Guide

This guide recreates the supplied reference layout using the included Superstore-style practice dataset. The screenshot is used as a visual/layout reference; field names are adapted to the included data.

## Theme and canvas
- Canvas: 16:9 (1280 × 720 or 1600 × 900).
- Background: deep navy `#0C1729`.
- Visual panels: slate navy `#22334F`.
- Primary accent: bright blue `#389DF5`.
- Secondary accent: teal `#18BEA4`.
- Text: off-white `#EFF5FC`; secondary text `#A4B5CB`.
- Import `powerbi/Executive_Navy_Teal_Theme.json` as a starting theme, then set page and visual backgrounds to the dark palette above.

## Page 1 — Executive Overview (match the reference)
### Header (top 14%)
- Left: simple logo/brand mark and report title “Executive Overview”.
- Subtitle: “Strategic Business Insights”.
- Navigation buttons: “Executive Overview” and “Transaction Performance”.
- Slicers on the right: Region, Store Name (use City or Customer Name as the available proxy), and Year.

### Left KPI rail (about 17% width)
Use five stacked card visuals:
1. Total Sales
2. Gross Profit (use Total Profit measure)
3. Gross Margin (use Profit Margin %)
4. Total Customers
5. Revenue per Customer

### Main top row
- Revenue Trend Analysis: clustered column chart for Total Sales by Month/Year Month and line for Total Profit.
- Revenue Composition: use a decomposition tree with Total Sales as Analyze and Country → Region → Category as Explain by. Since this practice dataset only contains United States, Country will have one value; use Region → Category → Segment if a more useful split is desired.

### Main middle row
- Regional Profitability Matrix: scatter chart with Total Sales on X, Total Profit on Y, Region as Details, Category as Legend, bubble size Total Orders.
- Top Market Performance: table by City with Total Customers, Total Orders and Total Sales. Apply data bars to the revenue column; sort descending and apply Top N = 7 or 10.

### Bottom executive strip
- Cards for Total Sales, Total Orders and Total Profit. Optional previous-month comparison measures may be added (see DAX file).

## Page 2 — Transaction Performance
- Header and navigation consistent with Page 1.
- KPI cards: Total Orders, Total Quantity, Average Order Value, Average Discount %.
- Line/column chart: monthly order count and sales.
- Bar chart: sales by Ship Mode.
- Matrix: Region × Category with Sales, Profit, Margin.
- Detail table: Order ID, Order Date, Customer Name, City, Category, Sales, Profit.
- Slicers: Year, Region, Segment, Category, Ship Mode.

## Page 3 — Profitability & Product Analysis (optional but recommended)
- Profit by Sub-Category (bar, ascending).
- Sales vs Profit scatter by Product Name / Category.
- Discount vs Profit chart.
- Region × Category matrix with conditional formatting.

## DAX mapping
Use `Total Profit` for the screenshot's “Gross Profit”; `Profit Margin %` for “Gross Margin”; and create:
`Revenue per Customer = DIVIDE([Total Sales], [Total Customers], 0)`.
For a single practice dataset, do not fabricate Store Name. Use City or Customer Name as a slicer and label it accurately.

## Interaction setup
- Slicers filter all visuals on the page.
- Add page navigation buttons for Executive Overview and Transaction Performance.
- Add a “Reset filters” bookmark button.
- Enable drill-through from City / Category to detail pages if needed.
- Set tooltips to show Sales, Profit, Margin and Orders.

## Important data note
The included data is synthetic practice data with a Superstore-like structure. The supplied reference image shows store-oriented fields and values that are not present in this dataset. Do not claim the included data contains store names or the same figures. If your course requires the exact source shown in the screenshot, replace the CSV with that source and map its real field names.
