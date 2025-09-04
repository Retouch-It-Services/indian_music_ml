# Analysis Summary

## 1. Bollywood_songs.csv
This file contains metadata for a collection of Bollywood songs. Each row represents a song and includes the following columns:
- **name**: Song title
- **album**: Album name
- **artist**: Artist(s) name
- **release_date**: Date of release (YYYY-MM-DD)
- **length**: Song duration in milliseconds
- **popularity**: Popularity score (0-100, as per Spotify)
- **spotify_url**: Direct link to the song on Spotify

The dataset covers a wide range of years (from 1976 to 2025) and includes songs from various artists and albums. It is suitable for statistical analysis, visualization, and machine learning tasks related to Indian music.

## 2. spotify_analysis.ipynb
This Jupyter notebook performs data analysis and visualization on the Bollywood songs dataset. Key steps and features include:
- **Data Loading & Cleaning**: Reads the CSV, removes missing values, converts song length to minutes, extracts year from release date, and cleans artist names.
- **Exploratory Analysis**:
  - Basic statistics (number of songs, artists, albums, average length, popularity)
  - Top artists and albums by number of songs and popularity
  - Distribution plots for popularity and song length
  - Trends over years (number of songs, average length)
  - Word cloud of song titles
  - Collaboration analysis (solo vs. collaboration songs)
  - Correlation heatmap for numerical features
- **Summary Statistics**: Prints total songs analyzed, time period, most common artist, most popular song, longest and shortest songs.

The notebook uses libraries such as pandas, matplotlib, seaborn, plotly, and wordcloud for analysis and visualization. It provides a comprehensive overview of the Bollywood songs dataset and uncovers trends and patterns in Indian music.
