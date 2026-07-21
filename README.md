# Data Cleaning and Preprocessing using Python (Pandas)

## Project Overview

This project demonstrates the complete data cleaning and preprocessing workflow using **Python (Pandas)**. The objective is to prepare a raw dataset for further analysis by identifying and handling missing values, removing duplicate records, standardizing text fields, correcting data types, and exporting the cleaned dataset.

## Dataset Details

* **Total Records:** 200
* **Total Columns:** 7

### Variables

* Applicant Name
* Email
* Phone
* Domain Applied
* University
* Application Date
* Status

Initially, all columns were stored as the **object** data type (text).

---

## Data Quality Assessment

### Missing Values

| Column         | Missing Values |
| -------------- | -------------: |
| Applicant Name |              9 |
| Email          |             10 |
| University     |             10 |
| Status         |             11 |

### Duplicate Records

* Duplicate rows identified: **8**

---

## Data Cleaning Process

### 1. Removed Duplicate Records

* Identified duplicate rows using Pandas.
* Removed all duplicate records from the dataset.

---

### 2. Handled Missing Values

* Removed records where **Applicant Name** was missing because applicant identification is essential.
* Filled missing values in the **University** column with **"Not Specified"**.
* Filled missing values in the **Status** column with **"Under Review"**.

---

### 3. Final Sample Size

After removing duplicate records and handling missing values:

* **Final Sample Size:** **174 records**

---

### 4. Standardized Text Fields

The **Domain Applied** column contained inconsistent values such as:

* data science
* Data Science
* WEB DEV
* Web Development
* web development
* ui ux
* ui/ux design

These were standardized into consistent categories:

* **Data Science**
* **Web Development**
* **UI/UX Design**
* **Digital Marketing**
* **Graphic Design**

The **University** and **Status** columns were also checked for consistency and standardized where necessary.

---

### 5. Corrected Data Types

#### Phone

* Converted the **Phone** column from object to string.
* Standardized phone numbers by removing spaces and hyphens.

#### Application Date

* Converted **Application Date** from object to datetime format.
* Standardized all dates into a consistent format (**YYYY-MM-DD**).

---

## Final Dataset

The cleaned dataset contains:

* No duplicate records
* No missing values in required fields
* Standardized categorical values
* Consistent phone number formatting
* Proper datetime format for application dates

---

## Technologies Used

* Python
* Pandas
* NumPy
* Google Colab / Jupyter Notebook

---

## Output

The final cleaned dataset was exported as:

```
cleaned_dataset.csv
```

---

## Learning Outcomes

This project demonstrates practical experience in:

* Data Cleaning
* Missing Value Treatment
* Duplicate Removal
* Text Standardization
* Data Type Conversion
* Exploratory Data Analysis (EDA)
* Data Preprocessing using Pandas

---

---

## Author

**Hajira Sajid**

This project was developed as part of my data science learning journey, demonstrating practical skills in data cleaning, preprocessing, and exploratory data analysis using Python and Pandas.
