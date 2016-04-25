- [word count example](https://github.com/dsindex/blog/blob/master/wordcount_spark.py)
- [programming guide](http://spark.apache.org/docs/latest/programming-guide.html)
- [api reference](http://spark.apache.org/docs/latest/api/python/index.html)
  - [pyspark api](http://spark.apache.org/docs/latest/api/python/pyspark.html)
- [shipping library files to cluster](http://stackoverflow.com/questions/24686474/shipping-python-modules-in-pyspark-to-other-nodes)
- [understanding spark deployment mode](http://www.trongkhoanguyen.com/2015/01/understand-spark-deployment-modes.html?m=1)
```
예를 들어, 

WORKER NODES : 68
Alive Workers: 60
cores per node : 24 (2 physical processor, 6 cores per processor, hyper-threading)
available total cores : 1440
memory per node : 32G
SPARK_WORKER_INSTANCES=1
SPARK_EXECUTOR_INSTANCES = 2
SPARK_EXECUTOR_CORES = 1
SPARK_EXECUTOR_MEMORY = 1G

SPARK_WORKER_CORES=16
이 설정은 각각의 node에서 사용 가능한 최대 core의 수를 의미한다. 
따라서, '60 * 16 = 960 cores'
spark master web ui를 보면 아래와 같이 보일 것이다. 
Cores in use: 960 Total, 550 Used

위와 같은 설정에서는 60대의 worker node 각각에 대해서 1개의 worker가 실행되고
worker는 2개의 executor를 실행시킨다. 또한, 개별 executor에서 사용 가능한 core는 1개.
(executor에서 여러개의 task가 돌지만 1개의 core만 사용한다는 의미)
따라서, 총 60개의 worker, 120개의 executor가 초기에 실행되고 
executor가 사용하는 core의 총 수는 120이라는 의미이다.  


그런데 만약, 아래와 같이 실행시킨다면, 

spark-submit --master spark-master-url --total-executor-cores=100 --executor-cores=5 --executor-memory=2G

submit되는 현재 job을 위해서 cluster에 있는 executor들을 사용하는데 최대 100개의 core를 사용한다. 
하나의 worker node에서는 2개의 executor가 있고 각각의 executor는 5개의 core를 쓸 수 있다. 
100개의 core는 20개의 executor이므로 worker node 10대를 사용하겠다는 의미다. 
(물론 실제는 스케쥴링에 따라 다를 것이다)
각각의 executor에서 최대 5개의 core를 사용할 수 있다는 것은 
executor에서 multi-thread로 실행되는 task들이 5개의 core를 활용 할 수 있다는 의미이다. 

```
- sample snippet to read, process, and save json files
```python
# -*- coding: utf-8 -*-
import sys
import datetime
from dateutil.relativedelta import relativedelta

from pyspark import *
from pyspark.sql import *
from pyspark.sql.types import *
...
sc     = SparkContext(pyFiles=['lib.py']) # with other python libraries
sqlCtx = SQLContext(sc)
...

# input data format : JSON
schema_data = StructType([
              StructField('x',      StringType(), False),
              StructField('y',      StringType(), False),
              StructField('z',      StringType(), False),
         ])

def func(x, resource_for_func) :
   # .....
   return x

p  = sqlCtx.jsonFile('/path/to/hdfs', schema_data)
# p  = sc.textFile('/path/to/hdfs')
# if input data format is TEXT

# check valid path if needed
try : p.first()
except Exception, e :
  sys.stderr.write(str(e) +'\n');
  sys.exit(1)

resource_for_func = initialize('/resource')

pp = p.map(lambda x : x.asDict()) \
      .map(lambda x : (x, 1)) \
      .reduceByKey(lambda x1, x2 : x1 + x2, numPartitions = 1024) \
      .flatMap(lambda x : func(x, resource_for_func)) \
      .filter(lambda x : exp)

pp.toDF().save('/path/to/hdfs', 'json')
...
```