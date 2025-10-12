# 🦈 Global Shark Attack Data Analysis

---

## 1️⃣ Group Information
**👥 Group Name:**  Due2daydo2day
 

**👩‍💻 Members:**
- Arago, Allan Jhasper P.  
- San Juan, John Christian C.  

**🎯 Assigned Theme:** Animals  
**📘 Topic:** Global Shark Attack  

---

## 2️⃣ Project Overview
**📊 Dataset Title:** *Global Shark Attack*  
**🔗 Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/mexwell/global-shark-attack)  
**📄 License / Attribution:** “Other (specified in description)” as listed by Kaggle.com

**🎯 Objective:**  
To explore and visualize global shark attack data from the following century, identifying patterns, hotspots, and risk factors that influence the frequency and nature of incidents.  

---

## 3️⃣ Preprocessing Summary
**🧹 Data Cleaning Steps Applied:**
- Handled missing and inconsistent values.  
- Removed duplicates and irrelevant columns.  
- Standardized categorical values (e.g., country names).  


---

## 4️⃣ Visualizations

### **Visualization 1: Histogram of Shark Attack VS Victim Age**
<img width="704" height="470" alt="image" src="https://github.com/user-attachments/assets/28c2d801-9cde-4346-be0c-cec489b8e093" />

**Desciprtion:** 

* The histogram illustrates the frequency of shark attack victims across age groups.

* The highest concentration occurs among individuals aged 20–29, showing that young adults are the most frequently affected demographic.

* This trend likely reflects greater participation in water-based activities such as surfing, swimming, and diving within this age group.

* Teenagers and individuals in their 30s also appear frequently, supporting the pattern that younger, active individuals face higher exposure risk.

* In contrast, older age groups (50+) show fewer incidents, likely due to less engagement in high-exposure ocean activities.

**Takeaway:** 
* Shark attacks predominantly affect younger, more active age groups, suggesting that lifestyle and exposure, rather than vulnerability, are key factors in encounter likelihood.
---
### **Visualization 2:  KDE of Attack Frequency per Year**
<img width="872" height="470" alt="image" src="https://github.com/user-attachments/assets/a63fee8c-3ac4-4548-8bde-979a10a58c9f" />

**Description:** 
* The KDE plot visualizes the distribution and frequency of shark attacks across a 100-year period.

* A small rise in the 1940s–1950s reflects limited but gradually increasing incident reports, likely affected by incomplete documentation during that era.

* The moderate rise around the 1970s aligns with the surge in ocean recreation and surfing culture, increasing human–shark interactions.

* The sharpest increase from the late 1990s to early 2020s highlights a significant growth in reported attacks — likely driven by more coastal tourism and improved global record-keeping rather than heightened shark aggression.

* The slight dip near 2023 may result from incomplete data for the most recent years.

**Takeaway:** 
* The long-term upward trend in shark attack records primarily reflects greater human ocean activity and improved reporting systems, not an actual rise in shark hostility.
---
### **Visualization 3: Scatter Plot of Age vs Year (Colored by Fatal Y/N)**
<img width="1543" height="611" alt="image" src="https://github.com/user-attachments/assets/0b5a24c5-7b7c-4f9e-b522-08a4008ca6e3" />

**Description:** 
* The scatter plot visualizes how victim age relates to the year of occurrence in shark attacks.

* Most data points cluster around the 15–35 age range, showing that younger individuals are more frequently involved in incidents, likely due to higher participation in recreational water activities.

* The increasing density of points in later years suggests a rise in reported shark attacks, which may result from both growing coastal activity and improved record-keeping.

* Despite the broader spread of ages over time, the concentration around young adults remains consistent, implying that exposure rather than age itself drives attack likelihood.

**Takeaway:** 
* Shark attacks are most common among active young adults, and their apparent increase through time likely reflects greater human–ocean interaction and enhanced reporting accuracy rather than a surge in shark aggression.
---
### **Visualization 4:  Pairplot of Age, Year, and Fatality**
<img width="583" height="518" alt="image" src="https://github.com/user-attachments/assets/b49d7204-d873-4d65-8286-38615233fa7a" />

**Description:** 
* The pairplot explores how victim age, year of attack, and fatality outcomes relate to each other across the dataset.

* Most victims fall within the 10–35 age range, indicating that younger individuals are the most frequently involved in shark encounters.

