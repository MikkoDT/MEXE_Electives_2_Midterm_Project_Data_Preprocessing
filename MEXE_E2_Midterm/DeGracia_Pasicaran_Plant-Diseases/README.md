## 1. Group Information
- **Group Name:**
- Plant and Friends
- **Members:**
  - de Gracia, Terrance Mae
  - Pasicaran, John Marlowe
- **Assigned Theme:**
  - Plants
- **Topic:**
  - Plant Disease

## 2. Project Overview
- **Dataset Title:**
  - Plant Diseases
- **Source (URL or reference):**
  - https://www.kaggle.com/datasets/turakut/plant-disease-classification
- **License/Attribution:**  
- **Objective:** (1–2 sentences about what you want to show with this dataset)  

## 3. Preprocessing Summary
   - Handling Missing Values
   - Encoding
   - Data Reduction

## 4. Visualizations
- Total: **10**  
  - Histogram indicates that the plant disease is most common in environments with high humidity and frequent rainfall. This means that moisture and wet conditions have a stronger influence on the disease’s occurrence than variations in temperature.
  - KDE plot shows that humidity has a bimodal distribution, with most values clustering toward the higher end, indicating generally high humidity levels.
  - Scatter plot shows how temperature and humidity relate to each other, with colors representing the presence of the disease. It clearly highlights the environmental factors linked to infection.
  - Pair plot indicates that humidity and rainfall, both linked to moisture, are the main factors influencing the disease, while temperature appears to have the lowest association.
  - Correlation Heatmap emphasizes that factors related to moisture are the key indicators of the disease, while temperature has little influence. It also verifies that the variables are mostly independent from each other.
  - Missingness plot shows that there are no missing values across all variables, indicating a complete dataset with consistent entries for each feature.
  - Count plot shows a strong class imbalance, with far more healthy samples than infected ones, which may bias the model. Balancing techniques and metrics like Recall and F1-Score are needed for fair evaluation.
  - Box plot shows the rainfall distribution for healthy (0) and infected (1) plants, clearly highlighting rainfall as a key environmental factor influencing the disease’s occurrence.
  - Violin plot shows how soil pH varies between healthy and infected plants, revealing its relationship with disease presence.
  - Clustering grouped the data into three distinct profiles mainly influenced by humidity and rainfall, while temperature and soil pH remained consistent across clusters.

## 5. Key Insights
- 3–5 main findings from your data.  

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`. 
