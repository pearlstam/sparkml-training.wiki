# Prepare the data

   Now that we have explored the data we know that: 
   1. We have a classification problem,
   2. We have three species of iris e.g. categories, each with 50 cases,
   4. We have 4 numerical features

<br/>

   As stated before, we are going to use the [decision tree algorithm](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.classification.DecisionTreeClassifier) to predict the species of the irises based on the dimensions of parts of the iris flower structures. The decision tree algorithm as defined in the spark ml package requires the labels to be predicted to be of double type, so we need to find a function that indexes our string column species into doubles.
<br/>
Find a function in the [spark ml feature documentation](https://spark.apache.org/docs/latest/ml-features.html) and create a new spark dataframe indexed_iris_df with a label column with the indexed values of the species.
