- [word count example](https://github.com/dsindex/blog/blob/master/wordcount_spark.py)
- [programming guide](http://spark.apache.org/docs/latest/programming-guide.html)
- [api reference](http://spark.apache.org/docs/latest/api/python/index.html)
  - [pyspark api](http://spark.apache.org/docs/latest/api/python/pyspark.html)
- [shipping library files to cluster](http://stackoverflow.com/questions/24686474/shipping-python-modules-in-pyspark-to-other-nodes)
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