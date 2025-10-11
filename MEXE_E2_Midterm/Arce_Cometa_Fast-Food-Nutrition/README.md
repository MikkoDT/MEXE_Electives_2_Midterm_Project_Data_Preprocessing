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
#### <p align = "center">Histogram showing how calorie values are spread across all menu items.</p>
<img width="1000" alt="hist" src="https://github.com/user-attachments/assets/745bb0b2-1792-450e-bb52-cb467ea6061b"/>

#### <p align = "center">Most fast-food items fall between 100–400 calories, forming a right-skewed distribution. A smaller number of items exceed 800–1000 calories, representing large meals or combo items that significantly contribute to daily caloric intake.</p>

---

### 2. KDE Plot: Protein v.s. Sugar
#### <p align = "center">KDE Plot reveals density of healthier vs. sweeter items across the dataset.</p>
<img width="1000" alt="kd" src="https://github.com/user-attachments/assets/b83c757e-2b87-4316-9eaa-7632db474554" />

#### <p align = "center">The majority of food items cluster around low protein and low sugar, implying that most offerings are not rich in protein but still maintain modest sugar content. Few items provide both high protein and low sugar, indicating limited healthy or fitness-oriented options.</p>


---

### 3. Scatter Plot: Calories vs. Protein
#### <p align = "center">Scatter Plot dentifies shows how calories correlate with protein content.</p>
<img width="1000" alt="scat" src="https://github.com/user-attachments/assets/b09a3f2c-15bf-48b2-a953-a1e96e40d0c4" />

#### <p align = "center">There’s a positive correlation  higher-protein items tend to have more calories, suggesting that protein-rich meals are often also calorie-dense. Differences among companies are visible but generally follow the same nutritional pattern.</p>


---

### 4. Pairplot: Calories, Total Fat, Carbs, and Protein
#### <p align = "center">Pair plot shows a quick overview of relationships among major nutrients, useful for detecting trade-offs.</p>
<img width="1000" alt="pair" src="https://github.com/user-attachments/assets/7c89c21e-7762-402a-9792-550f22e5166f" />

#### <p align = "center">The plots reveal strong positive relationships between calories, total fat, and carbohydrates. Protein shows a weaker relationship, suggesting that most calories come primarily from fat and carbs, not protein.</p>

---

### 5. Correlation Heatmap: Calories, Total Fat, Carbs, and Protein
#### <p align = "center">Correlation Heatmap reveals correlation among major nutrients.</p>
<img width="1000" alt="corr" src="https://github.com/user-attachments/assets/a07adf95-c5d2-42f7-a91a-7b10272b274e" />

#### <p align = "center">Calories correlate strongly with Total Fat (0.83) and Carbs (0.67), confirming that fat contributes the most to total calorie count. Protein’s weaker correlation (0.73) shows it’s less dominant in calorie composition.</p>

---

### 6. Missingness Plot: Missing data
#### <p align = "center">Missingness Plot shows missing data counts per column after imputation.</p>
<img width="1000" alt="miss" src="https://github.com/user-attachments/assets/72a4a4b4-b6d3-4427-9de2-1f9da8c10872" />

#### <p align = "center">Most nutritional fields are complete after preprocessing, but “Calories from Fat” initially had substantial missing values. Proper imputation ensures the dataset remains reliable for analysis and modeling.</p>

---

### 7. Count Plot: Average Calorie per Company
#### <p align = "center">Count Plot compares  mean calorie content per fast-food brand.</p>
<img width="1000" alt="count" src="https://github.com/user-attachments/assets/73cd5027-3e9d-4fc7-b456-777f778151be" />

#### <p align = "center">McDonald’s and Burger King items have the highest average calories, followed by KFC. Meanwhile, Pizza Hut and Taco Bell have generally lower-calorie items, reflecting menu diversity and portion differences between companies.</p>

---

### 8. Box Plot: Sodium per Company
#### <p align = "center">Box plot shows sodium content distribution by company.</p>
<img width="1000" halt="box" src="https://github.com/user-attachments/assets/f576399b-533a-4ed5-b1b5-47f894ef260c" />

#### <p align = "center">Sodium levels vary widely, with McDonald’s and Wendy’s showing numerous high-sodium outliers. This reflects heavy seasoning and preservation, emphasizing how many fast-food meals exceed recommended sodium intake.</p>

---

### 9. Bar Plot: Carbs Vs. Trans Fat
#### <p align = "center">Bar Plot compares average carbohydrate and trans fat content across companies.</p>
<img width="1000" alt="bar" src="https://github.com/user-attachments/assets/406a1df3-d26a-43ed-9d59-e422b0a10bc0" />

#### <p align = "center">Burger King and Wendy’s stand out with higher trans fat averages, while KFC and McDonald’s show slightly lower levels. This suggests varying cooking oils or preparation methods that impact overall healthiness.</p>

---

### 10. Clustering: Protein Vs Total Fat
#### <p align = "center">Clustering shows nutritional groupings based on protein and total fat.</p>
<img width="1000" alt="clust" src="https://github.com/user-attachments/assets/a8271c58-ea2d-4a42-9637-fce98f2cdbb5" />

* #### Three Clusters:
  * #### Cluster 0 : High Protein, High Fat (burgers and premium items)
  * #### Cluster 1 : Low Protein, Low Fat (snacks or sides)
  * #### Cluster 2 : Moderate Protein and Fat (balanced meals)

---

## 5. Key Insights
### <p>1. Nutritional Composition</p>
#### Most fast-food items cluster around high calorie and high fat content, with relatively low protein-per-calorie ratios.

### <p>2. Company Comparison</p>
#### The average calorie and sodium levels vary significantly by company some brands consistently offer lower-calorie options, while others prioritize flavor at the cost of sodium content.

### <p>3. Nutrient Correlation</p>
#### The correlation heatmap shows strong positive relationships between calories, total fat, and carbohydrates, suggesting that high-calorie items generally contain more fat and carbs.

### <p>4. Nutrient Ratio Insights</p>
#### Derived features like Protein_per_Calorie and Fat_per_Calorie highlight that only a few menu items provide efficient protein sources, while most are fat-dense relative to calories.

### <p>5. Clustering Analysis</p>
#### The clustering reveals three distinct nutritional groups based on protein and fat content. These include low-fat/low-protein snacks, moderately balanced meals, and high-fat/high-protein items such as burgers and fried entrées.

---

## 6. How to Run
<p>1. Download then open the notebook in Google Colab</p>
<p>2. Install dependencies from requirements.txt.</p>
<p>3. Run All cells</p>
<p>4. Upload Data Set named 'FastFoodNutritionMenuV2.csv' found in the data folder</p>
