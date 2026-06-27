# 📊 Employee Data Cleaning & Preprocessing using Excel Power Query

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-107C41?style=for-the-badge)
![Data Cleaning](https://img.shields.io/badge/Data_Cleaning-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

This project demonstrates a complete **data cleaning and preprocessing workflow** using **Microsoft Excel Power Query**.

The original employee dataset contained several real-world data quality issues, including:

- Missing values
- Invalid placeholder values
- Mixed date formats
- Combined columns
- Inconsistent phone numbers

The objective was to clean, transform, validate, and standardize the dataset to make it suitable for business reporting and further analysis.

---

## 🎯 Project Objectives

- Improve overall data quality
- Standardize inconsistent data
- Handle missing values
- Validate data integrity
- Prepare the dataset for reporting and dashboard creation

---

# 🛠 Tools Used

- Microsoft Excel
- Power Query
- GitHub

---

# 📂 Dataset Information

| Attribute | Value |
|-----------|-------|
| Dataset | Employee Records |
| Records | 1,021 |
| Columns | 12 |
| Tool | Excel Power Query |

---

# 🚨 Data Quality Issues Identified

| Issue | Status |
|--------|--------|
| Salary contained `N/A` values | ✅ Fixed |
| Mixed Join_Date formats | ✅ Fixed |
| Missing Age values | ✅ Reviewed |
| Department and Region combined | ✅ Fixed |
| Invalid Phone Numbers | ✅ Validated |

---

# 🔄 Data Cleaning Process

### ✔ Salary Cleaning

- Replaced `N/A` with `null`
- Converted Salary into Number

---

### ✔ Join_Date Standardization

The Join_Date column contained both:

- Excel Serial Dates
- Text Dates

A conditional transformation was used to convert all values into a consistent Date format.

---

### ✔ Missing Age Values

- Identified 211 missing values
- Preserved missing values instead of replacing them with estimated data

---

### ✔ Department & Region

Split the combined `Department_Region` column into:

- Department
- Region

---

### ✔ Phone Validation

Validated phone numbers based on digit length without modifying the original data.

---

# 📈 Final Dataset Summary

| Metric | Value |
|--------|------:|
| Total Records | 1,021 |
| Total Columns | 12 |
| Duplicate Rows Removed | 0 |
| Missing Age Values | 211 |
| Salary Issues Fixed | ✅ |
| Join_Date Standardized | ✅ |
| Department Split | ✅ |
| Phone Validation Completed | ✅ |

---

# 💼 Skills Demonstrated

- Data Cleaning
- Data Validation
- Data Transformation
- Data Profiling
- Power Query
- Data Quality Assessment
- ETL Concepts
- Business-Oriented Data Preparation

---

# 📁 Project Structure

```
Employee-Data-Cleaning-PowerQuery/
│
├── data/
│   ├── Employee_Data_Raw.xlsx
│   └── Employee_Data_Clean.xlsx
│
├── documentation/
│   └── Data_Cleaning_Report.pdf
│
├── screenshots/
│   ├── Raw_Data.png
│   ├── Power_Query.png
│   └── Cleaned_Data.png
│
└── README.md
```

---

# 📸 Project Screenshots

## Original Dataset

> Add your screenshot here

---

## Power Query Transformations

> Add your screenshot here

---

## Final Cleaned Dataset

> Add your screenshot here

---

# 🎯 Business Impact

After completing the cleaning process:

- Improved overall data quality
- Standardized inconsistent date formats
- Increased dataset usability
- Prepared the dataset for business reporting
- Enabled future dashboard development in Power BI

---

# 🚀 Future Improvements

- Develop an interactive Power BI dashboard
- Perform exploratory data analysis (EDA)
- Create HR KPIs
- Generate executive reports
- Automate data refresh using Power Query

---

# 👨‍💻 Author

**Manav Patel**

- 🎓 B.Tech Information Technology
- 📍 Vadodara, Gujarat, India

### Connect with me

- LinkedIn: https://www.linkedin.com/in/manav-patel-6b646b311
- GitHub: https://github.com/manavpatel17

---

⭐ If you found this project helpful, feel free to star the repository.
