1. Explore the data
   ```python
   movies_df = spark.read.csv( "/FileStore/tables/wiki_movie_plots_deduped.csv", multiLine=True, header=True, escape='"')
   movies_df = movies_df.withColumnRenamed("Plot\r", "Plot")
   movies_df.show()
   ```

<br/>

2. Prepare the data
   ```python
   from pyspark.ml.feature import RegexTokenizer, StopWordsRemover, CountVectorizer

   tokenizer = RegexTokenizer(inputCol="Plot", outputCol="all_words", minTokenLength=2, pattern="[^a-zA-Z]")

   remover = StopWordsRemover(inputCol="all_words", outputCol="words", 
   stopWords=StopWordsRemover.loadDefaultStopWords('english'))

   cv = CountVectorizer(inputCol='words', outputCol='features', minDF=2.0)
   ```

<br/>

3. Run the algorithm
   ```python
   from pyspark.ml.clustering import LDA

   lda = LDA(k=25, seed=123, featuresCol='features')
   ldamodel = lda.fit(rescaledData)

   ldaTopicIndices = ldamodel.describeTopics()

   ldaTopicIndices.show(20, False)
   ```

<br/>

4. Check the model performance
   ```python
   from pyspark.sql.types import ArrayType, StringType
   import pyspark.sql.functions as F

   def indices_to_terms(vocabulary):
     def indices_to_terms(xs):
       return [vocabulary[int(x)] for x in xs]
     return F.udf(indices_to_terms, ArrayType(StringType()))

   ldatopicswords = ldaTopicIndices.withColumn("topics_words", indices_to_terms(cv.vocabulary)("termIndices"))

   ldatopicswords.select("topics_words").show(25, False)
   ```

<br/>