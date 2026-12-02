# Inventory Reorder Tracker (Excel)

## Objective
A stock tracker that calculates current stock and flags items that need reordering.

## Data
Sample data created by me: 10 items and a stock log of IN and OUT entries.

## Method
- SUMIFS to total IN and OUT quantities per SKU
- Reorder point = daily use x lead time + safety stock
- IF formula to flag "Reorder" or "OK"
- Conditional formatting (red/green status)
- Summary sheet with KPIs and a clustered column chart

## Result
1 of 10 items fell below the reorder point.

## Tools
Microsoft Excel

## Screenshots
![Summary](screenshot.png)
![Items](items.png)
