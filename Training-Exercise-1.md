# Explore the data
In this exercise we are going to explore the dataset that we're going to use for our decision tree machine learning algorithm. We will take a dataset from the Seaborn visualization package, which has a handy function to load online sample sets. The `iris` dataset is the one we are going to use.

<br/>

1. Import the dataset

   Import the seaborn package as `sns` and load the iris dataset into the `iris` variable. See [exercise 1](https://github.com/jorisdevrede/seaborn-training/wiki/Training-Exercise-1) of the visualization training for help.

<br/>

2. Display the dataset

   Use the display function to explore the dataset. There are four features, containing the dimensions of parts of the iris flower structures. The label column is the Species of the flower. The goal is to create and test a decision tree algorithm to correctly classify the species. 
See if you can create a boxplot with the species as the key and the petal_width as the value. What do you notice? Also try the other widths and lengths. 

   **HINT** The Databricks Notebook environment has a special `display()` function, which takes as its parameter the object that you want to display.

<br/>

3. Convert the data to a spark dataframe

   Since we want to use the spark machine learning libraries we need to transform our dataset to a spark dataframe. Use the [`spark.createDataFrame()`](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.SparkSession.createDataFrame) function to create a spark dataframe from the iris dataset.

<br/>

4. Check datatypes

   Find out the datatypes of the columns of de [spark dataframe](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) just created.

<br/>

5. Count the number of rows per species

   Count the number of rows per species by [grouping](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame.groupBy) the data by species and counting the number of rows.

<br/>[Solutions to Exercise 1](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-1)<br/><br/>