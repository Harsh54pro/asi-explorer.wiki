# Weights and Estimation

## Why weights exist

ASI does not survey every registered factory. Large units (the **census sector**, `scheme_code = 1`) are all surveyed. The remaining units (the **sample sector**, `scheme_code = 2`) are surveyed in a random sample. Each sampled factory stands in for several similar factories that were not surveyed.

The column **`multiplier`** records how many factories each record represents. Among operational units in 2015-16 to 2023-24:

| Scheme | Records | Multiplier |
|---|---|---|
| Census (`scheme_code = 1`) | 345,936 | always 1 |
| Sample (`scheme_code = 2`) | 142,206 | median 8.7, maximum 71 |

So one sampled record can stand for dozens of factories.

## Estimating a total

```
Estimated all-India total of x = Σ (multiplier × x)
Estimated number of factories   = Σ multiplier
```

In the query builder, **Aggregated estimates** with **Apply sampling weights** ticked does exactly this. Without weights you get the total of the sample, which understates the population and over-represents large units.

## Estimating a ratio or mean

Use the ratio of weighted totals:

```
Average wage per worker = Σ (multiplier × wages_salaries) / Σ (multiplier × workers)
Female share of workers = Σ (multiplier × female_workers) / Σ (multiplier × workers)
```

## Which factories to include

For production statistics, keep only **operational units** (`status_code = 1`, "Open"). This is the builder's default. Closed and non-responding units have a multiplier but mostly empty values.

## How precise are the estimates?

Every weighted estimate carries sampling error. It is larger when:

* the group contains few sampled factories (check `sample_rows`), or
* the group is dominated by sample-sector units with large multipliers.

**Rule of thumb:** be cautious with any cell built from fewer than about 10–20 sampled factories, for example a small state × 5-digit industry. The explorer flags groups with fewer than 10 sampled factories: the `low_sample` column in aggregated downloads, shaded rows in the preview, and faded ⚠ marks in the charts. Standard errors are not yet provided; they are on the [roadmap](https://github.com/Harsh54pro/asi-explorer/blob/main/ROADMAP.md).

## Weighted percentiles

The *Spread across factories* chart orders factories by their value and accumulates their multipliers. The weighted median is the first value at which the cumulative weight reaches half of the total weight; the other percentiles work the same way. They describe the population of factories, not the sample.

## Comparing with published figures

Weighted all-India totals from this database are in line with MoSPI's published ASI aggregates. For 2023-24 they come to about 1.95 crore persons engaged and about ₹45.7 lakh crore of fixed capital. Small differences are expected because the derived indicators are simplified (see [[Derived Indicators]]).