* The density of attacks increases in later decades, suggesting that either shark incidents have become more frequent or data recording has improved over time.

* Both fatal and non-fatal attacks follow similar distributions across age and year, with non-fatal outcomes slightly more common — likely a reflection of advances in emergency care and public safety.

* The overall pattern highlights that age and year jointly explain attack trends, though fatality likelihood remains relatively stable.

**Takeaway:**
* Shark attacks have become more frequently documented over time, especially among younger individuals, but modern safety measures have contributed to a higher survival rate.
---
### **Visualization 5: Correlation Heatmap of Numerical Values**
<img width="640" height="605" alt="image" src="https://github.com/user-attachments/assets/39837b2b-f287-498c-9dde-c3f8dd5181ff" />

**Description:** 
* The correlation heatmap shows the relationships between numerical features — Age, Year, and Fatal (Y/N) — in global shark attack data.

* The Age–Year correlation (0.18) is weakly positive, meaning that the average age of victims has slightly increased over time, though the trend is minimal.

* The Age–Fatal correlation (0.02) is nearly zero, suggesting that age has no significant effect on whether an attack is fatal or not — both young and older victims face similar outcomes.

* The Year–Fatal correlation (-0.23) is weakly negative, indicating that fatal attacks have decreased over time, likely due to better safety practices, faster emergency response, and improved awareness.

* Overall, correlations are weak, showing that fatality outcomes are influenced more by external conditions (e.g., safety measures, medical access) than by the victim’s age or the year itself.

**Takeaway:**
* Fatal shark attacks have become less frequent in recent decades, reflecting advances in rescue and medical care, while victim age remains a minor factor in determining fatality.
---

---
## 5️⃣ Key Insights
**💡 Major Findings:**

* 📈 Shark attack frequency has increased over the past century, mainly due to greater human ocean activity and improved global reporting, not rising shark aggression.

* 👥 Young adults (ages 20–35) are the most affected group, reflecting their active participation in ocean-based recreation such as surfing and swimming.

* 🏖️ The USA, Australia, and South Africa record the highest number of incidents, correlating with extensive coastlines and popular beach tourism.

* ⚰️ Fatal attacks have decreased over time, likely due to better safety measures, faster medical response, and public awareness.

---
### **Visualization 6: Missingness Plot**
<img width="2069" height="1074" alt="image" src="https://github.com/user-attachments/assets/f69e4b90-b0c5-4304-8d90-19ec236a6249" />


**Desctiption:**

The missingness plot visualizes the proportion of missing values in key dataset features.

* Core fields like Date, Year, Type, Country, and Activity are mostly complete, ensuring strong reliability for temporal and geographic analysis.

* Features such as Age, Sex, and Species show notable gaps, which could limit detailed demographic or biological insights.

* Variables like Injury and Time also have missing values, likely due to inconsistent or incomplete incident reporting over time.
 
* Despite these gaps, the dataset remains suitable for identifying broad patterns and trends once appropriate cleaning and imputation are applied.

**Takeaway:**
* While the dataset provides a solid foundation for trend and frequency analysis, improving data consistency for personal and species details would enhance future research accuracy.

---
### **Visualization 7: Bar Plot: Top 10 Countries by Number of Shark Attacks**
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/00cfb119-88a2-4329-9573-13ca23bb3af3" />

**Description:**

The bar plot highlights the top countries with the most recorded shark attacks.

* The United States leads by a significant margin, followed by Australia and South Africa, reflecting their active coastal recreation and large surf communities.

* Papua New Guinea, the Bahamas, and Brazil show moderate incident counts, suggesting regional exposure to marine activities but smaller populations or fewer reporting mechanisms.

* Countries like New Zealand, Mexico, New Caledonia, and Réunion record fewer cases, indicating either lower exposure or stronger safety regulations.

* The distribution emphasizes that shark attacks correlate more with human ocean activity than shark population density.

**Takeaway:**
Shark attacks are most frequent in nations with long coastlines, warm waters, and thriving beach tourism, reinforcing that human presence in shark habitats—not shark aggression—is the main driver of attack frequency.

---

### **Visualization 8: Violin Plot Victim Age VS Fatal (Y/N)**
<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/a46d2c7a-a82b-4493-b4a3-4e9eb0b2b49f" />

**Description:**

The violin plot displays the distribution of victim ages in shark attacks, separated into fatal (1) and non-fatal (0) categories.

