## 1. Group Information
- **Group Name: Young Stunna**  
- Baldomero, Danielle Genly C.
- Amores, Shawn Michael B.
- **Assigned Theme: Entertainment**
- **Topic: Analysing Top 100 IMDb Movies till 2020**

## 2. Project Overview
- **Dataset Title: top_100_movies_full_best_effort**  
- **Source: [Kaggle](https://www.kaggle.com/datasets/shayanzk/imdb-top-100-movies-dataset-2025-edition)**  
- **License/Attribution: This data set has Attribution 4.0 International wherein users are free to: Share by copying and redistribute the material in any medium or format for any purpose, even commercially. Adapt wherein user is able to remix, transform, and build upon the material for any purpose, even commercially. The licensor cannot revoke these freedoms as long as user follows the license terms.**
  
- **Objective: To analyze the Top 100 IMDb movies with different visualizations or comparison plots and determine how each detailed information of a movie under the top 100 correlate to each other and what such information contributes to the movie and how people react to the movie through their ratings.**

## 3. Preprocessing Summary
With the missing values presented below:
  
  <img width="2045" height="1001" alt="image" src="https://github.com/user-attachments/assets/8e794a4f-1912-4b22-aba8-9431e0921e72" /> <!-- MIssingness Plot -->
The pair decided on integrating these preprocessing techniques:
1. Standardizing Categorical and Numerical Data
- *Removes spaces and inconsistencies like " USA " vs "USA".*
- *Convert columns that should be numeric and columns that should be text.*
4. Handling Missing Values
  - *Replacing NaN values into 0*
5. Imputation 
6. One-Hot Encoding
- *Split genres, actors and countries by '|' and strip whitespace.*

## 4. Visualizations

<h3 align="center"> Bar Chart – Top 10 Genres by IMDb Rating, Rotten Tomatoes and Metacritic </h3>

*Identifies which movie genres have the highest average IMDb ratings (50%), Rotten Tomatoes (30%) and Metacritic reviews (20%) among the Top 100 movies.*

<img width="990" height="590" alt="image" src="https://github.com/user-attachments/assets/58ba22d2-1381-4257-8c6c-280e1d872586" /> <!-- Plot for Top 10 Genres -->
#### Observation on analysing Bar Chart:
- Genres like Music, Sport, and Biography rank the highest in combined IMDb, Rotten Tomatoes, and Metacritic ratings. THis could suggest that audiences and critics favor real-life stories and artistic themes. Meanwhile, popular genres like Action and Sci-Fi score slightly lower, implying greater variability in quality within blockbuster-driven genres.

<h3 align="center"> Scatter Plot - Performance of Actors in the top 100 based on their IMDb ratings,Rotten Tomatoes and Movie Count </h3>

*Shows actors mentioned in the top 100 the rate of their performance based on the IMDb ratings and rotten tomatoes of the movie they are starred in* 

<img width="1169" height="473" alt="image" src="https://github.com/user-attachments/assets/1f2c3e6d-6765-4fd5-9a8f-ebaf1939cbbc" /> <!-- Scatter plot -->

<img width="1163" height="473" alt="image" src="https://github.com/user-attachments/assets/0bf039f8-57c8-4c2b-949c-43a018602b9c" /> <!-- Scatter Plot  -->

#### Observation on analysing Scatter Plot:
- Most actors appear on the left side (1–2 movies in the top 100), yet many of them still achieve high IMDb ratings (8.5–9.2). This suggests that even with fewer films in the top list, actors can maintain strong performance quality, indicating a “quality over quantity” pattern in top-rated films.

<h3 align="center">Line Chart – Average Ratings Over Years</h3>

*Tracks movie trends or box office growth over time*
<img width="1101" height="454" alt="image" src="https://github.com/user-attachments/assets/fc1a4134-3dd2-4aae-8bd8-952cf89a7ff5" /> <!-- Line Plot  -->

<img width="1099" height="436" alt="image" src="https://github.com/user-attachments/assets/69491bee-afb0-49cc-a5ab-e02567eb3519" /> <!-- Line Plot 2 -->
<img width="1060" height="480" alt="image" src="https://github.com/user-attachments/assets/3181037a-7c87-47cc-92e4-7fa7b586a602" /> <!-- Line Plot 2.1 -->

#### Observation on analysing Line Plot:
- Across nearly a century of film production, the average combined ratings mostly stayed between 7.5 and 9.0, showing that overall movie quality has remained strong and stable throughout the years and the sudden dips might correspond to historical or industrial disruptions, such as the effects of World War II or shifts in cinematic styles and audience expectations during the 1980s.

- The data where Box Office is focused, shows a noticeable surge in box office earnings starting around the 1970s, which continues to fluctuate at much higher levels compared to earlier decades. This rise likely reflects the commercialization of cinema, improvements in global distribution, and the rise of blockbuster filmmaking

<h3 align="center"> Stacked Bar Chart – Movies per Country by Decade </h3>
  
*Compares the number of movies produced by each country over different decades, highlighting regional trends in film production.*

<img width="1188" height="590" alt="image" src="https://github.com/user-attachments/assets/d2efb57f-4fd6-49f8-8c8d-2dfc77d3bdb2" />  <!-- Stacked Bar Plot-->
#### Observation on analysing Stacked Bar Chart:
- The graph showed how United States peaked in producing movies, contributing to releasing entertainment movies globally and even those produced got included to the Top 100.  However, upon reading the 2000s, it displayed the increased participation of Europe and Asia, highlighting the globalization of cinema.


<h3 align="center"> Area Chart – Number of Movies Released per Year </h3>
  
*Shows the trend of how many top-rated movies were released over time, reflecting the growth or decline of the film industry.*

<img width="1105" height="440" alt="image" src="https://github.com/user-attachments/assets/3396329f-68e1-4598-bd3c-ccbf895c838e" /> <!-- Area Chart Plot-->

<img width="1068" height="417" alt="image" src="https://github.com/user-attachments/assets/b52ae67c-d3f4-4999-8cf7-9518354a1e06" /> <!-- Area Chart Plot.1-->
#### Observation on analysing Area Chart:
- The graph shows no consistent upward or downward pattern, with movie counts fluctuating across the decades. This suggests that movie production was sporadic, possibly influenced by historical, technological, or economic factors rather than a steady industry growth.


<h3 align="center"> Correlation Heatmap - Comprehensive Online Database Metric Score and Year </h3>
  
*Highlighting positive and negative relationships between variables like ratings, votes, and revenue.*


<img width="896" height="804" alt="image" src="https://github.com/user-attachments/assets/276dd8bb-ce5b-4af4-8222-5b4e83a4964c" />  <!-- Heat Map-->
#### Observation on analysing Correlation Heat Map:
- The graph shows no consistent upward or downward pattern, with movie counts fluctuating across the decades. This suggests that movie production was sporadic, possibly influenced by historical, technological, or economic factors rather than a steady industry growth.

<h3 align="center"> Box Plot – Box Office Revenue per Genre and per Directors </h3>

*Genre categories and Directors visualizes how each performs in box office revenue.*

 <img width="1190" height="590" alt="image" src="https://github.com/user-attachments/assets/5d840597-486f-4bf7-a21c-c6b2f3053f84" /> <!--- Box Plot Genre-->
 <img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/4a51eb2f-8170-431d-94b4-43bd485711fa" />  <!--- Box Plot Directors-->

 #### Observation on analysing Box Plots of Genre on Box Office Contribution and Director Box Office Contribution:
- The box plots show that Action and Drama genres dominate with the highest earnings, whereas Thriller, Comedy, and Animation generate lower but more consistent revenues. Peter Jackson and Christopher Nolan lead in box office revenue, while classic directors earn less.

<h3 align="center">  Histogram – Distribution of IMDb Ratings per Genre </h3>

*Shows the frequency distribution of IMDb scores, highlighting how most movies cluster within certain rating ranges.*
<img width="988" height="595" alt="image" src="https://github.com/user-attachments/assets/94934a81-830b-43a8-8980-fd2e40e14353" />  <!---Histogram of Genres-->

#### Observation on analysing Histogram:
- The Hisrtogram plot shows that Western, Action, and History genres have the highest average IMDb ratings, indicating they are generally well-received by audiences. Meanwhile, genres like Sport, Film-Noir, and Horror have slightly lower ratings but still remain above 8, suggesting overall strong performance across all genres. The small variation in ratings implies that most genres in the dataset maintain consistently high audience approval.

<h3 align="center">  Pair Plot - Relationships between numerical features in the Top 100 Movies </h3>

<img width="1963" height="2031" alt="image" src="https://github.com/user-attachments/assets/0e95fcbe-923b-4e6f-932c-915cb9740938" />  <!--- Pair plot of all numerical features-->

 #### Observation on analysing Pair Plot relationship of all numerical features:
- The pair plot shows moderate positive correlations among IMDb Rating, Rotten Tomatoes %, and Metacritic Score, suggesting consistency between critics and audiences. Box Office ($M) slightly rises with higher ratings and Oscars Won, while Runtime and Year show weak relationships with other features.
  
<h3 align="center">  Cluster – Number of Movies Released per Year </h3>
  
*Creating a clean subset of movie numerical features for further pattern or group analysis.*
<img width="1168" height="477" alt="image" src="https://github.com/user-attachments/assets/65efc425-c18f-444c-96fd-e79ab28be327" />

#### Observation on analysing Area Chart:
- The graph clusters: Cluster 0 - High Performers / Critically Acclaimed ; Cluster 1 - Commercial Hits / Box Office Leaders (but mid average ratings ; Cluster 2 - Average or Balanced Movies ; Cluster 3 - Low Performers / Underrated or Niche Films.

## 5. Key Insights
- The data gave simple visualizations of how movies constantly spike or dip yearly or even in decades, giving us insight that movie popularity is either unpredictable or simply changes depending on factors that watchers are under.  Letting us know that movie preference or trends constantly change often unpredictably.
- Movies though that have almost a heartfelt production, with genres like Biography, Music, and Sport consistently achieve the highest combined scores across IMDb, Rotten Tomatoes, and Metacritic. This could suggest that audiences and critics tend to favor real-life stories and artistic or performance-based narratives over action-heavy or purely fictional content.
- Most actors appear in only 1–2 of the Top 100 films, yet they often star in highly rated movies (8.5–9.2 IMDb). This reflects how strong individual performances and well-selected roles contribute more to acclaim than the sheer number of appearances.  Or movies that remain in the top 100 despite the years and has high ratings than most, suggests that people prefer watching quality over quantity or actor-appearance or genre.

## 6. How to Run
- Open the notebook in Google Colab.
- Install dependencies from `requirements.txt`.
- Run All cells
- Upload Data Set: 'top_100_movies_full_best_effort.csv'
