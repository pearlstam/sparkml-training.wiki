# LDA
In the previous four exercises we went unsupervised with the k-means clustering algorithm. Now we are going to try another type of unsupervised clustering using latent Dirichlet allocation or LDA for short. LDA is works well in natural language processing, to discover topics within documents based on the words that they contain. In this case we are going to try and find related movies based on their plot description.

The method for using this LDA algorithm is no different than with the decision tree and k-means algorithms. It's only the details that are different. So dig right in!

1. Explore the data

   For this exercise we are going to use the movie plots data set from the [Spark SQL training](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-1).  Load the data and explore it's contents. If you did the Spark SQL training you should already be familiar with it. If not, then take some time to have a look.

<br/>

2. Prepare the data

   LDA uses weighted words in movie `Plot` to determine which combination of words form a potential topic. We'll need to extract the individual words from the Plot column by [tokenizing](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#module-pyspark.ml.feature) it.    


# Explore the data
In the first four exercises we worked with the supervised decision tree model. Now it's time to go unsupervised with the k-means clustering algorithm. We are going to let the algorithm group different cars based on common features.

<br/>

1. Upload the data

   Let's first get the list of cars. This dataset can be found [here](https://github.com/pearlstam/sparkml-training/blob/master/resources/datasets/cars.csv) in this repository. Download the `cars.csv` to your local computer by clicking the **Raw** button above the csv and then right clicking the page to **save as...**. You can then upload to dataset to your Databricks environment, by going to Data on the left and selecting the Add Data button. Select the `cars.csv` to upload and use the defaults.

<br/>

2. Load the data

   Load the data as a Spark SQL DataFrame named `cars_df`.

   **HINT** The default location where the file is stored in Databricks is `/FileStore/tables/cars.csv`.

<br/>

3. Display the data

   Look at the data to get a feel for its content. We can do this using the `display` function on the `cars_df` dataframe, or by using the `show` function of the dataframe itself. We can also use the `dtypes` property or `printSchema` function of the dataframe. What do you notice about the columns and their datatypes?

<br/>

4. Reload the data

   As you can see the first row of the data contains headers and most of the columns contain numbers (integers or doubles). When you load the data however without any additional parameters, Spark will load all the data as strings. You can change this by adding a `header` parameter during load and adding the `inferSchema` parameter. Unfortunately the data is a bit fickle and cannot be properly inferred by Spark. That's why we are going to provide an explicit schema together with the `header` parameter.

   **HINT** A Spark schema can be created using the StructType and StructField objects from the spark.sql.types package.

   ```python
   from spark.sql.types import StructType, StructField, DoubleType, IntegerType, StringType
   ```

<br/>

5. Verify the data

   Display the reloaded dataset again to verify that the data is now loaded using the correct datatypes.


<br/>[Solutions to Exercise 5](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-5)<br/><br/>