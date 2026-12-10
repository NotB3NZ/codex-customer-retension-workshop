**How often do Olist shoppers buy again within 90 days of their first observed purchase, and how does that rate differ between shoppers with on-time and late first deliveries?**

In this three-hour workshop for junior data analysts, you’ll use one notebook to audit the orders and customers tables, check their join, calculate a repeat-purchase baseline, compare shoppers by first-purchase month, and compare repeat rates by first-delivery timing.

## How we count a repeat purchase

We join orders to customer records on `customer_id` and use `customer_unique_id` to recognize the same shopper across orders. Delivered orders from the same shopper at the same timestamp count as one shopping occasion. A shopper’s first observed purchase is their earliest qualifying occasion in the data.

We use delivered orders purchased through July 31, 2018. A shopper is eligible if their first purchase plus 90 days falls before August 1, so everyone counted has a full follow-up window. A next occasion on or before that deadline counts as a repeat.

## What the notebook finds

**2.06%** of eligible shoppers made a repeat purchase within 90 days (**1,429 of 69,406**). Another **17,808** shoppers had insufficient follow-up and were excluded from the baseline.

December 2016’s **100%** rate came from one shopper. When a cohort is that small, one shopper determines the entire rate. May 2018 is a partial cohort because only first purchases on May 1 or 2 qualify.

![Monthly 90-day repeat rates against the 2.06% baseline, with December 2016 labeled off scale at 100% for one shopper](figures/90_day_repeat_by_cohort.png)

The pooled repeat rate was **2.08%** for on-time first deliveries (1,334 of 64,106 shoppers) and **1.79%** for late first deliveries (95 of 5,298). Each group had the higher rate in three of the six months with at least 200 shoppers per group. The 90-day clock starts at purchase, so a repeat purchase can precede the first delivery. The comparison describes an association and leaves open whether delivery timing affects repeat purchasing.

![Bar chart comparing 90-day repeat rates for on-time first deliveries at 2.08% and late first deliveries at 1.79%, with shopper counts above each bar](figures/90_day_repeat_by_delivery.png)

## Run the notebook

From the repository root, create a Python environment and install the packages in [requirements.txt](requirements.txt). The notebook was run with Python 3.12.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Keep `olist_orders_dataset.csv` and `olist_customers_dataset.csv` in `data/raw/`. Open [retention_analysis.ipynb](retention_analysis.ipynb) in a notebook editor, select the `.venv` Python kernel, and restart the kernel and run all cells from the repository root. The chart cells display the figures and regenerate both PNGs in `figures/`.

**What would you measure next before telling operations that improving delivery punctuality would increase repeat purchases?**
