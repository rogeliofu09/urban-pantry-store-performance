# Urban Pantry: Fix the Stores First, or Expand?

**Python · pandas · Matplotlib · Business Analysis**

**Urban Pantry**, a grocery chain with eight stores in Ireland, reported **+24.6% sales growth** and the CEO was ready to open more stores. I analysed two years of weekly store data to check whether that growth was real demand, or just more stores.

> *Synthetic dataset supplied for the Fundamentals in Data Analytics module (Higher Diploma in Data Analytics, City College Dublin). The raw data is not included in this repository.*

---

## Recommendation

**Fix first, expand later.** Invest first in three struggling stores (U04 Galway West, U05 Limerick South, U06 Waterford East) with a 90-day recovery plan. Release expansion money only after they meet clear recovery conditions.

## Key findings

**1. The headline growth comes from new stores.** Of the €1.10m increase in net sales, **96% came from the two stores opened in 2025**. The six established stores grew only **+1.0%**, and their gross profit **fell 1.5%**.

![Where the growth came from](figures/chart2_growth_bridge.png)

**2. The established stores have split in two.**

| 2025 vs 2024 | Healthy (U01–U03) | Struggling (U04–U06) |
|---|---|---|
| Net sales | +10.1% | **−12.1%** |
| Gross profit | +12.3% | **−21.2%** |
| Transactions | +3.2% | **−17.7%** |
| Discount rate (2025) | 4.3% | **10.5%** |
| Stockout hours per week (2025) | 2.2 | **8.9** |

In the struggling stores every measure moved the wrong way at once: discounts tripled, stockouts nearly quadrupled, complaints rose from 5.9 to 17.2 per 1,000 transactions and ratings fell from 4.43 to 3.91. **The discounts did not bring customers back.**

![Healthy vs struggling stores](figures/chart1_trend.png)

**3. The new stores are healthy.** About 40% gross margin with sound operating levels, so the format works when operations are sound.

## What I did

- **Data quality:** joined the weekly operations file (689 rows) with the store file, checked for missing values, duplicates and data before opening dates, and verified that the two accounting rules in the data dictionary held in every row.
- **Handled an outlier on purpose:** a 4-day closure at U05 was kept in totals (the sales were truly lost) but excluded from weekly averages and correlations.
- **Fair comparisons:** like-for-like growth (stores open in both years), ratios instead of totals (discount rate, waste %, complaints per 1,000 transactions, response-weighted ratings) and the new stores measured over their actual trading weeks.
- **Clear limits:** gross profit excludes wages and rent, and the data shows what happened together, not why.

## Repository structure

```
notebooks/urban_pantry_analysis.ipynb   full analysis with outputs
figures/                                 charts used in the executive report
```

---
**Author:** Rogelio Fuentes · [GitHub](https://github.com/rogeliofu09) · [Tableau Public](https://public.tableau.com/app/profile/rogelio.alberto.fuentes.zelaya)
