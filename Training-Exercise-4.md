# Check the model performance
We created our first machine learning model. Hooray! But how well did it do? In this exercise we are going to look at just that, the performance of the model.

<br/>

1. Select the label, prediction and probability column and try to explain what you see

   The label column tels us the actual label of the row. The probability column gives three probabilities, for each label one, the model has determined. The prediction column shows us the label with the highest probability in the probabilities column. If the label and the prediction are the same, it means the model has predicted the label correctly, if not, the model was wrong.

<br/>

2. Create a confusion matrix

   To get an idea of how well the model performs, we can create a [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix). Try to create a confusion matrix using the [pivot](https://spark.apache.org/docs/latest/api/python/_modules/pyspark/sql/group.html#GroupedData.pivot) function.

<br/>

3. Use the spark ml evaluator to evaluate the model

   With the confusion matrix we can easily count the number of correctly and incorrectly predicted labels. Spark ml also provides us with some functions to measure the performance of our model. Since we have a multi class classification model, we have to use the [MulticlassClassificationEvaluator](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.evaluation.MulticlassClassificationEvaluator) to evaluate the model. What is the accuracy of the model?
<details>
<summary>Bonus (Optional)</summary>

<br/>
It is also possible to put all the steps (idexer, assembler and classifier) in a pipeline so that you can do a fit and transform on the whole pipeline instead of all the steps individual. Try to create a pipeline

</details>

<br/>
<br/>[Solutions to Exercise 4](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-4)<br/><br/>

