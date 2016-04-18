- [word count example](https://github.com/dsindex/blog/blob/master/wordcount_spark.py)
  - execute
  ```
  spark-submit --master yarn-client --driver-memory 1g --executor-memory 2g --executor-cores 2 --num-executors 5 wordcount.py -f file_on_hdfs
  ```
  - cloudera manager 
    - ResourceManager 웹 UI -> nodes
      - ex) http://resource_manager_host:8088/cluster/nodes
    - Active Nodes : 21
    - Containers Running : 6
      - 1 for driver
      - 5 for executor
    - For each Node
      - Mem Avail : 8G
        - NodeManager Default Group -> '리소스 관리' -> '컨테이너 메모리(yarn.nodemanager.resource.memory-mb)' = 8G
      - Mem Used : 1.5G, 2.5G
        - 1.5G for driver-memory 1G + etc
        - 2.5G for executor-memory 2G + etc
      - VCores Avail : 8
        - NodeManager Default Group -> '리소스 관리' -> '컨테이너 가상 CPU 코어(yarn.nodemanager.resource.cpu-vcores)' = 8
      - VCores Used : 1, 2
        - 1 for driver
        - 2 for executor
- [programming guide](http://spark.apache.org/docs/latest/programming-guide.html)
- [api reference](http://spark.apache.org/docs/latest/api/python/index.html)
- [shipping library files to cluster](http://stackoverflow.com/questions/24686474/shipping-python-modules-in-pyspark-to-other-nodes)