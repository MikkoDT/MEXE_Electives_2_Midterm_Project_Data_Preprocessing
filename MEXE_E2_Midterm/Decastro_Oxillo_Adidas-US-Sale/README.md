<h1 align="center">
  <img src="https://readme-typing-svg.herokuapp.com/?font=Righteous&size=30&center=true&vCenter=true&width=900&height=80&duration=4000&lines=🏷️+Adidas+US+Sale;+Data+Analysis+and+Visualization+of+Adidas+Sales+Across+the+United+States!" />
</h1>

---

## 1 Group Information
**Group Name:**  
*—*  

**Members:**
- De Castro, Rod Andrei N.  
- Oxillo, Ivan Russ D.  

**Assigned Theme:** Business  
**Topic:** Adidas US Sale

---

## 2  Project Overview
**📊 Dataset Title:** *Adidas US Sale*  
**🔗 Source:** [[Kaggle Dataset](https://www.kaggle.com/datasets/mexwell/global-shark-attack)](https://www.kaggle.com/datasets/heemalichaudhari/adidas-sales-dataset)  
**📄 License / Attribution:** CC0: Public Domain / The dataset was uploaded by Heemali Chaudhari.

**🎯 Objective:**  
To analyze historical sales performance to identify key trends, measure product and regional performance, and derive actionable insights for inventory and marketing optimization.

---

## 3 Preprocessing Summary
Preprocessing Summary

- Handling Missing Values: Although the initial check showed no missing values, the code included steps to handle potential missing data by filling numerical columns with the median and categorical columns with the mode. This ensures robustness in case missing values appear in future iterations of the dataset.
- Feature Scaling / Normalization: Numerical features were identified and a pipeline was created to impute any missing values with the median and then apply StandardScaler to standardize their range. This is crucial for algorithms sensitive to the scale of features.
- Encoding Categorical Features: Categorical columns were identified and a pipeline was created to impute missing values with a constant value ('missing') and then apply OneHotEncoder to convert them into a numerical format suitable for machine learning models.
- Combining Preprocessing Steps: A ColumnTransformer was used to apply the defined numerical and categorical transformations to the appropriate columns in a single step.
- Data Transformation: The 'Total Sales' column was cleaned by removing '$' and ',' characters and converting it to a float type. It was then discretized into 5 bins to create a new categorical feature, 'Total_Sales_Bin'. The 'Operating Profit', 'Price per Unit', and 'Units Sold' columns were also cleaned and converted to float types for numerical analysis and visualization. The 'Invoice Date' column was converted to datetime objects and set as the index for time series analysis.
---

## 4 Visualizations

**Visualization 1:**
<h3 align="center">Plot a histogram for the distribution of 'Total Sales'
</h3>

<img width="980" height="569" alt="Screenshot 2025-10-12 114005" src="https://github.com/user-attachments/assets/706b56fe-f82d-4c81-8396-a6b8019297a2" />

Description: This histogram visualizes the distribution of 'Total Sales' in the dataset. The x-axis represents the range of total sales values, and the y-axis represents the frequency or count of sales within each range (bin). The KDE line overlaid on the histogram shows the estimated probability density function of the data.

Insight: The histogram reveals that the majority of sales fall into the lower total sales ranges, indicated by the tall bars on the left side of the plot. There are fewer sales as the total sales amount increases, creating a long tail to the right. This suggests that while there are many transactions with smaller total sales, there are also a few transactions with significantly higher total sales. The KDE line confirms this observation by showing a high density at lower values and a gradual decrease in density as sales values increase.

<h3 align="center">Plot a KDE plot for the distribution of 'Operating Profit'
</h3>

<img width="944" height="601" alt="Screenshot 2025-10-12 114022" src="https://github.com/user-attachments/assets/3ea19e42-b6d3-4296-ac29-f555050b62bb" />

Description: This KDE plot visualizes the probability density function of the 'Operating Profit' in the dataset. It shows the distribution of operating profit values, highlighting where the data is most concentrated and the overall shape of the distribution.

Insight: The plot indicates that the majority of operating profits are clustered around lower values, with a long tail extending towards higher profits. This suggests that while many sales result in smaller operating profits, there are a significant number of sales with considerably higher profit margins.

<h3 align="center">Scatter plot of Price per Unit vs Units Sold
</h3>

<img width="970" height="704" alt="Screenshot 2025-10-12 114038" src="https://github.com/user-attachments/assets/4f313bba-ef91-4277-837c-49a232288e24" />


Description: This scatter plot visualizes the relationship between 'Price per Unit' and 'Units Sold'. Each point represents a sale, with its position determined by the price per unit and the number of units sold. This plot helps to identify if there is a correlation between the price of a product and the quantity sold.

Insight: The scatter plot shows a general trend where as the 'Price per Unit' increases, the 'Units Sold' tends to decrease. This suggests an inverse relationship between price and the number of units sold, which is expected in many sales scenarios. However, there are variations, indicating that other factors might also influence the number of units sold.

<h3 align="center">Pairplot – Sales, Profit, Price, Units
</h3>

<img width="1304" height="645" alt="Screenshot 2025-10-12 114106" src="https://github.com/user-attachments/assets/ca6b0e02-325c-4d23-a33f-4646a2d43a72" />
<img width="1319" height="644" alt="Screenshot 2025-10-12 114124" src="https://github.com/user-attachments/assets/ab8f0796-0691-499a-8a05-ebefe3a9ad03" />


Description: This pairplot shows pairwise relationships between 'Total Sales', 'Operating Profit', 'Price per Unit', and 'Units Sold'. Each scatter plot in the grid displays the relationship between two of these variables, while the histograms on the diagonal show the distribution of each individual variable.

Insight: The pairplot reveals several interesting relationships:

'Total Sales' and 'Operating Profit' show a strong positive correlation, indicating that higher sales generally lead to higher profits.
'Price per Unit' and 'Units Sold' show a negative correlation, as observed in the scatter plot, suggesting that as price increases, the number of units sold tends to decrease.
The histograms on the diagonal provide insights into the distribution of each variable, confirming the skewness in 'Total Sales' and 'Operating Profit' distributions with a long tail towards higher values.

<h3 align="center">Correlation Heatmap – Business Metrics
</h3>


<h3 align="center"><img width="1009" height="793" alt="Screenshot 2025-10-12 114145" src="https://github.com/user-attachments/assets/29578812-6d71-4570-9880-651fbbd40f2a" />
</h3>

Description: This heatmap visualizes the correlation matrix of 'Total Sales', 'Operating Profit', 'Price per Unit', and 'Units Sold'. The color intensity and the numerical annotations in each cell represent the strength and direction of the linear relationship between the two corresponding variables. A value close to 1 indicates a strong positive correlation, a value close to -1 indicates a strong negative correlation, and a value close to 0 indicates a weak or no linear correlation.

Insight: The heatmap confirms the strong positive correlation between 'Total Sales' and 'Operating Profit' (close to 1), as well as the strong positive correlation between 'Total Sales' and 'Units Sold' (close to 1). It also shows a moderate negative correlation between 'Price per Unit' and 'Units Sold', supporting the observation from the scatter plot. The correlations between 'Price per Unit' and 'Total Sales' and 'Operating Profit' are positive but weaker, suggesting that while price has some influence, other factors like the number of units sold are more strongly related to total sales and profit.

<h3 align="center">Missingness Plot – Data Quality Check</h3>

<img width="1176" height="776" alt="Screenshot 2025-10-12 114232" src="https://github.com/user-attachments/assets/40556378-cc46-441a-8949-c8b42d831b0a" />


Description: This missingness matrix visualizes the presence of missing values in the dataset. Each row represents an observation (a row in the DataFrame), and each column represents a feature. A filled bar indicates that the value is present, while a blank space indicates a missing value. This plot helps to quickly identify columns with missing data and observe any patterns in missingness across different features.

Insight: Based on the missingness matrix, it appears that there are no missing values in this dataset as all the bars are filled. This indicates that the data is complete and no further imputation or handling of missing values is required for this dataset.

<h3 align="center"> Bar Plot – Average Sales by Region</h3>

<img width="976" height="584" alt="Screenshot 2025-10-12 114403" src="https://github.com/user-attachments/assets/58a43bdd-f8c3-474e-8892-5715a0dc0066" />


Description: This bar plot visualizes the average 'Total Sales' for each region in the dataset. The x-axis represents the different regions, and the y-axis represents the average total sales amount. The bars are sorted in descending order of average sales, making it easy to compare sales performance across regions.

Insight: The bar plot clearly shows that the Southeast region has the highest average total sales, followed by the West region. The Midwest region has the lowest average total sales. This insight can be valuable for strategic planning, marketing efforts, and resource allocation, highlighting regions with high performance and those that may require more attention.

<h3 align="center">Box Plot – Profit by Sales Method</h3>

<img width="995" height="589" alt="Screenshot 2025-10-12 114416" src="https://github.com/user-attachments/assets/08a618b3-2a5f-4f9a-a375-7874ed4fe049" />

Description: This box plot visualizes the distribution of 'Operating Profit' for different 'Sales Method' categories. Each box represents a sales method, showing the median, quartiles, and potential outliers of operating profit for that method. This plot helps to compare the profitability across different sales channels.

Insight: The box plot reveals that the 'Online' sales method generally has a higher median operating profit compared to 'In-store' and 'Outlet' sales. It also appears to have a wider range of profits, indicated by the larger box and whiskers. 'In-store' and 'Outlet' sales have lower median profits and less variability. This suggests that online sales are on average more profitable, although there is more variability in the profit generated from individual online sales.

<h3 align="center">Temporal Plot (Line Chart) – Weekly Sales Trend</h3>

<img width="1184" height="597" alt="Screenshot 2025-10-12 114427" src="https://github.com/user-attachments/assets/1cfb764b-e197-43c6-b990-de024698ecee" />


Description: This line plot visualizes the trend of 'Total Sales' over time, aggregated at a weekly frequency. The x-axis represents the time (Invoice Date), and the y-axis represents the sum of 'Total Sales' for each week. This plot helps to identify patterns, seasonality, or overall trends in sales performance over the observed period.

Insight: The temporal plot reveals fluctuations in weekly sales over time. There appear to be periods of higher and lower sales, suggesting potential seasonality or other time-based factors influencing sales performance. Analyzing specific peaks and troughs in the plot could provide further insights into the drivers of sales variations.

<h3 align="center">PCA Scatter – Regional Sales Clustering</h3>

<img width="959" height="703" alt="Screenshot 2025-10-12 114442" src="https://github.com/user-attachments/assets/7f59c1ff-afc8-4707-b458-c09294e53908" />


Description: This scatter plot displays the first two principal components derived from a Principal Component Analysis of the numerical features, with each point colored according to its corresponding sales region. The plot aims to visualize if sales data from different regions tend to cluster together in the reduced-dimensional space.

Insight: The PCA scatter plot shows some degree of separation and clustering among the different regions based on the first two principal components. This suggests that there are underlying patterns in the numerical sales data that differentiate the regions. However, there is also overlap between some regions, indicating that while there are regional differences, they are not entirely distinct based on these components alone. Further analysis or different dimensionality reduction techniques might provide clearer separation if desired.

---

## 5️ Key Insights
**💡 Major Findings:**
- **Sales and Profit Distribution**: The distributions of 'Total Sales' and 'Operating Profit' appear to be right-skewed, indicating that a few sales or operations contribute significantly more to the totals.
- **Price vs. Units Sold**: The scatter plot of 'Price per Unit' vs 'Units Sold' doesn't show a strong linear correlation, suggesting that the number of units sold is not directly proportional to the price per unit. Other factors likely influence sales volume.
- **Correlation of Business Metrics**: The heatmap reveals the correlation between 'Total Sales', 'Operating Profit', 'Price per Unit', and 'Units Sold'. We can observe strong positive correlations between 'Total Sales' and 'Units Sold', and between 'Total Sales' and 'Operating Profit', which is expected. 'Operating Profit' and 'Units Sold' also show a strong positive correlation.
- **Regional Sales Performance**: The bar plot of average sales by region shows variations in sales performance across different regions. The Northeast region appears to have higher average sales compared to other regions.
Profitability by Sales Method: The box plot of 'Operating Profit' by 'Sales Method' provides insights into the profitability of different sales channels. It seems that 'Online' and 'Outlet' sales methods might have different profit distributions compared to 'In-store' sales.
- **Weekly Sales Trend**: The line plot of weekly sales trend shows the overall pattern of sales over time, which can help identify seasonality or other temporal trends in the data.
- **Missing Values**: The missingness matrix shows that there are no missing values in the original data, which simplifies the data cleaning process.
- **PCA Analysis**: The PCA plot of numerical features by region shows that the first two principal components capture a significant portion of the variance in the numerical data. The different regions are somewhat separated in the PCA space, suggesting that regional differences in numerical features are captured by these components.

---

## 6️ How to Run
**▶️ Instructions:**
1. Open the notebook in **Google Colab**.  
2. Upload the dataset (or connect via Kaggle API).  
3. Install dependencies using:
   ```bash
   pip install -r requirements.txt
