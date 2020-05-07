# KISTI Intelligent Cloud

> [https://kicloud.ksc.re.kr/](https://kicloud.ksc.re.kr/)



### 1. Launch a Jupyter Notebook for PySpark Jobs



### 2. Misc. about Jupyter Notebook for PySpark at KISTI

#### 2.1 Install a custom package

In a cell block, run the system command below:
```
!pip install -U pip setuptools wheel
!pip install -U numpy scipy pandas pyarrow scikit-learn matplotlib astropy astroML
```

#### 2.2 Initiate `SparkSession` and `SQLContext`

```
# Basic PySpark Libraries


from pyspark.sql import SparkSession
from pyspark.sql import SQLContext

spark = SparkSession \
        .builder \
        .appName('pyspark-app') \
        .getOrCreate()

sc = spark.sparkContext
sqlsc = SQLContext(sc)
#sc.setCheckpointDir("hdfs://master:54310/tmp/spark/checkpoints")
#sc.setCheckpointDir("./checkpoints") # local file system yet; no hdfs

import pyspark.sql.functions as F
import pyspark.sql.types as T
from pyspark import Row
from pyspark.sql.window import Window as W

#spark.conf.set("ARROW_PRE_0_15_IPC_FORMAT","1") #pyarrow 0.15.x need this option
#spark.conf.set("spark.sql.execution.arrow.enabled", "true")
```
