# K-means model
We have all our data prepared and are ready to go clustering. In this exercise we are going to do just that.

<br/>

1. Train the model
   
   Create a KMeans [clustering](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#module-pyspark.ml.clustering) model and set the number of clusters to 3. Then train the model with the dataset to discover the optimal location of the cluster centers, when 3 centers are to be found.
   
<br/>

2. Show centers

   Print the centers that the model discovered. The model object has a function that returns them.

<br/>

3. Make the predictions

   Create a new `predictions` dataframe using the Kmeans model and the `cars_vec_df` dataframe. This will add a prediction column with the number of the cluster to which each row belongs.

<br />

4. Plot the result

   Now that we found the clusters we can visualize them by using a scatterplot. Create a scatterplot of the resulting dataframe. Differentiate between prediction, weightlbs and brand. You can use style, size and hue to differentiate. For x and y choose mpg and cylinders again.


<br/>[Solutions to Exercise 7](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-7)<br/><br/>