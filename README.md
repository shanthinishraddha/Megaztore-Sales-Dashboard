# Megaztore-Sales -Dashboard (Power BI)
An interactive **Power BI** sales performance dashboard for **Megaztore**, covering order volume, revenue, profit, unit quantities, monthly trends, category targets, and geographic distribution across India[cite: 1].
## Dataset Overview
The project uses three CSV files:
* **`List of Orders (1).csv`**: Order-level metadata (`Order ID`, `Order Date`, `CustomerName`, `State`, `City`) covering 500 valid orders across 19 states and 24 cities from **01-04-2018** to **31-03-2019** (contains 60 blank rows that should be filtered out during data preparation).
* **`Order Details (1).csv`**: Line-item order metrics (`Order ID`, `Amount`, `Profit`, `Quantity`, `Category`, `Sub-Category`) with 1,500 rows across 3 categories (`Clothing`, `Electronics`, `Furniture`) and 17 sub-categories, totaling **$431,502** in sales, **$23,955** in profit, and **5,615** units sold.
* **`Sales target (1).csv`**: Monthly category targets (`Month of Order Date`, `Category`, `Target`) across 12 months (**Apr-18** to **Mar-19**) and 3 categories (36 rows), totaling **$435,900** in targets.

## Data Modeling & Preparation Notes

* **Blank Row Cleanup**: Remove rows with blank `Order ID` values in `List of Orders (1).csv` so order counts and location slices stay accurate.
* **Relationships**:
  * Connect `List of Orders[Order ID]` (1) to `Order Details[Order ID]` (Many).
  * Align `List of Orders[Order Date]` and `Sales target[Month of Order Date]` by month (`Apr-18` through `Mar-19`) via a shared month/date field so time filtering stays consistent.
* **Target Grain Caveat**: Because `Sales target (1).csv` is recorded by `Month of Order Date` and `Category` without `State` or `City`, filtering by location narrows order actuals while targets remain at the category/month grain unless adjusted in DAX.

## Dashboard Layout & Visuals

* **KPI & Target Cards**: High-level summary indicators (`Total Order`, `Average Profit in Delhi`, `YTD Sales`, `Total Sales`) and category target benchmarks (`Clothing`, `Electronics`, `Furniture`).
* **Sales Target Achievement by Category**: Clustered bar chart comparing actual sales (`Sum of Amount`) against targets (`Sum of Target`) across `Electronics`, `Clothing`, and `Furniture`.
* **Max Profit Margin by Sub-Category**: Donut/margin breakdown across sub-categories (such as `Leggings`, `Furnishings`, `Accessories`, `T-shirt`, and `Chairs`).
* **Comparison of Profit and Quantity by Sub-Category**: Scatter plot contrasting `Quantity Sold` against `Total Profit` across sub-categories.
* **Sales Performance Matrix**: Hierarchical table drilling down across time and category alongside actuals and targets.
* **Geographic Sales Analysis by Location**: Map visual showing order and sales activity across Indian cities and states.
* **Monthly Sales Trend**: Line chart tracking monthly sales performance over time.
Project Objective
The main objective is to understand sales performance, identify profitable categories, monitor sales targets, and analyze geographical sales distribution.
Conclusion
The Power BI dashboard helps users understand business performance through interactive visualizations and DAX calculations. It supports better decision-making by presenting important sales insights in one place.
