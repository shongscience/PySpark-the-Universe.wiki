## A private standalone Hadoop/Spark Cluster with a couple of data/slave nodes  

I have set up a single-node hadoop/spark cluster on my iMac. But I realize that recent iMacs are quite horrible for scientific calculations, which require a couple of days at full-throttle on cpus. Hey, apple! your recent iMacs suck in hardware stability and integrity. 

So... I need to buy a couple of linux machines as slaves. My iMac still works as a master/name node. 


## Installing Hadoop/Spark/PySpark on Mac/OSX

My working ubuntu version is 16.04.3.


### 1. Brew java and hadoop

Basic set up for brew


### 2. Brew scala and spark 


### 3. Install anaconda and pyspark 



## Installing Hadoop/Spark/PySpark on PC/ubuntu

My working ubuntu version is 16.04.3.

### 1. Install java and hadoop


I followed [this link](https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-16-04)

#### Install java

To get started, we'll update our package list:

```bash
$ sudo apt-get update
$ sudo apt-get install vim
$ sudo apt-get install git
```


Next, we'll install OpenJDK, the default Java Development Kit on Ubuntu 16.04.

```bash
$ sudo apt-get install default-jdk
```

Once the installation is complete, let's check the version.

```bash
$ java -version
openjdk version "1.8.xxxxx"
OpenJDK Runtime Environment (build xxxxxx)
OpenJDK 64-Bit Server VM (build xxxxxx, mixed mode)
```

This output verifies that OpenJDK has been successfully installed.


#### Install hadoop

My hadoop version is a stable release of 2.8.3 ([hadoop site](http://hadoop.apache.org/releases.html)). 

untar the binary and copy them to /usr/local/hadoop
```bash
$ cd ~/Downloads/
$ tar -xzvf hadoop-2.8.3.tar.gz
$ sudo mv hadoop-2.8.3 /usr/local/hadoop
```
#### Configure JAVA_HOME for hadoop

find out where the java home is :

```bash
$ readlink -f /usr/bin/java | sed "s:bin/java::"
/usr/lib/jvm/java-8-openjdk-amd64/jre/
```

edit the env file

```
$ sudo vim /usr/local/hadoop/etc/hadoop/hadoop-env.sh
```

a. absolute path

```
#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/
```

b. dynamical path

```
#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
```


#### Add this as a data node to the iMac's name node


how ?


### 2. Install scala and spark 

scala versioni 2.11.11 

```bash
$ cd ~/Downloads/
$ sudo wget www.scala-lang.org/files/archive/scala-2.11.11.deb
$ sudo dpkg -i scala-2.11.11.deb
```


spark version 2.1.1 

spark repository : [https://spark.apache.org/downloads.html](https://spark.apache.org/downloads.html)


```bash
$ cd ~/Downloads/
$ tar -xzvf spark-2.1.1-bin-hadoop2.7.tgz
$ sudo mv spark-2.1.1-bin-hadoop2.7 /usr/local/spark
```


### 3. Install anaconda and pyspark

Download anaconda from [https://repo.continuum.io/archive/](https://repo.continuum.io/archive/)

```bash
$ cd ~/Downloads
$ bash Anaconda2-5.0.1-Linux-x86_64.sh -b -p ~/anaconda2
```
Conda pyspark with the version of 2.1.1

```bash
$ conda install -c conda-forge pyspark=2.1.1
```

And conda other useful packages


### 4. Environmental Variables 

```bash
# java home and scala home
#export JAVA_HOME=/usr/lib/jvm/java-7-oracle
#export PATH=$JAVA_HOME:$PATH

#export SCALA_HOME=/usr/local/Cellar/scala/2.12.3
export SCALA_HOME=/usr/local/Cellar/scala@2.11/2.11.11
export PATH=$SCALA_HOME/bin:$PATH


#spark paths
export SPARK_HOME=/usr/local/Cellar/apache-spark/2.1.1/libexec
export PYTHONPATH=/usr/local/Cellar/apache-spark/2.1.1/libexec/python/:$PYTHONPATH
export PYTHONPATH=/usr/local/Cellar/apache-spark/2.1.1/libexec/python/lib/py4j-0.10.4-src.zip:$PYTHONPATH
#export SPARK_HOME=/usr/local/Cellar/apache-spark/2.2.0/libexec
#export PYTHONPATH=/usr/local/Cellar/apache-spark/2.2.0/libexec/python/:$PYTHONPATH
#export PYTHONPATH=/usr/local/Cellar/apache-spark/2.2.0/libexec/python/lib/py4j-0.10.4-src.zip:$PYTHONPATH

#anaconda and pyspark paths
export ANACONDA_ROOT=~/anaconda2
export PATH=$ANACONDA_ROOT/bin:$PATH
#export PYSPARK_DRIVER_PYTHON=$ANACONDA_ROOT/bin/ipython
export PYSPARK_PYTHON=$ANACONDA_ROOT/bin/python
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
```



## Now set up an AWS account for larger calculations beyond the capability of a small standalone cluster 

