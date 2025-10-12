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
- **Source (URL or reference):** [Kaggle - [World Population Dataset]https://www.kaggle.com/datasets](https://www.kaggle.com/datasets/iamsouravbanerjee/world-population-dataset) 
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
1. **HISTOGRAM** – Distribution of population (2022)  
<img width="692" height="468" alt="image" src="https://github.com/user-attachments/assets/736fbbdf-2c2a-422c-a72b-2665ef5d137c" />

**Result:**
The histogram shows that most countries have populations below 100 million. Only a few countries reach populations in the hundreds of millions.

**Discussion:**
This indicates a high inequality in population distribution across nations, where a small number of countries (like China, India, and the United States) hold a large portion of the world’s total population, while most countries have relatively small populations.

2. **BAR PLOT** – Top 10 most populated countries (2022) 
<img width="752" height="468" alt="image" src="https://github.com/user-attachments/assets/14f17e0b-e1e1-4db6-81c3-5e695f9ffb95" />

**Result:**
The bar graph highlights China and India as the two most populated countries, followed by the United States, Indonesia, and Pakistan.

**Discussion:**
These top ten countries account for a majority of the world’s population. The dominance of Asian countries in this list reflects the continent’s dense and rapidly growing population, contributing significantly to global demographic trends.

3. **LINE PLOT** – Global population growth (1970–2022)
<img width="677" height="468" alt="image" src="https://github.com/user-attachments/assets/c0f130d3-5c4e-4076-9448-f080f6a358ee" />

**Result:**
The line plot displays a steady upward trend in total world population from 1970 to 2022.

**Discussion:**
This consistent increase reflects global improvements in healthcare, food production, and living conditions, which have reduced mortality rates and extended life expectancy. The trend also emphasizes the continuing challenge of supporting a growing global population.

4. **PIE CHART** – Population share by continent (2022)
<img width="481" height="502" alt="image" src="https://github.com/user-attachments/assets/d5b8b506-60ae-4b7e-a98d-17ed4606f9e5" />

**Result:**
The pie chart shows that Asia holds the largest share of the world’s population, followed by Africa, Europe, and the Americas.

**Discussion:**
Asia’s dominance can be attributed to its large landmass and concentration of populous nations. Meanwhile, Africa’s growing share indicates rapid population growth, while Europe’s smaller portion reflects slower growth and aging populations.

5. **BOX PLOT** – Population spread by continent (2022) 
<img width="688" height="468" alt="image" src="https://github.com/user-attachments/assets/ccde4767-3a70-49de-95a2-52cda2063078" />

**Result:**
The box plot shows wide variation in population sizes among Asian countries, with several outliers representing very large populations.

**Discussion:**
This variability highlights the demographic diversity within continents. In Asia, for instance, countries like China and India skew the distribution heavily due to their immense populations, whereas many neighboring nations have much smaller populations.

6. **SCATTER PLOT** – Area vs Population
<img width="688" height="468" alt="image" src="https://github.com/user-attachments/assets/7706403f-38f8-4464-9823-8270b51eb095" />

**Result:**
The scatter plot reveals no strong correlation between land area and population size. Some small countries have high populations, while some large nations have low population densities.

**Discussion:**
This indicates that population size depends more on social, economic, and geographic factors than on land area. For example, Japan and Bangladesh are small but densely populated, while Australia and Canada are vast yet sparsely inhabited.

7. **HEATMAP** – Correlation 
<img width="944" height="790" alt="image" src="https://github.com/user-attachments/assets/c8457e28-6b25-407f-a264-8092308b3a92" />

**Result:**
The heatmap shows positive correlations between population, density, and growth rate.

**Discussion:**
This suggests that countries with higher populations often have greater density and somewhat higher growth rates. Understanding these correlations helps in identifying how population growth affects land use, resource demand, and urban development.

8. **VIOLIN PLOT** – Growth Rate by Continent
<img width="704" height="468" alt="image" src="https://github.com/user-attachments/assets/7af8dfd9-d456-446f-9dfd-a0b7555d640c" />

**Result:**
The violin plot demonstrates that African countries have the highest population growth rates, while Europe and Asia show lower rates.

**Discussion:**
Africa’s higher growth rate reflects its young population and improving healthcare systems, leading to higher birth rates and lower mortality. Meanwhile, developed regions show slower or even declining growth due to aging populations and lower fertility rates.

9. **PAIRPLOT** – Population, Density, and Growth Rate (2022) 
<img width="741" height="770" alt="image" src="https://github.com/user-attachments/assets/34e213d9-e831-4ed4-99f6-45e3b919f7bd" />

**Result:**
The pairplot indicates positive relationships among population, density, and growth rate in several countries.

**Discussion:**
Countries with large populations and dense urban centers often maintain moderate to high growth rates. This pattern highlights the interplay between urbanization and demographic expansion, particularly in developing economies.

10. **Temporal Plot** – Population Change Over Time for Selected Countries
<img width="843" height="545" alt="image" src="https://github.com/user-attachments/assets/70814f0a-80e3-4f80-9c7f-53651ea12864" />

**Result:**
The temporal plot shows how the populations of China, India, the United States, Indonesia, and Brazil increased from 1970 to 2022.

**Discussion:**
China and India experienced the fastest growth, while the United States, Indonesia, and Brazil grew more slowly. This trend highlights Asia’s major role in global population growth over the past 50 years.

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
4. Run each cell in order to reproduce the preprocessing, visualizations, and analysis.
