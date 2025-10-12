<h1 align="center">MIDTERM OUTPUT</h1>

<p align="center">
  <font size="3"><em>Robotic Operations Performance</em></font>
</p>

## 1. Group Information  
Group Name: **CarML·AI** </br>
Members: **Bea Carmela V. Pasumbal** </br>
Assigned Theme: **Robotics**  
Topic: **Robotic Operations Performance**  

---

## 2. Project Overview  
Dataset Title: **Robotic Operations Performance Dataset**  
Source: **https://www.kaggle.com/datasets/ziya07/robotic-operations-performance-dataset**  
License/Attribution: **CC0: Public Domain**

**Objective:**  
To analyze the performance and operational patterns of robotic systems across different tasks, sensor types, and environmental conditions using key performance and categorical indicators.

---

## 3. Preprocessing Summary  
The following preprocessing steps were applied to prepare the data for visualization and analysis:

1. **Data Reduction** — removed non-essential identifiers (`Robot_ID`, `Component_ID`) and columns that contain redundant or already represented information (`Sensor_Data`) that do not directly contribute to analysis.  
2. **Categorical Variable Encoding** — converted categorical data into numerical form for analysis (`Human_Intervention_Needed`, `Obstacle_Detected`, `Defect_Detected`, `Environmental_Status`)
3. **Outlier Detection and Handling** — detected and removed outliers using the **Interquartile Range (IQR)** method for numerical features (`Accuracy (%)`, `Processing_Time (s)`, `Energy_Consumption (kWh)`)

---

## 4. Visualizations

Below are the 10 visualizations included in the analysis. Each plot includes a brief description and insight.  

### 1. Histogram — `Sensor_Type`, `Accuracy (%)`  
 - Shows the distribution of robot accuracy across various sensor types.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/e665d421-df7f-4f08-bd38-28265be4fafc" width="800">

<p align="center"> Most readings fall within a similar high-accuracy range, with some variation in frequency across sensor types; thus, no sensor type performs drastically worse or better overall.

---

### 2. KDE Plot — `Processing_Time (s)`  
 - Displays the probability density of processing times.  

**Insight:** The density curve reveals that most tasks share a common processing-time range and a moderate spread and there are fewer runs at the extreme low and high ends.

---

### 3. Scatter Plot — `Accuracy (%)`, `Processing_Time (s)`, `Energy_Consumption (kWh)`  
 - Visualizes the relationship between accuracy, speed, and energy use.

**Insight:** Points are fairly scattered rather than forming a clear line, indicating no strong linear relationship between processing time and accuracy; task types occupy overlapping but slightly shifted regions.

---

### 4. Pairplot — `Sensor_Type`, `Accuracy (%)`, `Processing_Time (s)`, `Energy_Consumption (kWh)`  
 - Provides a multi-dimensional view of relationships among sensor types and performance metrics.  
**Insight:**  Pairwise plots show mostly weak, dispersed relationships between metrics; sensor-type coloring highlights subtle clusters where certain sensors tend to group together in the metric space.

---

### 5. Correlation Heatmap — `Accuracy`, `Processing Time`, `Energy Consumption`, `Environmental Status`, `Human Intervention Needed`, `Obstacle Detected`, `Defect Detected`
 - Highlights correlations among key performance variables.  

**Insight:** The correlation matrix shows generally low correlation values between most pairs, indicating that no single variable has a strong linear association with another across the dataset.

---

### 6. Missingness Plot — All Dataset Columns  
 - Visualizes missing data patterns within the dataset.

**Insight:** The missingness visualization indicates that columns are effectively complete—there are no prominent gaps or patterns of missing data to address.

---

### 7. Count Plot — `Sensor_Type`, `Task_Type`  
 - Compares the frequency of task and sensor combinations.  

**Insight:** The count plot reveals which task types are most frequent and how sensor usage is distributed across tasks; task-sensor pairings show clear differences in prevalence.

---

### 8. Violin Plot — `Sensor_Type`, `Energy_Consumption (kWh)`
 - Shows the energy consumption distribution across sensor types. 

**Insight:** The violins show distributional differences in energy consumption by sensor type; some sensor types have greater variability, while others are more tightly concentrated.

---

### 9. Temporal Plot — `Energy_Consumption (kWh)`, `Human_Intervention_Needed`, `Defect_Detected`  
 - Illustrates performance-related occurrences over time.  

**Insight:** Runs with detected defects generally show higher or more irregular energy use, while tasks without defects or interventions tend to have steadier consumption patterns.

---

### 10. Grouped Heatmap — `Task_Type`, `Obstacle_Detected`, `Accuracy (%)`
 - Displays average accuracy grouped by task type and obstacle detection status.  

**Insight:** The heatmap highlights which task type and obstacle detection combinations have relatively higher or lower average accuracy; color contrasts reveal where performance differs when obstacles are present versus absent.

---

## 5. Key Insights  

- Robotic accuracy remains consistently high across sensor types.  
- Processing times show moderate variability, but no strong trade-off with accuracy.
- Energy consumption patterns vary slightly by sensor type.  
- Environmental and operational conditions do not exhibit strong linear influence on performance metrics.  
- Tasks encountering obstacles or defects show more irregular energy and accuracy behavior.

---

## 6. How to Run

1. Open the notebook in Google Colab.
2. Install dependencies from requirements.txt.

