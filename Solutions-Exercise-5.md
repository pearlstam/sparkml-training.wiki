2. Load the data
   ```python
   cars_df = spark.read.csv('/FileStore/tables/cars.csv')
   ```

<br/>

4. Reload the data
   ```python
   from pyspark.sql.types import StructField, StructType, StringType, IntegerType, DoubleType

   myCarSchema = StructType([
     StructField("mpg", DoubleType(), True),
     StructField("cylinders", IntegerType(), True),
     StructField("cubicinches", IntegerType(), True),
     StructField("hp", IntegerType(), True),
     StructField("weightlibs", IntegerType(), True),
     StructField("time-to-60", DoubleType(), True),
     StructField("year", IntegerType(), True),
     StructField("brand", StringType(), True)
   ])

   cars_df = spark.read.csv("/FileStore/tables/cars.csv", header=True, schema=myCarSchema)
   ```