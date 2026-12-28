# Supply Chain Analysis — Python (pandas & NumPy)

Cleaning and analysis of 985 purchase orders from 12 suppliers (Jan 2025 – Oct 2026): spend concentration, on-time delivery, freight cost and a supplier scorecard. Final project for the Python module of the Route Data Analysis diploma.

📓 **[Open the notebook](supply_chain_final_project.ipynb)** — all code, tables and charts, already run.

**Tools:** Python · pandas · NumPy · Matplotlib · Jupyter

## What I did

1. **Inspected** both files: 15 duplicated rows, mixed spellings (30 versions of 6 categories), and missing values.
2. **Cleaned** text and dates, and calculated the actual lead time of each order against its promised lead time.
3. **Filled 39 missing shipping costs** with the median freight *per unit* for the same category, region and transport mode. I tested three methods on known values; this one had the lowest median error (18% vs 35% and 45%).
4. **Corrected 3 prices** entered at about 10x their normal level, and **flagged 4 unrealistic quantities** without changing them.
5. **Merged** orders with the supplier master using a left join. An inner join would have dropped 8 orders from a supplier missing from the master file (SUP-13).
6. **Answered 8 business questions** and printed an executive summary report.

## Key findings

| # | Finding |
|---|---|
| 1 | Total spend is **$9.30M**, excluding cancelled orders. Seven of the 12 suppliers make up the top 80%. |
| 2 | **88.7%** of delivered orders arrived on time. SUP-11 and SUP-07 are consistently late, on about 27% of their orders. |
| 3 | Freight is 3.3% of merchandise value. All 13 orders where it passes 25% were shipped by air. |
| 4 | 61 orders worth **$562K** were cancelled. Tier C suppliers have the highest failure rate (14.6%). |
| 5 | December 2025 was the busiest month. Delays spiked in Feb 2025 and in Mar, Jun, Aug and Sep 2026; June is caused by a single order that was 53 days late. |
| 6 | If international freight rises 15% and domestic 6%, cost goes up by **$39.4K** on all orders, or about $5.0K on one quarter (Q3 2026 volumes). |
| 7 | SUP-05 ranks first and SUP-11 last in the supplier scorecard (40% on-time delivery, 30% price, 30% reliability). |

## Limitations

- **Contract discounts could not be checked.** The data has no discount or contract price column, so I analysed price differences instead.
- The 4 flagged quantities are worth $374K (4% of spend). Without them the same seven suppliers stay on top, but SUP-05's share drops from 14.2% to 11.9%.
- The scorecard depends on the weights. SUP-05 stays first in all four weightings I tested, but SUP-11 is last in only three of them.

## How to run

```
pip install pandas numpy matplotlib openpyxl jupyter
jupyter notebook supply_chain_final_project.ipynb
```

Keep `supply_chain_orders.csv` and `supplier_master.csv` in the same folder as the notebook, then choose **Run All**. It creates `cleaned_supply_chain_master.csv`.
