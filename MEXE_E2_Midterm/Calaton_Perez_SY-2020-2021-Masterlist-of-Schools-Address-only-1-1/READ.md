# 📑 Group README Template

Each group must include a `README.md` file inside their folder. Use this format:

## 1. Group Information
- **Group Name:** 404: School Not Found
- **Members:**  Marco Calaton and Megildo B. Perez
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

**1.Histogram**– Distribution of Schools by Region
- **Description:** Displays how many schools exist in each region across the Philippines.
- **Insight:** Regions IV-A and NCR have the highest number of schools, showing concentrated educational infrastructure in major urban areas.
<img width="859" height="534" alt="image" src="https://github.com/user-attachments/assets/35374b56-0666-428f-aa09-ad246021ea0a" />


**2. Bar Plot ** - Urban vs Rural School Distribution
- **Description:**Compares the number of schools located in urban and rural classifications.
- **Insight:**
  - Most schools are in partially urban areas.
  - Rural areas have the fewest schools.
  - Urban areas have a moderate number due to higher population density.
<img width="558" height="393" alt="image" src="https://github.com/user-attachments/assets/8a8ee944-cc80-433e-a6ee-5136cc1a008b" />


**3. Stacked Bar Chart** - Sector (Public/Private) by Region
- **Description:** Shows how public and private schools are distributed across each region.
- **Insight:** Public schools dominate in most regions, while private schools are more common in highly developed or city-centered areas.

<img width="859" height="534" alt="image" src="https://github.com/user-attachments/assets/657e36e4-0933-4e78-b1a7-07c0e6485426" />


**4. Grouped Bar Chart** - Urban/Rural Classification in Top 10 Municipalities
- **Description:** Highlights the urban vs rural breakdown among the top 10 municipalities with the most schools.
- **Insight:**
  - Urban areas like Quezon City and Cebu City have the most schools.
  - Partially urban areas such as Davao and Zamboanga also show high school counts.
  - Rural areas have very few schools across all top municipalities.
<img width="850" height="559" alt="image" src="https://github.com/user-attachments/assets/80d7d961-8da8-485e-881e-bddeeb38a7ea" />


**5. Heatmap** - Correlation Between Numerical Features
- **Description:**Displays the correlation between numerical features in the dataset, helping identify how strongly they are related to each other.
- **Insight:**
  - Only one numerical feature (BEIS School ID) is present.
  - The correlation value is 1.0, indicating a perfect self-correlation.
  - No other numeric variables are available for meaningful correlation analysis.
<img width="375" height="297" alt="image" src="https://github.com/user-attachments/assets/1d4ee58b-5264-4e98-b4eb-bfcd9bf41d98" />


**6. Missingness Plot** - Missing Data per Column (Data Quality Check)
- **Description:** Displays missing data across all dataset columns to check data completeness.
- **Insight:**
  - The heatmap shows no visible missing values.
  - Indicates that all columns are complete and well-maintained.
<img width="794" height="649" alt="image" src="https://github.com/user-attachments/assets/204ba3c6-a8fd-4a41-b1df-ff783f6f3f81" />


**7. Bar Chart** - Top 10 Divisions by Number of Schools
- **Description:** Displays the top 10 school divisions with the highest number of schools.
- Insight:
  - Iloilo has the most schools among all divisions.
  - Leyte, Cebu, and Bohol also show high school counts.
  - Cagayan and North Cotabato have fewer schools compared to other top divisions.
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/f802d160-b60b-4283-b050-a1f31e448e5b" />


**8. Box Plot** - School Distribution per Region by Urban/Rural.
- **Description:** Shows the distribution and variation of schools across regions, grouped by urban, rural, and partially urban classifications.
- **Insight:**
  - Partially urban areas have the widest school distribution in most regions.
  - Urban regions like NCR and Region IV-A show higher school density.
  - Rural areas generally have fewer schools and lower variation across regions
<img width="859" height="534" alt="image" src="https://github.com/user-attachments/assets/3a9e53c7-516b-410d-8dde-87a98c914ea0" />


**9. Line Plot** - Trend of Schools by Region (Ranked)
- **Description:** Shows the ranked trend of school counts by region, highlighting differences in the number of schools across the country.
- **Insight:**
  - Region IV-A has the highest number of schools.
  - Regions III, VI, and VII also show high school counts.
  - Car and Caraga have the fewest schools, indicating lower school density.
<img width="859" height="521" alt="image" src="https://github.com/user-attachments/assets/8c241f51-802f-4f0d-bc39-9d742e1f8ad3" />


**10. Scatter Plot (PCA)** - Clustering of Schools by Sector 
- **Description:** Displays the clustering of schools by sector (Public, Private, SUCs/LUCs) using PCA to show patterns and separation among categories in a 2D space.
- **Insight:**
  - Each school sector forms a distinct cluster, showing clear separation.
  - Public, private, and SUCs/LUCs schools have different attribute patterns.
  - Minimal overlap indicates consistent classification among sectors.
<img width="702" height="547" alt="image" src="https://github.com/user-attachments/assets/fbf647c9-0967-4a98-8674-60ec70936778" />


## 5. Key Insights
- **Regional Imbalance:** Educational infrastructure is unevenly distributed — urban regions have significantly more schools than rural ones, showing a gap in accessibility.
- **Urban Dominance:** Most schools are located in partially urban or urban settings, suggesting that population density and economic activity influence school concentration.
- **Public Sector Dependence:** The dominance of public schools indicates that many Filipino students rely on government-supported education, especially outside major cities.
- **Private School Clustering:** Private schools are concentrated in key metropolitan areas like NCR and Region IV-A, reflecting higher demand and income levels in those regions.
- **Rural Representation:** Although fewer in number, rural schools play a crucial role in reaching underserved communities, showing government effort to ensure inclusivity.
- **Data Consistency:** The cleaned dataset shows uniform capitalization and complete values, which strengthens the accuracy of the visualization and analysis.
- **Cluster Differentiation (PCA Result):** The PCA scatter plot indicates that each school sector (Public, Private, SUCs/LUCs) has distinct characteristics, meaning the data captures real structural differences between these types.
- **Educational Density Hotspots:** Regions IV-A, NCR, and Region III emerge as educational hubs, suggesting better access, infrastructure, and possibly higher educational quality.
- **Regional Outliers:** Regions like CAR and Caraga have significantly fewer schools, highlighting potential areas for educational investment or development.
## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`
- Run All cells
- Upload Data Set named 'SY-2020-2021-Masterlist-of-Schools-Address-only-1-1' found in the data folder
 
