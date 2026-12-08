
# Superstore Sales Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of a Superstore sales dataset using Python. The objective is to analyse sales performance, profitability, customer orders, product categories, regional performance, and discount patterns to identify meaningful business insights.

## Objectives

- Understand and explore the dataset.
- Perform data cleaning and validation.
- Analyse overall sales and profitability.
- Identify top-performing and loss-making products.
- Compare sales and profit across product categories and regions.
- Investigate the relationship between discounts and profitability.
- Analyse monthly and yearly sales trends.
- Develop data-driven business recommendations.

## Visualizations

### 1. Yearly Sales
![Yearly Sales](screenshots/Yearly_Sales.png)

### 2. Profit by Category
![Profit by Category](screenshots/Profit_by_Product_Category.png)

### 3. Discount vs Average Profit
![Discount vs Average Profit](screenshots/Discount_vs_Average_Profit.png)

### 4. Profit by Region
![Profit by Region](screenshots/Profit_By_Region.png)

### 5. Top 10 Products by Profit
![Top 10 Products by Profit](screenshots/Top_10_Products_by_Profit.png)

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Dataset

The project uses a Superstore sales dataset containing transaction-level information, including:

- Order and shipping dates
- Customer details
- Product categories and sub-categories
- Sales and quantity
- Discounts and profit
- Regional information

## Analysis Performed

### 1. Data Exploration
- Dataset structure and dimensions
- Column inspection and data types
- Statistical summaries

### 2. Data Cleaning
- Missing value checks
- Duplicate record checks
- Date format conversion
- Data validation and consistency checks

### 3. Exploratory Data Analysis
- Total sales and total profit
- Average order value
- Average profit per order
- Category and sub-category profitability
- Top and bottom-performing products
- Regional sales and profitability
- Discount impact on average profit
- Monthly and yearly sales trends

### 4. Data Visualization
Created visualizations using Matplotlib, including:
- Yearly sales trends
- Monthly sales trends
- Profit by category
- Sales and profit by region
- Top 10 products by sales
- Top 10 products by profit
- Bottom 10 products by profit
- Discount vs. average profit
- Sales distribution by category

## Key Findings

| Metric | Result |
|---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Total Orders | 5,009 |
| Average Order Value | 458.61 |
| Average Profit per Order | 57.18 |
| Overall Profit Margin | 12.47% |

### Business Insights

1. Technology generated the highest total profit among the three product categories.
2. Furniture had a significantly lower profit margin than Office Supplies and Technology.
3. Copiers were the most profitable sub-category.
4. The West region generated the highest sales and profit.
5. November 2017 recorded the highest monthly sales.
6. Higher discount groups were generally associated with lower average profit.
7. Some products generated negative profits and require further investigation.

## Business Recommendations

- Review Furniture pricing, costs, and discount strategies.
- Introduce better discount controls to protect profitability.
- Focus on products and categories with stronger profit contributions.
- Investigate consistently loss-making products.
- Study regional differences to identify opportunities for improvement.
- Use historical sales trends to improve inventory and promotional planning.

## Project Structure

```text
Superstore-Sales-Analysis/
│
├── Superstore_Sales_Analysis.ipynb
├── SuperStore.csv
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

3. Open the project folder.
4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Superstore_Sales_Analysis.ipynb` and run the cells.

## Conclusion

This project demonstrates the use of Python for data exploration, cleaning, analysis, and visualization. It also highlights how data analysis can support business decision-making by identifying sales trends, profitability patterns, and areas requiring improvement.

---

**Author:** Rabin Bista

**Tools:** Python | Pandas | NumPy | Matplotlib | Jupyter Notebook
