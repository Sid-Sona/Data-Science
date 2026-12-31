# Retail Sales Data Analysis & Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a retail sales dataset using Python. The goal is to understand sales performance, identify patterns, explore customer behaviour, and derive meaningful business insights from the data.

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Dataset Information

The dataset contains retail transaction records with information about:

- Order ID and Order Date
- Customer Age and Gender
- City
- Product Category
- Unit Price and Quantity
- Discount Percentage
- Payment Method
- Customer Rating
- Return Status
- Total Amount


## Project Workflow

### 1. Data Understanding
- Inspected the dataset using `head()`, `info()` and `describe()`.
- Examined the number of rows and columns.
- Identified missing values, duplicates and suspicious entries.

### 2. Data Cleaning
- Handled missing values.
- Identified and corrected invalid or inconsistent values.
- Standardized categorical columns.
- Converted order dates into datetime format.
- Checked and removed duplicate records.

### 3. Exploratory Data Analysis
- Analysed revenue across product categories.
- Compared sales performance across cities.
- Examined payment method usage.
- Analysed customer demographics.
- Investigated product return rates.
- Explored relationships between numerical variables using correlation.

### 4. Data Visualization
Created visualizations using Matplotlib, Seaborn and Plotly, including:

- Bar charts
- Line charts
- Histograms
- Boxplots
- Countplots
- Correlation heatmaps
- Interactive Plotly charts

### 5. Business Insights

Some key findings from the analysis:

- Electronics generated the highest revenue among all product categories.
- Beauty generated the lowest revenue and had the lowest average order value.
- Clothing had the highest number of orders but a relatively low average order value.
- Home products had the highest return rate.
- Mumbai generated the highest total revenue among the cities analysed.
- Pune had the highest average order value.

## Key Learnings

Through this project, I practised:

- Data cleaning and preprocessing using Pandas.
- Grouping and aggregating data.
- Filtering and analysing datasets.
- Handling missing values and duplicates.
- Identifying outliers and suspicious data.
- Creating meaningful data visualizations.
- Interpreting analytical results and deriving business insights.

## Project File

`retail_sales_eda.ipynb` – Contains the complete analysis, Python code, visualizations and findings.
