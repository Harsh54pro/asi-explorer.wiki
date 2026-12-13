# SQL Console

The **SQL console** tab runs any SQL query against the data, using [DuckDB's SQL dialect](https://duckdb.org/docs/sql/introduction). That dialect is close to PostgreSQL.

## Tables

| Table | Contents |
|---|---|
| `factory` | One row per factory-year: blocks A, B, F, G plus [[Derived Indicators]] |
| `fixed_assets`, `working_capital`, `employment`, `domestic_inputs`, `imported_inputs`, `products` | Line-item blocks C, D, E, H, I, J |
| `dim_year`, `dim_state`, `dim_sector`, `dim_scheme`, `dim_unit_status`, `dim_organisation_type` | Code lists |
| `dim_nic_section`, `dim_nic_division`, `dim_nic_group`, `dim_nic_class`, `dim_nic_subclass` | NIC-2008 hierarchy |
| `dim_fixed_asset_type`, `dim_working_capital_item`, `dim_employee_category`, `dim_domestic_input_line`, `dim_imported_input_line`, `dim_product_line` | Line-item code lists |
| `dim_npcms_product` | NPCMS-2011 product codes and descriptions |
| `map_employee_category` | Employee-category crosswalk |

The left panel lists every table's columns. Column meanings are in the **Data dictionary** tab and on [[Datasets and Survey Blocks]].

## How data is loaded

Each fact table is downloaded the first time a query names it. The console reads the years from `year_id = 2024` or `year_id IN (2023, 2024)` in your query and downloads only those years. Without such a filter, or with a range such as `year_id > 2020`, it downloads all nine years of each table named in the query.

**Tip:** always filter on `year_id` with `=` or `IN` when you need only some years.

## Patterns

**Join a line-item block to factory attributes**

```sql
SELECT s.state_name,
       SUM(f.multiplier * e.avg_persons_worked) AS female_workers
FROM employment e
JOIN factory f   ON f.year_id = e.year_id AND f.dsl = e.dsl
JOIN dim_state s ON s.state_code = f.state_code
WHERE e.year_id = 2024 AND e.emp_cat_code = 2 AND f.status_code = 1
GROUP BY 1 ORDER BY 2 DESC;
```

**Add industry names**

```sql
SELECT f.division_code, d.division_desc, SUM(f.multiplier * f.gva) / 1e7 AS gva_crore
FROM factory f
JOIN dim_nic_division d ON d.division_code = f.division_code
WHERE f.year_id = 2024 AND f.status_code = 1
GROUP BY ALL ORDER BY 3 DESC;
```

**Find products by name**

```sql
SELECT npcms_code, product_desc, unit
FROM dim_npcms_product
WHERE product_desc ILIKE '%cement%';
```

Both `factory` and the `dim_nic_*` tables have NIC columns (for example `section_code`). Qualify them, as in `f.section_code`, when you join, or the query fails with "ambiguous reference".

## Built-in examples

Clicking an example loads it into the editor and runs it.

1. Records per survey year
2. Top 10 states by GVA, 2023-24
3. Employment trend in selected industries
4. Labour productivity by industry, 2023-24
5. Female share of direct workers by state, 2023-24
6. Top products by ex-factory value, 2023-24
7. Import dependence by industry, 2023-24
8. Fixed capital per worker, rural vs urban
9. Electricity purchased by state, 2023-24

## Running and exporting

* **Ctrl + Enter** runs the query. The first 1,000 rows are shown.
* **Download CSV** exports the full result.
* In the query builder, **Open in SQL console** copies the builder's query here so you can extend it.

## Getting help from an AI assistant

The project is open source, so an AI assistant can read the table definitions in the repository ([`schema.sql`](https://github.com/Harsh54pro/asi-explorer/blob/main/schema.sql)) and this wiki. Tell it that the console uses DuckDB SQL and paste the table list above. It can then write and explain queries for you. Check its query against [[Caveats and Pitfalls]] before relying on the result.

## Running the same SQL against the SQLite database

The full SQLite database (`asi_relational.db`, built by `build_database.py`) has the same fact tables under their original names (`fact_factory`, `fact_employment`, …) and three analysis views (`v_factory_profile`, `v_factory_kpi`, `v_state_industry_year`). The console's `factory` table corresponds to `fact_factory` joined with `v_factory_kpi`, blocks B, F, G and the NIC hierarchy.
