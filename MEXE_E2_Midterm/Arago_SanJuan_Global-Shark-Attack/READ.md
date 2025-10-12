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

**Visualization 1: Histogram of Shark Attack VS Victim Age**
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
**Visualization 2:  KDE of Attack Frequency per Year**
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
