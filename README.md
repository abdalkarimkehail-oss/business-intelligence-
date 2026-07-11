# Sales & Logistics BI Dashboard

## Overview

A Power BI dashboard built for a Business Intelligence course assignment (Team 10). It analyzes company sales performance and logistics/freight operations using a star-schema data model, with interactive pages for sales trends, geographical distribution, and order fulfillment by city.

## Report Pages

**Sales Performance Analysis**
- Sales trend line chart
- KPI summary card
- Geographical Sales View (map)
- Current Month Sales vs Previous Months Average (gauge)
- Category / product / date slicers

**Logistics and Operational Analysis**
- Count of Orders by City (donut chart)
- Combo chart (line + clustered column) for freight/logistics trends
- Slicers for filtering by dimension

## Data Model

```
                        ┌───────────────┐
                        │   DimDate     │
                        └───────┬───────┘
                                │
    ┌───────────────┐   ┌──────┴──────┐   ┌────────────────┐
    │  DimLocation  ├───┤  FactSales  ├───┤   DimProduct    │
    └───────────────┘   └──────┬──────┘   └────────┬────────┘
                                │                    │
                       ┌────────┴────────┐  ┌────────┴────────┐
                       │ FactParcelFreight│  │  DimSubcategory │
                       └─────────────────┘  └────────┬────────┘
                                                       │
                                              ┌────────┴────────┐
                                              │   DimCategory   │
                                              └─────────────────┘
```

Star schema with two fact tables (`FactSales`, `FactParcelFreight`) and five dimension tables (`DimDate`, `DimLocation`, `DimProduct`, `DimSubcategory`, `DimCategory`).

## Tech Stack

| Layer | Technology |
|---|---|
| Tool | Power BI Desktop |
| Modeling | Star schema, DAX measures |
| Visuals | Line chart, map, gauge, donut chart, combo chart, slicers, KPI cards |

## Getting Started

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (Windows).
2. Open `BI-HW-2025-2-Team-10.pbix`.
3. Use the page tabs at the bottom to switch between **Sales Performance Analysis** and **Logistics and Operational Analysis**.

## Project Structure

```
BI-HW-2025-2-Team-10.pbix   Power BI report (data model + report pages)
```

## Author

Abdalkarim Kehail
