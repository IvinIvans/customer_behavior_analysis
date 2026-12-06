# Customer Shopping Behavior Analysis

This project uses Python, SQL and Power BI to explore how purchase behavior varies by customer segment, subscription status, discount use and shipping option.

## Business questions

- How do total revenue and average spending compare for subscribers and non-subscribers?
- Which customers used a discount but still spent at or above the average order amount?
- Which items lead purchase volume within each category?
- How do purchase history and subscription status differ among repeat buyers?

## Explore the work

| File | What it contains |
| --- | --- |
| [Summary report](Customer%20Shopping%20Behavior%20Analysis.pdf) | Overview of the analysis |
| [Business brief](Business%20Problem%20Document.pdf) | The questions behind the project |
| [Jupyter notebook](Customer_shopping_behavior.ipynb) | Python analysis workflow |
| [SQL queries](customer_shopping_behavior.sql) | Queries on spend, discounts, ratings, shipping, customer segments and top products |
| [Power BI dashboard](customer_behavior_dashboard.pbix) | Download and open in Power BI Desktop |
| [Project CSV](customer_shopping_behavior.csv) | Dataset included with the project |
| [Presentation](Customer-Shopping-Behavior-Analysis.pptx) | Slide summary |

## Notes

The SQL uses PostgreSQL syntax and refers to a prepared `customer` table. The analysis compares groups within this dataset; it does not establish that subscriptions or discounts cause changes in spending.
