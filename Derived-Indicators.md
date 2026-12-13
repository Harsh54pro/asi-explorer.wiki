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

## Built-in ratios

The query builder offers these ratios for factory-level data. Each is estimated as Σ multiplier × numerator ÷ Σ multiplier × denominator, over the factories that report both parts.

| Ratio | Numerator | Denominator |
|---|---|---|
| GVA per worker | gva | workers |
| GVA per person engaged | gva | persons_engaged |
| Output per worker | total_output | workers |
| Fixed capital per worker | fixed_capital | workers |
| Fixed capital to output ratio | fixed_capital | total_output |
| GVA to output (%) | gva | total_output |
| Wage share of GVA (%) | wages_salaries | gva |
| Compensation share of GVA (%) | wages_salaries + bonus + pf_contribution + welfare_expense | gva |
| Profit share of GVA (%) | profit (below) | gva |
| Profit to invested capital (%) | profit | invested_capital |
| Average wage per person engaged | wages_salaries | persons_engaged |
| Imported share of inputs (%) | imported_inputs | domestic_inputs + imported_inputs |
| Female share of direct workers (%) | female_workers | workers − contract_workers |
| Contract workers share (%) | contract_workers | workers |
| Persons engaged per factory | persons_engaged | number of factories |

**Profit** = GVA − depreciation − compensation (wages, bonus, PF, welfare) − interest paid − rent paid (buildings, land, plant and machinery). This follows the ASI definition in spirit but is approximate.

Missing bonus, PF, welfare, imported inputs, female and contract workers are treated as 0, because the schedule leaves them blank when there are none. With constant prices chosen, money values are deflated before the ratio is taken, so ratios of two money values barely change while per-worker values become real.
