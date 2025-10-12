## 1. Group Information
- **Group Name:** Busy-ness Duo
- **Members:**
  - Jhann-rey Naz
  - Beaver Freud Virrey
- **Assigned Theme:** Business
- **Topic:** Superstore Sales

## 2. Project Overview
- **Dataset Title:** Superstore Sales Dataset
- **Source (URL or reference):** https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting 
- **License/Attribution:** GPL 2 
- **Objective:** The objective of this activity is to analyze the Superstore Sales dataset to uncover key insights about sales performance, trends, and customer purchasing behavior across different regions, categories, and time periods.  

## 3. Preprocessing Summary
  
- **Handling Missing Values** - The dataset was checked for missing entries to ensure data quality. Any null or incomplete records in key columns such as Postal Code were handled appropriately and filled with suitable values to maintain consistency.
  
- **Data Reduction** - Unnecessary or redundant columns that did not contribute to the analysis (e.g., IDs or repeated information) were dropped to simplify the dataset and improve processing efficiency.
  
- **Encoding** - Categorical variables such as Ship Mode and Segment were converted into numerical form using encoding techniques so they could be used in further statistical analysis or machine learning models.

## 4. Visualizations 

**1. Histogram: Distribution of Sales**

<p align="center">
  <img src="https://github.com/user-attachments/assets/eaba7276-553d-42e5-bab5-49f9849622c0"></p>


- **Description:** Shows how frequently different sales amounts occur in the dataset.

- **Insight:** Most transactions are low-value sales, with only a few high-value outliers, indicating right-skewed sales distribution.

---

**2. KDE Plot: Distribution of Sales**

<p align="center">
  <img src="https://github.com/user-attachments/assets/59d0a568-bd0f-4e41-b016-800558e58752"></p>

- **Description:** Displays the smooth density curve of sales amounts to show overall sales distribution.

- **Insight:** The density peaks at lower sales values, confirming that most orders are small to moderate in size.

---

**3. Scatter Plot: Sales vs. Order Date**

<p align="center">
  <img src="https://github.com/user-attachments/assets/b01f2abc-9d1c-4ea7-8ee7-9922437313d3"></p>
   
- **Description:** Plots sales over time, categorized by product type.

- **Insight:** Sales remain steady throughout the years with occasional spikes, mostly from Technology products, suggesting time-based surges.

---

**4. Pairplot: Sales, Region, Category, and Sub-Category**

<p align="center">
  <img src="https://github.com/user-attachments/assets/80e7d1ab-ef4b-4820-a25a-e9b9307d2823"></p>

- **Description:** Visualizes relationships between sales and other features like postal code and ship mode.

- **Insight:** Standard Class dominates in frequency, and higher sales occur across different shipping modes but remain concentrated within specific postal ranges.

---

**5. Correlation Heatmap: Sales, Postal Code, Ship Mode, and Segment**

<p align="center">
  <img src="https://github.com/user-attachments/assets/76867760-9a50-4292-abba-ac5433f16db5"></p>

- **Description:** Displays the correlation between Sales, Postal Code, Ship Mode, and Segment using a heatmap.

- **Insight:** All variables show near zero correlation values, indicating no strong relationships and that each variable functions independently.

---

**6.  Missingness Plot: Missing Data**

 <p align="center">
  <img src="https://github.com/user-attachments/assets/9906376e-ad5b-4550-999c-1066e7537fe3"></p>
  
- **Description:** Visualizes the amount of missing data across key columns to assess data completeness.

- **Insight:** Only the Postal Code column initially had missing values, but these have already been filled during preprocessing, resulting to fully cleaned dataset.

---

**7. Bar Plot: Total Sales by Category**

<p align="center">
  <img src="https://github.com/user-attachments/assets/220fffb7-06c0-4f9d-946b-7e58288f8600"></p>

- **Description:** Compares total sales across product categories.

- **Insight:** Technology has the highest sales, showing stronger customer demand and profitability.

---

**8. Violin Plot: Sales by Region**

<p align="center">
  <img src="https://github.com/user-attachments/assets/ab21d6e8-4cbd-4fda-91fe-d2dfc7c430d4"></p>

- **Description:** Shows sales distribution across different regions.

- **Insight:** Sales are similarly distributed, but the South region shows greater variability in sales.

---

**9. Temporal Plot: Sales Trend Over Time**

<p align="center">
  <img src="https://github.com/user-attachments/assets/68065edd-5b53-478c-ae8d-786c40079dce"></p>
    
- **Description:** Plots total sales across order dates.

- **Insight:** Sales fluctuate over time with noticeable peaks, indicating seasonal or promotional surges.

---

**10. Grouped Heatmap: Region and Categories**

<p align="center">
  <img src="https://github.com/user-attachments/assets/110d737d-8a13-45c0-bd08-b1c786affeb1" /></p>

- **Description:** Shows the average sales across different regions and product categories.

- **Insight:** The heatmap reveals that Technology products generate the highest average sales across all regions, particularly in the South and East regions. In contrast, Office Supplies consistently record the lowest sales, while Furniture maintains moderate performance across regions.

---

## 5. Key Insights

**1. Sales Distribution Analysis**

The histogram and KDE plot show that most sales are below ₱1,000, indicating a right-skewed distribution with frequent low-value transactions and few high-value ones. This means the store relies mainly on small, consistent sales, suggesting that increasing purchase volume or upselling low-cost items could boost overall revenue.

**2. Category and Sub-Category Sales Trends**

Across the product categories, Technology and Office Supplies generate higher profit margins compared to Furniture. While Furniture contributes to large sales, it often yields lower or inconsistent profit due to higher shipping and production costs. Among sub-categories, products like Phones, Accessories, and Binders are among the most profitable, implying strong market demand for office and tech-related items.

**3. Regional Sales Behavior**

Sales distribution across regions appears fairly even, but the South region shows greater variability in sales amounts. Office Supplies dominate in all regions, especially in the West, suggesting broad and stable customer demand.

**4. Temporal Sales Trends**

Sales fluctuate over time with clear peaks during specific months, pointing to seasonal patterns or promotional sales periods. Technology products often drive these spikes, highlighting their responsiveness to demand cycles.


## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`.
- Click “Run All.”
- Upload the dataset (train.csv) on the first code cell.
