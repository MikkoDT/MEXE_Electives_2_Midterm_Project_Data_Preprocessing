# Banawa_Falcunaya_Netflix-Movies-and-TV-Shows

## 1. Group Information
Group Name:  **Watchers** <br>
Members: <br>
**Banawa, Kian Isaac P.** <br>
**Falcunaya, Vince Ian F.** <br>

Assigned Theme:  **Entertainment** <br>
Topic:  **Netflix Movies and TV Shows** <br>

---

## 2. Project Overview
Dataset Title:   **Netflix Movies and TV Shows** <br>
Source (URL or reference):https://www.kaggle.com/datasets/shivamb/netflix-shows <br>
License/Attribution:  **CC0: Public Domain** <br>

**Objective:** 
     To analyze Netflix’s catalog data and reveal patterns in content distribution over the years. This dataset aims to show trends in release years, genres, and content types, highlighting how Netflix’s library has evolved in size, variety, and focus over time.<br>

---

## 3. Preprocessing Summary
The preprocessing techniques that were used are:
1. Data Cleaning - Removed duplicates, irrelevant columns, and standardized text formatting to ensure consistent and accurate data.
2. Handling Missing Values - Filled or removed missing entries in important fields to maintain data completeness and reliability.
3. Outlier Handling - Detected and removed extreme or unrealistic values using the Interquartile Range (IQR) method to improve data accuracy.

---

## 4. Visualizations

### Visualization 1: Histogram Distribution of Netflix Titles by Release Dates
This plot shows how many titles were released each year, categorized by type (Movies or TV Shows).

<p align="center">
<img src="https://github.com/user-attachments/assets/037347b2-304a-4af6-8162-e33af766c266" width="800">

Netflix’s content library grew rapidly during the 2010s, showing how the platform focused on releasing newer titles and expanding its collection during that decade.

----

### Visualization 2: KDE Plot Distribution of Netflix Movie Durations
A kernel density plot visualizing the distribution of movie durations.

<p align="center">
<img src="https://github.com/user-attachments/assets/215388c8-8f4b-4d8f-b123-c4b73ac22b9e" width="800">

Most movies last between 90 to 120 minutes, which suggests that Netflix mainly offers standard-length films that are comfortable for general audiences to watch.

----

### Visualization 3: Scatter Plot of Release Year vs Duration by Type
Displays the relationship between a title’s release year and its duration, separated by content type.

<p align="center">
<img src="https://github.com/user-attachments/assets/27a41dfa-48f7-4850-99eb-4bd85112b0ed" width="800">

Movies tend to stay within a consistent runtime range across the years, while modern TV Shows often have fewer seasons, reflecting a trend toward shorter and more focused series.

----

### Visualization 4: Pairplot: Year Added, Duration, Release Year (by Type)
Shows pairwise relationships between numeric variables for both Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/6f91d92c-7dfa-4a9e-a5e1-023619f72126" width="800">

It shows that Netflix usually adds titles not long after their release, and both Movies and TV Shows maintain fairly consistent durations over time.

----

### Visualization 5: Correlation Matrix: Netflix Numeric Features
A heatmap showing correlations between numerical attributes like release year, duration, and seasons.

<p align="center">
<img src="https://github.com/user-attachments/assets/e6d8d6c0-090d-47c5-965f-2d412d4a773a" width="800">

A strong connection appears between release year and year added, meaning most new releases are quickly added to Netflix, while duration shows little connection to time-based features.

----

### Visualization 6: Missing Data Overview
Visualizes missing values in the dataset.

<p align="center">
<img src="https://github.com/user-attachments/assets/f387c910-f499-4fa9-b8cb-e54c48acd459" width="800">

It highlights that most details such as title, type, release year, and genre are complete, while only a few fields like the date a title was added or the number of seasons have missing information.

----

### Visualization 7: Count of Movies vs TV Shows
Compares the total number of Movies and TV Shows on Netflix.

<p align="center">
<img src="https://github.com/user-attachments/assets/57d30c8a-cff5-4ae3-9d50-925e7a14c449" width="800">

Movies make up most of the library, but the number of TV Shows has been steadily growing as Netflix continues to invest in original series.

----

### Visualization 8: Duration Distribution by Type
Displays how durations differ between Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/b820a1b1-03ce-47a4-aad5-814369361da8" width="800">

Movies generally fall around 90–120 minutes, while TV Shows vary widely depending on their number of seasons, showing more diversity in episode length and format.

----

### Visualization 9: Titles Added to Netflix per Year
Shows how many titles were added each year to the Netflix library.

<p align="center">
<img src="https://github.com/user-attachments/assets/e2637d06-291c-4541-8450-7e33b80878a7" width="800">

There’s a sharp rise in new additions between 2015 and 2019, highlighting Netflix’s major expansion period and focus on producing original content.

----

### Visualization 10: Genre vs Type Heatmap
Visualizes how genres are distributed between Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/4180a082-facb-4bfc-8718-0de5a1543c3f" width="800">

Drama and Comedy appear as the most common genres across both types, while Documentary and Reality content are more common among TV Shows, showing Netflix’s effort to offer a wide range of genres for different audiences.

----

## 5. Key Insights
- ### Rapid Growth in Recent Years –
  The number of titles on Netflix increased significantly after 2015, showing a strong expansion in its content library.
- ### Movies Dominate the Platform –
  Movies make up the majority of Netflix’s catalog, though TV shows have been steadily increasing in recent years.
- ### Typical Movie Length –
  Most Netflix movies have durations between 90 to 120 minutes, aligning with standard feature-length formats.
- ### Global Content Variety –
  The majority of titles come from the United States, but there’s a growing number of productions from India, the UK, and other countries, reflecting Netflix’s global strategy.
- ### Popular Genres –
  Drama and Comedy are the most common genres, dominating both movies and TV shows, followed by Documentaries and Action titles. 

## 6. How to Run
- Open the notebook in Google Colab.
- Install dependencies from requirements.txt.
- Run All cells
- Upload Data Set: 'netflix_titles.csv'

