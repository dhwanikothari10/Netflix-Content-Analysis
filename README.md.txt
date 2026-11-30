# Netflix Content Analysis

## Project Overview
This project explores Netflix Movies and TV Shows data to understand the platform's content library, content distribution, popular genres, country-wise production, ratings, and trends over time.

The analysis was performed using Python and data visualization libraries.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
- Dataset: Netflix Movies and TV Shows
- Source: [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Original records: 8,807
- Original columns: 12

## Project Workflow
1. Collected and loaded the Netflix dataset.
2. Explored the dataset using Pandas.
3. Identified and handled missing values.
4. Checked for duplicate records.
5. Converted date columns into datetime format.
6. Corrected inconsistent rating and duration values.
7. Created additional columns for year and month added.
8. Performed Exploratory Data Analysis (EDA).
9. Created visualizations using Matplotlib.
10. Saved the cleaned dataset and charts.

## Key Findings
- The dataset contains 6,131 Movies and 2,676 TV Shows.
- Movies account for approximately 69.62% of the content.
- The United States has the highest number of country credits, followed by India and the United Kingdom.
- 2019 had the highest number of content additions in the dataset, with 2,016 titles.
- International Movies, Dramas, and Comedies are among the most common genres.
- TV-MA is the most common content rating.
- The average movie duration is approximately 100 minutes.
- Most TV Shows have one season.

## Visualizations
The project includes eight visualizations:
1. Movies vs TV Shows
2. Top 10 Countries
3. Content Added Over Years
4. Top 10 Genres
5. Content Ratings
6. Movie Duration
7. TV Show Seasons
8. Release Year Trend

## Project Structure
```text
Netflix_Content_Analysis/
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   │
│   └── cleaned/
│       └── Netflix_Cleaned.csv
│
├── charts/
│   ├── 01_Movies_vs_TV_Shows.png
│   ├── 02_Top_10_Countries.png
│   ├── 03_Content_Added_Over_Years.png
│   ├── 04_Top_10_Genres.png
│   ├── 05_Content_Ratings.png
│   ├── 06_Movie_Duration.png
│   ├── 07_TV_Show_Seasons.png
│   └── 08_Release_Year_Trend.png
│
└── Netflix_Analysis.ipynb
```

## Conclusion
This project helped explore Netflix's content library and identify patterns in content types, genres, countries, ratings, and release trends using Python-based data analysis and visualization.