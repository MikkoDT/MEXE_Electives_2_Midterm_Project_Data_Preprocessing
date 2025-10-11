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
- Total: **10**  
- Short description + insight for each plot.  

<h2 align="center">KDE Plot: Humidity</h2>

**Description:**
  
  Kernel Density Estimate (KDE) plot visualizes the distribution of humidity values in the processed lettuce dataset. The filled blue area shows where humidity values are concentrated.

  <<img width="872" height="583" alt="image" src="https://github.com/user-attachments/assets/f2ff678c-6003-4688-9f2f-c258f81fbda7" />


**Insight:** 
  
  With the majority of humidity values dispersed equally over the range, the distribution seems to be quite symmetrical and homogeneous, suggesting that there are no notable peaks or skewness in the humidity levels.

<h2 align="center">Pairplot: Temperature, Humidity, TDS, pH, Growth Days</h2>

**Description**

  This pairplot displays histograms for the distribution of each variable and scatterplots for pairwise relationships, comparing all numerical aspects against one another.
  
<img width="774" height="617" alt="image" src="https://github.com/user-attachments/assets/ad28d767-4ddf-4b36-ada9-9d8d79c7ab76" />


**Insight:**

  Given how spread the scatterplots seem, it appears that most variable pairings do not have a strong linear relationship. This implies that factors like pH, TDS, temperature, and humidity might not be significantly influenced by one another.

<h2 align="center">Missingness Plot: All Dataset Variables</h2>

**Description:**

  The dataset's missing values are displayed in this figure. Each column represents a variable, while blue regions reflect available data.
  
<img width="523" height="282" alt="image" src="https://github.com/user-attachments/assets/8ad7c9ee-89b8-48c8-8267-f451b07646da" />


**Insight:**

  The graph is entirely filled in blue, suggesting that the dataset has no missing values. This indicates that there is no need for imputation and the dataset is clean and prepared for analysis.

<h2 align="center">Box Plot: Growth Days per Plant IDs</h2>

**Description:**

  With the help of medians, quartiles, and any outliers, this box plot illustrates the distribution of "Growth Days" for every plant ID.

<img width="585" height="341" alt="image" src="https://github.com/user-attachments/assets/3d91fed8-221d-4984-87aa-a7cb6336a6ae" />


**Insight:**

  The medians and ranges of the distributions for the various plant IDs are fairly comparable. This implies that there is little variation or outlier in the length of time that plants grow.

<h2 align="center">Clustering: Temperature, Humidity, TDS, pH</h2>

**Description:**

  The results of applying a clustering algorithm (likely K-Means) to temperature and humidity are displayed in this scatterplot. A distinct cluster is represented by each color.

<img width="436" height="340" alt="image" src="https://github.com/user-attachments/assets/4c841656-be6f-47a1-ac47-9eb0dcae36d7" />


**Insight:**

  The medians and ranges of the distributions for the various plant IDs are fairly comparable. This implies that there is little variation or outlier in the length of time that plants grow.

## 5. Key Insights
- (3–5 main findings from your data.)  
- Stable growing circumstances, with pH and temperature remaining within specific ideal parameters.
- Wide variations in humidity suggest setup or natural variations.
- Plant growth most likely depends on multi-factor interactions because there is no strong single-variable association with growth days.
- Data that is balanced but a little off—some plants have more records than others.
- Clusters display discrete condition groups, which may be helpful for optimizing growth in specific areas.


## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 

