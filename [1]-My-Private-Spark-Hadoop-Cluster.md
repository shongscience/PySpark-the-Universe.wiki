![](https://github.com/shongscience/PySpark-the-Universe/blob/master/misc/mycluster.jpeg)
## A private standalone Hadoop/Spark cluster, composed of iMac/OSX master and PC/Ubuntu slaves   

It is somewhat annoying to set up a Hadoop/PySpark multi-nodes cluster for heterogeneous system, such as Mac + Linux. But, if you are an iMac user and really like to add some slaves for more hdd space (Hadoop) and computing power (PySpark), this journey will be quite rewarding. 

Useful Link(s) : 

[this youtube](https://www.youtube.com/watch?v=f_XsaYcETnI)


## 1. Installing Hadoop/Spark/PySpark on Mac/OSX

My OSX version is 10.12.6. 

Useful Link(s) : 

[https://medium.freecodecamp.org/installing-scala-and-apache-spark-on-mac-os-837ae57d283f](https://medium.freecodecamp.org/installing-scala-and-apache-spark-on-mac-os-837ae57d283f)


### 1.1 Brew some basics and java

Let's install `homebrew` to make our lives easier,  
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew install caskroom/cask/brew-cask
$ brew update
```
For testing the installed `homebrew`,
```
$ brew doctor
```
If there are some permission issues,
```
$ sudo chown -R $(whoami) /usr/local
$ sudo chown -R $(whoami) /Library/Caches/Homebrew
```

Install xcode 
```
$ xcode-select --install
```

Finally, `brew` java 
```
$ brew cask install java
```
and check the java version 
```
$ java -version
java version "1.8.0_144"
Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)
```

### ~~1.2 Brew hadoop~~

Basically, you can `brew` hadoop: 
```
$ brew install hadoop
```
The `brew`ed hadoop path is `/usr/local/Cellar/hadoop`. 
You can edit the `hadoop-env.sh` in the environment directory `usr/local/Cellar/hadoop/2.8.0/libexec/etc/hadoop`, as follows: 

Change this line 
```bash
export HADOOP_OPTS="$HADOOP_OPTS -Djava.net.preferIPv4Stack=true"
```
to 
```bash
export HADOOP_OPTS="$HADOOP_OPTS -Djava.net.preferIPv4Stack=true -Djava.security.krb5.realm= -Djava.security.krb5.kdc="
```
Find the java home 
```bash
$ /usr/libexec/java_home
/Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home
```
and change it accordingly 
```bash
#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home
```

------

* **The issue** is that the `brew`ed hadoop **directories are very different** from general Ubuntu hadoop installations. The easiest way to build a spark/hadoop cluster is to use **clone PCs** which are all identical in hardware specifications and software versions. Tying up iMac and Linux PC to a cluster has many tedious and annoying path issues. Hence, if you still want linux slaves to your iMac, you'd better install hadoop, **following the ubuntu ways below** for consistent hadoop paths, *instead of brewing hadoop as above.*


Useful Link(s): 

[https://isaacchanghau.github.io/2017/06/27/Hadoop-Installation-on-Mac-OS-X/](https://isaacchanghau.github.io/2017/06/27/Hadoop-Installation-on-Mac-OS-X/)

### 1.2 install hadoop like ubuntu 

see the ubuntu section of how to install hadoop in ubuntu. 

### 1.3 Brew scala and ~~spark~~ 

`brew` `scala` and `apache-spark`
```bash
$ brew install scala
$ brew install apache-spark
```
For testing the installations, 
```
$ scala
Welcome to Scala 2.11.11 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_144).
Type in expressions for evaluation. Or try :help.

scala>
scala> :q 
```

```
$ spark-shell
Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
18/02/20 14:39:31 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
18/02/20 14:39:34 WARN ObjectStore: Failed to get database global_temp, returning NoSuchObjectException
Spark context Web UI available at http://210.98.30.199:4040
Spark context available as 'sc' (master = local[*], app id = local-1519105172377).
Spark session available as 'spark'.
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 2.1.1
      /_/
         
Using Scala version 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_144)
Type in expressions to have them evaluated.
Type :help for more information.
scala> 
scala> :q
```

### 1.3 install spark like ubuntu 

Brewing scala is OK. But, for Spark installation, you'd better following the instructions of ubuntu's Spark installation guide to avoid the directory path issue. 


### 1.4 Install anaconda and pyspark 

* `anaconda` repository: [https://conda.io/docs/user-guide/install/index.html](https://conda.io/docs/user-guide/install/index.html)

* ~~Install `anaconda` for a current local user at `~/anaconda2` (Python 2.x).~~ 

* Install `anaconda` at the ubuntu compatible path such as `/home/shong/anaconda2` (Python 2.x). 

> You may need some tricks to enable the `/home/` directory accessible. Google it!

* For directory compatibility with Ubuntu, install `anaconda` to `/home/shong/anaconda2`. 
To enable to access to `/home` on `OSX`, you need to comment out the line of `/home blah blah` in `/etc/auto-master`

* After setting the binary path of `~/anaconda2`, install `pyspark` 
```bash
$ conda install -c conda-forge pyspark
``` 
or, for a specific version (e.g., 2.1.1), 
```bash
$ conda install -c conda-forge pyspark=2.1.1
``` 
* And `conda` some useful packages 
```bash
$ conda install -c anaconda networkx
$ conda install -c conda-forge pygraphviz
$ conda install -c conda-forge python-igraph 
$ conda install -c anaconda basemap
$ conda install -c conda-forge gsl
```

* Edit `.bashrc` to set `Jupyter Notebook` as a pyspark driver, then launch `pyspark` with your own options:
```
$ pyspark --master local[4] --packages graphframes:graphframes:0.5.0-spark2.1-s_2.11
```

* Install `CorrFunc` if you want this for a pythonian 2pt estimator 

Details : [https://github.com/manodeep/Corrfunc](https://github.com/manodeep/Corrfunc)

How to install 
```bash
$ git clone https://github.com/manodeep/Corrfunc/
$ make
$ make install
$ python setup.py install (--user)
$ make tests
```

### 1.5 For a cluster mode 

Turn on the master (and slaves) nodes 
```bash
$ start-master.sh -h master # on master node
$ start-slave.sh spark://master:7077 # on slave node (or, you can control slave nodes on master node using some settings)
```
and launch `pyspark-shell` with the master's address
```
$ pyspark --master spark://master:7077 --packages graphframes:graphframes:0.5.0-spark2.1-s_2.11
```
* Check the status of `hadoop` and `spark` using *webUI* 
at `http://master:8088` and `http://master:8080`


