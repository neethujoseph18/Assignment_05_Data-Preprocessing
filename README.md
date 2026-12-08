# Employee Data Preprocessing

## Project Overview

This project demonstrates a comprehensive data preprocessing workflow using Python. It addresses common data quality challenges such as missing values, duplicate records, inconsistent formatting, inappropriate values and outliers.

The project prepares an employee dataset for further data analysis and machine learning applications.

## Objective

The main objective of this project is to improve the quality, consistency, reliability and usefulness of the dataset through five key stages:

1. Data Exploration
2. Data Cleaning
3. Data Analysis
4. Data Encoding
5. Feature Scaling

## Dataset Description

The original employee dataset consists of **148 rows and 6 columns**.

| Feature | Description |
|---|---|
| Company | Name of the employee's company |
| Age | Age of the employee |
| Salary | Salary of the employee |
| Place | Geographical location of the employee |
| Country | Country of residence |
| Gender | Binary categorical representation (0 or 1) |

## Technologies and Libraries Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Imputation, encoding and feature scaling
- **Jupyter Notebook / Google Colab** – Development environment

## Project Workflow

### 1. Data Exploration

The dataset was explored to understand its structure, characteristics and data quality.

- Examined the dataset dimensions, column names and data types.
- Displayed the first and last records.
- Identified unique values and their counts in each feature.
- Performed descriptive statistical analysis.
- Renamed column names to lowercase for consistency.

### 2. Data Cleaning

Data cleaning was performed to improve the accuracy and consistency of the dataset.

#### Handling Inappropriate Values

Inconsistent company names and spelling errors were corrected.

| Original Value | Corrected Value |
|---|---|
| Tata Consultancy Services | TCS |
| Infosys Pvt Lmt | Infosys |
| Congnizant | CTS |
| Podicherry | Pondicherry |

Unnecessary whitespace was also removed from categorical values.

#### Duplicate Removal

Four duplicate records were removed during the initial cleaning process, reducing the dataset from 148 to 144 records.

#### Handling Zero Age Values

Six records containing zero as the age value were identified and replaced with NaN before imputation.

#### Outlier Detection

Outliers were investigated using:

- Box plots
- Interquartile Range (IQR) method

| Measure | Age | Salary |
|---|---:|---:|
| First Quartile (Q1) | 23 | 3030 |
| Third Quartile (Q3) | 40 | 8000 |
| IQR | 17 | 4970 |
| Lower Bound | -2.5 | -4425 |
| Upper Bound | 65.5 | 15455 |
| Number of Outliers | 0 | 0 |

No outliers were detected in the Age and Salary columns using the IQR method.

#### Handling Missing Values

Missing values were treated using the `SimpleImputer` class from Scikit-learn.

Skewness was calculated before selecting the appropriate numerical imputation strategy.

| Feature | Skewness | Distribution |
|---|---:|---|
| Age | 0.261518 | Approximately symmetrical |
| Salary | 0.185252 | Approximately symmetrical |

Since both numerical features were approximately symmetrical and contained no detected outliers, mean imputation was selected.

| Feature | Initial Missing Values | Imputation Method | Final Missing Values |
|---|---:|---|---:|
| Company | 8 | Mode | 0 |
| Age | 18 | Mean | 0 |
| Salary | 24 | Mean | 0 |
| Place | 14 | Mode | 0 |
| Country | 0 | Mode | 0 |
| Gender | 0 | Mode | 0 |

After cleaning, the dataset contained no missing values.

### 3. Data Analysis

#### Employee Filtering

Employees satisfying the following conditions were identified:

- Age greater than 40
- Salary less than 5000

A total of **15 employees** satisfied both conditions.

A scatter plot was created to visualize the relationship between Age and Salary among the filtered employees.

#### Employee Distribution by Place

The number of employees from each place was calculated using the `value_counts()` function and represented visually using a bar chart.

Mumbai recorded the highest employee count, followed by Calcutta.

