### Import list of column names

```python

from column_names import col_names

```


### Install PsycoPG2

```

!pip install -y -c anaconda psycopg2

```


### Connect to Redshift

```python

import psycopg2  
con = psycopg2.connect(
        dbname= 'dev',
        host='examplecluster.cdbpwaymevt5.us-east-2.redshift.amazonaws.com', 
        port= '5439',
        user= 'awsuser',
        password= 'ENV PASSWORD')
cur = con.cursor()

```


### Query Redshift
```python

cur.execute("""SELECT * FROM pitches
               WHERE pitcher = 425844""")

```


### Convert Query Results to DataFrame
```python

df = pd.DataFrame(cur.fetchall(), columns = col_names)

```

### Close the Connection
```python

cur.close() 
con.close()

```