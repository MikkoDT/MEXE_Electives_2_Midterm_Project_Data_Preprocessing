# 🏋🏻💪Midterm Project: Daily Food Nutrition Dataset💪🏋🏻
## :one: 📔 Group Information
- **Group Name:** NutriGPT
- **Members:**
    - Earl Yuan L. Balabag
    - Nina Mikaela C. Espina
- **Assigned Theme:** Food
- **Topic:** Food & Nutrition

---

## :two: 📖 Project Overview
- **Dataset Title:** Daily Food & Nutrition Dataset
- **Source (URL or reference):**  www.kaggle.com/datasets/adilshamim8/daily-food-and-nutrition-dataset
- **License/Attribution:** No License Specified / All Rights Reserved.
- **Objective:** 
    - <p align="justify">This project aims to analyze daily food intake and nutritional values to identify patterns in calories, protein, and fat across meals and food categories. It also uses clustering to group foods based on their nutritional profiles, providing insights for diet analysis and health-related applications.

---

## :three: 💻 Preprocessing Summary
### 🧹1. Handling Missing Values
   - <p align="justify"> This technique identifies and resolves gaps in the dataset caused by missing or incomplete entries. Missing values can distort analyses, so they are either filled using statistical methods (mean, median, mode) or removed if minimal.

### 🚨 2. Outlier Detection and Removal
  * <p align="justify"> Outlier detection locates data points that significantly deviate from the rest of the dataset. These anomalies are removed or corrected to prevent them from skewing statistical summaries and visualizations.
  
### ⚖️ 3. Feature Scaling / Normalization
   - <p align="justify"> Feature scaling adjusts the range of numeric features so they are comparable in magnitude. Normalization (e.g., Min-Max scaling) ensures all values fall within a standard range, improving the accuracy of visual analysis and machine learning models.

---

## :four: 📋 Visualizations
### 📊 1. Histogram – Distribution of Calories across all Food Items 
* Shows the distribution of calories across all food items.
<p align="center"><img width="773" height="471" alt="image" src="https://github.com/user-attachments/assets/f2750023-027f-4d2f-9f43-f10afa1feec5" />
<p align="center"> The data suggests that food items are distributed roughly equally across all the standardized calorie bins between the minimum (0.0) and maximum (1.0) values. The average standardized calorie value for a food item in this dataset is 0.5.
    
---
    
### 📈 2. KDE Plot – Distribution of Protein and Carbohydrates
* Visualizes the smooth probability distribution of proteins or carbohydrates.
<p align="center"> <img width="779" height="471" alt="image" src="https://github.com/user-attachments/assets/f108940d-2229-428b-9582-e8f8dc21df72" />
<p align="center"> The data suggests that once standardized to a 0-to-1 scale, the relative frequency of the food items at any given level of protein is nearly identical to the relative frequency of food items at the same level of carbohydrates. Both nutrients exhibit a highly uniform distribution.

---

### 🥩 3. Scatter Plot – Calories vs. Protein
* This scatter plot shows the relationship between calorie content and the amount of protein consumed with each food item.
<p align="center"> <img width="1120" height="532" alt="image" src="https://github.com/user-attachments/assets/10829c69-7889-450b-b949-f102068eb388" />
<p align="center"> The scatter plot shows the relationship between calorie content and protein levels across different meal types (Breakfast, Lunch, Snack, and Dinner). The points appear widely dispersed, indicating no strong linear relationship between calories and protein content. Meals of all types span a similar range of calorie and protein values, suggesting that meal classification is not primarily determined by nutritional composition but likely by portion size or timing.

---

### 🍱 4. Pairplot – Relationships between Calories, Protein, Fat, Carbohydrates.
* Reveals pairwise relationships among calories, protein, fat, and carbohydrates.
<p align="center"><img width="986" height="1023" alt="image" src="https://github.com/user-attachments/assets/24fbf966-299c-48f9-9ea3-1c26c692cdf9" />
<p align="center">The pairplot shows that all four nutrients are fairly evenly distributed, with no strong patterns or correlations between them. This suggests a diverse dataset where calorie, protein, fat, and carbohydrate contents vary independently across different food items.

---