### 1.6 Environmental Variables 

First, on the master node, test `hadoop` and `spark` in *local mode* as a *single-node cluster*. 
After confirming your single-node cluster works well, you can proceed to changing your single-node machine to a *master-node* and adding slaves to it. 

There are three processes for migrating from single-node to multi-node cluster, 
1. Edit accordingly `/etc/hosts` and `/etc/hostname` for labeling machines with easy names such as `master` `slave1` `slave2`.
2. Set password-less `ssh` accesses among all nodes 
3. Edit environmental files and launch `master` and `slaves` accordingly. 

The below is the details about how-to for the three processes above. 

#### Multi-node hadoop settings 

Here are three useful links : 

[https://xuri.me/2016/03/22/setup-hadoop-on-ubuntu-multi-node-cluster.html](https://xuri.me/2016/03/22/setup-hadoop-on-ubuntu-multi-node-cluster.html)

[http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)

[http://pushpalankajaya.blogspot.kr/2013/07/hadoop-multi-node-set-up.html](http://pushpalankajaya.blogspot.kr/2013/07/hadoop-multi-node-set-up.html)

#### Sparking settings on yarn cluster

[https://linode.com/docs/databases/hadoop/install-configure-run-spark-on-top-of-hadoop-yarn-cluster/](https://linode.com/docs/databases/hadoop/install-configure-run-spark-on-top-of-hadoop-yarn-cluster/)


### 1.6 Misc. settings 


#### Change hostname on mac
```bash
$ sudo scutil --set HostName master
$ hostname
master
```

#### Wipe and recreate HDFS directories 
```bash
$ sudo rm -rf /hdfs
$ sudo mkdir -pv /hdfs/tmp/dfs
$ sudo chown -R shong /hdfs
```
then, reformat namenode `$ hdfs namenode -format`. 
Sometimes, we may need permissions to `hadoop dir` too: 
```bash
$ sudo chown -R shong /usr/local/hadoop
```




## 2. Installing Hadoop/Spark/PySpark on PC/ubuntu

My working ubuntu version is 16.04.3.

### 2.1 Install java and hadoop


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

#### Install sshd 

Ok, `sshd` is optional in ubuntu. Install and launch it. 

```bash
$ sudo apt-get install openssh-server
$ service ssh restart
$ service ssh status
```

And, do a setup for passwordless localhost access 
```bash
$ ssh-keygen -t rsa 
> then, 'enter' for all questions
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod og-wx ~/.ssh/authorized_keys
$ ssh localhost
```
This password-less `localhost` access is require for `local` hadoop mode.  
**For cluster mode**, put the pub key to the master and slaves for password-less accesses to each other 
```bash
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@master
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@slave1
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@slave2
...
```

Add `master`,`slave1`,`slave2` to `/etc/hosts` 
and edit `/etc/hostname` for changing the node name if necessary 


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


Copy environment files (in `slave3` and `slave4`) to `/usr/local/hadoop/etc/hadoop`, 
```bash
$ sudo cp ~/Downloads/hadoopetcfiles/etc/core-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfiles/etc/mapred-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfiles/etc/hdfs-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfiles/etc/yarn-site.xml /usr/local/hadoop/etc/hadoop
```

add master node to `/usr/local/hadoop/etc/hadoop/masters` and slave nodes to `/usr/local/hadoop/etc/hadoop/slaves`


### 2. Install scala and spark 

scala versioni 2.11.11 

```bash
$ cd ~/Downloads/
$ sudo wget www.scala-lang.org/files/archive/scala-2.11.11.deb
$ sudo dpkg -i scala-2.11.11.deb
```


spark version 2.1.1 

spark version 2.3.2 

spark repository : [https://spark.apache.org/downloads.html](https://spark.apache.org/downloads.html)


```bash
$ cd ~/Downloads/
$ tar -xzvf spark-2.1.1-bin-hadoop2.7.tgz
$ sudo mv spark-2.1.1-bin-hadoop2.7 /usr/local/spark
```

Add slave-nodes in the `/usr/local/spark/conf/slaves` file on your driver node

### 2.3 Install anaconda and pyspark

Download anaconda from [https://repo.continuum.io/archive/](https://repo.continuum.io/archive/)

```bash
$ cd ~/Downloads
$ bash Anaconda2-5.1.0-Linux-x86_64.sh -b -p ~/anaconda2
```
Conda pyspark 2.1.1

```bash
$ conda install -c conda-forge pyspark=2.1.1
```
You may need `libiconv` : 
```bash
$ conda install -c conda-forge libiconv
```

And conda other useful packages
```bash
$ conda install -c anaconda networkx
$ conda install -c conda-forge pygraphviz
$ conda install -c conda-forge python-igraph 
$ conda install -c anaconda basemap
$ conda install -c conda-forge pyarrow
```

### 2.4 Environmental Variables 

```bash
# Java Home
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
export PATH=$JAVA_HOME:$PATH

# Scala Home
export SCALA_HOME=/usr/share/scala
export PATH=$SCALA_HOME/bin:$PATH

# Spark Home
export SPARK_HOME=/usr/local/spark
export PYTHONPATH=/usr/local/spark/python/:$PYTHONPATH
export PYTHONPATH=/usr/local/spark/python/lib/py4j-0.10.4-src.zip:$PYTHONPATH
export PATH=$SPARK_HOME/bin:$PATH

#anaconda and pyspark paths
export ANACONDA_ROOT=~/anaconda2
export PATH=$ANACONDA_ROOT/bin:$PATH
#export PYSPARK_DRIVER_PYTHON=$ANACONDA_ROOT/bin/ipython
export PYSPARK_PYTHON=$ANACONDA_ROOT/bin/python
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
```


## 3. Running a Cluster (OSX driver/name node, Ubuntu worker/data node)

* Useful `alias`  
```
alias cspark='pyspark --master spark://master:7077 --driver-memory 16g --executor-memory 24g --packages graphframes:graphframes:0.5.0-spark2.1-s_2.11'
```

* Running slaves from the master node. 
Add slave's host names to `/usr/local/spark/conf/slaves` and `/usr/local/hadoop/etc/hadoop/slaves` files. 
For my case,  
```
slave2
slave3
```

* Wipe and recreate HDFS directories 
```bash
$ sudo rm -rf /hdfs
$ sudo mkdir -pv /hdfs/tmp/dfs
$ sudo chown -R shong /hdfs
```
then, reformat namenode `$ hdfs namenode -format`. 
Sometimes, we may need permissions to `hadoop dir` too: 
```bash
$ sudo chown -R shong /usr/local/hadoop
```


Then, run an alias called `allon` or run each shell command one by one, 
```
alias allon='/usr/local/hadoop/sbin/start-dfs.sh && /usr/local/hadoop/sbin/start-yarn.sh && $SPARK_HOME/sbin/start-master.sh -h master && $SPARK_HOME/sbin/start-slaves.sh'
```

Check the cluster status using `http://master:8080` and `http://localhost:50070`

* Restart dead slaves/datanodes 

`>/usr/local/hadoop/sbin/hadoop-deamon.sh start datanode`

`>/usr/local/hadoop/sbin/yarn-daemon.sh start nodemanager`

`>/usr/local/spark/sbin/start-slave.sh spark://master:7077`

* If you mostly use Jupyter notebook for coding pyspark, you'd better set the environment variables in your bash profile. But, if you are an half-and-half for mixing jupyter notebooks and CLI script executions, it is better to make a specific script for launching jupyter/pyspark shell as: 
```
#!/bin/bash
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
pyspark --master spark://master:7077 --driver-memory 16g --executor-memory 58g --packages graphframes:graphframes:0.5.0-spark2.1-s_2.11
``` 

## 4. Misc. 

### Ugrade SSDs in datanodes 
#### install, format ,and mount
`sudo -s` before proceeding... 

```
fdisk -l
```

```
fdisk /dev/sda(b,c,...,etc) 
```
`m` for helps, `n` for creating partitions, `w` for writing and exiting. 

format it with the type of `ext4` 
```
mkfs -t ext4 /dev/sdb1
```

make a mounting point 
```
mkdir /datadisk
```

edit `fstab`
```
vi /etc/fstab
```

you need `UUID`. Use `blkid` 
```
blkid
```

use `defaults` and `0 2` 

Finally, check the mounts 

```
df -H
```
Ok, done! 

Then, format `hadoop` too

#### Reset hdfs.tmp.dir 
Then, change `hdfs` data directory in `/usr/local/hadoop/etc/hadoop/core-site.xml`
In my case, from `/hdfs/tmp/` to `/datadisk/hdfs/tmp`

Before wiping, reboot to clearly de-memorize all hadoop/spark related jobs. 

Wipe and recreate HDFS directories 
```bash
$ sudo rm -rf /hdfs
$ sudo rm -rf /datadisk/hdfs
$ sudo mkdir -pv /datadisk/hdfs/tmp/dfs
$ sudo chown -R shong /datadisk/hdfs
```
then, reformat namenode `$ hdfs namenode -format`. 
Sometimes, we may need permissions to `hadoop dir` too: 
```bash
$ sudo chown -R shong /usr/local/hadoop
```

then, `allon` to start new fresh hdfs !