[README.md](https://github.com/user-attachments/files/22870273/README.md)
# Group README

## 1. Group Information
- **Group Name:** Jambalos_Hernandez  
- **Members:** Queian Kim Jambalos, Lelanie Lorraine Hernandez  
- **Assigned Theme:** Global Statistics and Demographics  
- **Topic:** World Population Dataset (1970–2022)

---

## 2. Project Overview
- **Dataset Title:** World Population Dataset (1970–2022)  
- **Source (URL or reference):** [Kaggle - World Population Dataset](https://www.kaggle.com/datasets)  
- **License/Attribution:** Open Data Commons Public Domain Dedication and License (PDDL)  
- **Objective:** To analyze world population trends from 1970 to 2022 and identify key insights such as regional distribution, population growth rates, and major contributing countries.

---

## 3. Preprocessing Summary
The following preprocessing steps were applied:
1. **Handling Missing Values** – Checked and filled missing population data with median values.  
2. **Removing Duplicates** – Ensured no duplicate country records existed.  
3. **Converting Data Types** – Converted year and population columns to appropriate numeric formats.  

---

## 4. Visualizations
**Total: 10 Plots**  

Each visualization is accompanied by an interpretation:
1. **Histogram** – Shows most countries have populations below 100 million.  
2. **Bar Chart** – Highlights top populated countries (China, India, USA, etc.).  
3. **Line Plot** – Displays steady growth of total world population from 1970–2022.  
4. **Pie Chart** – Shows Asia as the most populous continent.  
5. **Boxplot** – Reveals variation in population among continents.  
6. **Heatmap** – Displays population density by region.  
7. **Scatter Plot** – Compares GDP and population where data is available.  
8. **Temporal Plot** – Illustrates yearly changes in total population.  
9. **Correlation Matrix** – Identifies relationships between variables.  
10. **Missingness Plot** – Shows completeness of the dataset after cleaning.

---

## 5. Key Insights
1. Asia holds the majority of the world’s population share.  
2. China and India dominate global population figures.  
3. The world population has shown consistent growth from 1970 to 2022.  
4. Africa demonstrates the fastest growth rate among continents.  
5. Population distribution remains highly uneven across regions.

---

## 6. How to Run
1. Open the notebook file (`Jambalos_Hernandez_World_Population.ipynb`) in **Google Colab**.  
2. Upload the dataset file (`world_population.csv`).  
3. Install dependencies from `requirements.txt`:  
   ```bash
   pip install -r requirements.txt
   ```  
4. Run each cell in order to reproduce the preprocessing, visualizations, and analysis.