* Both fatal and non-fatal cases are most concentrated among individuals aged 20–30, indicating that young adults are the most commonly affected group.

* The age spread is wider for fatal cases, showing that while young people dominate the data, fatalities can occur across nearly all age ranges.

* The non-fatal group has a denser center, suggesting that most victims survive despite similar exposure patterns.

**Takeaway:**
Young adults face the highest risk of shark attacks, likely due to their active participation in ocean-related activities, but modern safety measures appear to reduce fatality rates.

---

### **Visualization 9: Temporal Plot, Annual Trend of Shark Attack by Activity and Fatality**
<img width="1179" height="684" alt="image" src="https://github.com/user-attachments/assets/b040320b-6af4-4823-8769-4f45a1aab080" />


**Description:**

This Temporal graph shows the annual trend of shark attacks grouped by the Activity the victim was engaged in, and also tracks the total number of Fatal (0) versus Non-Fatal (1) outcomes, all from 1923 to 2023.

* Dominant Category: The most frequent category of attack is "Unknown" activity (red line), which has surged dramatically since the 1990s.

* Top Known Activities: Among activities that were identified, Swimming and Fishing are the most common, showing a gradual increase in incidents over the 100-year period.

* Rarity of Fatalities: The lines for Fatal (0) and Non-Fatal (1) outcomes remain extremely low and stable throughout the century.

**Takeaway:**
While the total number of reported attacks has increased (driven by "Unknown" activity), the annual risk of a fatality from an attack has remained consistently minimal.

---

### **Visualization 10: Grouped Heatmap, Country vs Species**
<img width="1289" height="784" alt="image" src="https://github.com/user-attachments/assets/0077cdcb-e82c-45ec-8bc5-6b6f919a8e2b" />


**Description:**
This heatmap is a quick look at where and what kind of sharks are involved in attacks.

* The Biggest Finding: The vast majority of attacks in the two top-ranking countries, Australia and the USA, are recorded as being by an "Unknown Shark" (dark red cells). This means the species was not identified in most cases.
  
* Top Locations: Australia and the USA have the most recorded shark attacks overall.
  
* Overall Rarity: Attacks by specific, known species (like White, Tiger, or Bull Sharks) are relatively rare across all countries shown (mostly light yellow/orange cells).
  
**Takeaway:**
The USA and Australia have the most attacks, but we don't know the species for most of them.

---


***🌍 Overall Key Insights: Global Shark Attack Analysis (1923–2023)***

**📈 Increasing Trends Over Time:**

The temporal and KDE plots reveal a clear upward trend in recorded shark attacks throughout the 20th and early 21st centuries. This rise is largely attributed to improved global reporting, increased human activity in coastal waters, and the growth of recreational ocean sports such as surfing and diving.

**👥 Age Demographics and Risk Exposure:**

Across the histogram, scatter, and violin plots, the 20–35 age group consistently shows the highest number of victims. This suggests that younger adults, being the most active in ocean activities, face a higher risk of encounters rather than being more susceptible to fatal outcomes.

**⚰️ Fatality Patterns:**

The correlation heatmap and pairplot indicate that fatal attacks have decreased slightly over time, showing weak or negative correlations between fatality and year. This implies that better medical response, rescue systems, and awareness have helped reduce fatalities despite more total incidents.

**🌊 Geographic Distribution:**

The bar chart highlights that the USA, Australia, and South Africa record the highest number of attacks — countries known for extensive coastlines and popular beach tourism. The trend strongly links shark attacks to human presence in marine habitats rather than to specific shark population behaviors.

**🏄 Activity-Based Insights:**

The temporal activity plot shows that surfing, swimming, and diving account for most attacks. These activities involve high water exposure in nearshore environments, where sharks commonly feed or travel, explaining their elevated risk.

**🧩 Data Completeness and Reliability:**

The missingness plot indicates that while core variables like Date, Country, and Activity are well-documented, personal attributes such as Age, Sex, and Species have data gaps. Despite this, the dataset remains robust for analyzing temporal and activity-based trends after preprocessing and imputation.

---

## 6️⃣ How to Run
**▶️ Instructions:**
1. Open the notebook in **Google Colab**.  
2. Upload the dataset (or connect via Kaggle API).  
3. Install dependencies using:
   ```bash
   pip install -r requirements.txt
