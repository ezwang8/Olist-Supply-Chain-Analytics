# Olist Supply Chain Analytics
### Demand Profiles, Inventory Policy, and a Bullwhip Simulation in SQL

**Language:** SQL (DuckDB), with Python for orchestration and charts
**Domain:** Operations Analytics | Supply Chain | Inventory Management
**Status:** In Active Development

## Project Overview

Every inventory policy rests on two questions: **when** to reorder and **how much** to order. The answers depend on how large and how variable demand and lead times are, and the policy itself can amplify demand swings as orders move upstream, a pattern known as the bullwhip effect.

This project uses the Brazilian e-commerce marketplace data published by Olist to build those answers in SQL, step by step: measure real demand, measure real fulfillment lead times, turn them into reorder points and order quantities, then test how much a standard inventory policy amplifies real demand variability.

The central business question is:

**Given real demand and lead-time variability, what inventory policy should a seller follow, and how much upstream volatility does that policy create?**

## Business Objectives

- Build clean weekly demand profiles by product category, measuring average demand and variability.
- Classify categories by sales volume (ABC analysis) to focus on the products that matter most.
- Measure fulfillment lead times and their variability.
- Calculate reorder points with and without safety stock, and show how much the safety stock matters.
- Calculate Economic Order Quantity (EOQ) across a range of cost assumptions.
- Apply the newsvendor model to seasonal or promotion-driven demand.
- Simulate an inventory policy on real demand to measure order amplification (the bullwhip effect).

## Dataset

This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), which contains about 100,000 marketplace orders placed between 2016 and 2018.

| Table | Rows |
|---|---:|
| Orders | 99,441 |
| Order items (one row per unit) | 112,650 |
| Products | 32,951 |
| Sellers | 3,095 |
| Customers | 99,441 |
| Payments | 103,886 |
| Reviews | 99,224 |
| Geolocation | 1,000,163 |
| Category name translations | 71 |

**Data source:** Olist, via Kaggle. Licensed CC BY-NC-SA 4.0. The raw data is not included in this repository; the notebooks download it directly.

## Technologies

| Technology | Application |
|---|---|
| SQL (DuckDB) | Data loading, joins, window functions, aggregation, and statistics |
| Python | Notebook orchestration and charts |
| pandas | Query results and light data handling |
| Matplotlib | Visualization |
| kagglehub | Dataset download |
| JupyterLab | Execution environment |
| Git and GitHub | Version control and project documentation |

## Analytical Rules

These rules were set after the initial data inventory and apply to the demand analysis.

| Rule | Choice |
|---|---|
| Demand unit | Item rows in `order_items` (one row is one unit), not distinct orders |
| Excluded orders | `canceled` and `unavailable` |
| Time grain | Weeks (Monday to Sunday), by purchase date |
| Window | Full weeks from 2017-01-02 to 2018-08-26 |
| Steady period | From 2018-01-01. Used for EOQ and reorder points, which assume roughly stable demand |
| Category level | Product category, English name where available |
| Zero weeks | Kept as zeros, so average demand and variability are not distorted |

## Analytical Methodology

### 1. Data Inventory and Quality Assessment *(complete)*

The first notebook loads all nine tables into DuckDB and checks structure, coverage, and quality before any analysis.

Key observations:

- **Date coverage.** 2016 is nearly empty (4 orders in September, 324 in October, 1 in December, none in November). September and October 2018 are truncated (16 and 4 orders). The usable window is January 2017 through August 2018.
- **Growth.** Monthly orders climb from 800 in January 2017 to about 4,600 by October 2017, then settle between roughly 6,200 and 7,300 a month through August 2018. The 2018 period is the closest to the stable demand that classical inventory formulas assume.
- **A late-2017 spike.** Orders jump from 4,631 in October 2017 to 7,544 in November 2017, consistent with Black Friday promotions. This is a candidate for the promotion-driven demand analysis.
- **Order status.** 97.02% of orders are delivered. 625 were canceled and 609 are marked unavailable. 775 orders have no item rows at all.
- **Grain.** About 10% of orders contain multiple items (9,803), and 6,968 orders buy the same product more than once. Each item row is one unit, so demand has to be counted in item rows.
- **Product sparsity.** 112,650 units across 32,951 products is about 3.4 units per product on average, so most individual products sell too rarely to model. Analysis moves to the category level (73 named categories).
- **Lead times.** For the 96,470 delivered orders with a delivery date, purchase-to-delivery time averages 12.56 days (median 10.22, 90th percentile 23.1, standard deviation 9.55, maximum 209.63). The distribution is strongly right-skewed. No negative lead times were found.
- **Data quality.** 1,603 items (1.4%) have no product category. The products table has 73 category names against 71 translations, so a small number of items lack an English name (24 items). No zero or negative prices.

### 2. Weekly Demand Profiles *(complete)*

Demand is built into a zero-filled grid of every category by every week: 74 categories (73 named plus an "uncategorized" bucket) by 86 weeks, 6,364 rows. The grid holds 111,620 units across 97,789 orders, and a check confirms those units match the source query exactly, so nothing is lost or duplicated.

For each category the notebook computes mean weekly demand, standard deviation, and the coefficient of variation (CV, standard deviation divided by the mean) over both the full window and the steady 2018 period.

**Growth inflates apparent variability.** Over the full window, measured variability mixes genuine volatility with the marketplace's growth. Restricting to the steady period lowers the CV in 26 of the 28 modeled categories.

