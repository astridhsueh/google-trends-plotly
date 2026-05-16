# Google Trends Search Analysis (Python + Plotly)

## Overview

An interactive data visualization project analyzing Google Trends search engine data from 2001 to 2020. The project uses Python and Plotly to create dynamic visualizations including heatmaps, 3D scatter plots, animated bar charts, and geographic maps to reveal search behavior patterns across countries and categories.

## Key Questions

- How have search volumes changed globally from 2001 to 2020?
- Which countries dominate search activity, and how does the U.S. compare globally?
- What are the trending search categories (movies, technology, etc.) over time?
- How do search patterns differ between global and U.S. markets?

## Dataset

- **Source:** [Kaggle](https://www.kaggle.com/)
- **Size:** 26,955 rows × 5 columns
- **Period:** 2001–2020
- **Features:** Location, Year, Category, Rank, Query

## Visualizations Created

| Visualization | Type | Insight |
|---------------|------|---------|
| **Total Searches per Year** | Line graph | Minimal activity in 2000, significant growth around 2010 |
| **Unique Queries per Year** | Bar chart | Steady activity from 2016–2020 |
| **Search Distribution Heatmap** | Heatmap | Intensity across categories (movies, brands) by year |
| **Amazon Search Trends** | Line chart | Amazon search volume trends over time |
| **Movie Trends by Year** | Color-coded bar chart | Sharp increase in 2019–2020 |
| **Top 10 Locations** | Bar chart | U.S. leads with 2,000+ searches |
| **Category Comparison** | Paired bar charts | Global vs. U.S. market differences |
| **Search Trends by Country** | World map | U.S. and India as dominant regions |
| **3D Category Trends** | 3D scatter plot | Category evolution over time with bubble sizing |
| **Top Locations by Year** | Stacked bar chart | U.S. peak in 2016; China steadily increasing |

## Key Findings

- The U.S. consistently leads in search volume, peaking in 2016 with 1,800+ searches
- China shows a steady upward trend, unlike most other locations which are declining
- Movie-related searches surged significantly in 2019–2020
- India and the United Kingdom are strong secondary search markets

## Tools & Technologies

- **Python** — data manipulation and analysis
- **Plotly** — interactive charts, 3D visualizations, and geographic maps
- **Jupyter Notebook** — development environment
- **Pandas / NumPy** — data preprocessing

## Files

| File | Description |
|------|-------------|
| `Slides-Google Trends Analysis.pdf` | Project presentation slides |
| `Data Visualization and Motion.pdf` | Detailed methodology and visualization descriptions |
| `trends.csv` | Primary Google Trends dataset |
| `SEO.csv` | SEO-related supplementary data |

## Course

ISM6361 — Data Visualization | Seattle Pacific University
