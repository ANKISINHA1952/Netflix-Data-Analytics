# 🎬 Netflix Data Analytics Project  
### Data Cleaning | Exploratory Analysis | Interactive Dashboard | Business Insights

---

# 📌 1. Business Problem Statement

Netflix has thousands of movies and TV shows across multiple countries and genres.  
The objective of this project is to analyze Netflix content data to answer key business questions:

- How has Netflix content grown over time?
- Which countries contribute the most content?
- What genres dominate the platform?
- Who are the top content creators (directors)?
- What is the distribution between Movies and TV Shows?
- What ratings dominate the platform?

This project simulates a real-world data analytics workflow from raw dataset to business dashboard.

---

# 📂 2. Dataset Overview

The dataset contains metadata about Netflix Movies and TV Shows.

### 📊 Columns Description

| Column Name   | Description |
|---------------|------------|
| show_id       | Unique ID of content |
| type          | Movie or TV Show |
| title         | Title of the content |
| director      | Director name |
| country       | Country of origin |
| date_added    | Date added to Netflix |
| release_year  | Year of release |
| rating        | Age rating classification |
| duration      | Duration (minutes/seasons) |
| listed_in     | Genre category |

---

# 🧹 3. Data Cleaning Process

### 🔹 Issues Found in Raw Data
- Missing values in director and country
- Inconsistent date formats
- Multiple genres in single column
- Duplicate entries
- Null ratings

### 🔹 Cleaning Steps Performed
- Filled / handled missing values
- Converted `date_added` to datetime format
- Extracted year added
- Standardized content type labels
- Cleaned and separated genre values
- Removed duplicates
- Created derived columns for analysis

---

# 📉 Before vs After Cleaning

| Metric | Before Cleaning | After Cleaning |
|--------|-----------------|---------------|
| Missing Director Values | High | Reduced |
| Date Format | String | Datetime |
| Duplicate Records | Present | Removed |
| Genre Column | Unstructured | Standardized |

---

# 📊 4. Exploratory Data Analysis (EDA)

Analysis was performed using Python (Pandas, Matplotlib, Seaborn).

### Key Analytical Areas:

- Content Growth Over Years
- Movies vs TV Shows Comparison
- Country-wise Content Distribution
- Genre Popularity
- Top Directors by Titles
- Rating Distribution
- Content Duration Analysis

---

# 📈 5. Key Business Insights

🔹 Movies dominate the Netflix catalog compared to TV Shows.  

🔹 Content production increased significantly after 2015.  

🔹 Drama and International Movies are among the most common categories.  

🔹 A small number of countries contribute a large portion of content.  

🔹 Mature ratings (TV-MA, R) dominate the platform, indicating target audience focus.  

🔹 A few directors contribute multiple titles, but most directors contribute only 1–2 titles.

---

# 📊 6. Tableau Interactive Dashboard

An interactive dashboard was created using Tableau.

### Dashboard Components:

### 🔹 KPIs
- Total Titles
- Total Movies
- Total TV Shows

### 🔹 Global Map
- Country-wise content distribution
- Interactive filtering

### 🔹 Genre Analysis
- Top categories by volume

### 🔹 Director Analysis
- Top content creators

### 🔹 Advanced Features
- Map-based filtering
- Dynamic KPIs
- Clean professional layout
- Dashboard interaction controls

---

# 🌍 Live Dashboard (Optional)

Add your Tableau Public link here:

---

# 🚀 How to Run the Project

### 🔹 Python Analysis

1. Clone the repository
2. Install dependencies
3. Open Jupyter Notebook
4. Run `eda.ipynb`

### 🔹 Tableau Dashboard

Open:  ("https://public.tableau.com/views/NETFLIXANALYTICSDASHBOARD_17721708087870/NetflixContentAnalysisDashboard?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link")

# 👤 Author

Ankit Sinha  
Data Scientist  

---

# ⭐ If you found this project useful, consider giving it a star!