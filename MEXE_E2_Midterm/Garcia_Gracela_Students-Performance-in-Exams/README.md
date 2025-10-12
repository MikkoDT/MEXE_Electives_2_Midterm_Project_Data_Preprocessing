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
| **Description:** The histogram above displays the distribution of students’ Math scores. The data follows an approximately normal distribution, with the majority of scores concentrated between 50 and 80. This indicates that most students perform at an average to above-average level. Very few students scored below 30 or above 90, suggesting that extreme performance levels are uncommon. |
| **Insight:** Overall, the results imply that student performance in Math is well-balanced, with consistent outcomes across the sample. The pattern may reflect effective teaching methods and a solid understanding of the subject among most students. Nonetheless, the small number of low performers may require targeted academic support, while top-performing students could benefit from enrichment opportunities to further enhance their skills. |

---

<h3 id="visualization-1-histogram-plot">Visualization 2: Heatmap -  Score Correlation</h3>
<img width="533" height="435" alt="image" src="https://github.com/user-attachments/assets/ae471bce-5796-4edd-9aa7-446354e1dc34" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** The heatmap visualizes the correlation coefficients among Math, Reading, and Writing scores. The values range from 0.80 to 0.95, showing strong positive relationships across all subjects. The highest correlation (0.95) is observed between Reading and Writing scores, indicating that students who perform well in Reading also tend to perform well in Writing. |
| **Insight:** The strong correlations suggest that language-related skills (Reading and Writing) are closely linked, likely due to shared comprehension and communication abilities. Meanwhile, the moderately strong correlation between Math and the other two subjects implies that while mathematical and language skills are related, they also reflect distinct cognitive strengths. These insights can help educators design integrated learning approaches that reinforce overlapping skills while addressing unique subject challenges. |

---

<h3 id="visualization-1-histogram-plot">Visualization 3: Box Plots - Gender vs. Reading Score</h3>
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/440afeb3-a04f-4829-90ff-405eb40d0c91" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** The box plot compares Reading scores between female and male students. Female students generally have a higher median score and less variation in performance compared to males. Male students show a slightly lower median and wider distribution, suggesting more variability in Reading achievement. |
| **Insight:** Female students tend to outperform male students in Reading, displaying stronger and more consistent results. This may be influenced by differences in reading habits, language engagement, or classroom participation. Understanding these patterns can help educators develop targeted interventions to support male students and sustain female students’ high performance. |

---

<h3 id="visualization-1-histogram-plot">Visualization 4: Pair Plot - Score Relationships</h3>
<img width="740" height="741" alt="image" src="https://github.com/user-attachments/assets/d49f4cac-d560-4467-8fbc-c8dd429ff0ab" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** The pair plot visualizes relationships among Math, Reading, and Writing scores. Each diagonal shows the distribution of scores per subject, while off-diagonal scatterplots reveal strong positive linear relationships between every pair. |
| **Insight:** Student performance across all three subjects is strongly correlated. Those who excel in one subject tend to perform well in others, implying consistent academic strengths and transferable cognitive skills such as reasoning and comprehension. |

---

<h3 id="visualization-1-histogram-plot">Visualization 5: Count Plot - Parental Level Education</h3>
<img width="954" height="547" alt="image" src="https://github.com/user-attachments/assets/9f85d085-9032-4ca7-934e-5addbed7634f" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** The count chart presents the number of students grouped by parental education level. The largest groups come from families where parents completed some college or earned an associate’s degree. Fewer students have parents with bachelor’s or master’s degrees. |
| **Insight:** Most students come from households with moderate educational backgrounds, possibly reflecting broader population patterns. The smaller share of highly educated parents may impact access to learning resources or academic guidance, emphasizing the need for school-based support systems. |

---

