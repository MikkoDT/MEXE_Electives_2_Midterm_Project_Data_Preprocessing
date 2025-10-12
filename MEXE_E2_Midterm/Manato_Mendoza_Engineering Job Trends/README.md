# 🧠 Data-Driven Analysis of Engineering Job Trends and Skill Demands in the U.S. Tech Industry

---

## 1. Group Information
**<p>Group Name** : Trendineer </p> 
**<p>Members** : Charles Vazh Manato & Jancen Mendoza</p>
**<p>Assigned Theme** : Engineering</p>
**<p>Topic** : Data-Driven Analysis of Engineering Job Trends and Skill Demands in the U.S. Tech Industry </p>


---

## 2. Project Overview
**Dataset Title:** U.S. Technology Jobs on Dice.com  
**Source:** [Kaggle – Dice.com Job Postings Sample](https://www.kaggle.com/datasets/PromptCloudHQ/us-technology-jobs-on-dicecom) 
**License/Attribution:** CC BY-SA 4.0 

**Objective:**  
To analyze job trends, salary patterns, and skill demands in the U.S. tech industry using data preprocessing and visualization techniques. The goal is to identify which engineering roles and skills are most in demand and how experience affects salary levels.

---

## 3. Preprocessing Summary
**Data Cleaning**
- Removed duplicates and standardized column names.  
- Handled missing values using median (numeric) and most frequent (categorical) imputation.  
- Cleaned salary data and extracted numeric values from text.  
- Converted text data to lowercase for uniformity.  

**Data Transformation**
- Created a new `salary_median` feature using `salary_min` and `salary_max`.  
- Parsed and converted experience text into numeric values.  
- Encoded categorical variables for analysis.  
- Ensured correct data types for numeric and categorical fields.  

**Data Visualization Preparation**
- Aggregated average salary per job title and location.  
- Filtered top skills and regions for clearer visualizations.  
- Exported processed data (`processed_jobs.csv`) for visualization.  

---

## 4. Visualizations
**Total:** 10 Visualizations  

### 1. **Histogram – Job Count by Specialization**  
   #### <p align = "center">Shows the distribution of engineering job postings by specialization.</p>
 <img width="980" height="484" alt="Histogramplot" src="https://github.com/user-attachments/assets/aad71ef1-f346-   4adf-bb44-73424e260b8e" />
   *Insight:* Software and data engineering roles dominate job postings.  


3. **Bar Plot – Average Salary by Specialization** *(replaced scatter plot)*  
   Compares average salaries across engineering disciplines.  
   *Insight:* Data Engineers and AI Engineers have the highest salary averages.  

4. **KDE Plot – Salary Distribution**  
   Visualizes the density of salary levels across roles.  
   *Insight:* Most job salaries fall between mid to high ranges, showing strong demand for skilled professionals.  

5. **Pairplot – Experience, Salary, and Location**  
   Compares how experience and salary vary across top job locations.  
   *Insight:* Higher salaries correlate with higher experience levels in tech hubs like California and New York.  

6. **Correlation Heatmap – Skills vs. Salary**  
   Displays correlations between specific skills and salary levels.  
   *Insight:* Skills like Python, Machine Learning, and AWS show strong positive correlation with salary.  

7. **Word Cloud – Most Demanded Skills**  
   Highlights the most frequent skills in job postings.  
   *Insight:* Python, SQL, and AWS appear as the most sought-after technical skills.  

8. **Boxplot – Salary by Job Title**  
   Compares salary distributions across job titles.  
   *Insight:* Data Engineers show a tighter salary range, while Software Engineers show wider pay variation.  

9. **Violin Plot – Salary by Region**  
   Illustrates salary distribution by geographic location.  
   *Insight:* West Coast regions exhibit higher median salaries with less variation.  

10. **Temporal Plot – Job Posting Trends (Simulated)**  
   Shows the trend of job postings over the dataset sequence.  
   *Insight:* A steady upward trend indicates consistent hiring activity.  

11. **Skill Clustering – Grouping by Required Skills**  
   Clusters jobs based on skill similarity using K-Means.  
   *Insight:* Skill clusters reveal specialization categories such as software development, data science, and cloud engineering.  

---

## 5. Key Insights
1. Data-related and AI-focused roles offer the highest salaries.  
2. Python, SQL, and AWS are the most in-demand skills.  
3. Experience level strongly influences salary growth.  
4. Tech hubs (e.g., California, New York, Texas) dominate job availability.  
5. Skill-based clustering reveals clear specialization trends across engineering fields.  

---

## 6. How to Run
1. Open the notebook (`Midterm_Project_Data_Preprocessing.ipynb`) in **Google Colab**.  
2. Upload the dataset file (`dice_com-job_us_sample.csv`).  
3. Install dependencies by running:  
   ```bash
   !pip install pandas numpy seaborn matplotlib scikit-learn wordcloud
