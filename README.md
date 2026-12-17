# QuickSupplies CEE – Sales Performance Analysis

A business analytics project in **Microsoft Excel**: we analysed one year of sales data (731 contracts, €30.1M revenue) for a B2B office-supplies distributor in Central and Eastern Europe, found the problems behind its weak results and wrote a management report with recommendations.

Team project for the **Modeling Toolbox** course at Collegium da Vinci University, Poznań (December 2026).
Team: Zeynep Su Mızrak, Ali Kantarcı, Firat Süer.

## Files

| File | What it is |
|---|---|
| `QuickSupplies_Analysis.xlsx` | The full analysis: cleaned ERP data, calculated columns, one sheet per task, charts and a KPI scorecard |
| `QuickSupplies_Management_Report.pdf` | 15-slide management report presented to the class |

## What we did

1. **Data cleaning and validation** – merged duplicate customer names (18 → 17 customers), added the missing travel cost (km × fuel use × fuel price), flagged a tiny product category and checked the year-end cut-off.
2. **Margin analysis** – showed why the average of row margins is misleading and used a revenue-weighted margin instead: one salesperson's margin drops from 18.6% to 14.5%.
3. **Descriptive statistics** – contract size distribution (mean €41,149, median €25,000): 20% of contracts are under €5,000 but bring only 1.3% of revenue while using 20% of the kilometres driven.
4. **Customer analysis** – Pareto view of all customers: the largest customer is 35.5% of revenue, the top two are 49.9%.
5. **Product mix per salesperson** – radar chart of revenue by product line; the biggest line has the lowest margin (13.5%).
6. **Target and bonus analysis** – only 4 of 16 quarters reached the €2.5M bonus target, and under the proposed €3.5M target none would have.

## Key recommendations

- Pay bonuses on **gross profit, not revenue**, with a margin floor and a team component
- Give every key customer **one account owner** and split the rest by region to cut travel
- Set a **minimum order value** for field visits and move small orders to a **B2B web shop**
- Track 8 KPIs: gross profit per salesperson, gross margin %, revenue per km, average contract size, loss-making contracts, top customer share, target attainment and new customers

## Skills used

Excel (SUMIFS/COUNTIFS models, pivot tables, calculated fields, Pareto, radar and target charts), data cleaning, descriptive statistics, KPI design, business reporting and presentation.
