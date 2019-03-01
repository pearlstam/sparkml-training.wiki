# Prepare the data

   Now that we have explored the data we know that: 
   - We have a classification problem,
   - We have three species of iris e.g. categories, each with 50 cases,
   - We have 4 numerical features

<br/>

   As stated before, we are going to use the [decision tree algorithm](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.classification.DecisionTreeClassifier) to predict the species of the irises based on the dimensions of parts of the iris flower structures. 

<br/>

1. Find an indexer function 

   The decision tree algorithm as defined in the spark ml classification package requires the labels to be predicted to be of double type, so we need to find a function that indexes our string column species into doubles.
 
Find a function in the [spark ml feature documentation](https://spark.apache.org/docs/latest/ml-features.html) 

<br/>

2. Create an indexer
   
   Hopefully you found the StringIndexer function in the previous step. The first step to index the species column is to import the [StringIndexer](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.StringIndexer) from the pyspark ml feature package so that we can create an indexer with inputCol='species' and outputCol='label'    

<br/>

3. Fit the data on the indexer

   The next step is to create an indexer_model by fitting the iris_df on the indexer just created.

model = indexer.fit(df) 

<br/>

4. Apply the model to the df

   Now that we have created a model we can apply it to the dataset by calling the transform method. Let's create a new dataframe called indexed_iris_df where we transform the iris df.

new_df = model.transform(df)

<br/>

5. Verify the results

   Take a look at the indexed_iris_df just created. You should see a new column called 'label' with the index of the species column. 

Group the indexed_iris_df by label and species to check if the indexer has done his work properly.

 <br/>

6. Create a feature vector

   Sparks decisiontree algorithm also requires us to put all of the features we want to use to predict the label in a vector. For this task we can use the [vectorAssembler](https://spark.apache.org/docs/latest/ml-features.html#vectorassembler). First create an assembler and use the transform function to apply the assembler to the indexed_iris_df. 

<br/>[Solutions to Exercise 2](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-2)<br/><br/>

