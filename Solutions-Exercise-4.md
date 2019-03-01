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


   
   

   