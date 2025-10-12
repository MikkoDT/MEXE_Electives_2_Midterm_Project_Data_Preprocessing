## 1. Group Information
- **Group Name:** Plantitoes
- **Members:**
  - de Gracia, Terrance Mae
  - Pasicaran, John Marlowe
- **Assigned Theme:** Plants
- **Topic:** Plant Disease

## 2. Project Overview
- **Dataset Title:**
  - Plant Diseases
- **Source (URL or reference):**
  - https://www.kaggle.com/datasets/turakut/plant-disease-classification
- **License/Attribution:**
  - https://creativecommons.org/publicdomain/zero/1.0
- **Objective:** (1–2 sentences about what you want to show with this dataset)
- Data Acquisition and Exploration
- Data Visualization and Relationship Analysis
- Predictive Modelling 

## 3. Preprocessing Summary
   - Handling Missing Values
   - Encoding
   - Data Reduction

## 4. Visualizations
- Total: **10**  
   - **Histogram: Temperature**
<p align="center">
<img width="1319" height="629" alt="image" src="https://github.com/user-attachments/assets/60c356f1-7ef6-4619-b8ba-571cee9c4f9e" /></p>

plant diseases tend to appear more often in areas with high humidity and frequent rainfall, suggesting that moisture has a greater effect on disease occurrence than temperature
   - **KDE plot of humidity distribution** 
<p align="center">
<img width="1332" height="629" alt="image" src="https://github.com/user-attachments/assets/5157f464-a91d-47ff-840c-7c00cc5f1dac" /></p>

humidity has a bimodal distribution, with most values clustering toward the higher end, indicating generally high humidity levels

   - **Scatter Plot - Temperature vs. Humidity**
<p align="center">
<img width="854" height="552" alt="image" src="https://github.com/user-attachments/assets/48383969-7f26-48d1-b6f6-06661260ef6c" /></p>

the relationship between temperature and humidity, with colors marking disease presence and highlighting key factors linked to infection
   - **Pair Plot of Environmental Factors by Disease Presence** 
<p align="center">
<img width="1118" height="1023" alt="image" src="https://github.com/user-attachments/assets/7786f6de-dffa-494b-8009-81da72ab2488" /></p>

humidity and rainfall, both linked to moisture, are the main factors influencing the disease, while temperature appears to have the lowest association
  - **Correlation Heatmap: Temperature, Humidity, Rainfall, Soil pH, and Disease Presence**
<p align="center">
<img width="961" height="617" alt="image" src="https://github.com/user-attachments/assets/00834b42-37bc-4a17-8d28-9a25368b560a" /></p>

Moisture has a stronger link to the disease than temperature, showing that the two factors mostly act independently
  - **Missingness Plot: All Dataset Variables**
<p align="center">
<img width="2068" height="1042" alt="image" src="https://github.com/user-attachments/assets/9ae7da4a-6796-4173-ac65-183bf4b0d096" /></p>

there are no missing values across all variables, indicating a complete dataset with consistent entries for each feature
  - **Count of Healthy vs. Infected Plants**
<p align="center">
<img width="708" height="565" alt="image" src="https://github.com/user-attachments/assets/0271b64a-572b-45e5-bc33-3393fcee10be" /></p>

strong class imbalance favors healthy samples, so balancing methods and metrics like Recall and F1-Score are needed for fair evaluation
  - **Box Plot of Rainfall by Disease Presence**
 <p align="center">   
<img width="845" height="565" alt="image" src="https://github.com/user-attachments/assets/b2983b73-a8c0-430b-9d5c-e15503349197" /></p>

rainfall distribution for healthy (0) and infected (1) plants, clearly highlighting rainfall as a key environmental factor influencing the disease’s occurrence
  - **Violin Plot of Soil pH by Disease Presence**
<p align="center">
  <img width="837" height="565" alt="image" src="https://github.com/user-attachments/assets/a766772e-78ff-486d-9bc0-1657106c9ee9" /></p>

soil pH varies between healthy and infected plants, revealing its relationship with disease presence 
  - **Clustering: Temperature, Humidity, Rainfall, and Soil pH**
<p align="center">
  <img width="844" height="561" alt="image" src="https://github.com/user-attachments/assets/ef4c7675-31a8-461b-808d-a0c04e46dc30" /></p>

grouped the data into three distinct profiles mainly influenced by humidity and rainfall, while temperature and soil pH remained consistent across clusters

## 5. Key Insights
- for histogram
    - The analysis overwhelmingly points to high levels of humidity and rainfall as the primary environmental drivers for the presence of this plant disease. The conditions most associated with disease are characterized by wetness and moisture, not by changes in temperature.
- for pairplot
    - The analysis confirms that moisture-related factors (Humidity and Rainfall) are the primary predictors of the disease, while Temperature shows the least correlation.
- for countplot
    - This imbalance means the healthy class is over three times larger than the infected class. This high disparity presents a major challenge for classification models, as they will naturally become biased toward predicting the majority class (Healthy). To accurately identify true disease cases, the model must be evaluated using robust metrics like Recall and F1-Score rather than simple accuracy, and specialized techniques (like oversampling the minority class) will be necessary during training. 

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`.
- Upload the dataset.
- Run all cells in sequence or select Run all to execute the notebook.
- Save your progress in Google Drive and download the notebook to your device.
