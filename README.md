# Company-data-analysis

Data cleaning and exploratory data analysis (EDA) of a messy HRIS export with 1,500 employee records and 17 columns.

## Data cleaning
- Converted salary, hours, rating and date columns to the correct types
- Handled missing values
- Removed invalid ages (kept 18 to 65)
- Standardized text in department, status and city columns

## Analysis
- Distribution of employees by department, status and city
- Average performance rating by city
- Average salary and overtime hours by department
- Employment status by department

## Key insights
- About 84% of employees are Active.
- Cairo has the largest share of employees (about 43%).
- IT has the highest average salary among departments.
- Operations has the highest average overtime (about 21 hours).

## Tools
Python, Pandas, NumPy, Jupyter Notebook

## How to run
1. Install the libraries:
   ```bash
   pip install pandas numpy openpyxl notebook
   ```
2. Update the path of `employees.xlsx` in the notebook (the dataset is not included).
3. Open `Company data analysis.ipynb` and run all cells.

## Author
**Jovany Emad**
[GitHub](https://github.com/jovanyemad606-jpg) · [LinkedIn](https://linkedin.com/in/jovany-emad-6538b03b2)
