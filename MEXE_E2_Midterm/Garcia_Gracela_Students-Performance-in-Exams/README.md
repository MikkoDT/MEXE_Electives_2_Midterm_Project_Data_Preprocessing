## 1. Group Information
- **Group Name:**

  - GG

- **Members:**  

  - Garcia, Ron Ivan

  - Gracela, Jharry

- **Assigned Theme:**

  - School

- **Topic:** 

  - Students Performance in Exams

## 2. Project Overview
- **Dataset Title:** 

  Students Performance in Exams

- **Source (URL or reference):**  

  https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

- **License/Attribution:**  

  Unknown/Jakki Seshapanpu

  *We acknowledge the contributor for the data used in this analysis for educational purposes*

- **Objective:** (1–2 sentences about what you want to show with this dataset)  

  This project aims to identify patterns in students’ exam results and see how factors like parental education or test preparation impact their performance

## 3. Preprocessing Summary
- **Feature Engineering**

  Generates an overall average score and a binary column showing whether a student passed all subjects.
  
- **Data Cleaning**
  
  Handles data gaps, standardizes numeric scores, and encodes categorical fields for consistency.

- **Categorical Encoding**

  Encodes non-ordinal categorical data into numerical format for easier processing and modeling.
  
## 4. Visualizations
<div align="center">

<h3 id="visualization-1-histogram-plot">Visualization 1: Histogram - Math Score Distribution</h3>
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/8c99ef20-7d5e-4dd9-9a5c-64cc48e99ee8" />

| **Key Findings and Analysis** |
| :--- |
| **Description: The histogram above displays the distribution of students’ Math scores. The data follows an approximately normal distribution, with the majority of scores concentrated between 50 and 80. This indicates that most students perform at an average to above-average level. Very few students scored below 30 or above 90, suggesting that extreme performance levels are uncommon.** |
| **Insight: Overall, the results imply that student performance in Math is well-balanced, with consistent outcomes across the sample. The pattern may reflect effective teaching methods and a solid understanding of the subject among most students. Nonetheless, the small number of low performers may require targeted academic support, while top-performing students could benefit from enrichment opportunities to further enhance their skills.** |

---

<h3 id="visualization-1-histogram-plot">Visualization 2: Heatmap -  Score Correlation</h3>
<img width="533" height="435" alt="image" src="https://github.com/user-attachments/assets/ae471bce-5796-4edd-9aa7-446354e1dc34" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 3: Box Plots - Gender vs. Reading Score</h3>
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/440afeb3-a04f-4829-90ff-405eb40d0c91" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 4: Pair Plot - Score Relationships</h3>
<img width="740" height="741" alt="image" src="https://github.com/user-attachments/assets/d49f4cac-d560-4467-8fbc-c8dd429ff0ab" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 5: Count Plot - Parental Level Education</h3>
<img width="954" height="547" alt="image" src="https://github.com/user-attachments/assets/9f85d085-9032-4ca7-934e-5addbed7634f" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 6: Grouped Heatmap - Average Score by Parental Education</h3>
<img width="1036" height="624" alt="image" src="https://github.com/user-attachments/assets/8a2a6006-2ab0-4649-9a9e-b00e6f450803" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 7: Scatter Plot - Reading vs. Writing Scores</h3>
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/7078c39a-7da0-4489-af00-563c72033ffc" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 8: Strip Plot - Distribution of Individual Reading Scores</h3>
<img width="850" height="547" alt="image" src="https://github.com/user-attachments/assets/42b73589-934e-4c5a-8223-10b6bd0e5857" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 9: Missingness Plot - Data Absence</h3>
<img width="2062" height="947" alt="image" src="https://github.com/user-attachments/assets/ac5cbd62-127b-44d5-be45-52bd05ce40e9" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |

---

<h3 id="visualization-1-histogram-plot">Visualization 10: KDE Plot - Test Prep Course vs. Math Score</h3>
<img width="584" height="455" alt="image" src="https://github.com/user-attachments/assets/f007691c-f695-4e52-b91b-bb5a9b2e2a1f" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** |
| **Insight:** |


</div>

  
## 5. Key Insights
- Reading and writing scores are strongly correlated — students who perform well in reading tend to also perform well in writing.
- Completion of test preparation courses is associated with modestly higher average scores, particularly in reading and writing.
- Higher levels of parental education generally correspond with higher average student performance across all subjects. 
- Gender differences exist for specific subjects (e.g., reading) but magnitude should be reported with sample statistics (median, IQR) and significance tests.
- A non-negligible number of students fall below the *passed_all* threshold, indicating potential areas for targeted academic interventions.

## 6. How to Run
- Open the notebook in Google Colab.  
- Install the required libraries using `pip install -r requirements.txt`.  
- Make sure the file **StudentPerformance.csv** is in the `data/` folder (or update the path if it’s somewhere else).
- Run all the cells in order to see the analysis, visualizations, and results.
