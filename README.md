# Inventory Command Centre: Power BI dashboard

A three-page Power BI inventory dashboard with a navy sidebar, saved as a Power BI Project (PBIP with a PBIR report and a TMDL semantic model).

Open `Inventory_Dashboard.pbip` in Power BI Desktop. The model reads `Inventory_Management_Practice_Dataset.xlsx` from a local path (see `InventoryTable.tmdl`). Point it at your copy of the file, then refresh.

## Pages

| Overview | Stock Health | Product Performance |
|---|---|---|
| ![Overview](screenshots/1_overview.jpg) | ![Stock Health](screenshots/2_stock_health.jpg) | ![Product Performance](screenshots/3_product_performance.jpg) |

Every page has the same sidebar: page buttons, four synced dropdown slicers (Warehouse, Category, Supplier, Stock Status) and a stock-status colour key.

- **Overview:**
  - Hero card for inventory value at cost, plus cards for units on hand, SKUs to reorder, out-of-stock SKUs and inventory turnover.
  - Charts: value by category, stock-status mix, value vs potential sales by warehouse, stock-count trend, and the top 10 products by units sold.
- **Stock Health:**
  - Hero card for restock cost to reorder level, plus cards for SKUs to reorder, out of stock, units short and overstock value.
  - Charts: stock status by warehouse and reorder pressure by category.
  - A reorder watchlist table with colour-coded status cells.
- **Product Performance:**
  - Hero card for sales revenue, plus cards for sell-through, days of inventory, and fast- and slow-moving SKU counts.
  - Charts: top 10 products by stock value, the 10 slowest movers, gross margin % by category, and turnover vs stock value.
  - A category × warehouse matrix.

## Model

All measures live in the `Dax_House` measures table: 48 measures in 6 display folders, each with a format string.

1. **Stock Levels:** opening, received, sold, adjustments, closing, average inventory, quantity change %.
2. **Value & Margin:** inventory value, opening value, value change %, potential sales value and margin, sales revenue, COGS, gross profit, gross margin %.
3. **Stock Health:** SKU count, out-of-stock / low-stock / to-reorder / overstock / healthy SKUs, % to reorder, stock-out rate, units short of reorder level, restock cost, excess stock value.
4. **Turnover:** inventory turnover, sell-through %, period days, days of inventory, days of cover, slow-moving and fast-moving SKUs.
5. **Ranking:** product rank by units sold and by value, top seller, slowest mover.
6. **Labels:** report title and subtitle, KPI sub-lines, stock-status colour (used for conditional formatting).

Calculated columns on `InventoryTable`:
- **Count Date:** the Excel serial `Last Stock Count` as a date.
- **Stock Status:** Out of Stock (0); Low Stock (at or below reorder level); Overstock (above 3× reorder level); otherwise Healthy.

## Data caveats

- **Single snapshot:** the dataset is one stock snapshot with counts dated 1–12 Dec 2026, so there is no monthly history. The "trend" chart shows SKUs counted per count date. Change badges compare closing stock with opening stock, not with a previous period.
- **30-day period assumption:** days of inventory and days of cover assume the data covers 30 days, because the file has no period dates. Change the `[Period Days]` measure if the real period is different.
- **One row doesn't reconcile:** for one row, opening + received − sold + adjustment ≠ closing stock. Totals differ by 3 units (6,712 calculated vs 6,715 reported). Measures use the reported closing stock.
- **Status thresholds:** Overstock (> 3× reorder level), slow movers (< 25% sell-through) and fast movers (≥ 75%) are analysis choices, not values from the source data.
