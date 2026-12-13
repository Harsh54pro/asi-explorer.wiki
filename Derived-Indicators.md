# Derived Indicators

The `factory` table carries indicators assembled from the line-item blocks. They follow ASI concepts in **simplified form**. They are close to, but not guaranteed identical to, MoSPI's published definitions. All money values are in rupees, as reported.

## Employment (block E)

| Column | Definition |
|---|---|
| `persons_engaged` | Average persons worked in category 10 (total persons engaged). If category 10 is missing: sum of categories 6, 7, 8, 9. |
| `workers` | Category 6: total workers, direct plus through contractors |
| `female_workers` | Category 2: female workers employed directly |
| `contract_workers` | Category 5: workers employed through contractors |
| `wages_salaries` | Wages and salaries of categories 6 + 7 + 8 (workers, supervisory staff, other employees) |

## Capital (blocks C and D)

| Column | Definition |
|---|---|
| `fixed_capital` | Net closing value of total fixed assets (C, asset type 10) |
| `depreciation` | Depreciation during the year on total fixed assets (C, asset type 10) |
| `physical_working_capital` | Closing total inventory (D, item 7) |
| `net_working_capital` | Closing working capital = current assets − current liabilities (D, item 16) |
| `outstanding_loans` | Closing outstanding loans, excluding short term (D, item 17) |
| `invested_capital` | `fixed_capital` + `physical_working_capital` |

## Output, input and value added

| Column | Definition |
|---|---|
| `products_ex_factory` | Ex-factory value of total products (J, line 12) |
| `domestic_inputs` | Purchase value of total indigenous inputs consumed (H, line 23) |
| `imported_inputs` | Purchase value of total imported inputs consumed (I, line 7) |
| `total_output` | `products_ex_factory` + G: receipts for manufacturing and non-manufacturing services + electricity sold + own construction + net balance of goods resold + rent received for plant and machinery + change in semi-finished stock + production subsidies |
| `total_input` | `domestic_inputs` + `imported_inputs` + F: work done by others + repairs (buildings and other fixed assets) + operating expenses + F item 5 + insurance + rent for plant and machinery + R&D expenses |
| `gva` | `total_output` − `total_input` (gross value added, approximate) |

Missing components are treated as zero when they are added up.

## Building ratios correctly

Ratios such as GVA per worker must be calculated from **weighted totals**:

```
GVA per worker = Σ (multiplier × gva) / Σ (multiplier × workers)
```

Do **not** average each factory's own ratio. Large and small factories would then count equally, and factories with zero workers would break the calculation.

Example in the [[SQL Console]]:

```sql
SELECT division_code,
       SUM(multiplier * gva) / NULLIF(SUM(multiplier * persons_engaged), 0) AS gva_per_person
FROM factory
WHERE year_id = 2024 AND status_code = 1
GROUP BY division_code
ORDER BY gva_per_person DESC;
```

Built-in ratio measures are on the [roadmap](https://github.com/Harsh54pro/asi-explorer/blob/main/ROADMAP.md).
