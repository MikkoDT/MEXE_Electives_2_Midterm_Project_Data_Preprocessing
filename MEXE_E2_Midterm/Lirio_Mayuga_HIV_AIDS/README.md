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

## 2. Project Overview
- **Dataset Title:**
  - HIV/AIDS
- **Source (URL or reference):** [(https://www.kaggle.com/code/joebeachcapital/hiv-aids-data-import)]
  
- **License/Attribution:**  
- **Objective:** (1–2 sentences about what you want to show with this dataset)  

## 3. Preprocessing Summary
   - Data Cleaning 
   - Data Reduction
   - Data Transformation (Normalization)

## 4. Visualizations
- Total: **10**  
- Short description + insight for each plot.
1. Histogram - Distribution of PLHIV	Shows the frequency distribution of People Living with HIV (PLHIV) or prevalence values.
2. KDE Plot - Density of Prevalence/Deaths	Smooth density curve to understand how prevalence or deaths are distributed.
3. Scatter Plot – Prevalence vs. Deaths	Plots prevalence (x-axis) vs. deaths (y-axis) with a regression line to show trends.
4. Scatter Matrix – Relationships Between Features	Compares multiple numeric features to see pairwise relationships.
5. Correlation Heatmap – Feature Correlations	Displays correlation strengths between numeric features (e.g., PLHIV, prevalence, deaths, population).
6. Missingness Heatmap – Data Completeness	Visualizes missing values in the dataset to identify gaps in data quality.
7. Bar Chart – Top Countries by PLHIV	Highlights the countries with the highest PLHIV or prevalence values.
8. Boxplot – Regional Comparisons	Compares the spread of prevalence or PLHIV across different regions.
9. Violin Plot – Regional Distributions	Displays the distribution and variation of prevalence/PLHIV across regions in more detail.
10. PCA Scatter Plot – Advanced Dimensionality Reduction	Reduces numeric features into 2D space and visualizes patterns/groupings.

   
## 5. Key Insights 
- 3–5 main findings from your data.  

1. Africa's Disproportionate Burden: Over 70% of global PLHIV cases are in sub-Saharan Africa (Viz 7–9), with top countries like South Africa and Nigeria showing millions in prevalence and high variability, highlighting urgent regional needs.
2. Mortality Decline vs. Stable Prevalence: Deaths correlate strongly with PLHIV (r ~0.7, Viz 3 & 5) but have decreased post-2000 due to treatments, while prevalence remains skewed and high (Viz 1 & 2), signaling transmission risks.
3. Significant Data Gaps: 10–20% missing values in early years and low-burden regions (Viz 6), biasing estimates toward Africa and affecting trend accuracy in Viz 4.
4. Time and Geography Drive Patterns: Year and PLHIV show moderate correlation (r ~0.5, Viz 4 & 5); PCA (Viz 10) clusters regions distinctly, with ~75% variance captured, emphasizing spatio-temporal factors.
5. Top Countries Dominate Impact: ~80% of PLHIV in top 10 nations (Viz 7), with greater outliers in high-burden areas (Viz 9), suggesting scalable lessons from successes like reduced deaths in Africa.

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`.
- Upload the dataset.
- Run all cells in sequence or select Run all to execute the notebook.
- Save your progress in Google Drive and download the notebook to your device.
