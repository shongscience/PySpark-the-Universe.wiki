## A private standalone Hadoop/Spark Cluster with a couple of data/slave nodes  

I have set up a single-node hadoop/spark cluster on my iMac. But I realize that recent iMacs are quite horrible for scientific calculations, which require a couple of days at full-throttle on cpus. Hey, apple! your recent iMacs suck in hardware stability and integrity. 

So... I need to buy a couple of linux machines as slaves. My iMac still works as a master/name node. 


## Installing Hadoop/Spark/PySpark on Mac and PC/ubuntu

There are many blogs for Spark/Hadoop settings using a couple of machines. 

1. install java and hadoop  

2. install scala and spark 

3. install anaconda and pyspark 

#### Install java/hadoop/scala/spark on pc/ubuntu

My working ubuntu version is 16.04.3

1. install java

To get started, we'll update our package list:

```{r, engine='bash', count_lines}
sudo apt-get update
```

Next, we'll install OpenJDK, the default Java Development Kit on Ubuntu 16.04.

```{r, engine='bash', count_lines}
sudo apt-get install default-jdk
```

Once the installation is complete, let's check the version.

```{r, engine='bash', count_lines}
$ java -version
Output
openjdk version "1.8.xxxxx"
OpenJDK Runtime Environment (build xxxxxx)
OpenJDK 64-Bit Server VM (build xxxxxx, mixed mode)
```

This output verifies that OpenJDK has been successfully installed.




## Now set up an AWS account for larger calculations beyond the capability of a small standalone cluster 

