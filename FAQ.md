# FAQ

**Do I need to install anything or create an account?**
No. Open <https://harsh54pro.github.io/asi-explorer/> in a recent browser.

**Is my query sent to a server?**
No. The data files are downloaded to your browser and all queries run there.

**Why is the first query slower than the rest?**
The first query on a dataset downloads that dataset's files for the years you picked (about 7 MB per year of factory-level data). After that the data is in memory and queries take about a second. Reloading the page starts again.

**The page is stuck on "Starting the query engine…"**
Reload once. If it persists, try another browser and check that `cdn.jsdelivr.net` is not blocked on your network. The engine is loaded from there.

**Can I follow the same factory over time?**
No. `dsl` is assigned within each year and is not a stable factory identifier. See [[Caveats and Pitfalls]].

**Why do my totals look too small?**
You may have switched off the sampling weights. See [[Weights and Estimation]].

**Why do my totals look too large?**
You may be adding subtotal rows to their components (blocks C, D, E, H, I, J). Pick one category or group by category.

**Are the values in crore?**
No. All money values are in rupees as reported. Divide by 10⁷ for crore.

**Are values adjusted for inflation?**
No. They are nominal. Deflate before comparing across years.

**How do I open the CSV in Stata?**
`import delimited "file.csv", varnames(1) clear`. Direct `.dta` export is on the [roadmap](https://github.com/Harsh54pro/asi-explorer/blob/main/ROADMAP.md).

**How do I cite this?**
Cite the underlying data as *Annual Survey of Industries 2015-16 to 2023-24, unit-level data, National Statistics Office, Ministry of Statistics and Programme Implementation, Government of India*, and this project as *Ranjan, H. ASI Explorer: harmonised ASI database and interactive explorer, https://github.com/Harsh54pro/asi-explorer*. Include the codebook from your download so the extract can be reproduced.

**I found a problem or want a feature.**
Open an [issue](https://github.com/Harsh54pro/asi-explorer/issues).
