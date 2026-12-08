# Retail-Pricing-Strategy-Optimization
Retail pricing strategy analysis using Python, demand simulation and SciPy optimization.


## Project Overview
This project focuses on analyzing retail product pricing and developing an optimization-based approach to identify suitable pricing strategies. Using Python, data analysis, demand simulation, and SciPy optimization techniques, the project explores how changes in product prices can influence customer demand and business revenue.

The main objective is to understand the relationship between price and demand, simulate different pricing scenarios, and identify a revenue-focused price within a defined range.

## Project Objectives
- Analyze retail product pricing and sales quantity.
- Understand the relationship between product price and demand.
- Estimate demand using a price elasticity model.
- Simulate different pricing scenarios.
- Apply optimization techniques to identify a suitable price.
- Compare baseline revenue with optimized revenue.
- Generate visualizations to support business decisions.

## Dataset
**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

The dataset contains retail transaction details, including:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

A derived `TotalSales` column is created using:

`TotalSales = Quantity × UnitPrice`

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy

## Project Methodology

### 1. Data Preparation
- Loaded the cleaned Online Retail dataset.
- Checked missing values and invalid records.
- Filtered positive quantities and unit prices.
- Calculated total sales for product-level analysis.

### 2. Price and Demand Analysis
- Analyzed average product prices and sales quantities.
- Created visualizations to explore the price-demand relationship.

### 3. Demand Simulation
- Applied a price elasticity assumption of -1.5.
- Simulated demand at different price levels.
- Calculated expected revenue for each pricing scenario.

### 4. Price Optimization
- Used `scipy.optimize.minimize_scalar`.
- Applied a bounded optimization approach.
- Compared baseline and optimized revenue.

## Optimization Model

The demand estimation formula used is:

`Demand = Base Demand × (Price / Base Price) ^ Elasticity`

Revenue is calculated as:

`Revenue = Price × Demand`

**Note:** The elasticity value and demand figures are assumptions used for simulation. They are not directly measured causal effects from the historical dataset.

## Visualizations
The project includes:
- Average Price vs Total Quantity
- Price vs Simulated Demand
- Price vs Simulated Revenue
- Baseline vs Optimized Revenue
- Demand and Revenue Comparison

## Key Findings
- Price changes can significantly affect estimated demand.
- The elasticity-based model helps compare alternative pricing scenarios.
- Optimization identifies the revenue-focused price within the selected price range.
- The results demonstrate how data analysis can support pricing decisions.

**Important:** The optimization result depends on the assumed elasticity and selected price boundaries. It should be validated using real-world demand and cost information before business implementation.

## Limitations
- Price elasticity is assumed rather than estimated from real customer behavior.
- Competitor pricing is not included.
- Product costs and profit margins are not considered.
- Simulated demand may differ from actual market demand.

## Future Enhancements
- Estimate price elasticity using historical sales data.
- Include competitor pricing and product costs.
- Optimize profit instead of revenue.
- Develop an interactive pricing dashboard using Power BI or Streamlit.

## Conclusion
This project demonstrates the application of Python-based data analysis and optimization techniques in retail pricing strategy. By combining historical retail data with demand simulation and SciPy optimization, it provides a foundation for understanding pricing decisions and their potential impact on revenue.

---
**Project Category:** Data Analytics | Retail Analytics | Optimization

**Developed using:** Python, Pandas, NumPy, Matplotlib and SciPy
