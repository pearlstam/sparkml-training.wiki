1. Calculate the Silhouette score
   ```python
   from pyspark.ml.evaluation import ClusteringEvaluator
   evaluator = ClusteringEvaluator()

   silhouette = evaluator.evaluate(predictions)
   print(silhouette)
   ```

<br/>

2. Determine the optimal number of clusters
   ```python
   kmeans = KMeans()
   evaluator = ClusteringEvaluator()

   for i in range(2, 10):
     kmeans.setK(i)
     model = kmeans.fit(cars_vec_df)
     predictions = model.transform(cars_vec_df)
     silhouette = evaluator.evaluate(predictions)
     print("Clusters: {}, Score: {}".format(i, silhouette))
   ```