# MLB 2025 Season Analytics

## Overview

An exploratory sports analytics project analyzing MLB player and team performance during the 2025 season.

The project uses Python for data cleaning, PostgreSQL and SQL for data management and analysis, and Power BI for data visualization.

## Tools

- Python (pandas, NumPy)
- PostgreSQL
- pgAdmin
- SQL
- Power BI

## Data Cleaning

Used Python to prepare the raw batting, pitching, and team datasets for analysis.

The cleaning process included:
- Selecting relevant columns.
- Standardizing column names.
- Converting data types.
- Removing unnecessary columns.
- Handling missing values.
- Exporting cleaned datasets as CSV files.

## SQL Analysis

Imported the cleaned datasets into PostgreSQL and used SQL queries to explore player and team statistics.

SQL queries are available in `SQL/analysis_queries.sql`.

## Power BI Dashboard

Created a dashboard highlighting key 2025 MLB statistics.

**Hitting Statistics**
- Top 10 hitters by OPS and hits.
- Top 5 hitters by home runs and RBIs.
- Total home runs, stolen bases, and total bases.

**Pitching Statistics**
- Top 10 pitchers by strikeouts and ERA.
- Top 5 pitchers by innings pitched and saves.
- Total strikeouts, saves, and complete games.

## Dashboard Preview

![MLB 2025 Season Dashboard](Images/MLB%20Dashboard.png)

## Project Structure

```text
MLB2025Season/
├── Data/
│   ├── Clean/
│   └── Raw/
├── Images/
├── Notebooks/
│   └── data_cleaning.py
├── PowerBi/
│   └── MLBDashboard.pbix
├── SQL/
│   ├── analysis_queries.sql
│   └── README.md
└── README.md
