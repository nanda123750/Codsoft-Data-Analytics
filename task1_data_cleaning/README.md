# Task 1 - Data Cleaning and Preprocessing

## Objective
The objective of this task is to clean and preprocess the Titanic dataset by handling missing values, removing unnecessary data, and preparing the dataset for further analysis.

## Dataset
Titanic Dataset

## Tools and Libraries Used
- Python
- Pandas
- NumPy

## Steps Performed
1. Loaded the Titanic dataset.
2. Explored the dataset using:
   - df.head()
   - df.shape
   - df.columns
   - df.info()
   - df.describe()
3. Checked for missing values.
4. Checked for duplicate records.
5. Filled missing values in the **Age** column using the median.
6. Filled missing values in the **Embarked** column using the mode.
7. Dropped the **Cabin** column because it contained a large number of missing values.
8. Verified that no missing values remained.
9. Saved the cleaned dataset as **cleaned_dataset.csv**.

## Files Included
- task1.ipynb
- titanic.csv
- cleaned_dataset.csv
- README.md

## Output
A cleaned dataset named **cleaned_dataset.csv** was successfully generated and is ready for further analysis.