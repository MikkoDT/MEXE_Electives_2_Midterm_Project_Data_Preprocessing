# 🦾 Jusay_Vinegas_Robot-Navigation-in-Dynamic-3D-Environments

---

## 📰 1. Group Information
- **✍️Group Name:N**

  
- **✊Members:**
👨🏻‍🎓: Jhun Kenji Jusay
👩🏻‍🎓: Dianne Mae Q. Vinegas

  
- **🤖Assigned Theme:Robotics**
- **🦿Topic:Robot Dynamic**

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
- Total: **10**  
- Short description + insight for each plot.
<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/e0507a39-559e-4d67-8c2a-e66d22b5cee9" />

<img width="612" height="547" alt="image" src="https://github.com/user-attachments/assets/d435ffda-fe82-421e-9ffa-5f011f7c7072" />

---

## 🔑 5. Key Insights
- 3–5 main findings from your data.  

## ⚙️ 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
