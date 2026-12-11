# INVESTIGATING OLIST ECOMMERCE DATA

**How often do Olist shoppers buy again within 90 days of their first observed purchase, and how does that rate differ between shoppers with on-time and late first deliveries?**

In this three-hour retention workshop for junior data analysts, you’ll audit the orders and customers tables, check their join, calculate a repeat-purchase baseline, compare shoppers by first-purchase month, and compare repeat rates by first-delivery timing. [Retention notebook](retention_analysis.ipynb)

## How we count a repeat purchase

We join orders to customer records on `customer_id` and use `customer_unique_id` to recognize the same shopper across orders. Delivered orders from the same shopper at the same timestamp count as one shopping occasion. A shopper’s first observed purchase is their earliest qualifying occasion in the data.

We use delivered orders purchased through July 31, 2018. A shopper is eligible if their first purchase plus 90 days falls before August 1, so everyone counted has a full follow-up window. A next occasion on or before that deadline counts as a repeat.

## What the notebook finds

**2.06%** of eligible shoppers made a repeat purchase within 90 days (**1,429 of 69,406**). Another **17,808** shoppers had insufficient follow-up and were excluded from the baseline.

December 2016’s **100%** rate came from one shopper. When a cohort is that small, one shopper determines the entire rate. May 2018 is a partial cohort because only first purchases on May 1 or 2 qualify.

![Monthly 90-day repeat rates against the 2.06% baseline, with December 2016 labeled off scale at 100% for one shopper](figures/90_day_repeat_by_cohort.png)

The pooled repeat rate was **2.08%** for on-time first deliveries (1,334 of 64,106 shoppers) and **1.79%** for late first deliveries (95 of 5,298). Each group had the higher rate in three of the six months with at least 200 shoppers per group. The 90-day clock starts at purchase, so a repeat purchase can precede the first delivery. The comparison describes an association and leaves open whether delivery timing affects repeat purchasing.

![Bar chart comparing 90-day repeat rates for on-time first deliveries at 2.08% and late first deliveries at 1.79%, with shopper counts above each bar](figures/90_day_repeat_by_delivery.png)

**What would you measure next before telling operations that improving delivery punctuality would increase repeat purchases?**

## Delivery delays

**When orders arrive late, where did the time go?** [Delivery delays notebook](delivery_delays.ipynb)

Of 96,470 delivered orders with both dates, 6,534 arrived late (**6.77%**). São Paulo → São Paulo led with 1,428 late orders, **21.86%** of all mapped late orders. On that route, carrier handoff to customer delivery had the largest median gap, **13.438 days for late orders versus 3.344 days for on-time orders**. The median promised window was 16 calendar days for late orders and 18 for on-time orders.

![Grouped bars comparing median days across three delivery stages on São Paulo to São Paulo, with the largest gap after carrier handoff](figures/leading_route_delivery_stages.png)

[Late-order counts by route](figures/late_orders_by_route.png) · [Late product weight by route](figures/late_order_weight_by_route.png) · [Share of product weight arriving late by route](figures/late_weight_share_by_route.png)

## Delivery reviews

**How does the share of 1–2 star reviews change as deliveries get later?** [Delivery reviews notebook](delivery_reviews.ipynb)

Among reviewed orders, the 1–2 star rate was **9.27%** for on-time or early deliveries, **25.44%** for 1–2 days late, **63.86%** for 3–7 days late, and **79.29%** for 8+ days late. The jump into the 3–7 day bucket also appeared on São Paulo → São Paulo. Across all orders, restricting the comparison to reviews submitted at or after delivery narrowed that gap to **18.27% versus 20.31%** for the 1–2 and 3–7 day buckets, respectively.

![Bar chart of 1–2 star review rates by lateness bucket, rising from 9.27% for on-time or early orders to 79.29% for orders at least eight days late](figures/low_review_rate_by_days_late.png)

[Delivered-order review score distribution](figures/delivered_order_review_scores.png)

## Run the notebooks

From the repository root, create a Python environment and install the dependencies. The notebooks were run with Python 3.12. [Requirements](requirements.txt)

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Keep the Olist CSVs in `data/raw/`, including orders, customers, order items, sellers, products, and order reviews. Open a notebook in a notebook editor, select the `.venv` Python kernel, then restart the kernel and run all cells from the repository root. The chart cells display the figures and regenerate their PNGs in `figures/`.
