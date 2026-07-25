# Global Superstore Sales Analysis (2011-2014)

End-to-end data analysis project on the Global Superstore dataset: exploration, cleaning, 8 business questions covered with data and visualizations, final dashboard, and concrete recommendations.

## Overview

This project analyzes 4 years (2011-2014) of global e-commerce sales data, spanning 7 markets (APAC, LATAM, EU, US, EMEA, Africa, Canada). The goal is to understand what drives profitability, identify underperforming products and markets, and translate the findings into concrete business recommendations.

## Dataset

- **Source**: [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) (Kaggle)
- **Size**: 51,290 rows x 24 columns
- **Period**: January 2011 to December 2014
- **Granularity**: one row = one order line (one product within an order)

## Project structure

```
.
├── Global_Superstore_Sales_Analysis_2011_2014.ipynb   # Main notebook
├── data/
│   ├── Global_Superstore2.xlsx                        # Raw dataset
│   └── global_superstore_clean.csv                    # Cleaned dataset (exported from the notebook)
├── charts/
│   ├── q1_profit_by_month.png
│   ├── q2_profit_by_category.png
│   ├── q3_sales_evolution_region.png
│   ├── q4_discount_vs_profit.png
│   ├── q5_top_customer_profile.png
│   ├── q6_ship_mode.png
│   ├── q7_margin_by_market.png
│   ├── q8_profit_by_segment.png
│   └── dashboard_final_global_superstore.png
├── LICENSE
└── README.md
```

## Tools and libraries

- **Python 3**
- **Pandas** and **NumPy** for loading, cleaning, and analyzing the data
- **Matplotlib** and **Seaborn** for visualization
- Developed and run on **Google Colab**

## Project walkthrough

### 1. Data exploration (EDA)
Overview of the dataset, column types, descriptive statistics, missing-value analysis, duplicate checks, category consistency, and outlier detection using the IQR method.

### 2. Data cleaning
Documented cleaning decisions: date conversion, handling of the `Postal Code` column (80.5% missing, kept as is since it doesn't apply outside the US), and the deliberate choice **not to remove** statistical outliers in `Sales`/`Profit`/`Discount`, since they reflect real business activity rather than data errors.

### 3. Business questions
Eight questions answered with supporting data and charts:

1. What is the most profitable month over the last 3 years?
2. Which product category generates the most profit?
3. In which regions are sales declining?
4. Is there a correlation between the discount granted and profit?
5. What is the typical profile of the customer who generates the most revenue?
6. Which shipping mode is the most profitable, and what is its average delivery time?
7. Which market has the best margin (Profit / Sales), beyond gross revenue?
8. Does the customer segment (Consumer, Corporate, Home Office) impact average profit per order?

### 4. Final dashboard
A 9-chart dashboard (combined Matplotlib and Seaborn), including a correlation heatmap and a monthly time-series chart of sales and profit.

### 5. Conclusion
Key insights, business recommendations, and limitations of the analysis.

## Key results

- **Discounts above 20% systematically destroy profitability** (correlation r = -0.316 between discount and profit); average profit drops to -$98.89 for discounts above 50%.
- **Technology** is the most profitable category ($663,778 in cumulative profit), while the **Tables** sub-category is structurally loss-making (-$64,083).
- Sales show **strong seasonality**, peaking in November and over the September-December quarter.
- All regions grew over the period, with **no region in structural decline**, although North Asia and the West saw a one-off slowdown in 2012.
- The best customers stand out more for their **purchase frequency** than for company size or segment: the top 10% of customers by revenue (26.9% of the total) order twice as often as average.
- **Canada has the best margin** (26.62%) despite modest revenue, while EMEA has the lowest margin (5.45%) despite higher revenue.

Full details, charts, and reasoning are available in the notebook.

## Charts

**Final dashboard**

![Final dashboard](charts/dashboard_final_global_superstore.png)

**Q1 — Most profitable month**

![Profit by month](charts/q1_profit_by_month.png)

**Q2 — Profit by category and sub-category**

![Profit by category](charts/q2_profit_by_category.png)

**Q3 — Sales evolution by region**

![Sales evolution by region](charts/q3_sales_evolution_region.png)

**Q4 — Discount vs. profit**

![Discount vs profit](charts/q4_discount_vs_profit.png)

**Q5 — Top customer profile**

![Top customer profile](charts/q5_top_customer_profile.png)

**Q6 — Shipping mode profitability and delivery time**

![Ship mode analysis](charts/q6_ship_mode.png)

**Q7 — Margin by market**

![Margin by market](charts/q7_margin_by_market.png)

**Q8 — Profit by customer segment**

![Profit by segment](charts/q8_profit_by_segment.png)

## How to run it

1. Clone this repository
2. Open `Global_Superstore_Sales_Analysis_2011_2014.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab
3. Make sure `data/Global_Superstore2.xlsx` is present relative to the notebook (or update the path in the first cell)
4. Run all cells

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details. The dataset itself is subject to its own terms on Kaggle.
