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
| `sample_factories` | number of sampled factories in the group (line-item blocks only) |
| `est_factories` | estimated number of factories = Σ multiplier (factory-level only) |
| `low_sample` | 1 when the group rests on fewer than 10 sampled factories: treat it with caution |
| each measure | Σ multiplier × value with weights on, or Σ value with weights off |
| each ratio | Σ multiplier × numerator ÷ Σ multiplier × denominator (see [[Derived Indicators]]) |

With **Apply sampling weights** ticked you get all-India estimates. Unticked, you get totals of the sample only. See [[Weights and Estimation]].

A yellow warning appears when a choice would give misleading totals, for example adding up subtotal rows, or adding quantities measured in different units. After a run, a second warning counts the groups that rest on fewer than 10 sampled factories; those rows are shaded in the preview.

### Money values: current or constant prices
By default money is in **current rupees**, as reported. Choose a constant-price option to divide every rupee value by the Wholesale Price Index of its year, rescaled to the base year you pick:

* **WPI of each industry (NIC 2-digit)**: each factory's values use the WPI of its own NIC division's product group (recommended for output and value added).
* **WPI manufactured products**: one index for all factories.
* **WPI all commodities**: the headline WPI.

Ratios between two money values (shares, capital–output) do not change much; levels and growth rates do. The index is from the Office of the Economic Adviser, DPIIT (base 2011-12 = 100, financial-year averages).

### Readable names
**Add readable names next to codes** adds a description column after each code, for example `state_name` after `state_code` and `division_desc` after `division_code`.

## Step 6: Columns or measures

Columns are grouped by survey block. Hover over ⓘ for the definition. Quick picks: *recommended*, *all*, *none*. In aggregate mode only numeric columns are listed, and they become the measures that are totalled.

For factory-level data the first group is **Economic ratios**: GVA per worker, GVA per person engaged, output per worker, fixed capital per worker, capital–output ratio, GVA/output, wage share and compensation share of GVA, profit share of GVA, profit/invested capital, average wage, imported share of inputs, female share of direct workers, contract-worker share and persons per factory. In aggregated output each is a ratio of weighted totals; in unit-level rows it is each factory's own ratio. Definitions are in [[Derived Indicators]].

## The results panel

| Element | What it tells you |
|---|---|
| **You are fetching** | Your selection in plain English, plus the download size of the first run |
| **Preview** | Runs the query |
| **KPI tiles** | Rows in your CSV, factory-year records matched, estimated factories, years and states covered |
| **Charts** | Five charts of your selection. Choose the *Measure*: a count, estimated factories, or the weighted total of any numeric column. **Trend by survey year**: switch between *Level*, *Growth %* (year-on-year change) and *Index* (first selected year = 100). **India map**: each state shaded by the measure in five classes with equal numbers of states; switch between *Total* and *Per factory* (the total divided by the state's estimated number of factories); hover for value, rank and share. Before 2019-20 Ladakh is shown as part of Jammu & Kashmir, and Dadra & Nagar Haveli and Daman & Diu are shown as one UT, following how ASI codes them. Boundaries: DataMeet (CC BY 4.0). **Top 10 states** and **Industry mix** (top 5 NIC divisions + Other, as shares of the whole) and **By factory size** (persons-engaged classes) use the *latest selected year*, because adding stocks such as employment or capital across years has no meaning. **Rural vs urban** shows each year's split as 100% columns. In blocks with subtotal rows, the charts leave the subtotals out when no category is chosen, so nothing is counted twice. Hover any mark for exact values; open *Data* under a chart for its numbers. Axis labels use Indian units: k = thousand, L = lakh, Cr = crore, L Cr = lakh crore. Money is in current rupees unless you chose constant prices. The trend caption gives the **compound annual growth rate** (CAGR) between the first and last selected years. Ratios can be charted too: the map, state and industry charts then rank the ratio, and the rural/urban chart shows one line per sector. Marks resting on fewer than 10 sampled factories are faded and flagged ⚠. With an industry filter set, the map's **Specialisation** button shows location quotients (below). |
| **Distribution and concentration** | **Spread across factories**: weighted 10th, 25th, 50th, 75th and 90th percentiles of the measure per factory, by year (a log scale when values span a wide range). **By factory size**: shares of factories, persons engaged and GVA in each size class, showing the *missing middle*. **Concentration**: for the 12 largest industries one NIC level below your filter, the share of the 4 largest factories (weighted) and the Herfindahl–Hirschman index (HHI = Σ share² × 10,000). These are measured across factories, not firms. |
| **Location quotient** | LQ = (state's selected-industry value ÷ state's all-industry value) ÷ (the same ratio for India). Above 1: the state specialises in the selected industries. Classes: under 0.5, 0.5–0.8, 0.8–1.25, 1.25–2, 2 and above. |
| **SQL for this query** | The exact query. *Open in SQL console* lets you edit it. |
| **Preview table** | First 100 rows. Hover a column header for its definition. |

## Downloads

* **Download CSV**: the full result. Above 1.5 million rows the page asks before continuing, because the browser has to hold the file in memory.
* **Download .dta**: the full result as a Stata 14+ file. Variable labels come from the data dictionary; code columns (year, state, sector, scheme, status, organisation type, asset type, working-capital item, employee category) carry value labels, so Stata shows names while the data keep the codes. pandas (`read_stata`) and R (`haven::read_dta`) read it too.
* **Codebook**: a text file with the selection summary, every column's definition, notes on the data, the SQL, and a link that reproduces the query.
* **Copy link**: a shareable link to this exact selection.
