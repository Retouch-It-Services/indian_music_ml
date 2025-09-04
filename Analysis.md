# Tamil Music Dataset Analysis

## Dataset Overview
- **Rows x Columns:** 100 x 7
- **Columns:** name, album, artist, release_date, length, popularity, spotify_url

### Missing Values
- **name:** 1
- **album:** 1
- **artist:** 0
- **release_date:** 0
- **length:** 0
- **popularity:** 0
- **spotify_url:** 0

## Top 10 Artists by Number of Songs
| Artist | No. of Songs |
|--------|--------------|
| Anirudh Ravichander | 14 |
| A.R. Rahman | 12 |
| Various Artists | 10 |
| Harris Jayaraj | 9 |
| Yuvan Shankar Raja | 9 |
| G. V. Prakash | 6 |
| Ghibran | 4 |
| Hiphop Tamizha | 4 |
| Darbuka Siva | 3 |
| Sam C.S. | 3 |

## Popularity Insights
- **Average Popularity across all songs:** 45.96

## Key Observations
1. **Dominant Artists:** Anirudh Ravichander and A.R. Rahman are the most featured artists in this dataset.
2. **Missing Data:** Only 1 row with missing song name/album. Could be cleaned or removed.
3. **Track Duration (`length`):** Stored in milliseconds; could be converted to minutes/seconds for readability.
4. **Popularity Metric:** Helps you identify which songs are trending.
