# Breast Cancer Data Analysis and Preprocessing

## Project Overview

This project focuses on analyzing and preprocessing a breast cancer dataset using Python. The main objective is to explore breast cancer-related patient information, understand the distribution of different clinical features, identify patterns in the dataset, and prepare the data for further machine learning applications.

The project involves data cleaning, exploratory data analysis (EDA), feature engineering, categorical encoding, correlation analysis, and transformation techniques to improve data quality and prepare a structured dataset.

## Objectives

- Analyze breast cancer-related patient data.
- Perform data cleaning and handle missing values.
- Explore the distribution of different variables.
- Identify patterns and relationships between clinical features.
- Perform feature engineering and categorical encoding.
- Analyze correlations between numerical variables.
- Apply log transformations where necessary.
- Export the preprocessed dataset for further analysis and machine learning.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Pickle

## Dataset Description

The dataset contains breast cancer-related clinical information, including the following attributes:

| Feature | Description |
|---|---|
| Class | Recurrence status |
| Age | Patient age group |
| Menopause | Menopause status |
| Tumor Size | Tumor size category |
| Inv Nodes | Number of involved lymph nodes |
| Node Caps | Node capsule information |
| Deg Malig | Degree of malignancy |
| Breast | Left or right breast |
| Breast Quad | Breast quadrant |
| Irradiant | Radiation treatment information |

## Project Workflow

### 1. Data Loading and Understanding
- Imported the dataset using Pandas.
- Assigned meaningful column names.
- Examined dataset dimensions, data types, and initial records.
- Identified unique values in categorical columns.

### 2. Data Cleaning
- Identified missing values represented by '?'.
- Examined missing-value proportions.
- Removed columns with missing information.
- Handled rows containing missing values.

### 3. Exploratory Data Analysis (EDA)
- Analyzed the distribution of recurrence-related variables.
- Visualized target variable distribution using count plots and pie charts.
- Explored relationships between recurrence status and different clinical features.
- Analyzed age, menopause, tumor size, involved lymph nodes, malignancy degree, and breast-related attributes.

### 4. Feature Engineering
- Converted age groups into numerical representations.
- Processed categorical variables.
- Performed feature transformations on selected variables.

### 5. Categorical Encoding
Applied numerical encoding to categorical features using mapping techniques.

Also used One-Hot Encoding with Pandas `get_dummies()` to convert categorical variables into numerical features.

### 6. Correlation Analysis
- Generated a correlation matrix.
- Visualized relationships between numerical variables using a Seaborn heatmap.
- Examined correlations among the dataset features.

### 7. Data Transformation
- Calculated skewness and kurtosis.
- Identified variables requiring transformation.
- Applied log and log1p transformations based on predefined conditions.
- Compared statistical measures before and after transformation.

### 8. Data Export
Saved the processed dataset using Python Pickle for future analysis and machine learning applications.

## Visualizations

The project includes:
- Target variable distribution.
- Pie chart of target variable proportions.
- Recurrence distribution across different classes.
- Age distribution analysis.
- Menopause distribution.
- Tumor size distribution.
- Involved lymph nodes distribution.
- Malignancy degree distribution.
- Breast distribution.
- Correlation heatmap.



