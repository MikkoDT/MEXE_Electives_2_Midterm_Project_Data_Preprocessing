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

## 6️⃣ How to Run
**▶️ Instructions:**
1. Open the notebook in **Google Colab**.  
2. Upload the dataset (or connect via Kaggle API).  
3. Install dependencies using:
   ```bash
   pip install -r requirements.txt
