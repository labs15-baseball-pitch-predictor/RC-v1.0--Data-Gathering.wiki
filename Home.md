Welcome to the RC-v1.0--Data-Gathering wiki!

# Load Data into DataFrames by season

## First create a list of filenames and a list of dataframe names, both represented as strings
```python
filenames = ['pitches_' + str(i) + '.pkl' for i in range(2010,2019)]

seasons = ['df_' + str(i) for i in range(10,19)]
```

## Next create an empty dictionary and use a for loop to populate it with key value pairs consisting of dataframe names as keys and the dataframes as values

```python
season_dataframes = {}

for i in list(zip(filenames, seasons)):
        path = "RC-v1.0--Data-Gathering/season_pickles/" + i[0]
        season_dataframes[i[1]] = pd.read_pickle(path, compression='zip')
```

## Access a single season by calling a key
```python
season_dataframes['df_16']
```

## Or, concatenate all seasons into one dataframe
```python
all_pitches = pd.concat(season_dataframes.values())
```
# Preform Analysis on Concatenated DataFrame

## First, slice the DataFrame with the desired condition(s)
```python
pitcher_id = 425844.0
sample_pitcher = all_pitches[all_pitches['pitcher'] == pitcher_id]
```
## Then, create a cross tabulation of various features

```python
sample_crosstab = pd.crosstab(sample_pitcher['game_year'], sample_pitcher['pitch_name'], normalize = 'index')
```
