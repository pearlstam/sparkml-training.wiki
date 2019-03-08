1. Train the model
   ```python
   from pyspark.ml.clustering import KMeans
   
   kmeans = KMeans()
   kmeans.setK(3)

   model = kmeans.fit(cars_vec_df)
   ```

<br/>

2. Show the centers
   ```python
   print(model.clusterCenters())
   ```

<br/>

3. Make the predictions
   ```python
   predictions = model.transform(cars_vec_df)
   ```
