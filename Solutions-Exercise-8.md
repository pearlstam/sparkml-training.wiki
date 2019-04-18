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

3. Visualize the silhouette scores
   ```python
   import seaborn as sns
   import matplotlib.pyplot as plt

   silhouettes = []
   for x in range(2, 10):
     kmeans.setK(x)
     model = kmeans.fit(df3)
     predictions = model.transform(df3)
     silhouette = evaluator.evaluate(predictions)
     silhouettes.append([x,silhouette] )

   plt.subplot()
   sns.lineplot(x=[item[0] for item in silhouettes], y=[item[1] for item in silhouettes])
   display()
   ```

4. Visualize the optimal cluster size
   ```python
   kmeans.setK(4)
   model = kmeans.fit(df3)
   predictions = model.transform(df3)

   result = predictions.toPandas()

   plt.subplots()
   sns.scatterplot(x="mpg", y="cylinders", style='prediction', size='weightlbs', sizes=(15, 200), hue="brand", data=result)
   display()
   ```

   You can also show the plot the cluster centers using the following snippet.
   ```python
   plt.subplots()
   centers = model.clusterCenters()
   sns.scatterplot(x=[item[0] for item in centers], y=[item[1] for item in centers], palette=sns.xkcd_palette(["amber"]), size=[item[4] for item in centers], sizes=(15, 200), label='Center')
   display()
   ```