### 🔥 5. Correlation Heatmap – Correlation between Calories, Protein, Fat, Sodium, Sugars, etc.
* Highlights correlations between key nutrients like calories, protein, fat, sodium, and sugars.
<p align="center"><img width="738" height="641" alt="image" src="https://github.com/user-attachments/assets/ba7591fe-d88f-4550-bdb0-dfa7fea32d7c" />
<p align="center">The correlation heatmap shows that all the nutrient variables have very weak or near-zero correlations with each other. This means that in this dataset, changes in one nutrient (e.g., Calories) do not strongly influence or predict changes in others. Essentially, each nutritional attribute appears to vary independently, suggesting that the food items are diverse in composition rather than following consistent nutritional patterns.

---

### 🧩 6. Missingness Plot – Check missing data across all nutrition columns.
* Identifies missing values across nutritional columns in the dataset.
<p align="center"><img width="2083" height="1054" alt="image" src="https://github.com/user-attachments/assets/07018c7f-c5af-449a-b4f7-c15751e239ac" />
<p align="center">The missingness plot confirms that the nutrition dataset is fully complete, with no null or missing entries detected across all 14 variables and 10,000 records.

---

### 🥗 7. Bar Plot – Average Calories per Food Category (Meat, Fruits, etc.).
* Compares average calorie content across food categories.
<p align="center"><img width="984" height="584" alt="image" src="https://github.com/user-attachments/assets/b6319b07-f365-410a-824b-90a88bc41aa3" />
<p align="center">The bar plot shows the average calorie content per food category. From the chart, all categories appear to have comparable average calorie values, with slight variations between them.
This indicates that calorie distribution across food types in the dataset is relatively balanced, suggesting no single category (like Meat or Snacks) dominates in terms of caloric density.

---

### 🎻 8. Violin Plot – Distribution of Protein Intake by Meal Type (Breakfast, Lunch, Snack, etc.).
* Shows the distribution of protein intake by meal type.
<p align="center"> <img width="984" height="583" alt="image" src="https://github.com/user-attachments/assets/a7e2beee-2cef-4720-9390-0471acb1af1c" />
<p align="center"> The violin plot displays the distribution of protein intake across meal types (Lunch, Breakfast, Snack, Dinner). Each “violin” shape shows how protein values are spread within that meal category. The distributions appear similar in shape and spread, suggesting that protein intake remains fairly consistent across different meals. Each meal type shows a wide range of protein values—from low to high, indicating no extreme variation in protein content between meals.

---

### 📉 9. Temporal Plot – Calories trend over Date.
* Tracks calorie trends over time by date.
<p align="center"> <img width="1184" height="584" alt="image" src="https://github.com/user-attachments/assets/5ba9b5c0-caea-41b2-aabd-819a80a9d3c2" />
<p align="center"> The chart indicates day-to-day variability in calorie averages, but no major long-term trend in calorie levels across the year. It suggests that calorie intake (or measurement) fluctuates frequently but stays within a relatively stable range.

---

### 🧮 10. Clustering Plot – Cluster foods based on nutrition (e.g., Calories, Protein, Fat).
* Groups foods into clusters based on nutritional similarity.
<p align="center"> <img width="719" height="735" alt="image" src="https://github.com/user-attachments/assets/78a205cd-653d-4679-bfa4-39b9ffe4a724" />
<p align="center"> The foods are clearly separated into distinct clusters, indicating that the algorithm successfully identified groups of foods with similar nutritional profiles. High-protein foods (blue) occupy the upper region, reflecting higher protein and fat values. High-calorie foods (red) are located toward higher calorie values while maintaining moderate protein and fat levels. Meanwhile, low-calorie groups (pink and cyan) cluster in the lower regions of calories, protein, and fat, demonstrating relative differences within the dataset.

---

## :five: 🗝️ Key Insights
### Consistent Nutrient Intake Across Meals
  - <p align="justify"> Protein, fat, and calorie distributions are fairly consistent across Breakfast, Lunch, Dinner, and Snack, with no single meal type dominating nutrient intake.
### Relative Nutritional Clusters
  - <p align="justify"> Foods can be grouped into clusters based on their normalized nutritional values, highlighting relative differences such as higher protein, higher calorie, or higher fat items.
### Stable Daily Calorie Trends
  - <p align="justify"> Temporal analysis shows that average daily calorie intake remains relatively stable, with minor fluctuations likely due to special meals or logging variations.
### High-Calorie Food Categories
  - <p align="justify"> Certain food categories, such as meats and processed items, contribute disproportionately to calorie intake compared to fruits and vegetables.
### Normalized Data Limits Absolute Interpretation
  - <p align="justify"> Because all features are normalized, insights are relative within the dataset, making clustering and comparisons meaningful in context but not in absolute nutritional units.  

---

## :six: ⚙️ How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
