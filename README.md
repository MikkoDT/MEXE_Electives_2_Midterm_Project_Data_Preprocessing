# 📘 MEXE Electives 2 — Midterm Project: Data Preprocessing

## 🔹 Project Overview
Each pair will take the assigned **theme** (**excel file of your themes is attached to this repository**), find a real-world dataset, preprocess it, and produce **10 meaningful visualizations** using Python in **Google Colab**.  

- Work must be uploaded in this **central GitHub repository**.  
- Each group will have their own folder named:  
  ```
  <Pair1Surname>_<Pair2Surname>_<Topic>
  ```
- Inside the folder, include your **Google Colab notebook**, **cleaned dataset**, and a **README.md** (use the template provided).  

---

## 📅 Deadlines
- **Topic Submission (to Instructor):** Sunday, **October 5, 2025, until 12:00 AM**  
  - Submit pair name, dataset (title + source), planned 10 visualizations, and preprocessing steps (at least 3).  

- **Final Submission (GitHub):** During the **midterm presentation week** (date to be announced).  

---

## 📂 Repository Structure
```
MEXE_E2_Midterm/
│
├── Pair1Surname_Pair2Surname_Topic/
│   ├── notebooks/
│   │   └── Topic_Midterm_Pair1Surname_Pair2Surname.ipynb
│   ├── data
│   │   └── DATA_SOURCE.txt   # if dataset too large
│   ├── README.md             # pair project summary
│   └── requirements.txt
│
├── Pair1Surname_Pair2Surname_Topic/
│   └── ...
│
└── presentation/ (optional slides or PDFs per group)
```

---

## 📝 Student Instructions

### Step 1. Topic Submission
By the deadline, send to the instructor:
- Pair names or Individual name if no partner
- Topic
- Dataset (title + source link)  
- Planned 10 visualizations (list + short purpose)  
- Planned preprocessing tasks (at least 3)  

### Step 2. Project Work
- Preprocess the dataset step bystep, please see attached Ch9 notebook (handle missing values, duplicates, data types, outliers, etc.).  
- Generate at least **10 visualizations** that provide real insights.  
- Add short captions for each visualization.  

### Step 3. Upload to GitHub
- Create your pair folder: `<Pair1Surname>_<Pair2Surname>_<Topic>`  
- Include:
  - **Notebook** in `notebooks/`  
  - **Dataset** in `data/`  
  - **README.md** using the template below  
  - **requirements.txt** listing libraries (pandas, numpy, seaborn, matplotlib, etc.)  

### Step 4. Presentation
- Present directly from your GitHub folder.  
- Duration: **3–6 minutes**.  
- Flow: Dataset → Preprocessing → 3 key visuals → Insights.  

---

## 📊 Visualization Requirements
At least **10 plots**, including:  
- 2 distribution plots (histograms, KDE)  
- 2 multivariate plots (scatter, pairplot)  
- 1 correlation heatmap  
- 1 missingness plot  
- 1 categorical comparison (bar / countplot)  
- 1 box/violin plot (spread / outliers)  
- 1 temporal plot (if applicable)  
- 1 advanced (PCA / clustering / grouped heatmap)  

---

## ✅ Grading (100 pts)
- Preprocessing — 25 pts  
- Visualizations — 25 pts  
- Code & reproducibility — 15 pts  
- Documentation — 10 pts  
- Presentation & deadlines — 25 pts  

---

# 📑 Group README Template

Each group must include a `README.md` file inside their folder. Use this format:

## 1. Group Information
- **Group Name:**  
- **Members:**  
- **Assigned Theme:**
- **Topic:**

## 2. Project Overview
- **Dataset Title:**  
- **Source (URL or reference):**  
- **License/Attribution:**  
- **Objective:** (1–2 sentences about what you want to show with this dataset)  

## 3. Preprocessing Summary
- List preprocessing steps you applied.  

## 4. Visualizations
- Total: **10**  
- Short description + insight for each plot.  

## 5. Key Insights
- 3–5 main findings from your data.  

## 6. How to Run
- Open the notebook in Google Colab.  
- Install dependencies from `requirements.txt`.  
