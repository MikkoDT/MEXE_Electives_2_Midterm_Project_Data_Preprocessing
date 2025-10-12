# Banawa_Falcunaya_Netflix-Movies-and-TV-Shows

## 1. Group Information
Group Name:  **Watchers** 
Members:<br>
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

## 4. Visualizations

### Visualization 1: Histogram Distribution of Netflix Titles by Release Dates
This plot shows how many titles were released each year, categorized by type (Movies or TV Shows).

<p align="center">
<img src="[https://github.com/user-attachments/assets/f52e4435-34b4-4e40-9998-7ec95b478cc0](https://github.com/user-attachments/assets/037347b2-304a-4af6-8162-e33af766c266)" width="800">

The number of Netflix titles surged in the 2010s, showing rapid content growth during that decade.

----

### Visualization 2: KDE Plot Distribution of Netflix Movie Durations
A kernel density plot visualizing the distribution of movie durations.

<p align="center">
<img src="https://github.com/user-attachments/assets/215388c8-8f4b-4d8f-b123-c4b73ac22b9e" width="800">

Most Netflix movies tend to run between 90 and 120 minutes, indicating a focus on standard-length films appealing to broad audiences.

----

### Visualization 3: Scatter Plot of Release Year vs Duration by Type
Displays the relationship between a title’s release year and its duration, separated by content type.

<p align="center">
<img src="https://github.com/user-attachments/assets/27a41dfa-48f7-4850-99eb-4bd85112b0ed" width="800">

Older titles often have longer durations, while modern releases (especially shows) tend to be shorter and more concise.

----

### Visualization 4: Pairplot: Year Added, Duration, Release Year (by Type)
Shows pairwise relationships between numeric variables for both Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/6f91d92c-7dfa-4a9e-a5e1-023619f72126" width="800">

There’s a clustering effect suggesting consistent production durations for each content type, with TV shows added more recently.

----

### Visualization 5: Correlation Matrix: Netflix Numeric Features
A heatmap showing correlations between numerical attributes like release year, duration, and seasons.

<p align="center">
<img src="https://github.com/user-attachments/assets/e6d8d6c0-090d-47c5-965f-2d412d4a773a" width="800">

Duration correlates weakly with release year, indicating Netflix offers both short and long content across all eras.

----

### Visualization 6: Missing Data Overview
Visualizes missing values in the dataset.

<p align="center">
<img src="https://github.com/user-attachments/assets/d621be41-28f6-4ad4-9cf7-3d0ca094f2ef" width="800">

Some metadata fields (like director or cast) have significant missing data, which can impact deeper trend analysis.

----

### Visualization 7: Count of Movies vs TV Shows
Compares the total number of Movies and TV Shows on Netflix.

<p align="center">
<img src="https://github.com/user-attachments/assets/f6ba507e-f26e-406a-99bc-3a77117c7710" width="800">

Movies dominate the catalog, though TV shows are steadily increasing in share.

----

### Visualization 8: Duration Distribution by Type
Displays how durations differ between Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/b820a1b1-03ce-47a4-aad5-814369361da8" width="800">

Movies have fixed durations while TV shows cluster around shorter per-episode lengths.

----

### Visualization 9: Titles Added to Netflix per Year
Shows how many titles were added each year to the Netflix library.

<p align="center">
<img src="https://github.com/user-attachments/assets/e2637d06-291c-4541-8450-7e33b80878a7" width="800">

There’s a sharp increase in content additions from 2015 to 2019, highlighting Netflix’s expansion phase.

----

### Visualization 10: Genre vs Type Heatmap
Visualizes how genres are distributed between Movies and TV Shows.

<p align="center">
<img src="https://github.com/user-attachments/assets/4180a082-facb-4bfc-8718-0de5a1543c3f" width="800">

Genres like “Drama” and “Comedy” dominate both types, but “Documentaries” and “Reality TV” appear mostly under shows.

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



