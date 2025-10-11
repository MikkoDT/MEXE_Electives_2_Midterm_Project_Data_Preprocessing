# Engineering Graduate Salary Analysis

## 1. Group Information
- **Group Name:**  
  Engineering Graduate Salary Analysis  
- **Members:**  
  - Hernandez, Jhonas  
  - Ogayon, Neil John M.  
- **Topic:**  
  Engineering Graduate Salary  

---

## 2. Project Overview
- **Dataset Title:**  
  Engineering Graduate Salary  

- **Source:**  
  [Kaggle – Engineering Graduate Salary Dataset](https://www.kaggle.com/datasets/lovishbansal123/engineering-graduate-salary?resource=download)  

- **License/Attribution:**  
  Data belongs to the respective Kaggle uploader. Used for educational purposes.  

- **Objective:**  
  Analyze factors affecting engineering graduate salaries by field, experience, and location, and visualize salary trends to guide career decisions and wage negotiation.  

---

## 3. Preprocessing Summary
- **Steps Applied:**
  - Loaded CSV dataset and inspected structure.
  - Cleaned messy strings and missing values.
  - Converted salary and experience columns to numeric format.
  - Standardized categorical labels (e.g., engineering fields, universities).
  - Applied normalization using `MinMaxScaler` and `StandardScaler`.
  - Reduced dimensionality using PCA (Principal Component Analysis) for pattern visualization.  

- **Feature Engineering:**
  - Created derived metrics (e.g., normalized salary index).
  - Encoded categorical data for correlation analysis.
  - Generated experience-based features for salary trend modeling.  

---

## 4. Visualizations
Total: **10**

| # | Visualization | Description | Insight |
|---|----------------|-------------|----------|
| 1 | Salary distribution histogram | Shows spread of graduate salaries | Salaries skewed toward lower range. |
| 2 | Boxplot by engineering field | Compares salary variation per field | CS and IT fields show higher medians. |
| 3 | Bar chart of top universities | Average salary per university | Certain universities yield better-paying jobs. |
| 4 | Salary vs. experience scatterplot | Relationship of experience to salary | Positive correlation between experience and pay. |
| 5 | Correlation heatmap | Pairwise correlation of numerical features | Salary strongly tied to experience and location. |
| 6 | PCA biplot | Visualizes feature clustering | Distinct grouping by field and pay range. |
| 7 | Salary vs. location bar chart | Regional salary differences | Metro areas offer higher starting pay. |
| 8 | Pairplot (Seaborn) | Multi-variable distribution view | Confirms relationships between salary and other variables. |
| 9 | KDE plot of salary by degree type | Density comparison | Master’s graduates earn noticeably more. |
| 10 | Experience level barplot | Frequency of graduates per experience tier | Most graduates are early career (0–2 years). |

---

## 5. Key Insights
1. Salary increases significantly with experience and education level.  
2. Computer, Electrical, and IT-related fields offer higher median pay.  
3. Top-tier universities consistently yield better salary outcomes.  
4. Location strongly affects pay — urban centers provide higher wages.  
5. Feature scaling and PCA confirm distinct patterns between field clusters.  

---

## 6. How to Run
1. Open the notebook in **Google Colab**.  
2. Upload the dataset (`Engineering_graduate_salary.csv`).  
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
