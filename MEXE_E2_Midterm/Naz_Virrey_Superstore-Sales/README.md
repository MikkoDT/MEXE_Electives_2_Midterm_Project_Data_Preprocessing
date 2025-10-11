## 1. Group Information
- **Group Name:**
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
- Total: **10**  
- Short description + insight for each plot.  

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
