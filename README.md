# 🧑‍💻 Employee Dashboard Analysis

This repository documents the **Employee Dashboard**, a Power BI solution that provides a consolidated view of employees, departments, and salaries within the company.

## 📋 Dashboard Overview

The dashboard was developed to facilitate Human Resources (HR) analysis, covering workforce distribution, management structure, geographical department allocation, and aggregated salary analysis.

## 📊 Key Visualizations

The dashboard is composed of the following main visualizations:

### 📈 Sum of Employees Quantity by Manager Name (Bar Chart)
Displays the number of employees reporting to each manager.

### 🗺️ Department–Location Relationship (Geographic Map)
Shows the geographical location of departments, color-coded by department (*Administration*, *Headquarters*, and *Research*).

### 🍩 Count of Employees by Department Name (Donut Chart)
Exhibits the percentage distribution of employees across departments.

### 💰 Sum of Salary by Gender (Bar Chart)
Indicates the total sum of salaries paid, segregated by gender (Male - M and Female - F).

## ⚙️ Data Transformations (Power Query)

The raw data was sourced from an **Azure** resource and processed within Power Query to ensure the necessary quality and structure for the dashboard's modeling and visualization.

### General Processing Steps:

1.  **Extraction & Typing:** Data was extracted from Azure. Headers were promoted, and data types (e.g., dates, currency values) were adjusted.
2.  **Cleaning & Standardization:** The address column was split into more specific components (Unit, Street, City, State). Text substitutions were performed to standardize names.
3.  **Table Structure:** Unnecessary columns were removed, and the remaining ones were reordered. First and last names were combined into a `Full_Name` column.
4.  **Final Organization:** Data was sorted by department number (**Dno**) and the final column typing was adjusted to optimize calculations in Power BI.

---
*This dashboard was built using **Power BI** with data sourced from **Azure**.* ☁️
