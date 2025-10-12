## :one: Group Information
- **Group Name:** NutriGPT
- **Members:**
    - Earl Yuan L. Balabag
    - Nina Mikaela C. Espina
- **Assigned Theme:** Food
- **Topic:** Food & Nutrition

## :two: Project Overview
- **Dataset Title:** Daily Food & Nutrition Dataset
- **Source (URL or reference):**  www.kaggle.com/datasets/adilshamim8/daily-food-and-nutrition-dataset
- **License/Attribution:** No License Specified / All Rights Reserved.
- **Objective:** 
    - <p align="justify">This project aims to analyze daily food intake and nutritional values to identify patterns in calories, protein, and fat across meals and food categories. It also uses clustering to group foods based on their nutritional profiles, providing insights for diet analysis and health-related applications.

## :three: Preprocessing Summary
### 🧹1. Handling Missing Values
   - <p align="justify"> This technique identifies and resolves gaps in the dataset caused by missing or incomplete entries. Missing values can distort analyses, so they are either filled using statistical methods (mean, median, mode) or removed if minimal.

### 🚨 2. Outlier Detection and Removal
  * <p align="justify"> Outlier detection locates data points that significantly deviate from the rest of the dataset. These anomalies are removed or corrected to prevent them from skewing statistical summaries and visualizations.

### ⚖️ 3. Feature Scaling / Normalization
   - <p align="justify"> Feature scaling adjusts the range of numeric features so they are comparable in magnitude. Normalization (e.g., Min-Max scaling) ensures all values fall within a standard range, improving the accuracy of visual analysis and machine learning models.

## :four: Visualizations
- Total: **10**  
- Short description + insight for each plot.  

## :five: Key Insights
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

## :six: How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
