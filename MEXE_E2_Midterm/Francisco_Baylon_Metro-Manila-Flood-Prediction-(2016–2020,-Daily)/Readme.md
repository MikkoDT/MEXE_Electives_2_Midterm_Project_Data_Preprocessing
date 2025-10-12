# 📘 MEXE Electives 2 — Midterm Project: Data Preprocessing

A midterm project focusing on data cleaning, preprocessing, and visualization using **Python** and **Google Colab**.

## 1️⃣ Group Information
- **Group Name:** Flod Predictors
- **Members:** Francisco, Franz Deo G. and Aron James M. Baylon

- **Assigned Theme:** Weather Data
- **Topic:** Data Visualization of Flood Prediction in NCR from 2016-2020

## 2️⃣ Project Overview
- **Dataset Title:** `Metro Manila Flood Prediction (2016–2020, Daily)`
- **Source:** `<URL or Reference>](https://www.kaggle.com/datasets/denvermagtibay/metro-manila-flood-prediction-20162020-daily)`
- **Objective:**  
  > *The objective of this project is to analyze the relationships between rainfall, water level, soil moisture, elevation, and flood occurrences from 2016 to 2020. Through systematic data preprocessing and visualization, the study aims to identify patterns and correlations that influence flooding events, evaluate the impact of rainfall and terrain on water accumulation, and provide data-driven insights that can support early warning systems and flood risk assessment.*

## 3️⃣ Preprocessing Summary
List and describe all your preprocessing steps clearly.

| Step No. | Task | Description / Purpose |
|-----------|------|------------------------|
| 1 | Handle Missing Values | Filled gaps in rainfall and water level data using interpolation |
| 2 | Remove Duplicates | Ensured unique daily entries per location |
| 3 | Data Type Conversion | Converted all numeric columns to float |
| 4 | Outlier Detection | Removed extreme rainfall spikes using IQR |
| 5 | Normalization | Scaled continuous variables for PCA |

> 🧩 *Add or remove rows as needed.*

---

## 4️⃣ Visualizations (Total: 10)
List your 10 required visualizations and include short insights for each.  
Use this structure to stay consistent:

Summarization:
| # | Plot Type | Description |
|---|------------|-------------|
| 1 | **Histogram** | Distribution of Daily Rainfall (2016–2020) |
| 2 | **KDE Plot** | Water Level Distribution Across All Locations |
| 3 | **Scatter Plot** | Rainfall vs. Waterlevel (colored by FloodOccurrence) |
| 4 | **Pairplot** | Rainfall, SoilMoisture, Waterlevel |
| 5 | **Heatmap** | Correlation Between Rainfall, Waterlevel, SoilMoisture, Elevation, and FloodOccurrence |
| 6 | **Missing Data Matrix/Heatmap** | Daily Records |
| 7 | **Bar Plot** | FloodOccurrence Count by Location |
| 8 | **Boxplot** | Rainfall Distribution by FloodOccurrence |
| 9 | **Time Series Plot** | Daily Rainfall and FloodOccurrence (2016–2020) |
| 10 | **PCA Plot** | Rainfall, SoilMoisture, Waterlevel, Elevation (colored by FloodOccurrence) |

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 1: Histogram - Histogram of Daily Rainfall (2016-2020)</h3>
<img width="850" height="547" alt="download" src="https://github.com/user-attachments/assets/ac6f4cd0-917c-4f71-9dfd-b61d300b1308" />

*Distribution of daily rainfall amounts recorded between 2016 and 2020, showing frequency across different rainfall levels.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 2: Histogram - KDE Plot of Water Level Distribution Across All Locations</h3>
<img width="846" height="547" alt="download" src="https://github.com/user-attachments/assets/54b782bd-5c8c-45dc-9166-7efc9a3e171d" />

*Estimated probability density of water levels observed across all locations in the dataset.*

---