<h3 id="visualization-1-histogram-plot">Visualization 6: Grouped Heatmap - Average Score by Parental Education</h3>
<img width="1036" height="624" alt="image" src="https://github.com/user-attachments/assets/8a2a6006-2ab0-4649-9a9e-b00e6f450803" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** This heatmap shows the average student scores based on parental education and ethnicity (A–E). Darker colors mean higher scores. Students with parents holding college or master’s degrees generally perform better, while those with less educated parents score lower. |
| **Insight:** The study shows that students with more educated parents perform better in school. Ethnic groups D and E also scored higher, suggesting that culture, family support, resources, and motivation greatly influence student success. |

---

<h3 id="visualization-1-histogram-plot">Visualization 7: Scatter Plot - Reading vs. Writing Scores</h3>
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/7078c39a-7da0-4489-af00-563c72033ffc" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** This scatter plot shows the relationship between reading and writing scores of students. Each dot represents a student. The orange dots are those who completed test preparation, while the blue dots are those who did not. |
| **Insight:** Students who finished test prep usually scored higher in both reading and writing. There is also a clear positive relationship—students who are good at reading tend to be good at writing as well. |

---

<h3 id="visualization-1-histogram-plot">Visualization 8: Strip Plot - Distribution of Individual Reading Scores</h3>
<img width="850" height="547" alt="image" src="https://github.com/user-attachments/assets/42b73589-934e-4c5a-8223-10b6bd0e5857" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** This strip plot shows how students’ reading scores vary based on their parents’ education levels. Each dot represents one student’s score. |
| **Insight:** Students whose parents have higher education, such as a bachelor’s or master’s degree, tend to have higher reading scores. Those with parents who only finished high school or some high school usually have lower and more varied scores. |

---

<h3 id="visualization-1-histogram-plot">Visualization 9: Missingness Plot - Data Absence</h3>
<img width="2062" height="947" alt="image" src="https://github.com/user-attachments/assets/ac5cbd62-127b-44d5-be45-52bd05ce40e9" />

| **Key Findings and Analysis** |
| :--- |
| **Description:** This missingness plot shows that every column has complete data, with no missing values across all 1,000 student records. |
| **Insight:** The dataset is clean and fully complete, making it ready for further analysis. |

---

<h3 id="visualization-1-histogram-plot">Visualization 10: KDE Plot - Test Prep Course vs. Math Score</h3>
<img width="584" height="455" alt="image" src="https://github.com/user-attachments/assets/f007691c-f695-4e52-b91b-bb5a9b2e2a1f" />

| **Key Findings and Analysis** |
| :--- |
| **Description: This KDE (Kernel Density Estimate) plot displays the distribution of math scores for students based on whether they completed the test preparation course or did not.** |
| **Insight: Students who completed the test prep tend to have higher math scores, indicating that the preparation course may have had a positive impact on their performance.** |


</div>

  
## 5. Key Insights

### 1. Preparation Effectiveness

  The Test Preparation is Highly Effective. Students who completed the test preparation course evidently scored higher across all three subjects (Math, Reading, and Writing) than does who did not. This indicated a strong positive correlation between the test preparation and performance in test.

### 2. Parental Education Level Matters

  There is a positive correlation between the highest level of parental education and student scores. Students whose parents have a degree generally outperforms those whose parents only completed high school


### 3. Socio-Economic Disparity

  The disparity on Socio-Economic status is evident as students who receive "standard" lunch outperforms students who receive "Free/reduced" lunch. It highlights a pronounced influence of socio-economic status on the academic outcome of a student.

### 4. Math Score Variability

  Math is distinguished as the most variable subject as its distribution has the widest spread and lowest average. We could infer that it is the most challenging or variable subject for students.

### 5. Gender Performance Split

  The trend about gender performance is visible as female students typically score higher and Reading and Writing, while male students generally score higher in Math.


## 6. How to Run
- Open the notebook in Google Colab.  
- Install the required libraries using `pip install -r requirements.txt`.  
- Make sure the file **StudentPerformance.csv** is in the `data/` folder (or update the path if it’s somewhere else).
- Run all the cells in order to see the analysis, visualizations, and results.
