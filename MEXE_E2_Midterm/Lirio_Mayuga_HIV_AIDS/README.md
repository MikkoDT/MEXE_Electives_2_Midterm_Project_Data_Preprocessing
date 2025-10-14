## 1. Group Information
- **Group Name:**
  - SAH
- **Members:**
  - Lirio, Zyrus A.
  - Mayuga, Kiert
- **Assigned Theme:**
  - Illness
- **Topic:**
  - HIV/AIDS

---

## 2. Project Overview
- **Dataset Title:**
  - HIV/AIDS
- **Source (URL or reference):** [(https://www.kaggle.com/code/joebeachcapital/hiv-aids-data-import)]
  
- **License/Attribution:**  
- **Objective:** (1–2 sentences about what you want to show with this dataset)  

---

## 3. Preprocessing Summary

   - Data Cleaning
  
<img width="301" height="184" alt="image" src="https://github.com/user-attachments/assets/d127a1de-9b71-43a3-ac5a-fc565d4c5663" />
   
   - Data Reduction
   
<img width="386" height="161" alt="image" src="https://github.com/user-attachments/assets/13727e55-d387-4624-b6a4-bf3f0b486fa5" />       

   - Data Transformation (Normalization)

<img width="641" height="299" alt="image" src="https://github.com/user-attachments/assets/04551fca-4708-4239-b862-421fde28c9cb" />


---

## 4. Visualizations
Below are the 10 visualizations created from the HIV/AIDS dataset, each with a short description and insight.
- Total: **10**  
- Short description + insight for each plot.


### 1️⃣ Histogram – Distribution of People Living with HIV (PLHIV)
Shows the frequency distribution of PLHIV across regions.

<img width="1457" height="496" alt="image" src="https://github.com/user-attachments/assets/c38a9e56-0356-45ed-b020-9e4a6adeef89" />



### 2️⃣ KDE Plot – Density of Prevalence/Deaths
Displays the smooth density estimation of HIV prevalence and AIDS-related deaths.

<img width="1455" height="500" alt="image" src="https://github.com/user-attachments/assets/0f2c70cf-71e6-4ba4-b6b2-25cce9d2e3c6" />



### 3️⃣ Scatter Plot – PLHIV Prevalence vs. AIDS-related Deaths
Visualizes the correlation between PLHIV counts and AIDS-related deaths.

<img width="1453" height="497" alt="image" src="https://github.com/user-attachments/assets/78b34c77-dc08-4bc9-ad47-399c1192e763" />



### 4️⃣ Scatter Matrix – Relationships Between Key Features
Compares multiple features (PLHIV count, year, PCA values, etc.) to identify relationships.

<img width="1451" height="787" alt="image" src="https://github.com/user-attachments/assets/b7ddde58-919c-4985-ae50-4de9d7fdd98d" />


---

### 5️⃣ Correlation Heatmap – Numerical Features
Displays the correlation strength between numeric attributes such as PLHIV, PCA, and region encoding.

<img width="1454" height="495" alt="image" src="https://github.com/user-attachments/assets/8629fb1e-7a59-43c3-ab74-bc50b83a5691" />

---

### 6️⃣ Missingness Heatmap – Data Completeness by Country and Feature
Highlights missing data across features to show dataset completeness.

<img width="1457" height="595" alt="image" src="https://github.com/user-attachments/assets/16876b0b-9e72-4254-94e2-b43dc5fdee8e" />

---

### 7️⃣ Bar Chart – Top Countries by PLHIV
Identifies countries with the highest PLHIV counts or prevalence values.

<img width="1454" height="492" alt="image" src="https://github.com/user-attachments/assets/6baa917d-2b46-42aa-b1eb-c6d4e3e13c61" />


---

### 8️⃣ Boxplot – Regional Comparisons
Compares the spread and variation of PLHIV and prevalence across different regions.

<img width="1758" height="499" alt="image" src="https://github.com/user-attachments/assets/c519b012-9410-4f5d-ba1a-2d78dc510539" />

---

### 9️⃣ Violin Plot – Regional Distributions
Displays the distribution and density of PLHIV counts across WHO regions.

<img width="1758" height="498" alt="image" src="https://github.com/user-attachments/assets/be08e7f0-8deb-4a64-965b-5292fc8ed455" />

---

### 🔟 PCA Scatter Plot – Dimensionality Reduction
Projects data into two principal components to show group patterns or separations.

<img width="1757" height="496" alt="image" src="https://github.com/user-attachments/assets/4eecf285-606c-429c-a466-f005a844fc47" />

---
   
## 5. Key Insights 
- 3–5 main findings from your data.  

1. Africa's Disproportionate Burden: Over 70% of global PLHIV cases are in sub-Saharan Africa (Viz 7–9), with top countries like South Africa and Nigeria showing millions in prevalence and high variability, highlighting urgent regional needs.
2. Mortality Decline vs. Stable Prevalence: Deaths correlate strongly with PLHIV (r ~0.7, Viz 3 & 5) but have decreased post-2000 due to treatments, while prevalence remains skewed and high (Viz 1 & 2), signaling transmission risks.
3. Significant Data Gaps: 10–20% missing values in early years and low-burden regions (Viz 6), biasing estimates toward Africa and affecting trend accuracy in Viz 4.
4. Time and Geography Drive Patterns: Year and PLHIV show moderate correlation (r ~0.5, Viz 4 & 5); PCA (Viz 10) clusters regions distinctly, with ~75% variance captured, emphasizing spatio-temporal factors.
5. Top Countries Dominate Impact: ~80% of PLHIV in top 10 nations (Viz 7), with greater outliers in high-burden areas (Viz 9), suggesting scalable lessons from successes like reduced deaths in Africa.

---

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`.
- Upload the dataset.
- Run all cells in sequence or select Run all to execute the notebook.
- Save your progress in Google Drive and download the notebook to your device.

---
