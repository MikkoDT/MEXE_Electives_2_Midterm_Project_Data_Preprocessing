
## 1. Group Information
- **Group Name: Corona Chronicles**<img
  align=right
  width="675" 
  height="2056" 
  alt="stock-vector-bacteria-and-virus-pixel-art-set-germ-and-microbe-collection-infectious-pathogen-bit-sprite-2218646087"
  src="https://github.com/user-attachments/assets/d82ec5b1-3ee5-4dec-92ba-e6dc5c8afdd3" 
  style="margin-left:2000px;"
  />
- **Members:**
  - Mendoza, Mark Jason 
  - Pangilinan, Von Mathew
- **Assigned Theme:**
  - Illness
- **Topic:**
  - COVID-19 Cases In The Philippines

## 2. Project Overview
- **Dataset Title:**
  - Case_Information
- **Source (URL or reference):** https://www.kaggle.com/datasets/cvronao/covid19-philippine-dataset
  
- **License/Attribution:** Data files © Original Authors  
- **Objective:** The objective of this analysis is to explore COVID-19 case trends in the Philippines by examining confirmed cases, deaths, and recoveries across regions and time. This aims to provide meaningful insights into the spread, impact, and progression of the pandemic within the country. 

## 3. Preprocessing Summary
  <p align="justify"> 
    
   **Data Cleaning** - The dataset was checked for inconsistencies and unnecessary information. Duplicate entries and irrelevant records were removed to ensure that only valid COVID-19 case data were retained for analysis.
    
   **Encoding Categorical Features** – Only the most relevant columns such as date, location, confirmed cases, deaths, and recoveries were kept. This reduction eliminated unrelated variables and simplified the dataset for clearer insights. 
   
   **Handling Missing Values** – Missing or incomplete values were addressed by either filling them with appropriate defaults  or removing rows with insufficient data. This ensured accuracy and consistency throughout the dataset.
</p>

## 4. Visualizations

### 1. Daily Trends: Cases, Recoveries, Deaths (Temporal Plot)
**Description:** Displays the progression of daily cases, recoveries, and deaths over time.


<img width="960" height="540" alt="newplot (1)" src="https://github.com/user-attachments/assets/be0894a4-fdab-40dd-9331-b3fab7ea7234" />


**Insight:** Case numbers spiked sharply during outbreak peaks, with recoveries following at a slower pace. Deaths remained comparatively low, highlighting high survival rates.

---

### 2. Age Group Distribution (Histogram)
**Description:** Shows how cases are distributed across age groups.  


<img width="960" height="540" alt="newplot (2)" src="https://github.com/user-attachments/assets/31e882df-4d04-4abf-9315-b5abf2b1259f" />


**Insight:** Most infections occurred among working-age adults, reflecting greater exposure risks compared to children or the elderly.

---

### 3. Top 10 Provinces by Cases (Horizontal Bar Plot)
**Description:** Identifies provinces with the highest reported cases.


<img width="960" height="540" alt="newplot (3)" src="https://github.com/user-attachments/assets/ffc11457-ea47-4be6-8f2e-4aaa30cca419" />

**Insight:** Highly urbanized and densely populated provinces had the most cases, linking infection spread to population concentration.

---

### 4. Age vs. Date Announced (Scatter Plot by Status)
**Description:** Plots patient age against case announcement date, categorized by outcome (recovered, death, active).  

<img width="1097" height="617" alt="newplot (4)" src="https://github.com/user-attachments/assets/ca57befc-0052-46a9-a922-4adf4534b99e" />


**Insight:** While younger patients made up most cases, severe outcomes (deaths) were concentrated among older age groups, consistent with global COVID-19 patterns.

---

### 5. Age by Outcome (Box Plot)
**Description:** Compares age distribution for recovered, active, and deceased cases.  


<img width="1671" height="720" alt="newplot (5)" src="https://github.com/user-attachments/assets/e9927016-242f-48eb-8a02-4b6e6cb2a8eb" />


**Insight:** Median age for deaths was much higher than for recoveries, reinforcing age as a key mortality risk factor.

---

### 6. Announcements Over Time (2D KDE Plot)
**Description:** Heat-density plot of case announcements by date and age.  

<img width="960" height="540" alt="newplot (6)" src="https://github.com/user-attachments/assets/c7ffdf46-25dc-42b4-88a4-e18d84c81141" />


**Insight:** Middle-aged adults were most represented during outbreak peaks, while reports among children and elderly were less dense.

---

### 7. Pair Plot of Numeric Features
**Description:** Pairwise relationships among numeric variables (age, timing, outcomes).  


<img width="1660" height="1536" alt="newplot (7)" src="https://github.com/user-attachments/assets/8389a75e-a4ee-40aa-a458-4dfc0116a347" />

**Insight:** Clear patterns showed age linked to death probability, while timing variables revealed clustered outbreak waves.

---

### 8. Correlation Heatmap (Age, Recovery, Death)
**Description:** Correlation matrix of age and outcomes.  

<img width="960" height="540" alt="newplot (8)" src="https://github.com/user-attachments/assets/b0cae38b-8f55-4302-ad72-4754cec820c6" />


**Insight:** Age showed strong positive correlation with death and negative correlation with recovery, validating age as a key epidemiological predictor.

---

### 9. Missingness Plot (Across Columns)
**Description:** Visualizes missing vs. complete data across key variables.  

<img width="960" height="617" alt="newplot (9)" src="https://github.com/user-attachments/assets/fe8e059d-70c0-4f39-9d52-f70beabbd143" />



**Insight:** Certain fields recovery/death dates were often missing, requiring careful handling to avoid bias in results.

---

### 10. Province vs. Status (Group Heatmap)
**Description:** Heatmap comparing province-level distributions of active, recovered, and death cases.  


<img width="1200" height="2400" alt="newplot (10)" src="https://github.com/user-attachments/assets/f9fa0136-e97b-4ac5-a285-d93af57e5cdd" />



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
- Upload the dataset.
- Run all cells in sequence or select Run all to execute the notebook.
- Save your progress in Google Drive and download the notebook to your device.