| Place | Number of Employees |
|---|---:|
| Mumbai | 48 |
| Calcutta | 32 |
| Chennai | 14 |
| Delhi | 14 |
| Cochin | 13 |
| Noida | 8 |
| Hyderabad | 8 |
| Pondicherry | 3 |
| Pune | 2 |
| Bhopal | 1 |
| Nagpur | 1 |
| **Total** | **144** |

### 4. Data Encoding

Categorical variables were converted into numerical representations to make the dataset suitable for machine learning algorithms.

Two encoding techniques were implemented:

- Label Encoding
- One-Hot Encoding

| Feature | Encoding Technique |
|---|---|
| Company | One-Hot Encoding |
| Place | One-Hot Encoding |
| Country | Label Encoding |
| Gender | Already binary encoded |
| Age | Not required |
| Salary | Not required |

One-Hot Encoding was implemented using `pd.get_dummies()`, while Label Encoding was implemented using `LabelEncoder` from Scikit-learn.

After encoding, the dataset consisted of **144 rows and 18 numerical columns**.

### 5. Feature Scaling

Feature scaling was performed after data encoding to bring numerical features to comparable scales.

#### Standardization – StandardScaler

StandardScaler transforms nonconstant features to have:

- Mean of 0
- Population standard deviation of 1

The standardized dataset was stored in `df_standardized`.

#### Normalization – MinMaxScaler

MinMaxScaler transforms numerical features into a fixed range between 0 and 1.

The normalized dataset was stored in `df_normalized`.

Both scaling techniques were applied independently to the encoded dataset, retaining the original encoded column names.

## Data Visualizations

The following visualizations were created during the project:

| Visualization | Purpose |
|---|---|
| Age Box Plot | Identify potential outliers in Age |
| Salary Box Plot | Identify potential outliers in Salary |
| Scatter Plot | Visualize Age and Salary among filtered employees |
| Bar Chart | Represent employee distribution across different places |

## Key Findings

| Metric | Result |
|---|---|
| Original dataset dimensions | 148 × 6 |
| Duplicate records removed during initial cleaning | 4 |
| Zero age values replaced | 6 |
| Remaining missing values | 0 |
| Outliers detected in Age and Salary | 0 |
| Cleaned dataset dimensions | 144 × 6 |
| Employees aged above 40 with salary below 5000 | 15 |
| Number of unique places | 11 |
| Place with highest employee count | Mumbai (48) |
| Place with second-highest employee count | Calcutta (32) |
| Encoded dataset dimensions | 144 × 18 |
| Feature scaling techniques implemented | 2 |

## Project Structure

```
Employee-Data-Preprocessing/
│
├── Assignment05_DataPreprocessing(1).ipynb
├── Employee.csv
└── README.md
```

## How to Run the Project

### Step 1: Clone or download the repository

Download the repository to your local system.

### Step 2: Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 3: Load the dataset

Place the `Employee.csv` dataset in the same directory as the Jupyter Notebook.

Update the dataset path in the notebook:

```python
df = pd.read_csv("Employee.csv")
```

### Step 4: Run the notebook

Open the notebook using Jupyter Notebook or Google Colab and execute all cells sequentially.

## Limitations

- Mean imputation may reduce the variability of numerical features.
- Mode imputation may increase the frequency of the most common categories.
- Employee distribution by place includes imputed location values.
- The correction of Congnizant to CTS assumes that both represent the same company.
- Duplicate records were identified based on identical row values because the dataset does not contain a unique employee identifier.
- Country contains only one unique value and was retained to demonstrate Label Encoding.
- Feature scaling was applied to all encoded columns for demonstration purposes, although binary categorical features generally do not require scaling.
- The project focuses on data preprocessing rather than machine learning model development or evaluation.

## Conclusion

This project successfully demonstrates the importance of data preprocessing in preparing raw data for analysis and machine learning.

Through data exploration, cleaning, analysis, encoding and feature scaling, missing values and inconsistencies were addressed, duplicate records were removed, categorical variables were converted into numerical representations and features were transformed into comparable scales.

The resulting dataset is cleaner, more consistent and structured, providing a foundation for further data analysis and machine learning applications.

## Author

**Neethu Joseph**

Assignment 05 | Data Preprocessing

Academic Project | Python | Data Science | Machine Learning
