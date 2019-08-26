### Import list of column names

<pre><code>python

from column_names import col_names

</code></pre>


### Install PsycoPG2

<pre><code>

!pip install -y -c anaconda psycopg2

</code></pre>


### Connect to Redshift

<pre><code>python

import psycopg2  
con = psycopg2.connect(
        dbname= 'dev',
        host='examplecluster.cdbpwaymevt5.us-east-2.redshift.amazonaws.com', 
        port= '5439',
        user= 'awsuser',
        password= '47Westrange')
cur = con.cursor()

</code></pre>


### Query Redshift
<pre><code>python

cur.execute("""SELECT * FROM pitches
               WHERE pitcher = 425844""")

</code></pre>


### Convert Query Results to DataFrame
<pre><code>python

df = pd.DataFrame(cur.fetchall(), columns = col_names)

</code></pre>

### Close the Connection
<pre><code>python

cur.close() 
con.close()

</code></pre>