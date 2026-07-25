# Global Superstore Sales Analysis (2011-2014)

End-to-end data analysis project on the Global Superstore dataset. It covers exploration, cleaning, 8 business questions answered with data and visualizations, a final dashboard, and concrete recommendations based on the findings.

## Overview

This project analyzes 4 years (2011 to 2014) of global e-commerce sales data, spanning 7 markets: APAC, LATAM, EU, US, EMEA, Africa, and Canada. The goal was to understand what actually drives profitability in the business, spot which products and markets are underperforming, and turn those findings into recommendations someone could act on.

The dataset itself is realistic but messy in places, which made it a good candidate for practicing a full workflow: loading raw data, checking it for issues, making documented decisions about how to handle those issues, and then answering specific business questions rather than just producing generic summary statistics.

## Dataset

- **Source**: [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) on Kaggle
- **Size**: 51,290 rows and 24 columns
- **Period**: January 2011 to December 2014
- **Granularity**: one row equals one order line, meaning a single product within a single order

## Project structure
```
.
├── Global_Superstore_Sales_Analysis_2011_2014.ipynb # Main notebook
├── data/
│ ├── Global_Superstore2.xlsx # Raw dataset
│ └── global_superstore_clean.csv # Cleaned dataset, exported from the notebook
├── charts/
│ ├── q1_profit_by_month.png
│ ├── q2_profit_by_category.png
│ ├── q3_sales_evolution_region.png
│ ├── q4_discount_vs_profit.png
│ ├── q5_top_customer_profile.png
│ ├── q6_ship_mode.png
│ ├── q7_margin_by_market.png
│ ├── q8_profit_by_segment.png
│ └── dashboard_final_global_superstore.png
├── LICENSE
└── README.md
```


## Tools and libraries

- **Python 3**
- **Pandas** and **NumPy** for loading, cleaning, and analyzing the data
- **Matplotlib** and **Seaborn** for visualization
- Built and run on **Google Colab**, though it should work in any standard Jupyter environment

## Project walkthrough

### 1. Data exploration (EDA)

Started with a general overview of the dataset: shape, column types, descriptive statistics for the numerical fields, a check for missing values, a duplicate check on the row identifier, a review of category consistency across all the categorical columns, and outlier detection using the IQR method on Sales, Profit, Discount, Shipping Cost, and Quantity.

### 2. Data cleaning

Every cleaning decision is documented in the notebook along with the reasoning behind it. The main ones:

- Converted `Order Date` and `Ship Date` from text to proper datetime objects, which is needed for any time-based analysis.
- Left `Postal Code` as is even though it's missing in about 80.5% of rows, since the field simply doesn't apply to orders outside the US. Imputing it would have created fake geographic data.
- Chose not to remove the statistical outliers in `Sales`, `Profit`, and `Discount`. These aren't data entry errors, they reflect real orders, real discounts, and real losses tied to business decisions, so removing them would have distorted the profitability analysis rather than cleaned it up.

### 3. Business questions

Eight questions, each answered with supporting data and a chart:

1. What is the most profitable month over the last 3 years?
2. Which product category generates the most profit?
3. In which regions are sales declining?
4. Is there a correlation between the discount granted and profit?
5. What is the typical profile of the customer who generates the most revenue?
6. Which shipping mode is the most profitable, and what is its average delivery time?
7. Which market has the best margin (Profit divided by Sales), beyond just looking at gross revenue?
8. Does the customer segment (Consumer, Corporate, Home Office) impact average profit per order?

### 4. Final dashboard

A 9-chart dashboard combining Matplotlib and Seaborn, including a correlation heatmap across the numerical variables and a monthly time series of sales and profit across the full period.

### 5. Conclusion

The notebook closes with a summary of the key insights, a set of business recommendations tied directly to those insights, and an honest list of the analysis's limitations.

## Key results

- Discounts above 20% systematically destroy profitability. The correlation between discount and profit is moderate on its own (r = -0.316), but broken down by discount range the pattern is clear: average profit stays positive up to a 20% discount, then turns negative and drops to an average of -$98.89 once discounts exceed 50%.
- Technology is the most profitable category by far, with $663,778 in cumulative profit, well ahead of Office Supplies and Furniture. At the sub-category level, Tables is structurally loss-making at -$64,083, and it's dragging down a large part of Furniture's overall numbers on its own.
- Sales show strong seasonality, with profit peaking in November and staying elevated across the September to December stretch, consistent with year-end shopping patterns.
- Every region grew over the four-year period, so there's no region in structural decline. North Asia and the West did see a one-off slowdown in 2012, which is worth keeping an eye on if it happens again.
- The best customers stand out mainly because of how often they buy, not because of company size or segment. The top 10% of customers by revenue, who bring in 26.9% of total revenue, order about twice as often as the average customer.
- Canada has the best margin of any market at 26.62%, despite having some of the lowest total revenue. EMEA sits at the opposite end, with the lowest margin at 5.45% despite generating significantly more revenue than Canada.

The full reasoning, all the supporting numbers, and the code behind each chart are in the notebook itself.

## Charts

**Final dashboard**

![Final dashboard](charts/dashboard_final_global_superstore.png)

**Q1, most profitable month**

![Profit by month](charts/q1_profit_by_month.png)

**Q2, profit by category and sub-category**

![Profit by category](charts/q2_profit_by_category.png)

**Q3, sales evolution by region**

![Sales evolution by region](charts/q3_sales_evolution_region.png)

**Q4, discount vs profit**

![Discount vs profit](charts/q4_discount_vs_profit.png)

**Q5, top customer profile**

![Top customer profile](charts/q5_top_customer_profile.png)

**Q6, shipping mode profitability and delivery time**

![Ship mode analysis](charts/q6_ship_mode.png)

**Q7, margin by market**

![Margin by market](charts/q7_margin_by_market.png)

**Q8, profit by customer segment**

![Profit by segment](charts/q8_profit_by_segment.png)

## How to run it

1. Clone this repository.
2. Open `Global_Superstore_Sales_Analysis_2011_2014.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Make sure `data/Global_Superstore2.xlsx` is present relative to the notebook. If you move it, update the file path in the first code cell.
4. Run all cells in order.

Dependencies:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```
