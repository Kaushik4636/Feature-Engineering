# Feature Engineering: Employee Data Pipeline

A comprehensive Python-based pipeline designed to transform a raw, inconsistent employee dataset into a model-ready feature set. This project demonstrates advanced data cleaning, statistical imputation, and diverse categorical encoding techniques.

---

## 🚀 Project Overview

The objective of this project is to handle a *messy dataset* containing mixed-type columns, outliers, and missing values.  

The pipeline implements a structured **7-stage process** to ensure data integrity and feature relevance.

---

## 🛠️ Key Technical Features

### 🔹 Data Standardisation
- Custom regex and parsing logic to clean:
  - **SALARY** (currency strings)
  - **AGE** (outliers)
  - **GENDER** (inconsistent labels)

### 🔹 Advanced Imputation
- **Grouped Mean**: Filling performance scores based on departmental averages  
- **Median / Mode**: Statistical filling for skewed numeric and categorical data  
- **Time-Series Logic**: Forward and backward filling for loan approval status  

### 🔹 Feature Encoding
- **Ordinal Encoding**:
  - Education levels
  - Performance ratings mapped to logical hierarchies  
- **One-Hot Encoding**:
  - High-cardinality features such as *City* and *Department*

### 🔹 Outlier Treatment
- Applied **IQR Capping (Winsorization)** to handle extreme salary values

### 🔹 New Feature Creation
- `Tenure_Years`
- `Salary_Per_Year_Exp`
- `Exp_Age_Ratio`

---

## 📂 Pipeline Structure

1. **Exploration**
   - Dataset shape analysis  
   - Null percentage tracking  

2. **Cleaning**
   - Duplicate removal  
   - String-to-numeric conversion  

3. **Imputation**
   - Strategy-based missing value handling  

4. **Encoding**
   - Transforming categorical variables into numeric formats  

5. **Outlier Handling**
   - Detection using IQR and Z-score  
   - Treatment via capping  

6. **Binning**
   - Age and salary segmentation:
     - Equal-width binning  
     - Equal-frequency binning  

7. **Final Export**
   - Selection of optimized features  
   - Creation of `df_final` (model-ready dataset)

---

## 💻 Tech Stack

- **Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **Environment:** Google Colab / Jupyter Notebook  

---

## 📈 Results

- Final dataset contains:
  - ✅ Zero missing values  
  - ✅ Fully numeric feature set  
  - ✅ Optimized inputs for machine learning models  

---

## 📌 Conclusion

This project serves as a strong demonstration of real-world **feature engineering skills**, including data cleaning, transformation, and preparation for machine learning pipelines.

---
