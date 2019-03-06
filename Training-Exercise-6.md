# Prepare the data
In this exercise we are going to prepare the data for the K-means algorithm. As you can see in the documentation of [K-means](https://spark.apache.org/docs/latest/ml-clustering.html#k-means) the algorithm requires features which is a list of vectors.


<br/>

1. Create feature vectors

   The K-means algorithm needs a vector that contains all the features to work with, just like our previous decision tree algorithm. So we can use the [VectorAssembler](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.VectorAssembler) again. Create a VectorAssembler that takes all the columns except for the brand column as input and creates a `features` column as output. Use the assembler to create a `cars_vec_df` dataframe that has the features column.

<br/>

2. Display the result

   Show or display the new dataframe to see the resulting features column.



<br/>[Solutions to Exercise 6](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-6)<br/><br/>