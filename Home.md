Welcome to the RC-v1.0--Data-Gathering wiki!

# Load Data into DataFrames by season

## First create a list of filenames and a list of dataframe names, both represented as strings
```python
filenames = ['pitches_2010.pkl',  'pitches_2011.pkl',  'pitches_2012.pkl',
             'pitches_2013.pkl',  'pitches_2014.pkl',  'pitches_2015.pkl',
             'pitches_2016.pkl',  'pitches_2017.pkl',  'pitches_2018.pkl']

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
