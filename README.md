Flight Price EDA and Feature Engineering

Student Name: Akhil A. Shanbhag
USN: 4SF25CI016
Branch: CSE (AI & ML)
Section: 3C
Assignment: Milestone 2

Project Overview

This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering using a Flight Price dataset.

The objective is to understand the dataset, identify and clean data quality issues, explore patterns and relationships, create meaningful new features, and visualize the results using Python.

Dataset Details

- Dataset: Flight Price Dataset
- Format: CSV
- Original Records: 10,683
- Original Columns: 11
- Target Attribute: Price
- Source: Dataset provided for the course assignment.

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab
- Visual Studio Code

Tasks Performed

1. Dataset Understanding

- Loaded the dataset using Pandas.
- Inspected rows, columns and data types.
- Checked sample records and memory usage.

2. Data Cleaning

- Checked missing and null values.
- Identified and removed duplicate records.
- Handled inconsistent values.
- Converted columns into appropriate data types.
- Detected potential outliers.

3. Exploratory Data Analysis

- Univariate analysis.
- Bivariate analysis.
- Multivariate analysis.
- Histograms and box plots.
- Bar charts and scatter plots.
- Correlation heatmap.

4. Feature Engineering

Created meaningful features from existing attributes:

- Journey Day
- Journey Month
- Journey Weekday
- Departure Minutes
- Departure Hour
- Departure Period
- Arrival Minutes
- Arrival Hour
- Arrival Period
- Duration Minutes
- Duration Hours
- Stop Category
- Route City Count
- Route Key
- Journey Season

5. Final Analysis

- Validated engineered features.
- Analyzed relationships between variables.
- Exported cleaned and feature-engineered data into CSV files.

Repository Structure

4SF25CI016_3C/
│
├── MILESTONE2.ipynb
├── flight_price.xlsx
├── flight_price_original.csv
├── flight_price_cleaned_feature_engineered.csv
└── README.md

How to Run

1. Download or clone this repository.
2. Open "MILESTONE2.ipynb" using Google Colab or VS Code.
3. Upload or locate the original dataset.
4. Run all notebook cells sequentially.
5. The cleaned and feature-engineered CSV files will be generated automatically.

Conclusion

This project demonstrates the use of Python for data cleaning, exploratory data analysis, visualization and feature engineering.

The analysis helps identify patterns in flight ticket prices and creates useful additional features that can support further data analysis and machine learning applications.

---

Submitted as part of Milestone 2 – Exploratory Data Analysis and Feature Engineering.
