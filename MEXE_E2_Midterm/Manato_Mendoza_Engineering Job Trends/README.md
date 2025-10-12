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

### 1. **Histogram – Job Count by Specialization**  
   #### <p align = "center">Shows the distribution of engineering job postings by specialization.</p>
 <img width="980" height="484" alt="Histogramplot" src="https://github.com/user-attachments/assets/ae3c3826-bb88-4afd-835d-e8ee29ee8b74" />

   #### <p align = "center">The most frequent job titles indicate high-demand specializations. </p>
   This chart shows the top 15 job specializations by the number of postings.
It highlights that Java Developers, Project Managers, and Network Engineers are the most in-demand roles, indicating a strong demand for software and IT-related positions in the job market.

---

### 2. **KDE Plot – Salary Distribution**  
   #### <p align = "center"> Visualizes the density of salary levels across roles.</p>  
   <img width="701" height="479" alt="KDEplot" src="https://github.com/user-attachments/assets/ffd6c07f-221d-4843-8282-ba49de6f8f0d" />

   #### <p align = "center"> Most job salaries fall between mid to high ranges, showing strong demand for skilled professionals. </p>
   This KDE plot shows how salaries are spread across different roles.
Most salaries fall between $60,000 and $150,000 per year, with several peaks indicating common salary ranges within that interval.

---

### 3. **Bar Plot – Average Salary by Specialization** *(replaced scatter plot)*  
   #### <p align = "center">Compares average salaries across engineering disciplines.</p>
   <img width="984" height="484" alt="Barplot" src="https://github.com/user-attachments/assets/47a1040b-e654-4223-8443-c93ac8c45170" />
   
  #### <p align = "center"> Data Engineers and AI Engineers have the highest salary averages.</p>
  This bar chart shows the most in-demand skills mentioned in job postings.
It reveals that Java, SQL, and development skills are the most frequently required, highlighting their importance in today’s job market.

---


### 4. **Pairplot – Experience, Salary, and Location**  
   #### <p align = "center"> Compares how experience and salary vary across top job locations. </p>

   <img width="832" height="613" alt="pairplot2" src="https://github.com/user-attachments/assets/16d28d07-bfc0-4951-9d1a-20c0d2060072" />


   #### <p align = "center">  Higher salaries correlate with higher experience levels in tech hubs like California and New York.  </p>
   This pairplot shows the relationship between experience and median salary across major cities.
It indicates that salaries generally increase with experience, and locations like New York and San Francisco tend to have higher salary ranges compared to other cities.

---

### 5. **Correlation Heatmap – Skills vs. Salary**  
   #### <p align = "center"> Displays correlations between specific skills and salary levels.</p>
<img width="892" height="657" alt="Heatmap" src="https://github.com/user-attachments/assets/8145086e-4e69-46e3-9bed-9c4d08a8a61d" />

   #### <p align = "center"> Skills like Python, Machine Learning, and AWS show strong positive correlation with salary.</p>
   To find the most valuable skills, look at the bottom row, labeled salary_median. The darker the red square where a skill intersects with salary_median, the stronger its link to a higher salary.

---

### 6. **Missingness Plot – Most Demanded Skills**  
  #### <p align = "center"> Highlights the most frequent skills in job postings.  </p>
<img width="926" height="483" alt="missingness" src="https://github.com/user-attachments/assets/a4d294e9-eb33-403c-a54b-8e35563898e8" />


  
   #### <p align = "center"> The missingness plot provides a quick overview of how complete the dataset is, particularly for the skills-related column, which is essential for identifying demand trends in engineering jobs. If a large portion of skill data is missing, it suggests the need for data enrichment or more consistent job listings.</p>

---

### 7. **Boxplot – Salary by Job Title**  
   #### <p align = "center"> Compares salary distributions across job titles.  </p>
<img width="734" height="636" alt="Boxplot" src="https://github.com/user-attachments/assets/7e84718e-8138-49f0-b5d0-2c296e59ec95" />

   
   #### <p align = "center"> Data Engineers show a tighter salary range, while Software Engineers show wider pay variation. </p>
   This chart show thes the salary distribution for different job title, most job have a median salary between 100,000 and 120,000 USD. Systems Engineer and Developer Engineer teend to have slightly higher upper ranges compare to others.

---

### 8. **Scatter Plot – Salary by Region**  
  #### <p align = "center">  Illustrates salary distribution by geographic location. </p>

<img width="1286" height="682" alt="scatterplot" src="https://github.com/user-attachments/assets/5c47d333-d5c4-42d3-a2df-20882804e99e" />

  
  #### <p align = "center"> This visualization shows how salaries vary across different U.S. regions.
Each point represents a job posting, helping to identify which areas offer higher pay for engineering roles.
Clusters of higher points indicate regions with stronger salary demand, often corresponding to major tech hubs such as California, Texas, or New York.</p>

---

### 9. **Temporal Plot – Job Posting Trends (Simulated)**  
  #### <p align = "center">  Shows the trend of job postings over the dataset sequence. </p>
<img width="984" height="484" alt="Temporal" src="https://github.com/user-attachments/assets/4f0b38d7-5009-42e7-ac42-5cdbff38b1f7" />

  
  #### <p align = "center">  A steady upward trend indicates consistent hiring activity. </p>
  There's a steady upward trend, which indicates continuous and stable hiring activity with no major drops or slowdowns.

---

### 10. **Skill Clustering – Grouping by Required Skills**  
   #### <p align = "center"> Clusters jobs based on skill similarity using K-Means. </p>

<img width="692" height="551" alt="StaticCluster" src="https://github.com/user-attachments/assets/2b1789da-8a49-4e09-a308-bf3c1db0431e" />
<img width="898" height="465" alt="interactive" src="https://github.com/user-attachments/assets/795023e8-2c18-46a1-bc6d-7ea9ef3c3fd7" />

   
   #### <p align = "center"> Skill clusters reveal specialization categories such as software development, data science, and cloud engineering. Each cluster represents a distinct category of jobs that share common skill patterns (e.g., data-focused, software development, robotics, or cloud computing roles).
The Cluster IDs are color-coded and indicate different skill-based job groups.
This helps identify which skill combinations frequently appear together and how diverse the job market is across technical areas.</p> 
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
