# 🦾 Jusay_Vinegas_Robot-Navigation-in-Dynamic-3D-Environments

---

## 📰 1. Group Information
- **✍️Group Name:**

  
- **✊Members:**
👨🏻‍🎓: Jhun Kenji Jusay
👩🏻‍🎓: Dianne Mae Q. Vinegas

  
- **🤖Assigned Theme:Robotics**
- **🦿Topic:Robot Navigation in Dynamic 3D Envirnments**

--- 

## 📄 2. Project Overview
- **Dataset Title:**  
- **Source (URL or reference):**  
- **License/Attribution:**  
- **Objective:** (1–2 sentences about what you want to show with this dataset)  

---

## 🪜 3. Preprocessing Summary
- List preprocessing steps you applied.
- Feature Engineering:
Transformed raw coordinates (start and destination positions) into meaningful metrics like Shortest Possible Path and Pathfinding Efficiency (%) to better assess navigation performance.

- Outlier Removal:
Path Length (m) represents the actual distance traveled by the robot during navigation, while the Shortest Possible Path indicates the ideal minimum distance between the start and destination points. Unrealistic cases where the actual path length is shorter than the shortest possible path are considered invalid, as they violate geometric constraints. These entries are removed to ensure the dataset accurately reflects real robot movement and reliable pathfinding performance


- Data Normalization:
Scaled all numerical features (coordinates, distances, counts, timings) to a common range for balanced model input and fair comparison.

- Encoding:
Applied one-hot encoding to categorical variables such as Pathfinding Algorithm and Pathfinding Success.

---

## 📊 4. Visualizations
- Total: **10**  
- Short description + insight for each plot.  

---

## 🔑 5. Key Insights
- 3–5 main findings from your data.  

## ⚙️ 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
