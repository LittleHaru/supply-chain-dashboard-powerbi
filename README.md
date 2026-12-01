# Supply Chain KPI Dashboard (Power BI)

A three-page Power BI report that answers one question for a supply chain manager:
**which suppliers, carriers and routes cost us the most, and where are quality or stock at risk?**

![Overview page](images/01-overview.png)

**Tools:** Power BI Desktop · Power Query · DAX · Star-schema data modelling

---

## Key findings

<!-- Check every number here against your own report before publishing. -->

- **Supplier 4 is the highest quality risk.** Every inspected SKU failed (100% fail rate), and its average manufacturing cost (62.71) is about 33% above the overall average (47.27).
- **Supplier 1 is the strongest supplier.** It has the lowest average defect rate (1.80%) and the shortest average lead time (14.8 days).
- **14 of 100 SKUs are below 10 units of stock**, and SKU68 is out of stock. SKU68 also failed inspection and has one of the highest manufacturing costs, so reorder vs. replace should be reviewed.
- **Skincare drives the business**, with 41.8% of total revenue (241.6K of 577.6K).

<!-- Add a shipping finding from your Page 2 matrix, e.g. which carrier + mode is fastest or cheapest. -->

---

## Business questions (user stories)

| As a... | I want... | So that I can... |
| --- | --- | --- |
| Supply chain manager | to compare carriers and transport modes on shipping time and cost | choose the default for each route |
| Sourcing lead | defect rate, inspection results and lead time by supplier | decide which suppliers to review |
| Inventory planner | to see SKUs with low stock against their sales | reorder before they run out |
| Category manager | revenue by product type | see which category drives the business |

---

## Report pages

| Page | Answers | Main visuals |
| --- | --- | --- |
| 1. Overview | How is the business doing overall? | KPI cards, revenue by product type, slicers |
| 2. Shipping & logistics | Which carrier and mode is fastest and cheapest? | Carrier × mode matrix with conditional formatting, time vs cost scatter, cost by route |
| 3. Suppliers & stock | Which suppliers and SKUs need attention? | Supplier scorecard, low-stock table |
| SKU detail (drill-through) | What is going on with one product? | Right-click any SKU → Drill through |

![Shipping page](images/02-shipping.png)
![Suppliers page](images/03-suppliers.png)
![SKU drill-through](images/04-sku-detail.png)

---

## KPI definitions

| KPI | Definition | Better when |
| --- | --- | --- |
| Total revenue | Sum of Revenue generated | Higher |
| Units sold | Sum of Number of products sold | Higher |
| Avg shipping time (days) | Average of Shipping times | Lower |
| Avg shipping cost | Average of Shipping costs | Lower |
| Total logistics cost | Sum of Costs | Lower |
| Avg defect rate (%) | Average of Defect rates | Lower |
| Inspection fail rate (%) | Fail ÷ (Pass + Fail); Pending excluded | Lower |
| Low-stock SKUs | SKUs with stock below 10 units | Lower |

---

## Data model

Star schema: one fact table (`fact_SKUSupply`, one row per SKU) and six dimension tables, with one-to-many, single-direction relationships.

![Data model](images/05-model.png)

| Table | Rows | Contents |
| --- | --- | --- |
| fact_SKUSupply | 100 | Revenue, units, costs, stock, shipping time, defect rate + keys |
| dim_Product | 100 | SKU, product type, customer demographics, inspection result |
| dim_Supplier | 5 | Supplier name |
| dim_Location | 5 | Location (city) |
| dim_Carrier | 3 | Shipping carrier |
| dim_TransportMode | 4 | Transport mode |
| dim_Route | 3 | Route |

Location is its own dimension because each supplier appears in several cities.

---

## Dataset and data-quality notes

Public synthetic supply chain dataset for a beauty-products business: 100 SKUs, 24 columns, no missing values, no duplicate SKUs.

| Issue found | How I handled it |
| --- | --- |
| Revenue generated ≠ Price × Units sold (totals differ about 4×) | Used the Revenue column as given and documented it |
| Two similar columns: "Lead times" and "Lead time" | Assumed "Lead time" = supplier lead time; noted in report tooltips |
| "Shipping costs" (1–10) vs "Costs" (104–997) | Treated Costs as total logistics cost per SKU (assumption) |
| Defect rates already in percent (0.02–4.94) | Divided by 100 in DAX so it formats correctly as % |
| 41 SKUs have inspection result "Pending" | Excluded from fail rate (61.0%); including them as not-failed would give 36% |
| No date column | No trend or time-intelligence analysis possible (see below) |

---

## Validation

Every KPI card was reconciled to totals calculated directly from the CSV (e.g. revenue 577,604.82; units 46,099; 14 low-stock SKUs). Filtered views were checked per supplier against an Excel PivotTable.

---

## What I would add with more data

- **Order dates** → monthly trends, year-to-date and year-over-year comparisons, and a proper date table
- **Promised vs actual delivery dates** → on-time delivery %
- **Stock snapshots over time** → inventory turnover and days of cover
- **Scheduled refresh** in Power BI Service, with Power Automate alerts for low stock

---

## How to open

1. Download `supply-chain-dashboard.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows)
3. If prompted, point the data source to `data/supply_chain_data.csv`

## Repository structure

```
├── README.md
├── supply-chain-dashboard.pbix
├── data/
│   └── supply_chain_data.csv
└── images/
    ├── 01-overview.png
    ├── 02-shipping.png
    ├── 03-suppliers.png
    ├── 04-sku-detail.png
    └── 05-model.png
```

---

**Author:** Brandon How Jun Kai · Bachelor of Computer Science (Hons) in AI, Taylor's University
<!-- Add your LinkedIn and email here -->
