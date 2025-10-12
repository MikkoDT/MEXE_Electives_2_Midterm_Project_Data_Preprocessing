## 1. Group Information
- **Group Name: Corona Chronicles**  
- **Members:**
  - Mendoza, Mark Jason 
  - Pangilinan, Von Mathew
- **Assigned Theme:**
  - Illness
- **Topic:**
  - COVID-19 Cases In The Philippines

## 2. Project Overview
- **Dataset Title:**
  - Covid 19 Cases In The Philippines
- **Source (URL or reference):** https://www.kaggle.com/datasets/cvronao/covid19-philippine-dataset
  
- **License/Attribution:** Data files © Original Authors  
- **Objective:** The objective of this analysis is to explore COVID-19 case trends in the Philippines by examining confirmed cases, deaths, and recoveries across regions and time. This aims to provide meaningful insights into the spread, impact, and progression of the pandemic within the country. 

## 3. Preprocessing Summary
  <p align="justify"> Data Cleaning - The dataset was checked for inconsistencies and unnecessary information. Duplicate entries and irrelevant records were removed to ensure that only valid COVID-19 case data were retained for analysis.
    
   Feature Selection – Only the most relevant columns such as date, location, confirmed cases, deaths, and recoveries were kept. This reduction eliminated unrelated variables and simplified the dataset for clearer insights. 
   
   Handling Missing Data – Missing or incomplete values were addressed by either filling them with appropriate defaults  or removing rows with insufficient data. This ensured accuracy and consistency throughout the dataset.
</p>

## 4. Visualizations

### 1. Daily Trends: Cases, Recoveries, Deaths (Temporal Plot)
**Description:** Displays the progression of daily cases, recoveries, and deaths over time.  
**Insight:** Case numbers spiked sharply during outbreak peaks, with recoveries following at a slower pace. Deaths remained comparatively low, highlighting high survival rates.

---

### 2. Age Group Distribution (Histogram)
**Description:** Shows how cases are distributed across age groups.  
**Insight:** Most infections occurred among working-age adults, reflecting greater exposure risks compared to children or the elderly.

---

### 3. Top 10 Provinces by Cases (Horizontal Bar Plot)
**Description:** Identifies provinces with the highest reported cases.  
**Insight:** Highly urbanized and densely populated provinces had the most cases, linking infection spread to population concentration.

---

### 4. Age vs. Date Announced (Scatter Plot by Status)
**Description:** Plots patient age against case announcement date, categorized by outcome (recovered, death, active).  
**Insight:** While younger patients made up most cases, severe outcomes (deaths) were concentrated among older age groups, consistent with global COVID-19 patterns.

---

### 5. Age by Outcome (Box Plot)
**Description:** Compares age distribution for recovered, active, and deceased cases.  
**Insight:** Median age for deaths was much higher than for recoveries, reinforcing age as a key mortality risk factor.

---

### 6. Announcements Over Time (2D KDE Plot)
**Description:** Heat-density plot of case announcements by date and age.  
**Insight:** Middle-aged adults were most represented during outbreak peaks, while reports among children and elderly were less dense.

---

### 7. Pair Plot of Numeric Features
**Description:** Pairwise relationships among numeric variables (age, timing, outcomes).  
**Insight:** Clear patterns showed age linked to death probability, while timing variables revealed clustered outbreak waves.

---

### 8. Correlation Heatmap (Age, Recovery, Death)
**Description:** Correlation matrix of age and outcomes.  
**Insight:** Age showed strong positive correlation with death and negative correlation with recovery, validating age as a key epidemiological predictor.

---

### 9. Missingness Plot (Across Columns)
**Description:** Visualizes missing vs. complete data across key variables.  
**Insight:** Certain fields recovery/death dates were often missing, requiring careful handling to avoid bias in results.

---

### 10. Province vs. Status (Group Heatmap)
**Description:** Heatmap comparing province-level distributions of active, recovered, and death cases.  
**Insight:** Some provinces had disproportionately high active cases, suggesting differences in healthcare response, outbreak timing, or case detection efficiency.

---


## 5. Key Insights
1. **Case Concentration in Urban Areas**  
The dataset shows that most COVID-19 cases were concentrated in highly urbanized regions, particularly the National Capital Region (NCR). This indicates a strong link between population density and the spread of the virus.  

2. **Mortality and Recovery Trends**  
 While the number of deaths remained significantly lower than confirmed cases, recovery rates steadily improved over time. This suggests that healthcare response and patient management measures became more effective as the pandemic progressed.  

3. **Peak Case Periods**  
A major spike in reported cases occurred during the mid-2021 Delta variant wave, marking the highest surge compared to previous months. This reflects the impact of more transmissible variants on case acceleration.  

4. **Regional Disparities**  
Regions with larger and denser populations consistently reported higher case counts compared to rural provinces. This disparity highlights the importance of healthcare infrastructure and preparedness in highly populated areas.  

5. **Decline After Vaccination Rollout**  
From late 2021 onward, the data reveals a gradual decline in new cases, coinciding with the national vaccination campaign and stricter public health interventions. This suggests that vaccination significantly contributed to controlling the spread.

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 

