## 1. Group Information
- **Group Name:**
  - Plantita/to 
- **Members:**
  - Capuno, Raphael Juno
  - Del Rio, Francine Faith
- **Assigned Theme:**
  - Plants
- **Topic:**
  - Lettuce Growth Days Analysis

## 2. Project Overview
- **Dataset Title:** Lettuce Growth Days Analysis
- **Source (URL or reference):** [https://www.kaggle.com/datasets/cvronao/covid19-philippine-dataset](https://www.kaggle.com/datasets/jurijsruko/lettuce)
- **License/Attribution:**  Apache 2.0
- **Objective:** The dataset aims to investigate the environmental factors that affect lettuce plant growth rate over time, including temperature, humidity, TDS, and pH level. Analyzing trends and connections between growth days and environmental factors is its goal in order to maximize lettuce production.

## 3. Preprocessing Summary
   - Handling Missing Values it is essential because incomplete data can create bias and distort statistical relationships. By filling or removing missing entries, the dataset becomes consistent and usable for downstream analysis without introducing artificial patterns.
   - Data Type Conversion ensures that each variable behaves according to its nature: numerical values can be processed mathematically, dates can be sorted chronologically, and categorical values can be grouped meaningfully. Without proper conversion, even simple analyses like correlations or plots could yield misleading interpretation
   - Outliner Removal focuses on data pieces that don't fit within the typical range of environmental or biological plausibility. These points may be the consequence of infrequent patterns, data input errors, or sensor problems. Eliminating them fixes the statistical distribution, improves trend clarity, and keeps models from being distorted by high but non-representative data.

## 4. Visualizations
<h2 align="center">Histogram: Temperature</h2>

**Description:**
  
  Two separate temperature groups can be seen in the histogram: one around 18–25°C and another around 29–33°C.  This shows that temperature measurements were taken in two distinct settings or environmental situations.
  
  <p align="center"> 
  <img width="876" height="597" alt="Screenshot 2025-10-12 030520" src="https://github.com/user-attachments/assets/810c04e3-7b6b-400c-a5ef-bcbd445eb837"/>
  </p>

**Insight:** 
  
 The dataset could indicate two distinct growth settings or time periods, according to the dual pattern.  Understanding possible environmental division in the experiment is made easier by identifying these groups.

<h2 align="center">KDE Plot: Humidity</h2>

**Description:**
  
  Kernel Density Estimate (KDE) plot visualizes the distribution of humidity values in the processed lettuce dataset. The filled blue area shows where humidity values are concentrated.
  
  <p align="center"> 
  <img width="872" height="583" alt="image" src="https://github.com/user-attachments/assets/f2ff678c-6003-4688-9f2f-c258f81fbda7" />
  </p>

**Insight:** 
  
  With the majority of humidity values dispersed equally over the range, the distribution seems to be quite symmetrical and homogeneous, suggesting that there are no notable peaks or skewness in the humidity levels.

<h2 align="center">Scatter Plot: Temperature vs Growth Days</h2>

**Description:**
  
  The scatter plot shows that growth days are evenly distributed at temperatures below 25°C but become more scattered and less frequent at higher temperatures. There is a visible decrease in data density as temperature increases.

<p align="center">
<img width="711" height="577" alt="Screenshot 2025-10-12 030544" src="https://github.com/user-attachments/assets/78338626-3d34-4df1-839e-ac8f28dd7a88" />
</p>

**Insight:** 
  
  According to this pattern, the number of plants exposed to high temperatures decreased, and the duration of their growth grew less predictable. Higher temperatures have the potential to cause instability or stress, which could impact the steady growth of plants.
  
<h2 align="center">Pairplot: Temperature, Humidity, TDS, pH, Growth Days</h2>

**Description**

  This pairplot displays histograms for the distribution of each variable and scatterplots for pairwise relationships, comparing all numerical aspects against one another.

<p align="center">
<img width="774" height="617" alt="image" src="https://github.com/user-attachments/assets/ad28d767-4ddf-4b36-ada9-9d8d79c7ab76" />
</p>

**Insight:**

  Given how spread the scatterplots seem, it appears that most variable pairings do not have a strong linear relationship. This implies that factors like pH, TDS, temperature, and humidity might not be significantly influenced by one another.

<h2 align="center">Correlation Heatmap: Plant_ID, Temperature, Humidity, TDS, pH, Growth Days</h2>

**Description:**
  
  Variables with low correlation coefficients, including temperature, humidity, pH, plant ID, tds value, and growth days, are shown in the heatmap.  Temperature and Plant_ID had the strongest inverse relationship (-0.67).

<p align="center">
<img width="798" height="684" alt="Screenshot 2025-10-12 030610" src="https://github.com/user-attachments/assets/87fd0e85-3e4e-42ab-a807-d94ea331d171" />
</p>

**Insight:** 
  
   Low direct linear relationships between the variables are shown by poor correlations.  Rather than being the result of causal effects, the negative correlation between plant ID and temperature may be due to variations in plant batches or environmental grouping.
  
<h2 align="center">Missingness Plot: All Dataset Variables</h2>

**Description:**

  The dataset's missing values are displayed in this figure. Each column represents a variable, while blue regions reflect available data.

<p align="center">
<img width="774" height="617" alt="image" src="https://github.com/user-attachments/assets/8ad7c9ee-89b8-48c8-8267-f451b07646da" />
</p>

**Insight:**

  The graph is entirely filled in blue, suggesting that the dataset has no missing values. This indicates that there is no need for imputation and the dataset is clean and prepared for analysis.

<h2 align="center">Countplot: Plant ID (number of records per plant)</h2>

**Description:**
  
 The number of records for each plant at pH values between 6.0 and 6.8 is shown in the bar chart.  The majority of plants have several entries for various pH values, indicating a range of observations for each plant.
 
  <p align="center">
  <img width="1723" height="410" alt="Screenshot 2025-10-12 030633" src="https://github.com/user-attachments/assets/14c22ab1-ca2c-40bb-8a33-d3b9a09174c8" />
  </p>

**Insight:** 

  Consistent sampling and data gathering for every plant under various pH conditions is indicated by the balanced pattern.  This facilitates accurate pH effect analysis for the entire plant set.
  
<h2 align="center">Box Plot: Growth Days per Plant IDs</h2>

**Description:**

  With the help of medians, quartiles, and any outliers, this box plot illustrates the distribution of "Growth Days" for every plant ID.

<p align="center">
<img width="774" height="617" alt="image" src="https://github.com/user-attachments/assets/3d91fed8-221d-4984-87aa-a7cb6336a6ae" />
</p>

**Insight:**

  The medians and ranges of the distributions for the various plant IDs are fairly comparable. This implies that there is little variation or outlier in the length of time that plants grow.

<h2 align="center">Temporal Plot (Line Plot): Date vs Temperature</h2>

**Description:**
  
 The line plot displays temperature trends over time for a number of plants, with the majority maintaining temperatures between 18 and 24°C and a small number (such as Plant IDs 15, 30, 45, and 60) maintaining higher temperatures between 30 and 33°C.
 
  <p align="center">
  <img width="1237" height="722" alt="Screenshot 2025-10-12 030713" src="https://github.com/user-attachments/assets/969b100e-dedc-41c3-9997-51280e813145" />
  </p>

**Insight:** 
  
  Some plants were exposed to different environmental circumstances or controlled setups, as shown by the variations.  Monitoring these fluctuations makes it easier to determine how particular temperature ranges impact plant performance over time.
  
<h2 align="center">Clustering: Temperature, Humidity, TDS, pH</h2>

**Description:**

  The results of applying a clustering algorithm (likely K-Means) to temperature and humidity are displayed in this scatterplot. A distinct cluster is represented by each color.

<p align="center">
<img width="774" height="617" alt="image" src="https://github.com/user-attachments/assets/4c841656-be6f-47a1-ac47-9eb0dcae36d7" />
<p align="center">

**Insight:**

  The medians and ranges of the distributions for the various plant IDs are fairly comparable. This implies that there is little variation or outlier in the length of time that plants grow.

## 5. Key Insights
- Stable growing circumstances, with pH and temperature remaining within specific ideal parameters.
- Wide variations in humidity suggest setup or natural variations.
- Plant growth most likely depends on multi-factor interactions because there is no strong single-variable association with growth days.
- Data that is balanced but a little off—some plants have more records than others.
- Clusters display discrete condition groups, which may be helpful for optimizing growth in specific areas.


## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 

