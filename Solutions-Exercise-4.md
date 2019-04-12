1. Select the label, prediction and probability column and try to explain what you see
```
predictions.select("label", "probability", "prediction").show()
```
<br/>

2. Create a confusion matrix
```
>>> predictions.groupby('label').pivot('prediction').count().show()
```
<br/>

3. Use the spark ml evaluator to evaluate the model
```
>>> from pyspark.ml.evaluation import MulticlassClassificationEvaluator
>>> evaluator = MulticlassClassificationEvaluator(labelCol="label", predictionCol="prediction", metricName="accuracy")
>>> accuracy = evaluator.evaluate(predictions)
>>> print("The accuracy is {}".format(accuracy))
```
bonus
```
from pyspark.ml import Pipeline

indexer = StringIndexer(inputCol="species", outputCol="label")
assembler = VectorAssembler(inputCols=["sepal_length", "sepal_width", "petal_length", "petal_width"], outputCol="features")
dt = DecisionTreeClassifier(labelCol="label", featuresCol="features")

(train_df, test_df) = iris_df.randomSplit([0.7, 0.3], seed=123)
pipeline_stages = [indexer, assembler, dt]

dt_pipeline = Pipeline(stages=pipeline_stages)

model = dt_pipeline.fit(train_df)

pred = model.transform(test_df)

accuracy = evaluator.evaluate(pred)

print(accuracy)
```

   
   

   