# The cow with three quarters

**Can a milking robot's conductivity readings warn a farmer about udder problems?** I tested the idea on 16 months of real robot data: 4,887 milkings from five cows.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ckots/milking-robot-udder-health/blob/main/udder_health.ipynb)

![Out of 100 milkings flagged: 17 had a high cell count when picking at random, 14 with zeros included, 40 with active quarters only, 87 using the last cell count](figures/alarm_results.png)

## What I found

**The obvious alarm was worse than picking at random.** An infected quarter usually gives milk with higher conductivity, so I compared the highest and lowest quarter at each milking. Two of the cows had a quarter that had stopped giving milk. The robot stores that as `0`, so the rule kept flagging the empty quarter.

![Milk per quarter for Salakka and Sosuli. The left rear quarter drops to zero in mid-2023 for both cows](figures/three_quarters.png)

**A small change in the SQL fixed it.** Count only the quarters that gave milk:

```sql
MAX(cond) FILTER (kg > 0 AND cond > 0) - MIN(cond) FILTER (kg > 0 AND cond > 0) AS active_gap
```

Of the 10% of milkings this rule finds most suspicious, 40% had a high cell count. That compares with 14% before the fix and 17% by chance.

**A recent cell count is still the best guide** (87%), but it goes out of date. Its score (AUC) falls from 0.93 to 0.74 once the count is a week old, not far above conductivity at 0.68.

**Machine learning added almost nothing.** Tested on cows it had not seen, a model using conductivity did no better than the simple rule.

## What I would tell the farmer

1. Check Samurai first. Every tested milking in her last two weeks was high.
2. Tell the system which quarters are dry, or the alarm will never stop.
3. Use conductivity to choose which cows to test, not to diagnose them.
4. Keep cell counts fresh. After about a week, most of their extra value is gone.

## Limits

Five cows on one farm is a small sample, and there are no vet records, so a high cell count here is a warning sign and not a diagnosis. The notebook lists my assumptions, including the cell count unit.

## Run it

Open the notebook in Colab with the button above and choose **Run all**. It downloads the data from Zenodo. It uses SQL (DuckDB), pandas, scikit-learn and Matplotlib.

## Data and credit

Palmio, A., Ryynänen, M. K., & Pastell, M. (2026). *Milking visit dataset of five cows from 2022-12-03 to 2024-04-15* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24143163. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data is not copied into this repository. I combined the tables, removed some milkings and calculated new columns, as the notebook shows.

The code is under the MIT licence. Built with help from an AI coding assistant (Claude).

**Caleb Koton**, Voi, Kenya. [github.com/ckots](https://github.com/ckots)
