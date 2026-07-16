## Predicting World Cup 2026 Outcomes by Using & Evaluating Historical Pre-Tournament ELO Ratings

The World Cup is Here! This project is a fun way to participate in the excitement.

[NOTE: WORK IN PROGRESS]

### Table of Contents
#### - Overview
#### - Background on World Cup & ELO Ratings
#### - Available Data Sources
#### - Analytical Methodology
#### - Step by Step Analysis
#### - Conclusion 



### Overview
This project leverages readily available historical data to train a model that can make a predictive assessment of the 2026 World Cup.


### Background on The World Cup & Historical ELO Ratings
The World Cup has been around since the 1930s. Over time, as the sport has grown and more countries have participated, the tournament itself has grown in size and scope. 

The ELO System is a mathematical way to create competitive rankings for players or teams in a sport or competing group. Most notably, it is used in professional and competitive chess tournaments to determine relative ranking of players across the world, based on all of their current and historical matches against each other. In simple terms, every time a participant wins or loses, their rating goes up or down, respectively - however, multiple weighted factors are also taken into account in the calculation of the ELO Rating itself, in order to preserve the accuracy of the ratings given all available information, such as the weighting of outliers or recency. For example, a win or loss that is an outlier may have a more significant impact for players with less available match history, but over time the impact of that outlier on the rating may decrease once more recent data/information is available for calculation. In short, the ELO rating creates a snapshot of competitive rankings of all players at any given point in time.

ELO Rating data is available back to the 1900s, though much of the historical data is unofficial. 

### On Available Data Sources

While there is data available from official sources, much of it requires scraping or API calls to acquire the data and then advanced analysis perform the abstractions to convert raw sport data into data that is meaningfully assembled and ready for analysis. Sports data is surprisingly complex and most analysis is not open-source.

#### The following data sources are used: 

#### Source #0: World Cup Team + Year (create)

The foundational source-of-truth that will be used across all datasets is the combination of World Cup Team + Year. If one of the following data sources has a clean and comprehensive foundation to derive it from, then that is the best method; otherwise it will have to be designed so that there is a joinable standard across all datasets. 

Note: 
- Most likely using the ELO dataset for this, although it may have some gaps and imperfections. In particular, most World Cup 2026 datasets seem to filter for only the teams actually participating, which means teams including Italy, Chile, Romania, Cameroon, Russia, and other historical participants relevant to historical analysis are missing. Additional work may be needed to make the source of truth more comprehensive. 

v0.1 = likely limited to world cup teams since that is what most datasets focus on

v0.2 = potentially expand to include non wc 2026 teams


#### Source #1: Rich ELO Ratings (Essential)

This dataset provides very rich ELO ratings and other values for World Cup 2026 teams.

Notable fields: year, snapshot_date, country, (missing country code, create function)....
rating, rank_max, rating_max, rank_avg, rating_avg, rank_min, rating_min,  
matches_total, matches_home, matches_away, matches_neutral, wins, losses, draws, goals_for, goals_against, confederation, is_host

https://www.kaggle.com/datasets/afonsofernandescruz/2026-fifa-world-cup-historical-elo-ratings 

#### Source #2: Historical ELO Ratings (Optional, Supplemental) 

This dataset provides annual/historical values for ELO that can be used to fill in gaps in dataset #1. 
notable fields: date (snapshot_date), team (add country code), rating 

https://www.kaggle.com/datasets/saifalnimri/international-football-elo-ratings
*unicode needs cleaned up 
drop: 'change', ...

#### Source #3: All World Cup Editions (Very Important)

This dataset gives historical context on the world cups.

notable fields:
drop: attendance, final_city

https://www.kaggle.com/datasets/kulkarniparth09/fifa-world-cup-complete-dataset-19302026 (qa)


#### Source #4: All World Cup Matches (Important, Supplemental)

This dataset is important to understand how teams ranked in historical world cups. 

https://www.kaggle.com/datasets/nawfeelrahman1124444/the-ultimate-fifa-world-cup-dataset-1930-to-2026

needs aggregated by team + year so it can be joined, to give additional info on what stage each team reached (more context than dataset #2), likely attributing a "highest round" to each team such as 1, 2, 4, 8, 16, 32, etc
notable fields: all distinct teams, year, max stage (need to convert), 

#### Source #5: World Cup 2026 Fixtures (Essential)
This dataset is needed to simulate outcomes of matches in 2026, and to apply the trained model to.

#### Source #6: World Cup 2026 Teams (Optional)
- notable fields: fifa rank, best_wc_result, debut


#### Data Out Of Scope:
- Player related data
- Coach related data 
- Stadium related data
- Country related data 


### Methodology 
The methodology is as follows:
- Phase 1: Data Acquisition and Cleaning
- Phase 2: Data Engineering and Transformation
- Phase 3: Data Science and Analytics


### Analysis 
Using Python to perform analysis per the methodology.


### Review 
Reviewing predictions.


### Conclusion
In conclusion... 


### Resources


## [Note: Work in Progress]


