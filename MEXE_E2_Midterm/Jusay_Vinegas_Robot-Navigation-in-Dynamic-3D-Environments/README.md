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
- Total: **10**  
- Short description + insight for each plot.
<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/e0507a39-559e-4d67-8c2a-e66d22b5cee9" />

<img width="612" height="547" alt="image" src="https://github.com/user-attachments/assets/d435ffda-fe82-421e-9ffa-5f011f7c7072" />

<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/287b9f80-de4b-4fe2-853d-86acb3d9b30c" />

<img width="896" height="770" alt="image" src="https://github.com/user-attachments/assets/68546d10-6ef2-4c9b-9c39-859b38ea89e1" />


<img width="1466" height="989" alt="image" src="https://github.com/user-attachments/assets/e99e1d44-fb38-4a58-bcac-e1ce3827d75b" />


<img width="1122" height="837" alt="image" src="https://github.com/user-attachments/assets/50f4c981-42c2-49c8-8807-9fba21bef677" />

<img width="695" height="547" alt="image" src="https://github.com/user-attachments/assets/57db264b-6140-4b66-a117-6c0912c49507" />

<img width="686" height="547" alt="image" src="https://github.com/user-attachments/assets/f481b93d-3ee7-40a8-8120-46499dbce5be" />

<img width="708" height="547" alt="image" src="https://github.com/user-attachments/assets/d686316a-b864-45a3-996f-483891547fb3" />

<img width="902" height="590" alt="image" src="https://github.com/user-attachments/assets/14dfcefa-d481-499d-a278-4aaeeaa66e11" />


---

## 🔑 5. Key Insights
- 3–5 main findings from your data.  

## ⚙️ 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
