1. Create feature vectors
   ```python
   assembler = VectorAssembler(
    inputCols=["mpg", "cylinders", "cubicinches", "hp", "weightlbs", "time-to-60", "year"],
    outputCol="features")
   ```
   