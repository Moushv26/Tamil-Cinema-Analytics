🎬 Tamil Cinema Analytics — Excel Dashboard
📚 Project Overview
Tamil Cinema Analytics is an interactive Excel (.xlsm) dashboard that explores Kollywood movie data to surface trends across genres, years, directors, and lead actors. It blends PivotTables, PivotCharts, slicers, and lightweight calculations to answer questions like “Which genres rate highest?”, “How have ratings trended by year?”, and “Does hero rating correlate with movie rating?”

🎯 Key Objectives
Summarize movie performance by Genre, Year, Director, and Actor.

Highlight top/bottom performers with quick KPIs and comparative visuals.

Provide interactive filtering (slicers) for fast, ad-hoc exploration.

Examine the relationship between hero ratings and overall movie ratings.

Offer a clean, presentation-ready Dashboard sheet for stakeholders.

🛠️ Tech Stack
Excel (.xlsm) with PivotTables, PivotCharts, Slicers, Conditional Formatting

Data model: single flat table (DATASET) feeding pivots

Basic formulas/aggregations; no external add-ins required

✅ What’s Implemented (Dashboard Features)
Pivot analysis by Genre: Average movie_rating per genre (e.g., Biography ≈ 9.00, Adventure ≈ 8.33, Comedy ≈ 8.21).

Yearly trends: Average movie_rating by year (e.g., 2011 ≈ 8.27, 2013 ≈ 8.32, 2014 ≈ 7.90), enabling quick trend comparisons.

Director view: Average movie_rating by director (top examples in the sample include Pradeep Ranganathan, R. Ravikumar, etc., ≈ 9.00 in this dataset).

Actor (Hero) view: Average Hero_Rating by actor (several actors show averages near 9.00 based on available rows).

Correlation insight: Calculated correlation between Hero_Rating and movie_rating ≈ -0.03 (very weak/near-zero), suggesting star power alone doesn’t guarantee higher ratings.

Interactive slicers: Slicer objects (e.g., for Year/Genre/Director/Actor) to narrow down pivots and charts instantly.

Clean presentation layer: A DASHBOARD sheet composed from the pivot outputs with charts and formatting for quick storytelling.

Notes: Values above are derived from the included sample and will update as you refresh/extend the dataset.

📈 Business & Analytical Value
Identifies high-performing genres/directors for green-lighting similar projects.

Surfaces year-over-year shifts in audience preferences.

Separates actor buzz from movie quality via correlation, helping balance casting vs. script/director decisions.

Enables fast stakeholder exploration without writing formulas—just use slicers.

💡 Key Learnings
How to structure a flat table for PivotTables and maintain refreshable analysis.

Building conditional aggregation views (genre/year/director/actor) that stay robust as data grows.

Designing a single-page dashboard that’s both interactive and presentation-ready.

Interpreting weak correlations and avoiding misleading conclusions from small samples.

📂 Workbook Structure
DATASET — Source table with columns like Movie name, Genre, Rating, Director, Actor, PeopleVote, Year, Hero_Rating, movie_rating, content_rating, and a correlation field.

PIVOT ANALYSIS — Pivot tables for:

Average of movie_rating by Genre

Average of movie_rating by Year

Average of movie_rating by Director

Average of Hero_Rating by Actor

DASHBOARD — Curated visuals (pivot charts, KPIs, slicers) arranged for executive consumption.

▶️ How to Use
Open the .xlsm file and enable macros (if prompted).

Use slicers (e.g., Year, Genre, Director, Actor) to filter the entire dashboard.

Click Data → Refresh All after updating or replacing the dataset.

Export as PDF or present directly from the DASHBOARD sheet.

🚀 Future Enhancements
Add Top-N toggles (e.g., Top 10 movies/directors by rating).

Introduce box plots / distributions for deeper spread analysis of ratings.

Add trend lines and YoY deltas for clearer movement over time.

Create a quality score combining rating, votes, and recency.

Integrate a Power BI / Tableau version for web-shareable interactivity.

