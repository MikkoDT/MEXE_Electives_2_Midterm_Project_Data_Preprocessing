<h1 align="center">
    <img src="https://readme-typing-svg.herokuapp.com/?font=Righteous&size=35&center=true&vCenter=true&width=500&height=70&duration=4000&lines=📊+Adidas+US+Sale;" />
</h1>

---

## 1️⃣ Group Information
**👥 Group Name:**  
*—*  

**👩‍💻 Members:**
- De Castro, Rod Andrei N.  
- Oxillo, Ivan Russ D.  

**🎯 Assigned Theme:** Business  
**📘 Topic:** Adidas US Sale

---

## 2️⃣ Project Overview
**📊 Dataset Title:** *Adidas US Sale*  
**🔗 Source:** [[Kaggle Dataset](https://www.kaggle.com/datasets/mexwell/global-shark-attack)](https://www.kaggle.com/datasets/heemalichaudhari/adidas-sales-dataset)  
**📄 License / Attribution:** “Other (specified in description)” as listed by Kaggle.com

**🎯 Objective:**  
To analyze historical sales performance to identify key trends, measure product and regional performance, and derive actionable insights for inventory and marketing optimization.

---

## 3️⃣ Preprocessing Summary
Preprocessing Summary

- Handling Missing Values: Although the initial check showed no missing values, the code included steps to handle potential missing data by filling numerical columns with the median and categorical columns with the mode. This ensures robustness in case missing values appear in future iterations of the dataset.
- Feature Scaling / Normalization: Numerical features were identified and a pipeline was created to impute any missing values with the median and then apply StandardScaler to standardize their range. This is crucial for algorithms sensitive to the scale of features.
- Encoding Categorical Features: Categorical columns were identified and a pipeline was created to impute missing values with a constant value ('missing') and then apply OneHotEncoder to convert them into a numerical format suitable for machine learning models.
- Combining Preprocessing Steps: A ColumnTransformer was used to apply the defined numerical and categorical transformations to the appropriate columns in a single step.
- Data Transformation: The 'Total Sales' column was cleaned by removing '$' and ',' characters and converting it to a float type. It was then discretized into 5 bins to create a new categorical feature, 'Total_Sales_Bin'. The 'Operating Profit', 'Price per Unit', and 'Units Sold' columns were also cleaned and converted to float types for numerical analysis and visualization. The 'Invoice Date' column was converted to datetime objects and set as the index for time series analysis.
---

## 4️⃣ Visualizations

**Visualization 1:**

***Plot a histogram for the distribution of 'Total Sales'***

<img width="1167" height="675" alt="Screenshot 2025-10-12 013401" src="https://github.com/user-attachments/assets/0be4aabe-5e78-410b-9d5c-1cd3545aa4e7" />

Description: This histogram visualizes the distribution of 'Total Sales' in the dataset. The x-axis represents the range of total sales values, and the y-axis represents the frequency or count of sales within each range (bin). The KDE line overlaid on the histogram shows the estimated probability density function of the data.

Insight: The histogram reveals that the majority of sales fall into the lower total sales ranges, indicated by the tall bars on the left side of the plot. There are fewer sales as the total sales amount increases, creating a long tail to the right. This suggests that while there are many transactions with smaller total sales, there are also a few transactions with significantly higher total sales. The KDE line confirms this observation by showing a high density at lower values and a gradual decrease in density as sales values increase.

---

## 5️⃣ Key Insights
**💡 Major Findings:**
1. blah blah blah

---

## 6️⃣ How to Run
**▶️ Instructions:**
1. Open the notebook in **Google Colab**.  
2. Upload the dataset (or connect via Kaggle API).  
3. Install dependencies using:
   ```bash
   pip install -r requirements.txt
