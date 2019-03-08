1. Create feature vectors
   ```python
   assembler = VectorAssembler(
    inputCols=["mpg", "cylinders", "cubicinches", "hp", "weightlbs", "time-to-60", "year"],
    outputCol="features")

   cars_vec_df = assembler.transform(cars_df)
   ```

   Note that when you run the assembler transformation directly on the cars_df it will return an error, because the dataframe contains empty values. You can solve this by dropping the empty values before performing the transform, or by performing the transform with the special handleInvalid parameter.

   ```python
   # drop empty values and store the result in the same variable
   cars_df = cars_df.dropna()
   
   # or tell the assembler to skip empty records
   assembler = VectorAssembler(
    inputCols=["mpg", "cylinders", "cubicinches", "hp", "weightlbs", "time-to-60", "year"],
    outputCol="features",
    handleInvalid="skip")

   cars_vec_df = assembler.transform(cars_df)
   ```