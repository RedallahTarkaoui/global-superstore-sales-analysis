# Global Superstore Sales Analysis (2011-2014)

What drives profit, and what destroys it, in four years of global retail sales? This project answers 8 business questions with Python, from raw data to recommendations.

I did this project during my internship at Sopra Solutions, using a public Kaggle dataset. It contains no company data.

**Main finding:** large discounts go with losses. Average profit per order line is positive up to a 20% discount and negative above it. Order lines that lose money have an average discount of 45.1%, against 4.3% for the others.

![Average profit by discount range](charts/q4_discount_vs_profit.png)

## The eight questions

| # | Question | Short answer |
|---|---|---|
| 1 | Which month is the most profitable? | November, with $142,740 of profit added up over 2012-2014. |
| 2 | Which product category earns the most? | Technology, with $663,779. Tables is the only sub-category that loses money (-$64,083). |
| 3 | In which regions are sales declining? | None between 2011 and 2014. North Asia (-21.7%) and West (-5.4%) dipped in 2012 only. |
| 4 | Are discounts linked to profit? | Yes. Average profit turns negative above a 20% discount. |
| 5 | Who are the best customers? | Those with bigger orders: $734 per order on average, against $464 for the rest. |
| 6 | Does the shipping mode change profit? | Very little: $27.73 to $28.94 per order line, depending on the mode. |
| 7 | Which market has the best margin? | Canada, with 26.62%, but on very small sales. EMEA is the lowest, with 5.45%. |
| 8 | Does the customer segment change profit per order? | Very little: $56.31 to $58.73, depending on the segment. |

## Dashboard

![Final dashboard with nine charts](charts/dashboard_final_global_superstore.png)

## Results

### 1. Profit by month

![Total profit by month, 2012-2014](charts/q1_profit_by_month.png)

Profit is lowest in February, April and January, and highest from August to December. November comes first with $142,740, followed by September with $134,661.

### 2. Profit by category

![Profit by category and sub-category](charts/q2_profit_by_category.png)

| Category | Total profit |
|---|---:|
| Technology | $663,779 |
| Office Supplies | $518,474 |
| Furniture | $285,205 |

Copiers is the most profitable sub-category ($258,568). Tables loses $64,083, which pulls Furniture down.

### 3. Sales by region

![Sales by region and year](charts/q3_sales_evolution_region.png)

All 13 regions sold more in 2014 than in 2011, from +36.0% in North Asia to +172.2% in Canada.

### 4. Discount and profit

| Discount | Average profit per order line |
|---|---:|
| None | $61.04 |
| Up to 10% | $72.28 |
| Over 10%, up to 20% | $27.61 |
| Over 20%, up to 30% | -$21.88 |
| Over 30%, up to 50% | -$61.55 |
| Over 50% | -$98.89 |

The overall correlation is moderate (r = -0.316), but the averages by range show a clear threshold at 20%.

### 5. Best customers

![Top 10% of customers: segments, number of orders and sales per order](charts/q5_top_customer_profile.png)

The top 10% of customers (80 of 795) bring in 16.7% of revenue.

| Average per customer | Top 10% | Other customers | Difference |
|---|---:|---:|---:|
| Sales per order | $734 | $464 | +58% |
| Number of orders | 36.6 | 31.9 | +15% |

They stand out mainly by the size of their orders. More than half of them (56.2%) are in the Consumer segment, close to its share of all customers (51.4%), so the best customers are not mainly companies.

**Data trap:** the dataset has 1,590 Customer IDs but only 795 names. Every name has exactly two IDs, almost always used in different markets. Counting by ID would split each customer in two and make the best customers look twice as frequent as the others, so this analysis groups them by name.

### 6. Shipping mode

![Average profit and delivery time by shipping mode](charts/q6_ship_mode.png)

| Mode | Average profit per order line | Average days from order to shipping |
|---|---:|---:|
| Standard Class | $28.94 | 5.00 |
| Second Class | $28.38 | 3.23 |
| Same Day | $28.20 | 0.04 |
| First Class | $27.73 | 2.18 |

### 7. Margin by market

![Profit margin by market](charts/q7_margin_by_market.png)

| Market | Sales | Profit | Margin |
|---|---:|---:|---:|
| Canada | $66,928 | $17,817 | 26.62% |
| EU | $2,938,089 | $372,830 | 12.69% |
| US | $2,297,201 | $286,397 | 12.47% |
| APAC | $3,585,744 | $436,000 | 12.16% |
| Africa | $783,773 | $88,872 | 11.34% |
| LATAM | $2,164,605 | $221,643 | 10.24% |
| EMEA | $806,161 | $43,898 | 5.45% |

Canada has only 384 order lines out of 51,290, so its margin may not hold at a larger scale.

### 8. Customer segment

![Profit per order by customer segment](charts/q8_profit_by_segment.png)

Average profit per order is $58.73 for Home Office, $57.07 for Corporate and $56.31 for Consumer.

## Recommendations

1. **Review discounts above 20%.** Require an approval or set a cap, and test the effect on sales volume first.
2. **Review how Tables are sold**, starting with their prices and discounts.
3. **Test offers that increase the size of orders**, such as bundles, in every segment. The best customers stand out by how much they spend per order.
4. **Prepare stock and marketing before the strong August to December period.**
5. **Find out why EMEA's margin is so low** before investing more there.

## Data

Source: [Global Superstore dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) on Kaggle.

- 51,290 rows and 24 columns, from January 2011 to December 2014
- One row is one order line: one product in one order
- 7 markets, 13 regions, 3 categories and 17 sub-categories

## Data preparation

| Check | Result | Decision |
|---|---|---|
| Dates | Stored as text | Converted to real dates |
| Duplicates | None | Nothing to remove |
| Missing values | Postal Code empty in 80.51% of rows | Left empty and not used in the analysis |
| Extreme values | 1.7% to 19.0% of rows, depending on the column | Kept, because large sales and losses are part of the question |
| Shipping before ordering | No case | Nothing to correct |
| Customer IDs | Two IDs for each customer name | Customers grouped by name in question 5 |
| Order IDs | 659 are shared by several customers | One order = Order ID + Customer ID in question 8 |

Four columns were added: order year, order month, order year and month, and the number of days between order and shipping.

## Limits

- **A link is not proof.** The analysis does not isolate the effect of discounts from the product, the market or other factors.
- **Customers are identified by name.** Two different people with the same name would be counted as one.
- **Region names mix markets.** Names such as Central, North and South are used in more than one market.
- **Shipping date is not delivery date.** The dataset does not say when the customer received the order.
- **Local costs are unknown.** Market margins only reflect the profit recorded in the dataset.

## Repository

```
├── README.md
├── Global_Superstore_Sales_Analysis_2011_2014.ipynb   full analysis and code
├── charts/                                            the 9 images shown above
└── data/
    ├── Global_Superstore2.xlsx                        raw dataset
    └── global_superstore_clean.csv                    prepared dataset
```

## How to run it

```bash
git clone https://github.com/RedallahTarkaoui/global-superstore-sales-analysis.git
cd global-superstore-sales-analysis
pip install pandas numpy matplotlib seaborn openpyxl notebook
jupyter notebook Global_Superstore_Sales_Analysis_2011_2014.ipynb
```

Then run all the cells in order. The notebook reads the raw file in `data/`, and writes the prepared dataset and the charts again.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

## Author

Redallah Tarkaoui

