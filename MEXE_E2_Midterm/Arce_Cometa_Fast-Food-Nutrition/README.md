<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/aeb9f9e0-2038-4ad8-baef-5f0064ac532c" />

---

## 1. Group Information
<p>Group Name : Preservation</p>
<p>Members : Brian Arce & Steven Cometa</p>
<p>Assigned Theme : Food</p>
<p>Topic : Leading Fast Food Chain Nutrition </p>

---

## 2. Project Overview

# 🍔 Leading Fast Food Chain Nutrition 
**Dataset Source:** [Kaggle - Fast Food Dataset](https://www.kaggle.com/datasets/joebeachcapital/fast-food)

<p>License/Attribution : Database Contents License (DbCL) v1.0</p>

## 🎯 Objectives

* To analyze and visualize nutritional content of menu items from leading fast food chains to identify trends in calories, fats, carbs, and proteins.  
* To determine which brands and food categories offer healthier or higher-calorie options.

---

## 3. Preprocessing Summary
* **Handling Missing Values:**
  * Numeric : filled with median values.
  * Categorical : filled with most frequent values.
* **Feature Engineering**
  * Added Ratios:
    * Protein/Calorie, Fat/Calorie, Carbs/Calorie
  * Shows nutrient density per calorie.
* **Aggregation**
  * Calculated mean/median nutrients per company.

---

## 4. Visualizations
### 1. Histogram: Calorie Distribution
<p>Description : Identify common calorie ranges.</p>
<img width="1000" alt="hist" src="https://github.com/user-attachments/assets/745bb0b2-1792-450e-bb52-cb467ea6061b"/>


---

### 2. KDE Plot: Protein v.s. Sugar
<p>Description : Reveals density of healthier vs. sweeter items across the dataset.</p>
<img width="1000" alt="kd" src="https://github.com/user-attachments/assets/b83c757e-2b87-4316-9eaa-7632db474554" />


---

### 3. Scatter Plot: Calories vs. Protein
<p>Description : Identifies whether higher calories correlate with higher protein content.</p>
<img width="1000" alt="scat" src="https://github.com/user-attachments/assets/b09a3f2c-15bf-48b2-a953-a1e96e40d0c4" />


---

### 4. Pairplot: Calories, Total Fat, Carbs, and Protein
<p>Description : Quick overview of relationships among major nutrients, useful for detecting trade-offs.</p>
<img width="1000" alt="pair" src="https://github.com/user-attachments/assets/7c89c21e-7762-402a-9792-550f22e5166f" />


---

### 5. Correlation Heatmap: Calories, Total Fat, Carbs, and Protein
<p>Description : Reveals correlation among major nutrients.</p>
<img width="1000" alt="corr" src="https://github.com/user-attachments/assets/a07adf95-c5d2-42f7-a91a-7b10272b274e" />


---

### 6. Missingness Plot: Missing data
<p>Description : Reveals where values are missing.</p>
<img width="1000" alt="miss" src="https://github.com/user-attachments/assets/72a4a4b4-b6d3-4427-9de2-1f9da8c10872" />


---

### 7. Count Plot: Average Calorie per Company
<p>Description : Shows which fast food chain generally serves higher-calorie foods.</p>
<img width="1000" alt="count" src="https://github.com/user-attachments/assets/73cd5027-3e9d-4fc7-b456-777f778151be" />


---

### 8. Box Plot: Sodium per Company
<p>Description : Highlights variability and outliers in sodium content across brands.</p>
<img width="1000" halt="box" src="https://github.com/user-attachments/assets/f576399b-533a-4ed5-b1b5-47f894ef260c" />


---

### 9. Bar Plot: Carbs Vs. Trans Fat
<p>Description : Shows how many trans fat there are in the carbs of the listed Items.</p>
<img width="1000" alt="bar" src="https://github.com/user-attachments/assets/406a1df3-d26a-43ed-9d59-e422b0a10bc0" />


---

### 10. Clustering: Protein Vs Total Fat
<p>Description : Shows which menu Items are healthy or not</p>
<img width="1000" alt="clust" src="https://github.com/user-attachments/assets/a8271c58-ea2d-4a42-9637-fce98f2cdbb5" />


---

## 5. Key Insights
<p>3–5 main findings from your data.</p>

---

## 6. How to Run
<p>1. Download then open the notebook in Google Colab</p>
<p>2. Install dependencies from requirements.txt.</p>
<p>3. Run All cells</p>
<p>4. Upload Data Set named 'FastFoodNutritionMenuV2.csv' found in the data folder</p>
