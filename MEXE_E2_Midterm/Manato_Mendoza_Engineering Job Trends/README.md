# 🧠 Data-Driven Analysis of Engineering Job Trends and Skill Demands in the U.S. Tech Industry

---

## 1. Group Information
**<p>Group Name** : Trendineer </p> 
**<p>Members** : Charles Vazh Manato & Jancen Mendoza</p>
**<p>Assigned Theme** : Engineering</p>
**<p>Topic** : Analysis on Data Engineer Jobs </p>


---

## 2. Project Overview
**Dataset Title:** DataEngineer  
**Source:** [Kaggle – Data Engineer Jobs](https://www.kaggle.com/datasets/andrewmvd/data-engineer-jobs) 
**License/Attribution:** CC BY-SA 4.0 

**Objective:**  
To analyze job trends, salary patterns, career progression patterns, and regional differences in demand in the U.S. Data Engineering industry using data preprocessing and visualization techniques.
---

## 3. Preprocessing Summary
**Data Cleaning**
These steps ensure the dataset is free from errors, inconsistencies, and unusable formats.
- Removed placeholder values (“-1”) and converted them to NaN.
- Cleaned the Salary Estimate column by removing symbols and text labels.
- Extracted min, max, and average salary from salary strings.
- Standardized text fields (e.g., removing line breaks, fixing spacing).
- Verified company-related fields (Size, Revenue, Founded) for consistency.

**Data Transformation**
These steps convert raw data into structured, meaningful features.
- Created new numeric salary features: min_salary, max_salary, and avg_salary.
- Converted text columns to lowercase for uniformity.
- Converted categorical fields (Industry, Sector, Ownership Type, Easy Apply) into numeric encodings.
- Ensured proper data types for numeric and categorical columns.

**Handling Missing Values**
These steps ensure that missing information does not corrupt the analysis.
- Identified all missing values (including those hidden as “-1”).
- Replaced missing categorical values with NaN.
- Prepared the dataset for future imputation or removal strategies.

**Feature Engineering (Light)**
We created new meaningful information from existing columns.
- Generated the average salary, which becomes the target variable for linear regression.
- Prepared job descriptions for potential keyword extraction (skills frequency visualization).

**Visualization Preparation**
Transformations done specifically to support visual insights.
- Cleaned and formatted salary data for histograms and boxplots.
- Organized text data for keyword bar charts (e.g., Python, SQL, AWS counts).
- Structured numeric fields (Rating, Salary) for scatter plots and correlations.


---

## 4. Visualizations

### 1. **Histogram – Job Count by Specialization**  
   #### <p align = "center">Shows the distribution of engineering job postings by specialization.</p>
 <img width="980" height="484" alt="Histogramplot" src="https://github.com/user-attachments/assets/f1a470ce-2916-4ff6-bd6c-73f676efe312" />

   #### <p align = "center">The most frequent job titles indicate high-demand specializations. </p>
   This chart shows the top 15 job specializations by the number of postings.
It highlights that Java Developers, Project Managers, and Network Engineers are the most in-demand roles, indicating a strong demand for software and IT-related positions in the job market.

---

### 2. **KDE Plot – Salary Distribution**  
   #### <p align = "center"> Visualizes the density of salary levels across roles.</p>  
   <img width="701" height="479" alt="KDEplot" src="https://github.com/user-attachments/assets/5b0c5f20-71b2-4ae8-bd13-657425dfe46e" />

   #### <p align = "center"> Most job salaries fall between mid to high ranges, showing strong demand for skilled professionals. </p>
   This KDE plot shows how salaries are spread across different roles.
Most salaries fall between $60,000 and $150,000 per year, with several peaks indicating common salary ranges within that interval.

---

### 3. **Bar Plot – Average Salary by Specialization** *(replaced scatter plot)*  
   #### <p align = "center">Compares average salaries across engineering disciplines.</p>
   <img width="984" height="484" alt="Barplot" src="https://github.com/user-attachments/assets/b4764600-30b8-4457-be97-02980cdecd66" />
   
  #### <p align = "center"> Data Engineers and AI Engineers have the highest salary averages.</p>
  This bar chart shows the most in-demand skills mentioned in job postings.
It reveals that Java, SQL, and development skills are the most frequently required, highlighting their importance in today’s job market.

---


### 4. **Pairplot – Experience, Salary, and Location**  
   #### <p align = "center"> Compares how experience and salary vary across top job locations. </p>

   <img width="832" height="613" alt="pairplot2" src="https://github.com/user-attachments/assets/40f82cfe-b7b1-46d3-9593-e52f951e3812" />


   #### <p align = "center">  Higher salaries correlate with higher experience levels in tech hubs like California and New York.  </p>
   This pairplot shows the relationship between experience and median salary across major cities.
It indicates that salaries generally increase with experience, and locations like New York and San Francisco tend to have higher salary ranges compared to other cities.

---

### 5. **Correlation Heatmap – Skills vs. Salary**  
   #### <p align = "center"> Displays correlations between specific skills and salary levels.</p>
<img width="892" height="657" alt="Heatmap" src="https://github.com/user-attachments/assets/755332ca-9798-4560-b948-6935c83ec30e" />

   #### <p align = "center"> Skills like Python, Machine Learning, and AWS show strong positive correlation with salary.</p>
   To find the most valuable skills, look at the bottom row, labeled salary_median. The darker the red square where a skill intersects with salary_median, the stronger its link to a higher salary.

---

### 6. **Missingness Plot – Most Demanded Skills**  
  #### <p align = "center"> Highlights the most frequent skills in job postings.  </p>
<img width="926" height="483" alt="missingness" src="https://github.com/user-attachments/assets/d7779fbb-013e-491c-b126-6b5b68b5d42b" />


  
   #### <p align = "center"> The missingness plot provides a quick overview of how complete the dataset is, particularly for the skills-related column, which is essential for identifying demand trends in engineering jobs. If a large portion of skill data is missing, it suggests the need for data enrichment or more consistent job listings.</p>

---

### 7. **Boxplot – Salary by Job Title**  
   #### <p align = "center"> Compares salary distributions across job titles.  </p>
<img width="734" height="636" alt="Boxplot" src="https://github.com/user-attachments/assets/144e2f60-0a01-4721-b23c-2a7edb45bfaa" />

   
   #### <p align = "center"> Data Engineers show a tighter salary range, while Software Engineers show wider pay variation. </p>
   This chart show thes the salary distribution for different job title, most job have a median salary between 100,000 and 120,000 USD. Systems Engineer and Developer Engineer teend to have slightly higher upper ranges compare to others.

---

### 8. **Scatter Plot – Salary by Region**  
  #### <p align = "center">  Illustrates salary distribution by geographic location. </p>

<img width="1286" height="682" alt="scatterplot" src="https://github.com/user-attachments/assets/80f5d71e-e406-49e5-a58a-144dc5b95911" />

  
  #### <p align = "center"> This visualization shows how salaries vary across different U.S. regions.
Each point represents a job posting, helping to identify which areas offer higher pay for engineering roles.
Clusters of higher points indicate regions with stronger salary demand, often corresponding to major tech hubs such as California, Texas, or New York.</p>

---

### 9. **Temporal Plot – Job Posting Trends (Simulated)**  
  #### <p align = "center">  Shows the trend of job postings over the dataset sequence. </p>
<img width="984" height="484" alt="Temporal" src="https://github.com/user-attachments/assets/4b153ab8-e043-4434-8274-136179f06b4b" />

  
  #### <p align = "center">  A steady upward trend indicates consistent hiring activity. </p>
  There's a steady upward trend, which indicates continuous and stable hiring activity with no major drops or slowdowns.

---

### 10. **Skill Clustering – Grouping by Required Skills**  
   #### <p align = "center"> Clusters jobs based on skill similarity using K-Means. </p>

<img width="692" height="551" alt="StaticCluster" src="https://github.com/user-attachments/assets/ca9a9a2f-1321-4c2f-adb2-5af0af7298a8" />

   
   #### <p align = "center"> Skill clusters reveal specialization categories such as software development, data science, and cloud engineering. Each cluster represents a distinct category of jobs that share common skill patterns (e.g., data-focused, software development, robotics, or cloud computing roles). The Cluster IDs are color-coded and indicate different skill-based job groups. This helps identify which skill combinations frequently appear together and how diverse the job market is across technical areas.</p> 
**</p>Cluster ID meaning**</p>
   </p> 0: 'Data Analyst Roles'</p>
   </p> 1: 'Web Development Jobs'</p>
   </p> 2: 'Mechanical/Robotics'</p>
   </p> 3: 'Cloud & DevOps'</p>
   </p> 4: 'Machine Learning Engineers'</p>

---

## 5. Key Insights
1. Data-related and AI-focused roles offer the highest salaries.  
2. Python, SQL, and AWS are the most in-demand skills.  
3. Experience level strongly influences salary growth.  
4. Tech hubs (e.g., California, New York, Texas) dominate job availability.  
5. Skill-based clustering reveals clear specialization trends across engineering fields.  

---

## 6. How to Run
<p>1. Download the file located at the "notebooks" folder then open the notebook in Google Colab</p>
<p>2. Install dependencies from requirements.txt.</p>
<p>3. Run All cells</p>
<p>4. Upload Data Set named 'dice_com-job_us_sample.csv' found in the data folder</p>
