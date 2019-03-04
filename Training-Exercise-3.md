# Decision tree model
In this exercise we are going to use the data that we prepared to make a decision tree model, so let's start modeling.

<br/>

1. Split the data in a train and a test set 

   To be able to evaluate our model later on we need to split our dataset into a trainset and a testset. The trainset will be used to train the model, and with the testset we can evaluate the performance of the model.

   Take a look at the [randomSplit](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame.randomSplit) function and create a train_df and a test_df where you assign 70% of the data to the train_df and 30% to the test_df. Use a seed of 123 to make a consistent split.

<br/>

2. Check if the labels are evenly distributed over the trainset and the testset

   Check that all species are represented in both datasets and that there are roughly the same amount of rows of each of the species in both datasets.

<br/>

3. Create a classifier
   
   Now we can start creating our [classifier](https://spark.apache.org/docs/latest/ml-classification-regression.html). Create a decision tree classifier.

<br/>

4. Fit a model

   Create a decision tree_model by fitting the classifier to the train data

<br/>

5. View the model

   Since the model is fairly simple (there is a small number of features and a small number of outcomes) we can visualize the model to get a better understanding of it. Use the `toDebugString` function on the model to see what it looks like. Try to draw the decision tree.

   Because we are in the Databricks environment we can also use the special `display` function to visualize the model, by giving it the model.stages[-1] as the parameter.


<br/>

6. Transform the test data

   Now that we have created a model and understand how it works we can create predictions by applying the model to to our testset by using the transform function. 

<br/>

7. Look at the predictions
 
   Now let's take a look at the predictions. Note that the result of the model.transform(df) is again a dataframe so you can use dataframe functions on the predictions.


<br/>[Solutions to Exercise 3](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-3)<br/><br/>


   





