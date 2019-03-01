1. Import the dataset
```
>>> import seaborn as sns
>>> iris = sns.load_dataset("iris")
```

<br/>

2. Display the dataset
```
>>> iris.display()
```

  <br/>

3. Covert the data to a spark dataframe
```
>>> iris_df = spark.createDataFrame(iris)
```

<br/>

4. Find out the datatypes of the columns of de spark dataframe just created.
```
>>> iris_df.dtypes
```

<br/>

5. Count the number of rows per species
```
iris_df.groupby("species").count().show()
```

<br/>





<br/>[Solutions to Exercise 1]()<br/><br/>