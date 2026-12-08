# Weather Data – EDA

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a weather dataset using Python.

The main objective was to understand the dataset, clean inconsistent data, handle missing values, detect outliers, and explore relationships between different variables.

This project helped me gain practical experience with data cleaning, preprocessing, statistical methods, and data visualisation.

## 🛠️ Tools & Libraries Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation

## 🔍 Work Performed

### 1. Data Inspection and Cleaning
- Loaded and explored the dataset using Pandas.
- Examined data types and dataset structure.
- Handled inconsistent values in the Month column.
- Converted columns to appropriate data types.
- Identified and removed duplicate records.
- Renamed and removed unnecessary columns.

### 2. Missing Value Treatment
- Visualised missing values using a Seaborn heatmap.
- Used median imputation for Ozone.
- Used mean imputation for Solar radiation.
- Used mode imputation for Weather.

### 3. Outlier Detection and Treatment
- Used the Interquartile Range (IQR) method to identify outliers.
- Examined outliers using boxplots.
- Applied median replacement to selected outliers.
- Checked the outlier counts after treatment.

### 4. Data Visualisation
- Created a heatmap to identify missing values.
- Used boxplots to examine numerical distributions.
- Created pairplots to explore relationships between numerical variables.

### 5. Categorical Encoding
- Applied one-hot encoding to the Weather column using Pandas.

## 📚 Key Learnings

Through this project, I practised:

- Data cleaning and preprocessing.
- Handling missing values using statistical methods.
- Understanding and detecting outliers using IQR.
- Applying mean, median, and mode imputation.
- Exploring data distributions through visualisation.
- Converting categorical variables into numerical features.

## 💻 How to Run This Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the `weather_eda.ipynb` file and run the cells.

## 👨‍💻 Siddhesh Jaiswar

Data Analyst / Data Scientist with skills in multiple python libraries
