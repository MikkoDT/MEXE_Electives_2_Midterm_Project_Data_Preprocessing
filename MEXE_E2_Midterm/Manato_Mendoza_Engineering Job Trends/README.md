# 🧠 Data-Driven Analysis of Engineering Job Trends and Skill Demands in the U.S. Tech Industry

---

## 1. Group Information
**<p>Group Name** : Trendineer </p> 
**<p>Members** : Charles Vazh Manato & Jancen Mendoza</p>
**<p>Assigned Theme** : Engineering</p>
**<p>Topic** : Analysis on Data Engineer Jobs </p>


---

## 2. Project Overview
**Dataset Title:** DataEngineer  
**Source:** [Kaggle – Data Engineer Jobs](https://www.kaggle.com/datasets/andrewmvd/data-engineer-jobs) 
**License/Attribution:** CC BY-SA 4.0 

**Objective:**  
To analyze job trends, salary patterns, career progression patterns, and regional differences in demand in the U.S. Data Engineering industry using data preprocessing and visualization techniques.
---

## 3. Preprocessing Summary
**Data Cleaning**

These steps ensure the dataset is free from errors, inconsistencies, and unusable formats.
- Removed placeholder values (“-1”) and converted them to NaN.
- Cleaned the Salary Estimate column by removing symbols and text labels.
- Extracted min, max, and average salary from salary strings.
- Standardized text fields (e.g., removing line breaks, fixing spacing).
- Verified company-related fields (Size, Revenue, Founded) for consistency.

**Data Transformation**

These steps convert raw data into structured, meaningful features.
- Created new numeric salary features: min_salary, max_salary, and avg_salary.
- Converted text columns to lowercase for uniformity.
- Converted categorical fields (Industry, Sector, Ownership Type, Easy Apply) into numeric encodings.
- Ensured proper data types for numeric and categorical columns.

**Handling Missing Values**

These steps ensure that missing information does not corrupt the analysis.
- Identified all missing values (including those hidden as “-1”).
- Replaced missing categorical values with NaN.
- Prepared the dataset for future imputation or removal strategies.

**Feature Engineering**

We created new meaningful information from existing columns.
- Generated the average salary, which becomes the target variable for linear regression.
- Prepared job descriptions for potential keyword extraction (skills frequency visualization).

**Visualization Preparation**

Transformations done specifically to support visual insights.
- Cleaned and formatted salary data for histograms and boxplots.
- Organized text data for keyword bar charts (e.g., Python, SQL, AWS counts).
- Structured numeric fields (Rating, Salary) for scatter plots and correlations.


---

## 4. Visualizations

### 1. **Histogram – Average Salary**  
  
 <img width="980" height="484" alt="Histogramplot" src="https://github.com/user-attachments/assets/f1a470ce-2916-4ff6-bd6c-73f676efe312" />

   This histogram shows that the salary distribution is slightly right-skewed, indicating that while most average salaries cluster around  $90Kto $130K, there is a longer tail of high-paying jobs pushing the average up.

---

### 2. **KDE Plot – Company Rating**  
   
   <img width="701" height="479" alt="KDEplot" src="https://github.com/user-attachments/assets/5b0c5f20-71b2-4ae8-bd13-657425dfe46e" />

   The KDE plot highlights that the vast majority of Data Engineer job postings originate from companies with high ratings, primarily concentrated between 3.5 and 4.5 stars.
   
---

### 3. **Violin Plot –  Salary Spread by Job Seniority** 
  
   <img width="984" height="484" alt="Barplot" src="https://github.com/user-attachments/assets/b4764600-30b8-4457-be97-02980cdecd66" />
   
  The violin plot clearly demonstrates a salary progression with seniority. Senior and Lead/Principal roles show a higher median salary and a wider spread (or greater variance) in their pay ranges compared to Mid-Level and Junior roles.

---


### 4. ** Bar Plot – Top Job Markets**  
   
   <img width="832" height="613" alt="pairplot2" src="https://github.com/user-attachments/assets/40f82cfe-b7b1-46d3-9593-e52f951e3812" />

This bar chart identifies the top job markets. California (CA) and Texas (TX) lead by volume, indicating they are the primary states for Data Engineer employment opportunities.
   
---

### 5. **Temporal Plot - Jobs by Company Founding Year**  
  
<img width="892" height="657" alt="Heatmap" src="https://github.com/user-attachments/assets/755332ca-9798-4560-b948-6935c83ec30e" />

 This plot shows the number of job posts originating from companies based on their founding year. It reveals a significant rising trend in job opportunities from younger companies (founded more recently), reflecting the rapid growth and expansion of the tech industry.

### 6. **Scatter Plot - Salary vs. Rating**  
  
<img width="926" height="483" alt="missingness" src="https://github.com/user-attachments/assets/d7779fbb-013e-491c-b126-6b5b68b5d42b" />


  The scatter plot visually confirms a weak linear relationship between a Company's Rating and its Average Salary offer. Higher-rated companies simply offer a wider, more competitive range of salaries across all seniority levels.
 
---

### 7. ** Pairplot - Salary, Rating and Founded Year**  
   
<img width="734" height="636" alt="Boxplot" src="https://github.com/user-attachments/assets/144e2f60-0a01-4721-b23c-2a7edb45bfaa" />

   The pairplot displays the pairwise relationships and individual distributions of Salary, Rating, and Founded Year. It serves as a comprehensive check, confirming the weak correlations observed individually.
  
---

### 8. **Correlation Heatmap - Salary, Rating And Founded Year**  
  
<img width="1286" height="682" alt="scatterplot" src="https://github.com/user-attachments/assets/80f5d71e-e406-49e5-a58a-144dc5b95911" />

  This heatmap provides a numerical view of linear relationships. As expected, Min, Max, and Avg Salary are highly correlated ( ≈1 ). Crucially, it shows that the correlation between Salary, Rating, and Founded Year is minimal ( ≈0 ), suggesting these features are largely independent.
  
---

### 9. **Group Heatmap - Salary by State and Seniority**  
  
<img width="984" height="484" alt="Temporal" src="https://github.com/user-attachments/assets/4b153ab8-e043-4434-8274-136179f06b4b" />

  This heatmap simultaneously shows the influence of two categorical factors on salary. It reveals that California (CA) and New York (NY) consistently offer the highest average salaries across most seniority levels.
  
---

### 10. **Clustering: Job Posts**  
   
<img width="692" height="551" alt="StaticCluster" src="https://github.com/user-attachments/assets/ca9a9a2f-1321-4c2f-adb2-5af0af7298a8" />

   
 K-Means clustering identifies four distinct market segments (clusters) based on the combined features of Avg Salary, Rating, and Founded Year. This allows for segmentation into groups like "High-Salary/High-Rating" companies versus "Mid-Salary/Lower-Rating" companies.

---

## 5. Key Insights
1. Data Engineer salaries cluster around $80K–$120K, with an overall average of about $100K.
2. High-paying roles consistently require skills like Python, SQL, AWS, and Spark.
3. Larger or well-established companies offer higher salaries, especially in IT, finance, and consulting sectors.
4. Higher company ratings generally align with higher salary ranges, indicating stronger employer quality.
5. Clustering shows clear job segments, separating senior high-salary roles, mid-level positions, and entry-level listings.

---

## 6. How to Run
<p>1. Download the file located at the "notebooks" folder then open the notebook in Google Colab</p>
<p>2. Install dependencies from requirements.txt.</p>
<p>3. Run All cells</p>
<p>4. Upload Data Set named 'dice_com-job_us_sample.csv' found in the data folder</p>
