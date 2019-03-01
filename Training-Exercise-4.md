# Check performance

Now that we have created a model and applied the model to the testset we can take a look at the performance of the model.


1. Select the label, prediction and probability column and try to explain what you see

   The label column tels us the actual label of the row. The prediction column gives three probabilities, for each label one, the model has determined. The prediction column shows us the label with the highest probability in the probabilities column. If the label and the prediction are the same, it means the model has predicted the label correctly, if not, the model was wrong.

<br/>

2. Create a confusion matrix

   To get an idea of how wel the model performs, we can create a [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix). Try to create a confusion matrix using the [pivot](https://spark.apache.org/docs/latest/api/python/_modules/pyspark/sql/group.html#GroupedData.pivot) function.

  



   
   

   