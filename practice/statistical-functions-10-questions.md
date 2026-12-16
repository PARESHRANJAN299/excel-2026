# Excel Statistical Functions — 10 Practice Questions

**Topic:** Statistical functions (basic → advanced)
**Date practised:** 2026-12-16

## Sample data

Put these 10 numbers in a row (e.g. `H:Q` in one row), then apply each formula to that range:

```
12, 7, 20, 7, 3, 15, 7, 9, 0, 18
```

Sorted (for checking): `0, 3, 7, 7, 7, 9, 12, 15, 18, 20`

> In the formulas below, replace `range` with your actual cells, e.g. `H15:Q15`.

---

## Basic

| # | Question | Formula | Answer |
|---|----------|---------|--------|
| 1 | Average (mean) | `=AVERAGE(range)` | **9.8** |
| 2 | Median (middle value) | `=MEDIAN(range)` | **8** |
| 3 | Mode (most frequent) | `=MODE(range)` | **7** |
| 4 | Minimum | `=MIN(range)` | **0** |
| 5 | Maximum | `=MAX(range)` | **20** |

## Intermediate

| # | Question | Formula | Answer |
|---|----------|---------|--------|
| 6 | Sample standard deviation | `=STDEV.S(range)` | **6.408** |
| 6b | (Bonus) Population standard deviation | `=STDEV.P(range)` | **6.08** |
| 7 | 2nd largest value | `=LARGE(range, 2)` | **18** |
| 8 | 3rd smallest value | `=SMALL(range, 3)` | **7** |

## Advanced

| # | Question | Formula | Answer |
|---|----------|---------|--------|
| 9 | Spread = largest − smallest (the "range") | `=MAX(range)-MIN(range)` | **20** |
| 10 | Average of only values greater than 10 | `=AVERAGEIF(range, ">10")` | **16.25** |

---

## Key things I learned

- **Median needs sorting first.** The two middle numbers are the middle *by size* (7 and 9 → average = 8), **not** the middle of the row as typed (3 and 15 was the trap).
- **Mode does not need sorting** — it just counts how often each value appears (sorting only helps your eyes spot repeats).
- **Mean = average** — there's no separate `MEAN` function; use `AVERAGE`.
- **Spread / range** = how wide the data is = `MAX − MIN`.
- `STDEV.S` = **sample** (÷ n−1), `STDEV.P` = **population** (÷ n).
- `LARGE(range, k)` counts from the top; `SMALL(range, k)` counts from the bottom — change `k` for 1st, 2nd, 3rd…
- **`AVERAGE(range)>10` gives TRUE/FALSE** (a yes/no question). To average only the values over 10, use **`AVERAGEIF(range, ">10")`** — condition in quotes.
