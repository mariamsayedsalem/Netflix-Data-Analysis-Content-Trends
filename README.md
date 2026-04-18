# 🎬 Netflix Data Analysis & Content Trends

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.3.0+-blue.svg)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.4+-orange.svg)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.11+-green.svg)](https://seaborn.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-yellow.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Project Idea](#project-idea)
- [Key Objectives](#key-objectives)
- [Tools & Technologies](#tools--technologies)
- [Dataset Description](#dataset-description)
- [Project Workflow](#project-workflow)
- [Project Timeline](#project-timeline)
- [Project Insights](#project-insights)
- [Team Members](#team-members)
- [Roles & Responsibilities](#roles--responsibilities)
- [KPIs](#kpis)
- [Instructor](#instructor)
- [Future Improvements](#future-improvements)
- [Installation](#installation)
- [Project Files](#project-files)
- [Contact](#contact)

---

## 📖 Project Overview

Understanding content distribution and historical trends is crucial for streaming platforms. This project analyzes a comprehensive Netflix dataset to explore the ratio of movies to TV shows, geographical production trends, and release patterns over time.

Using data cleaning and exploratory data analysis (EDA) techniques, this project transforms raw data into actionable insights, providing a clear picture of Netflix's global content strategy.

---

## 💡 Project Idea

This project aims to take a raw dataset of Netflix shows and movies, apply rigorous data cleaning methodologies to create a "Golden Record", and perform deep exploratory analysis. The final output includes insightful visualizations that highlight audience preferences, top producing nations, and platform growth.

---

## 🎯 Key Objectives

- 🔄 Clean and preprocess raw Netflix data (handling duplicates, missing values).
- 📊 Analyze distribution patterns between Movies and TV Shows.
- 🌍 Identify geographical dominance in content production.
- 📈 Visualize growth trends of added content over the decades.
- 🛠️ Demonstrate proficiency in Python data manipulation.

---

## 🛠️ Tools & Technologies

| Category | Technologies |
|----------|-------------|
| **Programming** | Python |
| **Data Processing** | pandas, numpy |
| **Visualization** | Matplotlib, Seaborn |
| **Development** | Jupyter Notebook |

---

## 📊 Dataset Description

The dataset (`netflix_titles.csv`) contains **8,790+ records** including:
- `type`: Identifier - A Movie or TV Show
- `title`: Title of the Movie / TV Show
- `director` & `country`: Production details
- `date_added` & `release_year`: Time-based metrics
- `rating` & `duration`: Content specifics
- `listed_in`: Genres and categories

---

## 🔄 Project Workflow

### 1. 🧹 Data Cleaning & Preprocessing
- Removed duplicate records to ensure data integrity.
- Standardized column names and stripped whitespace.
- Converted `date_added` to standard datetime format.
- Extracted numerical values from the text-based `duration` column.

**Tools used:** Python (pandas)

---

### 2. 📈 Exploratory Data Analysis (EDA)

Exploratory analysis was performed to answer key questions such as:
- What is the ratio of Movies to TV Shows?
- Which countries produce the most content?
- How has content production grown over the years?
- What are the most common genres?

**Tools used:** Python (pandas, Matplotlib, Seaborn)

---

### 3. 📊 Data Visualization

Generated static visualizations to clearly present insights:
- **Pie Charts:** For content type distribution.
- **Bar Charts:** Ranking the top producing countries.
- **Line Graphs:** Tracking the exponential growth of content releases.

**Tools used:** Python (Matplotlib, Seaborn)

---

## 📅 Project Timeline

| Phase | Duration | Focus | Key Tasks |
|-------|----------|-------|-----------|
| **Problem Definition** | Week 1 | Business Understanding | • Define key questions to answer<br>• Understand dataset structure |
| **Data Understanding & EDA** | Weeks 2-3 | Initial Quality Check | • Load and inspect dataset<br>• Check for missing values & duplicates<br>• Summary statistics |
| **Data Cleaning** | Weeks 4-5 | Dataset Engineering | • Standardize dates and extract features<br>• Export clean dataset |
| **Deep Analysis & Insights** | Weeks 6-7 | Pattern Detection | • Build charts for countries, years, and types<br>• Identify top genres |
| **Visualization & Reporting** | Weeks 8-9 | Dashboard & Storytelling | • Create final visualizations<br>• Summarize key findings |
| **Final Delivery** | Week 10 | GitHub Documentation | • Document methodology in README<br>• Upload all files |

---

## 📊 Visual Project Timeline

```mermaid
gantt
    title Netflix Data Analysis Project Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1
    Problem Definition           :a1, 2026-04-01, 7d
    section Phase 2
    Data Understanding & EDA      :a2, after a1, 14d
    section Phase 3
    Data Cleaning                 :a3, after a2, 14d
    section Phase 4
    Deep Analysis & Insights      :a4, after a3, 14d
    section Phase 5
    Visualization & Reporting     :a5, after a4, 14d
    section Phase 6
    Final Delivery                :a6, after a5, 7d
```

## 💡 Project Insights

The analysis helps manufacturing managers to:

- 🎭 Genres: Dramas, International Movies, and Comedies are the most common genres.
- 🚀 Explosive Growth: There was a massive spike in content added after the year 2015.
- 🌍 Top Producers: The United States is the leading country in content production, followed by India and the UK.
- 🎬 Content Dominance: Movies heavily dominate the platform (69.7%) compared to TV Shows (30.3%).

---

## 📊 KPIs (Key Performance Indicators)

> Metrics used to measure project success:

-✅ Data Quality: 100% of duplicate rows removed and dates standardized.
-✅ Code Efficiency: Clean, commented, and reproducible Python notebook.
-✅ Insight Clarity: Clear visualizations answering all business questions.
-✅ Documentation Completeness: Comprehensive README and project structure

---

## 🧑‍🏫 Instructor

**Under the supervision of:**  
**Dr. Dina Ezzat**

---

## 🚀 Future Improvements

- [ ] Connect the cleaned dataset to Power BI or Tableau to build an interactive dashboard.
- [ ] Perform sentiment analysis on the movie titles or descriptions.
- [ ] Build a simple recommendation system based on genres and directors.
- [ ] Integrate external data (e.g., IMDB ratings) for deeper analysis.

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/mariamsayedsalem/Manufacturing-Downtime-Analysis-Forecasting.git

# Navigate to project directory
cd Manufacturing-Downtime-Analysis-Forecasting

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebooks
jupyter notebook notebooks/
```

---

## 📁 Project Files

You can access all project files, datasets, and notebooks here:  
🔗 **[GitHub Repository](https://github.com/mariamsayedsalem/Manufacturing-Downtime-Analysis-Forecasting)**

---

## 📬 Contact

If you would like to collaborate, discuss data projects, or professional opportunities, feel free to reach out.

<p align="left">

<a href="mailto:mariems00000@gmail.com">
<img src="https://img.shields.io/badge/Email-mariems00000%40gmail.com-red?style=for-the-badge&logo=gmail">
</a>

<a href="tel:+201128533281">
<img src="https://img.shields.io/badge/Phone-%2B20%20112%20853%203281-green?style=for-the-badge&logo=whatsapp">
</a>

<a href="https://github.com/mariamsayedsalem">
<img src="https://img.shields.io/badge/GitHub-mariamsayedsalem-black?style=for-the-badge&logo=github">
</a>

<a href="https://www.linkedin.com/in/maryam-sayed-salem-6265702a7">
<img src="https://img.shields.io/badge/LinkedIn-Maryam%20Salem-blue?style=for-the-badge&logo=linkedin">
</a>

</p>

---

## ⭐ Support

If you found this project useful, please consider giving it a star on GitHub!

---
**© 2026 Manufacturing Downtime Analysis Team. All Rights Reserved.**