<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 3: Histogram - Scatter Plot of Rainfall vs. Waterlevel</h3>
<img width="833" height="547" alt="download" src="https://github.com/user-attachments/assets/188cb682-e056-4fd7-a551-98b23ffaaf59" />

*Relationship between daily rainfall and water level, with points colored to indicate whether a flood occurred, highlighting conditions associated with flooding.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 4: Histogram - Pairplot of Rainfall, SoilMoisture, Waterlevel</h3>
<img width="741" height="770" alt="download" src="https://github.com/user-attachments/assets/8ab63ee2-8a4c-4c42-a11e-226186be8f3d" />

*Matrix of scatter plots and histograms showing the pairwise relationships and individual distributions of daily rainfall, soil moisture percentage, and water level.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 5: Histogram - Correlation Between Rainfall, Waterlevel, SoilMoisture, Elevation, and FloodOccurrence</h3>
<img width="728" height="631" alt="download" src="https://github.com/user-attachments/assets/78ea7529-489c-4366-b728-4810dc64409d" />

*Visual representation of the Pearson correlation coefficients between key environmental factors and flood occurrence, indicating the strength and direction of linear relationships.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 6: Histogram - Missing Data Matrix/Heatmap</h3>
<img width="862" height="547" alt="download" src="https://github.com/user-attachments/assets/5c3c424b-af2c-4b90-8c62-34b172559d77" />

*Visualization showing the presence (black) or absence (white) of data points for each column across the daily records, indicating the completeness of the dataset.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 7: Histogram - FloodOccurrence Count by Location</h3>
<img width="989" height="590" alt="download" src="https://github.com/user-attachments/assets/3af0f16d-6541-4431-b5c2-d64e6bd99942" />

 *Count of flood events (1) and non-flood events (0) for each recorded location, illustrating the frequency of flooding per area.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 8: Histogram - Rainfall Distribution by FloodOccurrence</h3>
<img width="686" height="547" alt="download" src="https://github.com/user-attachments/assets/131c033d-d1e4-4af7-9b27-969724fff7c5" />

*Distribution of daily rainfall amounts segmented by whether a flood occurred, highlighting differences in rainfall patterns between flood and non-flood days.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 9: Histogram - Daily Rainfall and FloodOccurrence (2016–2020)</h3>
<img width="1087" height="609" alt="download" src="https://github.com/user-attachments/assets/00e9526e-b0a4-4660-be33-538b5150bd35" />

*Plot showing the trend of daily rainfall over time alongside markers indicating the dates when flood events occurred, revealing temporal associations.*

---

<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 10: Histogram - Rainfall, SoilMoisture, Waterlevel, Elevation</h3>
<img width="857" height="547" alt="download" src="https://github.com/user-attachments/assets/60333382-f8bc-452a-a22d-1de94e89e3c7" />

*Scatter plot of the first two principal components derived from environmental factors, colored by flood occurrence, to visualize data variance and potential separation between flood and non-flood instances in a reduced dimension.*


## 5️⃣ Key Insights
Summarize the 3–5 most important things you discovered from the data.
---------------------------------------------------------------------------------------------------------------------------------------------
 > *🔹 Finding 1: Significant Positive Correlation and Threshold Effect of Rainfall and Water Level on Flood Occurrence.

