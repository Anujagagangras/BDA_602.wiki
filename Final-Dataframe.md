Game_ID, loacl date , home team ID and Away team ID are unique identifiers of the game.
Computed each feature from team batting counts and team pitching counts for home and away team separately.
Joined home and away features for that particular game_ID and local date.
Joined response variable hometeamwins to the respective game_ID.
After creating Final feature table, I calculated rolling matric for few features for last 100 days.
Stored final table in SQL.

### Import table to Python
To import sql table to python Mariadb Connector is downloaded from [mariadb-connector](https://mariadb.com/downloads/connectors/)
By importing table to python , stored that table into Pandas dataframe.