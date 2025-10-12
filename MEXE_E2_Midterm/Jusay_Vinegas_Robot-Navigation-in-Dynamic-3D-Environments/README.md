# 🦾 Jusay_Vinegas_Robot-Navigation-in-Dynamic-3D-Environments

---

## 📰 1. Group Information
- **✍️Group Name:N**

  
- **✊Members:**
👨🏻‍🎓: Jhun Kenji Jusay
👩🏻‍🎓: Dianne Mae Q. Vinegas

  
- **🤖Assigned Theme:Robotics**
- **🦿Topic:Robot Navigation in Dynamic 3D Environments**

--- 

## 📄 2. Project Overview
- **📉Dataset Title: Pathfinding Robot Navigation Dataset**  
- **Source (URL or reference): https://www.kaggle.com/datasets/ziya07/robot-navigation-in-dynamic-3d-environments**  
- **License/Attribution:**  
- **Objective:** This dataset evaluates the performance of pathfinding algorithms in robot navigation tasks across varying levels of environmental complexity and obstacle density. The aim is to identify the algorithm that delivers the most efficient, accurate, and reliable navigation performance under diverse conditions.
---

## 🪜 3. Preprocessing Summary
- List preprocessing steps you applied.
- Feature Engineering:
The raw coordinates of the start and destination positions (X, Y, Z) are not directly useful for analysis. They are converted into derived features such as the Shortest Possible Path and Pathfinding Efficiency (%), which offer more meaningful insights in each pathfinding algorithm performance.

- Outlier Removal:
Path Length (m) measures the robot’s actual travel distance, while the Shortest Possible Path represents the ideal minimum distance between start and destination points. Any data where the actual path is shorter than the shortest possible path is removed, as it is geometrically invalid. This ensures the dataset accurately reflects realistic robot movement and reliable pathfinding performance.


- Data Normalization:
Scaled all numerical features (coordinates, distances, counts, timings) to a common range for balanced model input and fair comparison.

- Encoding:
Applied one-hot encoding to categorical variables such as Pathfinding Algorithm and Pathfinding Success.

---

## 📊 4. Visualizations

<div/>

### 1. Histogram: Distribution of Path Length (m) by Pathfinding Success

<p align="center">
  <img src="https://github.com/user-attachments/assets/42dcc74e-8e18-46e2-82e6-f9ad5168ca63" width="90%" alt="Histogram">
</p>

<div/>

- Description: A histogram comparing the distribution of path lengths for successful vs unsuccessful paths.

<div/>

- Insight: Successful pathfinding tends to occur more frequently at shorter path lengths, implying that longer routes increase the chance of failure. 

---

### 2. KDE Plot: Distribution of Static and Dynamic Object Count
<p align="center">
  <img src="https://github.com/user-attachments/assets/5a6ce64d-dab2-4dfc-9ee9-e4ab7d532025" width="90%" alt="KDE Plot">
</p>

<div/>

- Description: A kernel density estimation plot showing the relationship between starting positions and dynamic object counts.

<div/>

- Insight: Regions with higher dynamic object counts are clustered in specific start zones, suggesting certain starting areas are more obstacle-dense and harder to navigate 

---

### 3. Scatter Plot: Pathfinding Efficiency (%) vs Path Length (m)
<p align="center">
  <img src="https://github.com/user-attachments/assets/d32e0032-f84b-4ae2-9d6b-2a0d160cfc6b"       width="90%"
       width="90%"
       alt="Scatter Plot">
</p>

<div/>

- Description: A scatter plot examining how path length relates to energy effeciency.

<div/>

- Insight: There's a inversely proportional correlation — as the path lenth increases, energy effeciency decreases, showing that longer travel distances consume more energy

---

### 4. Pair Plot: Static Object Count, Dynamic Object Count, Path Length, and Pathfinding Success
<p align="center">
  <img src="https://github.com/user-attachments/assets/272eca12-1e34-4e83-941f-61119161fefe"
    alt="Pair Plot">
</p>

<div/>

- Description: A pair plot showing relationships between several key parameters such as path length, effeciency, and collision rate.

<div/>

- Insight: Strong associations appear between shorter paths, higher effeciency, and fewer collisions — indicating well-optimized routes improve overall success.


---

### 5. Correlation Heatmap
<p align="center">
  <img src="https://github.com/user-attachments/assets/8e752a03-d32c-4436-9fe6-ec18e13aa1b4"
       width="90%"
       alt="Correlation Heatmap">
  
<div/>

- Description:

<div/>

- Insight: 

---

### 6. Missingness Plot: Missing Data Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/0c7e3444-56cc-4097-9c3d-a7643e7901b7"
       width="90%"
       alt="Missingness Plot">
</p>

<div/>

- Description:

<div/>

- Insight: 

---

### 7. Bar Plot: Computation Time (%) by Pathfinding Algorithm

<p align="center">
  <img src="https://github.com/user-attachments/assets/1af865f5-a7a3-4f69-a424-41c52266ca9e"
       width="90%"
       alt="Bar Plot">
</p>

<div/>

- Description:

<div/>

- Insight: 

---

### 8. Violin Plot: Distribution of Daily Success Rate(%) Across Pathfinding Algorithm

<p align="center">
  <img src="https://github.com/user-attachments/assets/a7bab035-2980-413c-8231-7219ca454833"
       width="90%"
       alt="Violin Plot">
</p>

<div/>

- Description:

<div/>

- Insight: 

--- 

### 9. Box Plot: Distribution of Collision Avoidance Rate (%) Across Pathfinding Algorithms

<p align="center">
  <img src="https://github.com/user-attachments/assets/40da3ca7-6339-444a-930b-63d7c7d16fc9"
       width="90%"
       alt="Box Plot">
</p>

<div/>

- Description:

<div/>

- Insight: 

--- 

### 10. Group HeatMap: Pathfinding Efficiency, Energy Efficiency,  Collision Avoidance Rate, Daily Success Rate, Computation Time, Pathfinding Algorithm

<p align="center">
  <img src="https://github.com/user-attachments/assets/c126ed10-674c-4132-bfe6-49836ad53022"
       width="90%"
       alt="Group HeatMap">
</p>

<div/>

- Description:

<div/>

- Insight:
.
---
 
## 🔑 5. Key Insights
- 3–5 main findings from your data.

<div/>

- The number of static and dynamic obstacles directly influences the robot’s pathfinding success rate. As obstacle density increases, the complexity of the navigation environment also rises, which can reduce the likelihood of successful path completion.

- The pathfinding algorithms MABC (Modified Artificial Bee Colony) and ABC (Artificial Bee Colony)
 exhibit comparable overall performance. However, MABC generally achieves slightly higher Pathfinding Efficiency and Success Rate, while maintaining noticeably lower computation time compared to ABC.

- The lack of strong correlation among the performance metrics can be attributed to the inherently nonlinear and complex nature of the pathfinding algorithms. Therefore, small changes in the environment can cause large, unpredictable changes in the resulting path.

## ⚙️ 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
