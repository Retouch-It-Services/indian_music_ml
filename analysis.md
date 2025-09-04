
# Devotional Playlist Analysis

## Introduction
This analysis combines information from a curated dataset (`Devotional_playlist.csv`) and a Jupyter Notebook (`analysis.ipynb`) that used the Spotify API via the Spotipy library. The goal was to understand the characteristics of devotional songs, their popularity trends, and artist/album contributions.

---

## Dataset Overview
- **File:** Devotional_playlist.csv  
- **Rows:** 100  
- **Columns:** 7  

| Column        | Description |
|---------------|-------------|
| name          | Song title |
| album         | Album name |
| artist        | Artist name |
| release_date  | Release date (YYYY-MM-DD) |
| length        | Duration in milliseconds |
| popularity    | Popularity score (0–100, Spotify metric) |
| spotify_url   | Direct Spotify link |

✅ No missing values were found.  
✅ Data is clean and ready for analysis.

---

## Notebook Analysis (analysis.ipynb)
The Jupyter Notebook performs the following steps:
1. **Spotify API Access**  
   - Used `Spotipy` with Client Credentials to fetch artist and album data.  
   - Retrieved metadata like followers, genres, albums, and tracks.

2. **Exploratory Data Analysis (EDA)**  
   - Investigated popularity distribution of tracks.  
   - Checked variation in song length across the playlist.  
   - Compared songs and albums from different artists.  
   - Looked at release trends (by year).

3. **Visualizations (Plotly Express)**  
   - Popularity vs. Song Length scatter plots.  
   - Distribution of popularity scores (histograms).  
   - Release year trends (bar/line charts).  
   - Artist contributions (number of tracks per artist).

---

## Key Findings
- **Song Duration**: Most devotional songs range between **3–7 minutes** (180k–420k ms).  
- **Popularity**: Popularity scores cluster around **40–65**, with a few highly popular tracks above 70.  
- **Artists**: A handful of artists (e.g., Hansraj Raghuwanshi, Jubin Nautiyal) dominate the playlist with multiple tracks.  
- **Albums**: Many songs are singles rather than part of larger albums.  
- **Release Trends**: Majority of tracks are recent (2020 onward), showing a surge in devotional music releases on Spotify.  

---

## Conclusion
The dataset and notebook reveal that devotional music has gained notable traction in recent years, especially on digital platforms. Artists with consistent releases maintain higher visibility. While most songs fall within a standard devotional length, popularity varies widely, reflecting differences in reach, production quality, and artist recognition.

---

*This analysis.md was generated using insights from both `Devotional_playlist.csv` and `analysis.ipynb`.*
