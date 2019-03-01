1. Split the data in a train and a test set 
```
>>> (train_df, test_df) = indexed_vectorized_iris_df.randomSplit([0.7, 0.3], seed=123)
```
<br/>

2. Check if the labels are evenly distributed over the trainset and the testset
```
>>> train_df.groupby('species').count().show()
>>> test_df.groupby('species').count().show()
```

3. Create a classifier
```
>>> from pyspark.ml.classification import DecisionTreeClassifier
>>> classifier = DecisionTreeClassifier(labelCol="label", featuresCol="features")
```
<br/>

3. Fit a model
```
>>> dt_model = classifier.fit(train_df)
```

4. View the model
```
>>> print(dt_model.toDebugString)
```

<br/>

5. Transform the test data
```
>>> predictions = dt_model.transform(test_df)
```

<br/>

6. Look at the predictions
```
predictions.show()
```

 


   





