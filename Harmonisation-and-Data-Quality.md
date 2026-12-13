# Harmonisation and Data Quality

The nine source rounds were released as 90 CSV files whose layout and coding change over time. `build_database.py` loads them into one SQLite database with a single set of keys and codes.

## Problems found and how they were fixed

| Issue in the source files | Fix in the database |
|---|---|
| Year coded `2016` in 2015-16, but `17` … `24` afterwards | One `year_id` key, plus `dim_year.fiscal_year` |
| 2015-16 files named `Block-X-201516.csv`, later years named by content | Mapped to the same 10 tables |
| 6,947 NIC codes lost their leading zero (`1111` instead of `01111`) | Zero-padded to 5 digits. The raw value is kept in `nic5_raw`. |
| NIC master typo: `20313` has no parent class (should be `20213`, plant growth regulators) | Corrected. This recovers 74 factory-years. |
| NIC `20120` used in the data but absent from the NIC-2008 list | Added under class 2012 and flagged with `in_nic2008_master = 0` |
| The NIC list had no sections | Built the full hierarchy: section › division › group › class › sub-class |
| Block E has 9 rows in 2015-16 to 2022-23 but 10 in 2023-24 | Crosswalk `map_employee_category`. Verified in 100% of factories: old 3 = 1 + 2, old 5 = 3 + 4, old 9 = 5 + … + 8. |
| Code lists for blocks C and D do not match the subtotals in the data | Descriptions rebuilt from the subtotal identities (C: 8 = Σ2..7, 10 = 1 + 8 + 9; D: 4 = Σ1..3, 7 = Σ4..6, 11 = Σ7..10, 15 = Σ12..14, 16 = 11 − 15). Each holds in at least 99.9% of factories. |
| State 37 (Ladakh) missing from the state list | Added |
| Accounting-year end coded `3` in most years but `32024` in 2023-24 | Both mapped to month 3 |
| Fields not collected in early years | Stored as empty (NULL), not 0 |
| Extra serial numbers in blocks H, I, J (e.g. H rows 25–165) | Added to the line lists as "additional item" |

## Checks run on every build

* **Row counts**: the database has exactly as many rows as the source CSVs, for every block and year.
* **Referential integrity**: `PRAGMA foreign_key_check` returns **0 violations**. Every B–J row has a parent factory, and every code resolves to a lookup.
* **Coverage**: 100% of factory NIC codes resolve to the NIC hierarchy, and 100% of product item codes (block J) match the NPCMS master.
* **Plausibility**: weighted all-India totals are in line with published ASI aggregates.

The output of the latest build is in [`build_log.txt`](https://github.com/Harsh54pro/asi-explorer/blob/main/build_log.txt).

## Still to verify against the ASI schedule

* Block F item 5 (`raw_material_expenses`) sits in the slot the schedule calls "non-operating expenses".
* Block H line 24 (item code `9999999`) is treated as a residual entry.
* The simplified output and input concepts behind `gva`.
