Data source is Baseball.sql i.e SQL database downloaded from https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/6/0/2.
This database consists of 30 tables for different baseball statistics.
Some important tables used for this project are
1. Game table
           Game_ID and Local_Date columns are considered from this table.
2.Boxscore
           Home_runs, Away_runs, Home_errors, Away_errors columns are considered from this table.
3.Team batting counts 
           Slugging percentage, hit, atbat, walk, strikeout, ground_put, fly_out, intent_walk
4.Team Pitching counts
           team_id, plateappearance, triple_play, single, double, triple, walk, flyout, straikeout
### ### Response variable - we are predicting home team wins or not.
         Respone variable is HomeTeamWins which is derived from boxscore table 
CASE when winner_home_or_away = "H" then 1 (HomeTeamWins) otherwise 0 (AwayTeamWins)
Response variable is categorical.

Remove irrelevant data
Game 175986 has the temperature record of 7882 degrees…
Since there's only one game that has this impossibly high temperature, I removed the game before further analysis.


