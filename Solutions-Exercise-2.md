1. Find an indexer function

[StringIndexer](https://spark.apache.org/docs/latest/api/python

<br/>

2. Create an indexer
```
>>> from pyspark.ml.feature import StringIndexer
>>> indexer = StringIndexer(inputCol="species", outputCol="label")
```
<br/>

3. Fit the data on the indexer
```
>>> index_model = indexer.fit(iris_df)
```

<br/>

4. Apply the model to the df
```
>>> indexed_iris_df = index_model.transform(iris_df)
```
<br/>

5. Verify the results
```
>>> indexed_iris_df.show()
>>> indexed_iris_df.groupBy("species", "label").count().show()
```

<br/>

6. Create a feature vector
```
>>> from pyspark.ml.feature import VectorAssembler
>>> assembler = VectorAssembler(inputCols=["sepal_length", "sepal_width", "petal_length", "petal_width"],
    outputCol="features")
>>> indexed_vectorized_iris_df = assembler.transform(indexed_iris_df)
>>> indexed_vectorized_iris_df.show()
```

