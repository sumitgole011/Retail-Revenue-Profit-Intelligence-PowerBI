# KPI reconciliation and artifact audit

Verified 2026-12-23 by running the generator and validator in isolation
(copies in a clean directory, no network), twice. Both runs produced a
byte-identical `sumit_retail_sales.csv`
(SHA-256 `93eb29803661f860ae9ceae8ca17c8389ab1a46c1338fa964f5a4554d7dc2c96`,
1,200 data rows + header, Python 3.12.3). The generated CSV is a local build
artifact and is intentionally not committed (see `.gitignore`).

## Validator output (source of truth)

```text
PASS: 1,200 records; schema, unique orders and row arithmetic verified
Net sales: INR 15,099,553.95
Profit: INR 3,819,871.35
Cost: INR 11,279,682.60
Units sold: 4,790
Orders: 1,200
Distinct customers: 360
Profit margin: 25.30%
Average order value: INR 12,582.96
```

Order dates in the generated data span 2024-01-01 to 2025-12-29.

## Static PDF vs generated CSV — reconciles (rounded)

`Sumit_Gole_Retail_Intelligence_Dashboard.pdf` is a static two-page reference.
Its printed KPI cards match the validator output at the PDF's rounding:

| KPI | Validator (exact) | PDF (printed) | Match |
|---|---:|---:|---|
| Total sales | INR 15,099,553.95 | INR 1.51Cr | Yes, rounded |
| Total profit | INR 3,819,871.35 | INR 38.20L | Yes, rounded |
| Units sold | 4,790 | 4,790 | Exact |
| Profit margin | 25.30% | 25.3% | Yes, rounded |
| Orders | 1,200 | 1,200 | Exact |
| Customers | 360 | 360 | Exact |
| Average order value | INR 12,582.96 | INR 0.13L | Yes, rounded |
| Total cost | INR 11,279,682.60 | INR 1.13Cr | Yes, rounded |

Labelled chart values also reconcile with aggregates computed from the CSV:

- **Profit contribution by category:** Electronics 37.2%, Home 22.9%,
  Fashion 22.0%, Fitness 17.9% (CSV: 37.2 / 22.9 / 22.0 / 17.9).
- **Channel revenue mix:** Online 34%, Marketplace 33%, Retail 32%
  (CSV: 34.4 / 33.5 / 32.1).
- **Top products by sales:** Smartwatch, Keyboard, Speaker, Headphones,
  Coffee Maker (CSV: INR 16.01L, 14.29L, 13.57L, 13.23L, 10.40L).
- **Regional sales order:** West (39.93L) > North (38.12L) > East (37.23L) >
  South (35.72L), as charted.
- **Category profit margin order:** Fashion 26.01% > Home 25.85% >
  Electronics 24.92% > Fitness 24.58%, as charted.
- **Monthly sales trend:** 24 months (2024-01 to 2025-12); highest month
  2024-03 at INR 8.90L, matching the tallest bar.

Unlabelled chart geometry (exact bar heights / slice angles beyond the printed
labels) was not independently measured. Reconciliation of the PDF does **not**
make it a Power BI export: it remains a static design reference whose numbers
happen to be derived from this synthetic dataset.

## Legacy PBIX vs synthetic dataset — does not match

`Sumit_Gole_Retail_Store_Analysis.pbix` was inspected read-only (its
`Report/Layout`, `DiagramLayout` and `Metadata` parts). It is a different
report on a different dataset:

| Aspect | Legacy PBIX in repo | Synthetic project (CSV/PDF) |
|---|---|---|
| Tables | Single table `Sheet1` | `RetailSales` + planned `Calendar` |
| Fields | Beverage Brand, Retailer, City, State, Region, Invoice Date, Total Sales, Units Sold, Operating Profit, Operating Margin | OrderID, OrderDate, CustomerID, Region, Category, Product, Quantity, UnitPrice, DiscountRate, NetSales, Cost, Profit, Channel |
| Example values | Coca-Cola, Diet Coke, Sprite, Fanta, Dasani Water, Powerade; California, Florida, Georgia, Hawaii, New York, Texas, Washington | Electronics/Home/Fashion/Fitness products; North/South/East/West; Online/Retail/Marketplace |
| Pages | "Sumit Gole \| Retail Overview" (15 visuals), "Sumit Gole \| Category Insights" | Executive Overview / Profitability Deep Dive (planned) |
| Theme | Built-in base theme `CY22SU11` + a gradient JPG background | `theme.json` "Midnight Teal" (not applied to the PBIX) |
| Provenance metadata | Created from cloud, release 2022.12 | Generator/validator in this repo |

So the PBIX cannot reproduce the PDF or the CSV KPIs, and the proposed DAX in
`DAX_measures.txt` is not implemented in it. It is kept only as a
legacy/reference artifact. A matching interactive PBIX still needs to be built
in Power BI Desktop from the generated CSV, following `BUILD_GUIDE.md`, then
reopened, refreshed, KPI-checked against the validator output above, and only
then exported to replace the static PDF.

## What is and is not claimed

- Claimed and verified: deterministic synthetic data generation, schema /
  arithmetic validation, the exact KPIs above, and rounded reconciliation of
  the static PDF's printed values.
- Not claimed: a working interactive Power BI report for this dataset,
  verified DAX in any PBIX, real retail business results (data is synthetic).
