# Getting Started

This page walks through a first query in about five minutes.

## What you need

A recent desktop browser: Chrome, Edge, Firefox or Safari. The site runs a full database engine ([DuckDB](https://duckdb.org/)) inside the browser, so a phone works but is cramped.

## 1. Open the site

Go to <https://harsh54pro.github.io/asi-explorer/>. A blue bar reads *"Starting the query engine…"* for a second or two. The page then runs a first query on its own: every factory-level record for all nine years, open units only.

> **The first query downloads data.** All nine years of factory-level data are about 63 MB. The summary box tells you the size before you run anything ("The first run downloads about 62.6 MB"). The data stays in memory for the rest of your visit, so later queries on the same data take about a second.

## 2. A worked example: food-processing employment in Gujarat and Maharashtra

**Question:** How many people did food-processing factories in Gujarat and Maharashtra employ in 2022-23 and 2023-24?

1. **Step 1, What do you want to fetch?** Keep **Factory-level**.
2. **Step 2, Survey years.** Click *none*, then click **2022-23** and **2023-24**.
3. **Step 3, Which factories?**
   * *State / UT*: open the list, type `guj`, tick **Gujarat**, type `mah`, tick **Maharashtra**.
   * *Unit status*: leave it on **Open**.
   * *Industry*: keep the level on *Division (2-digit)*, open the list and tick **10: Manufacture of food products**.
4. **Step 4, Output shape.** Choose **Aggregated estimates**. Under *Group by*, keep **Survey year** and **State**. Leave *Apply sampling weights* ticked.
5. **Step 5, Measures to total.** Pick *recommended* or tick **Persons engaged** and **Gross value added (GVA)**.
6. Read the **You are fetching** box. It now reads something like: *Weighted all-India estimates from factory-level … one row per survey year × state … for 2022-23, 2023-24, in Gujarat, Maharashtra, status Open, industry NIC division 10…*
7. Click **Preview**. You get four rows (2 years × 2 states), the charts, and the SQL behind the result.
8. Click **Download CSV** for the data, and **Codebook** for a text file explaining each column.

## 3. Share or save your query

**Copy link** puts a link to this exact selection on the clipboard. Anyone who opens it sees the same filters. The codebook also contains this link, so a downloaded file can always be traced back to its query.

## 4. Next steps

* Every option is explained in the [[Query Builder Guide]].
* Read [[Caveats and Pitfalls]] before writing anything up.
* For questions the builder cannot answer, use the [[SQL Console]].
