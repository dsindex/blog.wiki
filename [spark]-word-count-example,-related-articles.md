- [word count example](https://github.com/dsindex/blog/blob/master/wordcount_spark.py)
  - execute
  ```
  spark-submit --master yarn-client --driver-memory 1g --executor-memory 2g --executor-cores 1 --num-executors 5 wordcount.py -f file_on_hdfs
  ```
- [programming guide](http://spark.apache.org/docs/1.1.0/programming-guide.html)
- [api reference](http://spark.apache.org/docs/1.1.0/api/python/index.html)