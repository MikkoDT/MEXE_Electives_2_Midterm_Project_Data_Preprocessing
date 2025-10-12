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
  <img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/83cfffb5-26bf-47d0-a69c-51155260e6fc" />
  </p>

**Insight:** 
  
 The dataset could indicate two distinct growth settings or time periods, according to the dual pattern.  Understanding possible environmental division in the experiment is made easier by identifying these groups.

<h2 align="center">KDE Plot: Humidity</h2>

**Description:**
  
  Kernel Density Estimate (KDE) plot visualizes the distribution of humidity values in the processed lettuce dataset. The filled blue area shows where humidity values are concentrated.
  
  <p align="center"> 
  <img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/662230b3-c5ac-497e-aecd-64e1f665d177" />
  </p>

**Insight:** 
  
  With the majority of humidity values dispersed equally over the range, the distribution seems to be quite symmetrical and homogeneous, suggesting that there are no notable peaks or skewness in the humidity levels.

<h2 align="center">Scatter Plot: Temperature vs Growth Days</h2>

**Description:**
  
  The scatter plot shows that growth days are evenly distributed at temperatures below 25°C but become more scattered and less frequent at higher temperatures. There is a visible decrease in data density as temperature increases.

<p align="center">
<img width="563" height="455" alt="image" src="https://github.com/user-attachments/assets/b0340c98-2111-4cc1-8686-ac16f542e199" />
</p>

**Insight:** 
  
  According to this pattern, the number of plants exposed to high temperatures decreased, and the duration of their growth grew less predictable. Higher temperatures have the potential to cause instability or stress, which could impact the steady growth of plants.
  
<h2 align="center">Pairplot: Temperature, Humidity, TDS, pH, Growth Days</h2>

**Description**

  This pairplot displays histograms for the distribution of each variable and scatterplots for pairwise relationships, comparing all numerical aspects against one another.

<p align="center">
<img width="1243" height="1275" alt="image" src="https://github.com/user-attachments/assets/674bd3dd-225d-48d2-99be-0686d0f784b6" />
</p>

**Insight:**

  Given how spread the scatterplots seem, it appears that most variable pairings do not have a strong linear relationship. This implies that factors like pH, TDS, temperature, and humidity might not be significantly influenced by one another.

<h2 align="center">Correlation Heatmap: Plant_ID, Temperature, Humidity, TDS, pH, Growth Days</h2>

**Description:**
  
  Variables with low correlation coefficients, including temperature, humidity, pH, plant ID, tds value, and growth days, are shown in the heatmap.  Temperature and Plant_ID had the strongest inverse relationship (-0.67).

<p align="center">
<img width="633" height="541" alt="image" src="https://github.com/user-attachments/assets/6a293654-92b6-4e79-8a6c-5ccf11cbc646" />
</p>

**Insight:** 
  
   Low direct linear relationships between the variables are shown by poor correlations.  Rather than being the result of causal effects, the negative correlation between plant ID and temperature may be due to variations in plant batches or environmental grouping.
  
<h2 align="center">Missingness Plot: All Dataset Variables</h2>

**Description:**

  The dataset's missing values are displayed in this figure. Each column represents a variable, while blue regions reflect available data.

<p align="center">
<img width="840" height="451" alt="image" src="https://github.com/user-attachments/assets/b10f1f61-7fe2-4103-a133-b4b16ddf9829" />
</p>

**Insight:**

  The graph is entirely filled in blue, suggesting that the dataset has no missing values. This indicates that there is no need for imputation and the dataset is clean and prepared for analysis.

<h2 align="center">Countplot: Plant ID (number of records per plant)</h2>

**Description:**
  
 The number of records for each plant at pH values between 6.0 and 6.8 is shown in the bar chart.  The majority of plants have several entries for various pH values, indicating a range of observations for each plant.
 
  <p align="center">
  <img width="2505" height="590" alt="image" src="https://github.com/user-attachments/assets/d2be40c0-4655-4b2b-a54e-cf525f002ae8" />
  </p>

**Insight:** 

  Consistent sampling and data gathering for every plant under various pH conditions is indicated by the balanced pattern.  This facilitates accurate pH effect analysis for the entire plant set.
  
<h2 align="center">Box Plot: Growth Days per Plant IDs</h2>

**Description:**

  With the help of medians, quartiles, and any outliers, this box plot illustrates the distribution of "Growth Days" for every plant ID.

<p align="center">
<img width="936" height="547" alt="image" src="https://github.com/user-attachments/assets/0a151aa4-342c-4400-9a49-116027d62781" />
</p>

**Insight:**

  The medians and ranges of the distributions for the various plant IDs are fairly comparable. This implies that there is little variation or outlier in the length of time that plants grow.

<h2 align="center">Temporal Plot (Line Plot): Date vs Temperature</h2>

**Description:**
  
 The line plot displays temperature trends over time for a number of plants, with the majority maintaining temperatures between 18 and 24°C and a small number (such as Plant IDs 15, 30, 45, and 60) maintaining higher temperatures between 30 and 33°C.
 
  <p align="center">
  <img width="991" height="590" alt="image" src="https://github.com/user-attachments/assets/b3e9afe9-dfd4-4811-b5fd-94fb0ac4a2a0" />
  </p>

**Insight:** 
  
  Some plants were exposed to different environmental circumstances or controlled setups, as shown by the variations.  Monitoring these fluctuations makes it easier to determine how particular temperature ranges impact plant performance over time.
  
<h2 align="center">Clustering: Temperature, Humidity, TDS, pH</h2>

**Description:**

  The results of applying a clustering algorithm (likely K-Means) to temperature and humidity are displayed in this scatterplot. A distinct cluster is represented by each color.

<p align="center">
<img width="702" height="547" alt="image" src="https://github.com/user-attachments/assets/bef07138-3379-4134-947b-173b471328be" />
</p>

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
- Upload the dataset.
- Run all cells in sequence or select Run all to execute the notebook.
- Save your progress in Google Drive and download the notebook to your device.
