# 🚔 Police Data Analysis using Pandas  

## 📌 Project Overview  
This project focuses on analyzing a real-world police check post dataset using **Python and Pandas**. The goal is to perform **data cleaning, transformation, and exploratory data analysis (EDA)** to extract meaningful insights about traffic stops, violations, and driver behavior.

---

## 📂 Dataset  
The dataset contains records of police stops, including:

- **Driver Gender** – Male/Female drivers  
- **Driver Age** – Age of the driver  
- **Violation** – Type of violation (e.g., Speeding)  
- **Search Conducted** – Whether a search was conducted  
- **Stop Duration** – Duration of the stop  
- **Country Name** – Column with missing values (removed during cleaning)  

---

## 🛠️ Technologies Used  

- 🐍 Python  
- 📊 Pandas  
- 📓 Jupyter Notebook  

---

## 🔧 Data Cleaning Steps  

- Identified missing values using `.isnull()`  
- Removed unnecessary column (`country_name`)  
- Converted categorical duration data into numerical values for analysis  

---

## 📊 Key Analysis & Insights  

### 1️⃣ Speeding Violations  
- Analyzed which gender was stopped more often for **speeding**  
- Used filtering and `value_counts()`  

### 2️⃣ Search Conducted Analysis  
- Checked whether **gender affects search probability**  
- Used `groupby()` and aggregation  

### 3️⃣ Stop Duration Analysis  
- Converted stop duration categories into numeric values  
- Calculated the **average stop duration**  

### 4️⃣ Age Distribution by Violation  
- Compared **driver age distribution across different violations**  
- Used `groupby()` and `describe()`  

---

## 📈 Sample Operations Performed  

- Filtering data  
- Grouping and aggregation (`groupby`)  
- Value counting  
- Data mapping and transformation  
- Descriptive statistics  

---

## 🎯 Key Learnings  

- Handling missing data effectively  
- Performing real-world data analysis using Pandas  
- Extracting insights using grouping and aggregation  
- Converting categorical data into numerical form for analysis  

---

## 📌 Conclusion  
This project demonstrates how **data analysis techniques** can be applied to real-world datasets to uncover patterns and insights. It highlights the importance of **data cleaning and transformation** before performing meaningful analysis.

---

## 🚀 Future Improvements  

- Add visualizations using **Matplotlib / Seaborn**  
- Build a dashboard for interactive insights  
- Apply machine learning for prediction analysis  

---
