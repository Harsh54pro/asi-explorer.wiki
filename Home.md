# ASI Explorer

**Query nine years of India's Annual Survey of Industries (ASI) unit-level data in your browser and download exactly the slice you need.**

🔗 **Open the explorer: <https://harsh54pro.github.io/asi-explorer/>**

| | |
|---|---|
| Survey rounds | 9 (2015-16 to 2023-24) |
| Factory-year records | 607,772 (about 65–69 thousand factories per year) |
| Rows across all blocks | about 26.8 million |
| Industries | NIC-2008, from section down to 5-digit sub-class |
| States / UTs | 37 |
| Cost to use | Free. Nothing to install, no account, no server |

## What you can do

* **Filter** by year, state, unit status, sector, organisation type, sampling scheme, industry (any NIC level), and items within a survey block.
* **Choose the shape**: one row per factory, or weighted all-India estimates grouped however you like.
* **See what you are fetching** before downloading: a plain-English summary, row counts, charts by year, state and industry, a 100-row preview and the exact SQL.
* **Download** a CSV plus a codebook that defines every column and records how the file was made.
* **Write your own SQL** in the built-in console, with worked examples.

## Start here

| If you want to… | Read |
|---|---|
| Use the site for the first time | [[Getting Started]] |
| Understand every option in the query builder | [[Query Builder Guide]] |
| Know which survey block holds which variable | [[Datasets and Survey Blocks]] |
| Know how persons engaged, GVA, fixed capital etc. are calculated | [[Derived Indicators]] |
| Produce all-India estimates correctly | [[Weights and Estimation]] |
| Avoid the common mistakes | [[Caveats and Pitfalls]] ⚠️ |
| Know what was cleaned and checked | [[Harmonisation and Data Quality]] |
| Write SQL queries | [[SQL Console]] |
| Rebuild the data or run the site yourself | [[Architecture and Rebuilding]] |
| Quick answers | [[FAQ]] |

## Source and credit

Unit-level data: **Annual Survey of Industries, National Statistics Office (NSO), Ministry of Statistics and Programme Implementation (MoSPI), Government of India.** This project harmonises the nine rounds into one relational database and adds the interactive explorer. It is not an official MoSPI product.

Planned features are listed in the [roadmap](https://github.com/Harsh54pro/asi-explorer/blob/main/ROADMAP.md). Questions and suggestions are welcome as [issues](https://github.com/Harsh54pro/asi-explorer/issues).
