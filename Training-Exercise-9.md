# LDA
In the previous four exercises we went unsupervised with the k-means clustering algorithm. Now we are going to try another type of unsupervised clustering using latent Dirichlet allocation or [LDA](https://medium.com/@lettier/how-does-lda-work-ill-explain-using-emoji-108abf40fa7d) for short. LDA is works well in natural language processing, to discover topics within documents based on the words that they contain. In this case we are going to try and find related movies based on their plot description.

The method for using this LDA algorithm is no different than with the decision tree and k-means algorithms. It's only the details that are different. So dig right in!

<br/>

1. Explore the data

   For this exercise we are going to use the movie plots data set from the [Spark SQL training](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-1).  Load the data and explore it's contents. If you did the Spark SQL training you should already be familiar with it. If not, then take some time to have a look.

<br/>

2. Prepare the data

   LDA uses weighted words in movie `Plot` to determine which combination of words form a potential topic. We'll need to extract the individual words from the Plot column by [tokenizing](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.RegexTokenizer) it. When we have the individual words, we can determine their [frequency](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.CountVectorizer) per plot. The result of this frequency counting will become more accurate and useful after we have [removed stop words](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.StopWordsRemover). This will leave more meaningful words to count.

<br/>

3. Run the algorithm  

   The term frequency vector that you created in step 2 are the weigthed words or _features_ that you can feed the [LDA](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.clustering.LDA) algorithm. Note that LDA works the same way as k-means in that it will try to find a predetermined amount of `k` for you, which are topics in the case of LDA instead of clusters. Let's set `k` to 25 and see what it gives us.

   The result of the algorithm can retrieved using the [`describeTopics()`](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.clustering.LDAModel.describeTopics) on the resulting model. This will return the topics found each with a list of word indices that make up the topic. 

   Did you know that you get bonus points for placing all this in a pipeline? ;-)

<br/>

4. Check the model performance

   The performance of this algorithm cannot be calculated, but must instead be validated by a domain expert. Since we are all domain experts when it comes to movies, we can verify the results ourselves. Let's do this by converting the list of word indices per topic to a list of actual words to see if the combination of words make sense. You can do this using the [vocabulary](https://spark.apache.org/docs/latest/api/python/pyspark.ml.html#pyspark.ml.feature.CountVectorizerModel.vocabulary) that the CountVectorizer created. Can you make sense of the topics formed? 

<br/>

<details>
<summary>Bonus (Optional)</summary>

<br/>
The results in step 4 will show that most of the topics are formed on lists of names. Wouldn't it be fun to filter out the names and see what LDA comes up with then?

</details>


<!--
<br/>[Solutions to Exercise 9](https://github.com/pearlstam/sparkml-training/wiki/Solutions-Exercise-9)<br/><br/> -->