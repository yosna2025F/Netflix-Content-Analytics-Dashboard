# Netflix-Content-Analytics-Dashboard
End-to-end Netflix content analysis dashboard built with Python and Tableau Public, analyzing 8,700+ titles across genres, geography, ratings, and catalog growth trends.

## 🔗 Live Dashboard
[View on Tableau Public](https://public.tableau.com/views/NetflixContentAnalyticsDashboard_17835096806040/ExecutiveOverview?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## 📸 Dashboard Preview
![Overview](overview.png)

## 🛠️ Tech Stack
- Python (pandas) — data cleaning & transformation
- Tableau Public — interactive dashboard
- Dataset: Netflix Movies and TV Shows (Kaggle)

## 🔑 Key Findings
1. Netflix added 90% of its catalog between 2015 and 2020
2. Movies make up 70% of all titles; TV Shows 30%
3. The United States dominates with 3,600+ titles — nearly 4x India
4. Nearly 46% of Netflix content is Adult-rated (TV-MA/R)
5. Netflix movies peak at 90–105 minutes runtime

## 📊 Calculated Fields (Tableau)
- **Total Titles**: `COUNTD([Show Id])`
- **Total Movies**: `COUNTD(IF [Type] = "Movie" THEN [Show Id] END)`
- **Total TV Shows**: `COUNTD(IF [Type] = "TV Show" THEN [Show Id] END)`
- **Movie %**: `[Total Movies] / [Total Titles]`
- **Avg Movie Duration**: `AVG(IF [Type] = "Movie" THEN [Duration Minutes] END)`
- **Adult Content %**: `COUNTD(IF [Rating Group] = "Adult" THEN [Show Id] END) / [Total Titles]`

## 🧹 Python Cleaning Steps
1. Converted `date_added` from string to datetime
2. Extracted `year_added` and `month_added` as separate columns
3. Split `duration` into `duration_minutes` (movies) and `duration_seasons` (TV shows)
4. Grouped ratings into 4 buckets: Kids, Family, Teen, Adult
5. Exploded `listed_in` into `netflix_genres.csv` (one row per genre)
6. Exploded `country` into `netflix_countries.csv` (one row per country)

## 📁 Repository Structure
Netflix-Content-Analytics-Dashboard/
├── clean_netflix.py
├── netflix_clean.csv
├── netflix_genres.csv
├── netflix_countries.csv
├── netflix_content_analytics_dashboard.twbx
├── screenshots/
│   ├── overview.png
│   ├── geography.png
│   ├── ratings.png
│   └── deep_dive.png
└── README.md
