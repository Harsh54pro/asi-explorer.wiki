# Query Builder Guide

The query builder is the left-hand column of the main tab. You work through it from top to bottom. The right-hand column always shows what your current choices will return.

## Step 1: What do you want to fetch?

Pick one dataset. Each corresponds to one or more blocks of the ASI schedule (see [[Datasets and Survey Blocks]]).

| Card | One row per | Typical use |
|---|---|---|
| **Factory-level** | factory-year | Most analysis: employment, capital, output, GVA, expenses, receipts |
| **Fixed assets** (C) | factory × asset type | Land vs machinery, depreciation, investment |
| **Working capital** (D) | factory × item | Inventories, debtors, creditors, loans |
| **Employment** (E) | factory × employee category | Male/female, direct/contract, mandays, wages by category |
| **Domestic inputs** (H) | factory × input line | Raw materials, fuel, electricity |
| **Imported inputs** (I) | factory × input line | Import dependence |
| **Products** (J) | factory × product line | What is produced, quantities and values |

Choosing a card resets the columns to a recommended set for that dataset.

## Step 2: Survey years

Click years to switch them on or off. *latest only* picks 2023-24. Years are labelled as fiscal years. In the data they are stored as `year_id`, the ending calendar year (2024 = 2023-24).

## Step 3: Which factories?

Every filter is a searchable list: type to narrow it, tick the entries you want, and remove one by clicking its tag. **An empty filter means "include everything".**

| Filter | Notes |
|---|---|
| State / UT | 37 states and union territories |
| Unit status | Defaults to **Open** (code 1). Closed and non-responding units have mostly empty values. |
| Sector | Rural / Urban |
| Type of organisation | Proprietorship, partnership, public/private company, co-operative… |
| Sampling scheme | *Census* (every large unit is surveyed) or *Sample* (units drawn at random and weighted) |
| Industry (NIC-2008) | First choose the level (section, 2-digit division, 3-digit group, 4-digit class, 5-digit sub-class), then the codes. Changing the level clears the selection. |

## Step 4: Line items (blocks C, D, E, H, I, J only)

Line-item blocks have several rows per factory, so this step picks which rows.

* Rows marked **[total]** are subtotals, for example *Total fixed assets* or *TOTAL WORKERS*. Pick a total on its own. Adding it to its components double counts.
* For blocks H, I and J you can also filter on **item codes** (7-digit NPCMS-2011). Search a product name ("cement", "yarn") and click a result to add its code.

## Step 5: Output shape

### Unit-level rows
One row per factory (or per factory × item). Use this to run your own regressions or calculations in Stata, R or Excel.

### Aggregated estimates
One row per group. Choose the grouping under *Group by*: any combination of year, state, sector, scheme, status, organisation type and NIC level, plus the item category for line-item blocks.

Each output row contains:

| Column | Meaning |
|---|---|
| the group columns | e.g. `year_id`, `state_code` and their names |
| `sample_rows` | number of survey records in the group (unweighted) |
| `est_factories` | estimated number of factories = Σ multiplier (factory-level only) |
| each measure | Σ multiplier × value with weights on, or Σ value with weights off |

With **Apply sampling weights** ticked you get all-India estimates. Unticked, you get totals of the sample only. See [[Weights and Estimation]].

A yellow warning appears when a choice would give misleading totals, for example adding up subtotal rows, or adding quantities measured in different units.

### Readable names
**Add readable names next to codes** adds a description column after each code, for example `state_name` after `state_code` and `division_desc` after `division_code`.

## Step 6: Columns or measures

Columns are grouped by survey block. Hover over ⓘ for the definition. Quick picks: *recommended*, *all*, *none*. In aggregate mode only numeric columns are listed, and they become the measures that are totalled.

## The results panel

| Element | What it tells you |
|---|---|
| **You are fetching** | Your selection in plain English, plus the download size of the first run |
| **Preview** | Runs the query |
| **KPI tiles** | Rows in your CSV, factory-year records matched, estimated factories, years and states covered |
| **Charts** | Five charts of your selection. Choose the *Measure*: a count, estimated factories, or the weighted total of any numeric column. **Trend by survey year**: switch between *Level*, *Growth %* (year-on-year change) and *Index* (first selected year = 100). **India map**: each state shaded by the measure in five classes with equal numbers of states; switch between *Total* and *Per factory* (the total divided by the state's estimated number of factories); hover for value, rank and share. Before 2019-20 Ladakh is shown as part of Jammu & Kashmir, and Dadra & Nagar Haveli and Daman & Diu are shown as one UT, following how ASI codes them. Boundaries: DataMeet (CC BY 4.0). **Top 10 states** and **Industry mix** (top 5 NIC divisions + Other, as shares of the whole) and **By factory size** (persons-engaged classes) use the *latest selected year*, because adding stocks such as employment or capital across years has no meaning. **Rural vs urban** shows each year's split as 100% columns. In blocks with subtotal rows, the charts leave the subtotals out when no category is chosen, so nothing is counted twice. Hover any mark for exact values; open *Data* under a chart for its numbers. Axis labels use Indian units: k = thousand, L = lakh, Cr = crore, L Cr = lakh crore. Money is in current rupees, not adjusted for inflation. |
| **SQL for this query** | The exact query. *Open in SQL console* lets you edit it. |
| **Preview table** | First 100 rows. Hover a column header for its definition. |

## Downloads

* **Download CSV**: the full result. Above 1.5 million rows the page asks before continuing, because the browser has to hold the file in memory.
* **Codebook**: a text file with the selection summary, every column's definition, notes on the data, the SQL, and a link that reproduces the query.
* **Copy link**: a shareable link to this exact selection.
