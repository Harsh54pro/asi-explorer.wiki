# Datasets and Survey Blocks

The ASI return (schedule) is divided into blocks A to J. The explorer exposes them as seven datasets. In the SQL console each dataset is a table with the name shown in `code`.

## Overview

| Block | Content | Table | Grain | Rows (9 years) |
|---|---|---|---|---|
| A | Identification: state, industry, sector, status, multiplier, working days, labour benefits | `factory` | factory-year | 607,772 |
| B | Particulars: organisation type, ISO, year of initial production, R&D, training | `factory` | factory-year | 605,372 reported |
| F | Other expenses | `factory` | factory-year | 505,173 reported |
| G | Other output and receipts | `factory` | factory-year | 459,234 reported |
| C | Fixed assets | `fixed_assets` | factory × asset type | 4,886,812 |
| D | Working capital and loans | `working_capital` | factory × item | 8,435,565 |
| E | Employment and labour cost | `employment` | factory × employee category | 4,527,925 |
| H | Indigenous (domestic) inputs | `domestic_inputs` | factory × input line | 5,222,932 |
| I | Imported inputs | `imported_inputs` | factory × input line | 280,911 |
| J | Products and by-products | `products` | factory × product line | 1,231,591 |

Blocks A, B, F and G each have one row per factory, so they are merged into the single `factory` table. Where a factory has no B, F or G record (mostly non-operating units), those columns are empty. `factory` also carries the [[Derived Indicators]] calculated from blocks C, D, E, H, I and J.

## Keys

Every table has `year_id` and `dsl`.

* **`year_id`**: survey year as the ending calendar year (2016 = 2015-16, …, 2024 = 2023-24).
* **`dsl`**: serial number of the factory within that survey year.
* **`(year_id, dsl)` identifies one factory-year.** Join line-item tables to `factory` on both columns.

⚠️ `dsl` is **not** the same factory across years. See [[Caveats and Pitfalls]].

## Code lists

| Column | Values |
|---|---|
| `state_code` | 1–37 (37 = Ladakh) |
| `sector_code` | 1 Rural, 2 Urban |
| `scheme_code` | 1 Census, 2 Sample |
| `status_code` | 1 Open; 2–8 closed, non-operating or non-response categories |
| `org_type_code` | 1 Proprietorship … 9 Others (HUF, trusts, KVIC…) |
| `section_code` … `nic5_code` | NIC-2008 hierarchy |
| `iso_certified`, `foreign_share_capital` | 1 yes, 2 no |

The full lists are in the **Data dictionary** tab of the explorer.

## Line items in blocks C, D, E, H, I, J

### C: Fixed assets (`asset_type_code`)
1 Land · 2 Building · 3 Plant and machinery · 4 Transport equipment · 5 Computer equipment including software · 6 Pollution control equipment · 7 Other fixed assets · **8 Sub-total (2–7)** · 9 Capital work in progress · **10 Total (1 + 8 + 9)**

Each row has gross values (opening, additions, deductions, closing), depreciation (up to year start, during the year, adjustment, up to year end) and net values (opening, closing).

### D: Working capital (`wc_item_code`)
1 Raw materials · 2 Fuels · 3 Spares and stores · **4 Sub-total (1–3)** · 5 Semi-finished goods · 6 Finished goods · **7 Total inventory** · 8 Cash · 9 Sundry debtors · 10 Other current assets · **11 Total current assets** · 12 Sundry creditors · 13 Overdraft and short-term loans · 14 Other current liabilities · **15 Total current liabilities** · **16 Working capital (11 − 15)** · 17 Outstanding loans

Each row has opening and closing balances.

### E: Employment (`emp_cat_code`, harmonised)
1 Male workers (direct) · 2 Female workers (direct) · 3 Children/adolescents (direct) · **4 Sub-total direct workers** · 5 Workers through contractors · **6 TOTAL WORKERS** · 7 Supervisory and managerial staff · 8 Other employees · 9 Unpaid family · **10 TOTAL PERSONS ENGAGED**

Each row has mandays (manufacturing, non-manufacturing, total), average persons worked, days paid, and wages and salaries.

### H: Domestic inputs (`line_no`)
1–11 Basic items (high-value raw materials, each with a 7-digit item code) · **12 Total basic items** · 13 Non-basic chemicals · 14 Packing items · 15 Electricity generated · 16 Electricity purchased · 17 Petrol, diesel, oil, lubricants · 18 Coal · 19 Gas · 20 Other fuel · 21 Consumable stores · **22 Total non-basic items** · **23 Total consumed** · 24 Residual entry. Lines above 24 are additional basic items.

### I: Imported inputs (`line_no`)
1–5 Major imported items · 6 Other imported items · **7 Total imports consumed**

### J: Products (`line_no`)
1–10 Major products · 11 Other products and by-products · **12 Total products**

Each product row has quantity manufactured and sold, gross sale value, GST, other taxes, distributive expenses, subsidy, per-unit net sale value and ex-factory value.

Item codes in H, I and J are 7-digit **NPCMS-2011** codes. Their descriptions are in the `dim_npcms_product` table.
