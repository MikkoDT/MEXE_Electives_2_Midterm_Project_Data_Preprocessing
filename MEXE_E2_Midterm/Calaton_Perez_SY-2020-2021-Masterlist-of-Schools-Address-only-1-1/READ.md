# 📑 Group README Template

Each group must include a `README.md` file inside their folder. Use this format:

## 1. Group Information
- **Group Name:**
- **Members:**  Calaton and Perez
- **Assigned Theme:** School
- **Topic:** SY-2020-2021-Masterlist-of-Schools-Address-only-1-1

## 2. Project Overview
- **Dataset Title:**   SY-2020-2021-Masterlist-of-Schools-Address-only-1-1
- **Source (URL or reference):**  https://www.kaggle.com/datasets/bwandowando/deped-philippine-school-masterlist-2020-21
- **License/Attribution:**  CC0: Public Domain
- **Objective:** To analyze and visualize the distribution, classification, and characteristics of Schools across different regions, divisions, and municipalities in the Philippines. This project aims to uncover patterns in location types, sector classification, and regional educational presence  

## 3. Preprocessing Summary
#### **Handling Missing Values**

###### To ensure data consistency, missing entries in key columns are replaced using appropriate strategies:

- Street Address → replaced with "missing"

- Barangay → replaced with "missing"

- Other categorical columns (Region, Division, District, Municipality, Legislative District, Sector, Urban/Rural,
School Subclassification, Modified Curricural Offering Classification) → replaced with "missing"

##### This process ensures no null values remain in the dataset, allowing smoother encoding and analysis later on.

### **Feature Encoding**

##### Categorical features are transformed into numerical form to make them compatible with machine learning models.

- Columns to encode:
Region, Division, District, Municipality, Legislative District, Barangay, Sector, Urban/Rural,
School Subclassification, and Modified Curricural Offering Classification

- Encoding Method:
Apply One-Hot Encoding using OneHotEncoder from sklearn.preprocessing to represent each category as a binary vector.

### **Data Cleaning and Standardization**

- Textual Features (School Name, Street Address):

  - Trim extra spaces and convert to proper case (capitalize first letters).

  - These are textual identifiers, so they are not numerically standardized.

- Numerical Feature (BEIS School ID):

  - Retained as an identifier (not scaled).

  - Can be excluded from modeling if not needed.

- Categorical Features:

  - Clean inconsistent capitalization (e.g., “urban” → “Urban”).

  - Ensure uniform formatting across all text-based columns.

## 4. Visualizations
- Total: **10**  
- Short description + insight for each plot.  

## 5. Key Insights
- Most schools are concentrated in urbanized and densely populated regions such as NCR and Region IV-A.
- Public schools dominate nationwide, but private schools are clustered in major cities.
- Rural education access remains present but comparatively limited.
- Data completeness varies—some fields like District and Subclassification are inconsistently reported.
- Categorical data diversity supports cluster differentiation, as seen in PCA projections.
## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`