| Category | Mean weekly units (2018) | CV, steady period | CV, full window |
|---|---:|---:|---:|
| health_beauty | 173.6 | 0.24 | 0.58 |
| bed_bath_table | 172.4 | 0.18 | 0.51 |
| computers_accessories | 137.6 | 0.43 | 0.66 |
| sports_leisure | 132.0 | 0.27 | 0.47 |
| furniture_decor | 120.5 | 0.29 | 0.50 |

**Black Friday 2017 is a clear one-week spike.** In the week of November 20, 2017 (which contains Black Friday on November 24), the marketplace sold 3,490 units, 2.75 times the average of the preceding four weeks. Weekly units had run between roughly 1,100 and 1,500 in the weeks before. The following week stayed elevated at 2,373 units, and by mid-December weekly units had fallen back to about 1,100 to 1,600. A smaller, unexplained jump appears in the week of July 30, 2018 (2,286 units, 1.48 times the prior four-week average) and is flagged for a closer look.

**ABC classification.** Categories are ranked by total units. Class A covers the first 80% of volume, B the next 15%, and C the remaining 5%.

| Class | Categories | Units | Share of units |
|---|---:|---:|---:|
| A | 16 | 90,529 | 81.1% |
| B | 17 | 15,778 | 14.1% |
| C | 41 | 5,313 | 4.8% |

Sixteen of 74 categories (22%) account for 81% of units. The largest are bed_bath_table (9.9% of units), health_beauty (8.6%), and sports_leisure (7.7%).

**Analysis set.** Categories averaging at least 10 units per week in the steady period are modeled individually. Twenty-eight qualify: all 16 class A categories and 12 class B categories, with no class C category. Category-level demand is dense enough to model: only one of the 28 has even a single zero-demand week in the steady period. The set currently includes the "uncategorized" bucket, which mixes products with missing category data.

### 3. Lead Times and Reorder Points *(planned)*

Reorder point (`ROP = average daily demand × lead time`) computed per category, then extended with safety stock based on demand and lead-time variability. The comparison between the two will show how often a mean-only reorder point would run out of stock.

### 4. Economic Order Quantity *(planned)*

`Q* = √(2SD / H)` per category. Olist contains no ordering or holding costs, so these are explicit assumptions, and the analysis reports how the recommended order quantity changes across a range of values.

### 5. Newsvendor Analysis *(planned)*

Critical-fractile stocking decisions for seasonal or promotion-driven demand, using the late-2017 spike as the motivating case.

### 6. Bullwhip Simulation *(planned)*

Real weekly demand is fed through a reorder-point and batch-ordering policy to generate simulated upstream orders. The variance of those orders is compared with the variance of real demand. This isolates the order-batching and promotion effects on amplification.

## Limitations

- **Olist is a marketplace.** It records customer orders and deliveries but not seller inventory, supplier orders, or replenishment lead times. A true multi-tier bullwhip effect cannot be measured directly from this data.
- **The bullwhip analysis is a simulation.** It shows what a standard policy does to real demand. It does not prove that amplification occurred in Olist's actual supply chain.
- **Lead time is a proxy.** Purchase-to-delivery time is customer-facing fulfillment time, used in place of supplier replenishment lead time.
- **Costs are assumed.** Ordering and holding costs for EOQ and the newsvendor model are not in the data and are treated as scenario parameters.
- **Demand is not stationary over the full window.** The marketplace grew rapidly through 2017, which inflates variability measured over the full period. Formulas that assume stable demand use the 2018 steady period.
- **Category-level analysis.** Most individual products sell too rarely to model, so results describe categories, not products.
- **Two years of history.** A short window limits what can be said about annual seasonality.

## Project Roadmap

- [x] Data acquisition and inventory
- [x] Data-quality assessment and analytical rules
- [x] Weekly demand profiles by category
- [x] ABC classification and analysis set
- [ ] Lead-time distribution analysis
- [ ] Reorder points with and without safety stock
- [ ] EOQ with cost-assumption sensitivity
- [ ] Newsvendor analysis of promotion-driven demand
- [ ] Bullwhip simulation
- [ ] Final visualizations and recommendations

## Repository Structure

**`notebooks/01_data_inventory.ipynb`**

Loads the nine Olist tables into DuckDB and checks table structure, date coverage, order status, grain, missing timestamps, lead times, and price and category quality.

**`notebooks/02_weekly_demand.ipynb`**

Builds zero-filled weekly demand by category, with variability statistics, ABC classification, and the analysis set used by later notebooks.

**`notebooks/results/`**

Small summary tables produced by notebook 02: `weekly_category.csv` (units per category per week), `category_stats.csv` (mean, standard deviation, CV, and zero weeks for the full and steady periods), `abc_classes.csv`, and `analysis_set.csv`.

As the project develops, additional notebooks will be added.

## Reproducing the Analysis

1. Open a notebook from `notebooks/` in Google Colab.
2. Run the setup cell, which installs `duckdb` and `kagglehub`.
3. Run the data cell. By default it downloads the dataset from Kaggle automatically. If that fails, download the files from Kaggle, upload the CSVs to Colab, and set `DATA_DIR` to that folder.
4. Run the remaining cells in order. Each notebook loads the tables it needs, so the notebooks can be run independently.

The raw data is not committed to this repository. An internet connection is required for the dataset download.

## Data Attribution

Brazilian E-Commerce Public Dataset by Olist, released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Project Status

This project is actively being developed as part of a business analytics portfolio, with an emphasis on connecting inventory theory to real demand data. Findings, methods, and recommendations will be updated as each stage is completed.
