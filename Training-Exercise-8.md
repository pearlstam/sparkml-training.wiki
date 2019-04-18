# Check the model performance
We discovered the optimal centers for 3 clusters using the K-means algorithm. The only question is whether 3 is the optimal number of clusters. Maybe the dataset is better off being grouped into more or less clusters. In this exercise we are going to find the optimal number of clusters using a [ClusteringEvaluator](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.evaluation.ClusteringEvaluator), which can calculate the [silhouette score](https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html) for us.

<br/>

1. Calculate the Silhouette score

   Create a [ClusteringEvaluator](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.evaluation.ClusteringEvaluator) and determine the silhouette score for the `predictions` dataframe that you created in exercise 7.

<br/>

2. Determine the optimal number of clusters

   Run your Kmeans model and its evaluation again to calculate the silhouette score for cluster sizes from 2 through 10. Find which cluster size has the optimal score.

<br/>

3. Visualize the silhouette scores

   The optimal score can be found more easily when you plot the scores in a visualization. Can you put the scores of step 2 in a lineplot to find the optimal score?

<br/>

4. Visualize the optimal cluster size

   Now that we found the optimal score we can train the model again and then visualize it by using a scatterplot. Create a scatterplot of the optimal cluster size. Differentiate between `prediction`, `weightlbs` and `brand`. You can use style, size and hue to differentiate. 

<br/>[Solutions to Exercise 8](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-8)<br/><br/>