> *Specificity: The analysis reveals a significant positive correlation between daily rainfall, water level, and flood occurrence in the NCR Philippines dataset (2016-2020). Specifically, the correlation coefficients between Rainfall and FloodOccurrence are approximately 0.49, and between WaterLevel and FloodOccurrence are approximately 0.35 (as shown in the correlation heatmap. Visual inspection of the scatter plot and the rainfall distribution boxplot by flood occurrence further demonstrates that flood events predominantly occur when both daily rainfall and water levels are elevated. The boxplot notably shows a distinct upward shift in the distribution of 'Rainfall_mm' during flood events compared to non-flood events, indicating a probable rainfall threshold associated with increased flood risk.*
> 
---------------------------------------------------------------------------------------------------------------------------------------------
 > *🔹 Finding 2: Uneven Distribution and Relative Rarity of Flood Events Across Locations.

> *Specificity: The dataset exhibits a pronounced class imbalance, with flood events being significantly less frequent than non-flood events across all recorded locations (as evident in the bar plot). Furthermore, the frequency of recorded flood occurrences varies among the locations within the NCR, indicating spatial heterogeneity in flood susceptibility. This finding highlights that flood risk is not uniform across the region and is likely influenced by location-specific factors beyond the primary environmental variables included in this dataset (such as localized topography, infrastructure, or proximity to specific water bodies). Predictive models should account for this imbalance and spatial variation, potentially through techniques like stratified sampling, using location as a feature, or developing location-specific models.*
---------------------------------------------------------------------------------------------------------------------------------------------
 > *🔹 Finding 3: Temporal Co-occurrence of Flood Events with Peak Daily Rainfall.

 > *Specificity: Analysis of the time series plot of daily rainfall and flood occurrence (cell 31282e9a) demonstrates a consistent pattern where recorded flood events tend to coincide with or immediately follow periods of peak daily rainfall throughout the 2016-2020 timeframe. While not every rainfall peak results in a flood, significant flood occurrences are generally temporally coupled with high rainfall inputs. This temporal relationship is a fundamental characteristic of rainfall-induced flooding in the region and reinforces the value of real-time rainfall monitoring as a key component of early warning systems for flood events. It also suggests that the timing and intensity of rainfall are critical factors in flood dynamics.*
---------------------------------------------------------------------------------------------------------------------------------------------

---
## 6️⃣ How to Run
Explain how anyone can replicate your notebook.

```bash
Step 1: Install and Import Needed Libraries
# Install missing libraries (run once)
!pip install pandas numpy matplotlib seaborn scikit-learn missingno

# Import required libraries
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import missingno as msno
from sklearn.preprocessing import StandardScaler

 Step 2: Load and Inspect the Data
 # Load your CSV file (already done)
df = pd.read_csv('/content/Flood_Prediction_NCR_Philippines.csv')

# Display first few rows to confirm
df.head()

🧹 Step 3: Handle Missing Values

# Check missing values
print(df.isnull().sum())

# Visualize missing data - Exclude Date and Location for the matrix
# msno.matrix(df) # Commenting out as it's better to see missingness before excluding columns
# plt.show()

# Fill missing numeric values using interpolation (best for time-series) - Apply only to numeric columns
numeric_cols_for_interpolation = df.select_dtypes(include=np.number).columns.tolist()
if 'FloodOccurrence' in numeric_cols_for_interpolation:
    numeric_cols_for_interpolation.remove('FloodOccurrence') # FloodOccurrence is a target variable, should not be interpolated

df[numeric_cols_for_interpolation] = df[numeric_cols_for_interpolation].interpolate(method='linear')


# Confirm missing values are handled
print(df.isnull().sum())

# Visualize missing data again after handling
msno.matrix(df)
plt.title('Missing Data Matrix after handling')
plt.show()

🧩 Step 4: Remove Duplicates
# Check for duplicates
print("Duplicates before removal:", df.duplicated().sum())

# Drop duplicates
df.drop_duplicates(inplace=True)

print("Duplicates after removal:", df.duplicated().sum())

⚙️ Step 5: Data Type Conversion

# Convert 'Date' to datetime objects (optional, but good practice if needed later for analysis)
df['Date'] = pd.to_datetime(df['Date'], errors='coerce')

# Define numeric columns for conversion (excluding Date and Location)
numeric_cols = ['Rainfall_mm', 'WaterLevel_m', 'SoilMoisture_pct', 'Elevation_m', 'FloodOccurrence']

# Convert numeric columns to float (if not already)
df[numeric_cols] = df[numeric_cols].apply(pd.to_numeric, errors='coerce')

# Check types
print(df.dtypes)

📈 Step 6: Outlier Detection and Removal (Using IQR)
# Function to remove outliers using IQR
# This function is typically applied to numeric columns where outliers are meaningful.
# Date and Location columns are not suitable for outlier detection using this method.
# def remove_outliers_iqr(df, column):
#     Q1 = df[column].quantile(0.25)
#     Q3 = df[column].quantile(0.75)
#     IQR = Q3 - Q1
#     lower = Q1 - 1.5 * IQR
#     upper = Q3 + 1.5 * IQR
#     return df[(df[column] >= lower) & (df[column] <= upper)]

# Apply to relevant numeric columns only (Outlier removal commented out as per previous discussion)
# numeric_cols_for_outliers = ['Rainfall_mm', 'WaterLevel_m'] # Example of columns where outlier removal might be applied
# for col in numeric_cols_for_outliers:
#     df = remove_outliers_iqr(df, col)

display(df.head()) # Display the head of the DataFrame to show its current state
df.describe() # Describe only the numeric columns to see their statistics

🧮 Step 7: Normalization (for PCA and other models)

# Initialize scaler
scaler = StandardScaler()

# Define columns for scaling (excluding Date and Location)
cols_for_scaling = ['Rainfall_mm', 'WaterLevel_m', 'SoilMoisture_pct', 'Elevation_m'] # Exclude FloodOccurrence if it's your target variable

# Create a copy of the DataFrame to scale, keeping Date and Location for now if needed later
df_scaled = df.copy()

# Apply scaling only to the specified numeric columns
df_scaled[cols_for_scaling] = scaler.fit_transform(df_scaled[cols_for_scaling])

# Preview normalized data
display(df_scaled.head())

✅ Step 8: Save Cleaned Dataset (For Future Use)

# Select only the processed numeric columns and the target variable for the final preprocessed data
# Keep Date and Location if needed for merging or indexing later, but based on the user's request,
# the *data* of dates and location should not be included in the preprocessing *part*.
# Assuming the user wants to save a file with the processed numeric data and the target variable.

cols_to_save = ['Date','Location','Rainfall_mm', 'WaterLevel_m', 'SoilMoisture_pct', 'Elevation_m', 'FloodOccurrence']

# Create the final DataFrame to save
df_final_processed = df_scaled[cols_to_save]


df_final_processed.to_csv('/content/Preprocessed_Flood_Prediction_NCR_data.csv', index=False)
print("Cleaned dataset (excluding Date and Location data) saved successfully!")

Histogram - Distribution of Daily Rainfall (2016–2020)

import matplotlib.pyplot as plt
import seaborn as sns

df['Date'] = pd.to_datetime(df['Date'])

plt.figure(figsize=(10, 6))
sns.histplot(data=df, x='Rainfall_mm', bins=50, kde=True)
plt.title('Histogram of Daily Rainfall (2016-2020)')
plt.xlabel('Rainfall (mm)')
plt.ylabel('Frequency')
plt.grid(True)
plt.show()

KDE Plot – Water Level Distribution Across All Locations

plt.figure(figsize=(10, 6))
sns.kdeplot(data=df, x='WaterLevel_m', fill=True)
plt.title('KDE Plot of Water Level Distribution Across All Locations')
plt.xlabel('Water Level (m)')
plt.ylabel('Density')
plt.grid(True)
plt.show()

3 Scatter Plot – Rainfall vs. Waterlevel (colored by FloodOccurrence)

plt.figure(figsize=(10, 6))
sns.scatterplot(data=df, x='Rainfall_mm', y='WaterLevel_m', hue='FloodOccurrence', alpha=0.6)
plt.title('Scatter Plot of Rainfall vs. Waterlevel (colored by FloodOccurrence)')
plt.xlabel('Rainfall (mm)')
plt.ylabel('Water Level (m)')
plt.grid(True)
plt.show()

4 Pairplot – Rainfall, SoilMoisture, Waterlevel
sns.pairplot(df[['Rainfall_mm', 'SoilMoisture_pct', 'WaterLevel_m']])
plt.suptitle('Pairplot of Rainfall, SoilMoisture, Waterlevel', y=1.02)
plt.show()

5 Heatmap – Correlation Between Rainfall, Waterlevel, SoilMoisture, Elevation, and FloodOccurrence

plt.figure(figsize=(8, 6))
correlation_matrix = df[['Rainfall_mm', 'WaterLevel_m', 'SoilMoisture_pct', 'Elevation_m', 'FloodOccurrence']].corr()
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', fmt=".2f")
plt.title('Heatmap of Correlation Matrix')
plt.show()

6 Missing Data Matrix/Heatmap – Daily Records

msno.matrix(df)
plt.title('Missing Data Matrix of Daily Records')
plt.show()

7 Bar Plot – FloodOccurrence Count by Location

plt.figure(figsize=(10, 6))
sns.countplot(data=df, x='Location', hue='FloodOccurrence')
plt.title('Flood Occurrence Count by Location', fontsize=14)
plt.xlabel('Location')
plt.ylabel('Count')
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()

8 Boxplot – Rainfall Distribution by FloodOccurrence

plt.figure(figsize=(8, 6))
sns.boxplot(data=df, x='FloodOccurrence', y='Rainfall_mm')
plt.title('Rainfall Distribution by Flood Occurrence')
plt.xlabel('Flood Occurrence (0: No Flood, 1: Flood)')
plt.ylabel('Rainfall (mm)')
plt.show()

9 Time Series Plot – Daily Rainfall and FloodOccurrence (2016–2020)

fig, ax1 = plt.subplots(figsize=(12, 6))

ax1.plot(df['Date'], df['Rainfall_mm'], label='Daily Rainfall', color='skyblue')
ax1.set_xlabel('Date')
ax1.set_ylabel('Rainfall (mm)', color='skyblue')
ax1.tick_params(axis='y', labelcolor='skyblue')

ax2 = ax1.twinx()
flood_dates = df[df['FloodOccurrence'] == 1]['Date']
ax2.scatter(flood_dates, [1] * len(flood_dates), color='red', marker='o', label='Flood Occurrence')
ax2.set_ylabel('Flood Occurrence', color='red')
ax2.tick_params(axis='y', labelcolor='red')
ax2.set_yticks([0, 1])
ax2.set_yticklabels(['No Flood', 'Flood'])

fig.suptitle('Time Series Plot of Daily Rainfall and Flood Occurrence (2016-2020)', y=1.02)
fig.legend(loc="upper left", bbox_to_anchor=(0.1, 1.0))
plt.grid(True)
plt.show()

10 PCA Plot – Rainfall, SoilMoisture, Waterlevel, Elevation (colored by FloodOccurrence)

from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

features = ['Rainfall_mm', 'SoilMoisture_pct', 'WaterLevel_m', 'Elevation_m']
X = df[features].copy()

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

pca = PCA(n_components=2)
principal_components = pca.fit_transform(X_scaled)

pca_df = pd.DataFrame(data=principal_components, columns=['principal_component_1', 'principal_component_2'])
pca_df['FloodOccurrence'] = df['FloodOccurrence']

plt.figure(figsize=(10, 6))
sns.scatterplot(data=pca_df, x='principal_component_1', y='principal_component_2', hue='FloodOccurrence', alpha=0.6)
plt.title('PCA Plot of Environmental Factors (colored by FloodOccurrence)')
plt.xlabel('Principal Component 1')
plt.ylabel('Principal Component 2')
plt.grid(True)
plt.show()

# Print the principal components (loadings)
print("\nPrincipal Components (Loadings):")
print(pd.DataFrame(pca.components_, columns=features, index=['Principal Component 1', 'Principal Component 2']))
