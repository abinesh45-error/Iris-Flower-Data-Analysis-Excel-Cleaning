# Iris Flower Data Analysis and Excel Data Cleaning

## 1. Project Overview
This project performs Exploratory Data Analysis (EDA) and Excel Data Cleaning using Python in Google Colab. The main objective is to load a public dataset, read Excel files, check data types, clean incorrect data, and visualize the results.

## 2. Dataset Details
- **Dataset Name:** Iris Flower Dataset
- **Dataset Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

## 3. Dataset Column Description

| Column Name | Description |
|---|---|
| sepal_length | Length of sepal in cm |
| sepal_width | Width of sepal in cm |
| petal_length | Length of petal in cm |
| petal_width | Width of petal in cm |
| species | Type of Iris flower |

## 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- OpenPyXL

## 5. Project Implementation
1. Selected the Iris Flower Dataset from UCI Repository.
2. Imported the required Python libraries.
3. Checked Python and library versions.
4. Loaded the dataset using Pandas.
5. Displayed the first five rows using `df.head()`.
6. Checked dataset dimensions using `df.shape`.
7. Performed statistical analysis using `df.describe()`.
8. Created an Excel workbook with two sheets.
9. Read the Excel file using `pd.read_excel()`.
10. Read a named sheet using `sheet_name`.
11. Checked column data types.
12. Removed blank rows and corrected invalid values.
13. Created charts using Matplotlib.

## 6. Excel Data Cleaning
The Excel workbook contains two sheets:
- **IrisData:** Original flower dataset with sample data errors.
- **SpeciesSummary:** Average measurements for each flower species.

Data cleaning operations:
- Removed completely blank rows.
- Converted numeric columns into proper numeric data types.
- Identified and removed rows containing invalid numeric values.
- Reset the dataset index after cleaning.

## 7. Data Visualization
Two charts were created:

**Chart 1:** Petal Length vs Petal Width (Scatter Plot).

**Chart 2:** Average Petal Length by Flower Species (Bar Chart).

## 8. Findings
- The Iris dataset contains 150 original flower records and 5 columns.
- It contains three species: Setosa, Versicolor, and Virginica.
- Petal length and petal width show a relationship.
- Blank rows and incorrect values were identified and cleaned.
- Setosa flowers generally have smaller petals than the other species.

## 9. Conclusion
This project demonstrates data loading, Excel file handling, data type checking, data cleaning, exploratory data analysis, and visualization using Python libraries.

## 10. Project Files
- `Iris_Excel_Data_Analysis.ipynb` – Google Colab notebook.
- `Iris_Dataset.xlsx` – Excel workbook containing two sheets.
- `Iris_Cleaned_Dataset.xlsx` – Cleaned Excel dataset.

## 11. Author
Created as a Python Data Analysis and Excel Data Cleaning project.
