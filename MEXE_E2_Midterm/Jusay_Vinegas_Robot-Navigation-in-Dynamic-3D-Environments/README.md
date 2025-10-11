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
Path Length (m) measures the robot’s actual travel distance, while the Shortest Possible Path represents the ideal minimum distance between start and destination points. Any data where the actual path is shorter than the shortest possible path is removed, as it is geometrically invalid. This ensures the dataset accurately reflects realistic robot movement and reliable pathfinding performance.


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
