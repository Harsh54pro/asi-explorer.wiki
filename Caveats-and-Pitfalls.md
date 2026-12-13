# Caveats and Pitfalls

Read this before you analyse or publish anything from the data.

## 1. `dsl` does not follow a factory across years ⚠️

A factory-year is identified by `(year_id, dsl)`. `dsl` is a serial number assigned **within** one survey year. The same `dsl` in 2023 and 2024 is generally **a different factory**.

✅ Cross-sections, and trends in aggregates (state, industry, all-India)
❌ Factory-level panels: growth of a firm, entry and exit, survival

## 2. Use the weights

Unweighted sums describe only the sample. See [[Weights and Estimation]].

## 3. Restrict to operational units

For production, employment and value added, filter `status_code = 1` (Open). Closed or non-responding units have mostly empty values.

## 4. Do not add subtotal rows to their components

Blocks C, D, E, H, I and J contain subtotal and total rows:

| Block | Totals |
|---|---|
| C Fixed assets | 8 (sub-total), 10 (total) |
| D Working capital | 4, 7, 11, 15, 16 |
| E Employment | 4, 6, 10 |
| H Domestic inputs | 12, 22, 23 |
| I Imported inputs | 7 |
| J Products | 12 |

Summing all rows of a block double counts. Pick one category, or group by category. The builder warns you when this would happen.

## 5. Quantities have different units

`quantity`, `qty_manufactured` and `qty_sold` are in each item's own unit (tonnes, kg, numbers, litres…). Add them up only within a single item code.

## 6. Values are nominal

All money is in current rupees. Growth between 2015-16 and 2023-24 includes inflation. Deflate with a price index (WPI or a GVA deflator) before comparing real growth. A built-in deflator option is on the [roadmap](https://github.com/Harsh54pro/asi-explorer/blob/main/ROADMAP.md).

## 7. Missing is not zero

Empty values mean "not reported" or "not collected that year":

* `formal_training` is collected from 2020-21 only.
* `inward_transport_cost` and `outward_transport_cost` are collected from 2019-20 only.
* B, F and G are missing for some factories, mostly non-operating ones.

## 8. Employee categories were recoded

The 2023-24 schedule inserted a "children/adolescents" row at position 3 and shifted the others down. Earlier years were mapped to the 2023-24 codes, so `emp_cat_code` means the same thing in every year. `emp_cat_raw` keeps the original code. Category 3 is empty before 2023-24.

## 9. GVA is approximate

`total_output`, `total_input` and `gva` follow ASI concepts in simplified form. See [[Derived Indicators]].

## 10. Check F item 5

`raw_material_expenses` (block F, item 5) sits in the slot the ASI schedule calls "non-operating expenses". Verify it against the schedule before using it on its own. It is included in `total_input`.

## 11. Small cells

Estimates for small groups (few sampled factories) are unreliable. Check `sample_rows` in aggregate output.
