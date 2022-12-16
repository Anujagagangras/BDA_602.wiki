Game_ID, loacl date , home team ID and Away team ID are unique identifiers of the game.
Computed each feature from team batting counts and team pitching counts for home and away team separately.
Joined home and away features for that particular game_ID and local date.
Joined response variable hometeamwins to the respective game_ID.
After creating Final feature table, I calculated rolling matric for few features for last 100 days.
Stored final table in SQL.

### Import table to Python
To import sql table to python Mariadb Connector is downloaded from [mariadb-connector](https://mariadb.com/downloads/connectors/)
By importing table to python , stored that table into Pandas dataframe.

![mariadb](https://user-images.githubusercontent.com/85315169/208187118-e7f2fdf9-9638-4c6a-a9ec-e9a9d7976961.JPG)

### Cleaning and Inspecting data
Shape of the dataframe 
df.shape() = 11616 x 50 (11619 rows and 50columns.),
total 50 features stored in the final table.
Checking null values,
df.isnull.sum()
Removing/dropping null values
df.dropna(axis=0)

### Final Dataframe
I have changed local_date format to standard pandas datetime format to devide the data into training and testing.
80% training data = [local_date] <= "12/30/2010"
20% testing data = [local_date] . "12/30/2010"

Then removed local_date, game_ID, home_team_ID and away_team_ID columns from the dataframe as these are not significant to get the results.
