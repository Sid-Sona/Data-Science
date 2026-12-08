# Insurance Cost – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on exploring an insurance dataset using Python.

The objective was to understand the dataset, examine numerical and categorical variables, study data distributions, apply transformations to reduce skewness, and create new features for further analysis.

## Tools & Libraries Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- SciPy – Box-Cox transformation

## Work Performed

### 1. Data Inspection
- Loaded and explored the insurance dataset.
- Examined data types and descriptive statistics.
- Studied numerical and categorical columns.

### 2. Data Transformation
- Applied Box-Cox transformation to the BMI column.
- Applied logarithmic transformation to insurance charges using `np.log1p()`.
- Compared distributions before and after transformations.
- Examined skewness to understand changes in data distribution.

### 3. Feature Engineering
- Created BMI categories using `pd.cut()`.
- Grouped customers into age categories.
- Created an age-smoking interaction feature.

### 4. Data Visualisation
- Created histograms with KDE curves.
- Used boxplots to compare insurance charges across BMI categories.
- Examined distributions of categorical variables.


## Libraries Installation

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

## How to Run

1. Clone or download this repository.
2. Install the required libraries.
3. Open Jupyter Notebook.
4. Open `insurance_eda.ipynb` and run the cells.

## Project Status

Completed as a beginner-level EDA learning project. Further improvements may be made as I continue developing my Data Science skills.

## Author
Siddhesh Jaiswar
Data analyst / Data Science 
