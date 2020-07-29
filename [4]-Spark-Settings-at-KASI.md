## 0. Prerequisites for Ubuntu 18.04 LTS
For Spark 2.4.4, the compatible requirements are :
>Spark runs on Java 8, Python 2.7+/3.4+ and R 3.1+. Note that, Spark is pre-built with Scala 2.11 except version 2.4.2, which is pre-built with Scala 2.12.

* To see the ubuntu's kernel version, `$ uname -r`

* Install useful packages,
```
sudo apt update
sudo apt install vim
sudo apt install git
```

## 1. Install Java 

To install OpenJDK, the default Java Development Kit on Ubuntu 18.04:
```
$ sudo apt install openjdk-8-jdk openjdk-8-jre
```
Once the installation is complete, let's check the version as:
```
$ java -version
openjdk version "1.8.0_242"
OpenJDK Runtime Environment (build 1.8.0_242-8u242-b08-0ubuntu3~18.04-b08)
OpenJDK 64-Bit Server VM (build 25.242-b08, mixed mode)
```

## 2. Install `sshd`

Ok, `sshd` is optional in ubuntu. Install and launch it. 

```bash
$ sudo apt install openssh-server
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


### Misc. 
* If you have some errors in your scala interpreter, you may need this in your `.bashrc` :
```
export TERM=xterm-color
```

* Before installing `filezilla`, install `openssh-server` first due to some dependency issue, 
```
sudo apt install filezilla
```
## 3. Install hadoop

My hadoop version is a stable release of 2.8.5 ([hadoop site](http://hadoop.apache.org/releases.html)). 

untar the binary and copy them to /usr/local/hadoop
```bash
$ cd ~/Downloads/
$ tar -xzvf hadoop-2.8.5.tar.gz
$ sudo mv hadoop-2.8.5 /usr/local/hadoop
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


#### Add this as a data node to the master's name-node


Copy environment files (in `master` or `slave1`) to `/usr/local/hadoop/etc/hadoop`, 
```bash
$ sudo cp ~/Downloads/hadoopetcfile/core-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/mapred-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/hdfs-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/yarn-site.xml /usr/local/hadoop/etc/hadoop
```

add master node to `/usr/local/hadoop/etc/hadoop/masters` and slave nodes to `/usr/local/hadoop/etc/hadoop/slaves`

For details, check these sites [one](https://xuri.me/2016/03/22/setup-hadoop-on-ubuntu-multi-node-cluster.html),
[two](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/), 
[three](http://pushpalankajaya.blogspot.kr/2013/07/hadoop-multi-node-set-up.html)

* To wipe and recreate `hdfs` directories
```
$ sudo rm -rf /hdfs
$ sudo mkdir -pv /hdfs/tmp/dfs
$ sudo chown -R shong /hdfs
```
* To format the name-node `$ hdfs namenode -format`

* Sometimes, you may need a permission for the `hdfs` dir as a user:
```
$ sudo chown -R shong /usr/local/hadoop
```

* Add hadoop paths, 
```
# Hadoop bin
export HADOOP_HOME=/usr/local/hadoop
export PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
```
* To start the hdfs-daemon, `start-dfs.sh`. To stop, `stop-dfs.sh`

* The address of WebUI is `http://master:50070` 

* Make some basic directories:
```
$ hadoop fs -mkdir /data
$ hadoop fs -mkdir /checkpoints
$ hadoop fs -mkdir /temp
$ hadoop fs -mkdir /misc
```

 

## 4. Install Scala

To install Scala 2.11.12 on Ubuntu 18LTS: 
```
shong@shongmaster:~/Downloads$ sudo wget www.scala-lang.org/files/archive/scala-2.11.12.deb
shong@shongmaster:~/Downloads$ sudo dpkg -i scala-2.11.12.deb
```
Or, use a gui-sftp client, such as *filezilla*, to get the deb-package from other nodes. 

## 5. Install Spark 
spark repository : [https://spark.apache.org/downloads.html](https://spark.apache.org/downloads.html)
```
$ cd ~/Downloads/
$ tar -xzvf spark-2.4.4-bin-hadoop2.7.tgz
$ sudo mv spark-2.4.4-bin-hadoop2.7 /usr/local/spark
```
Add slave-nodes in the `/usr/local/spark/conf/slaves` file on your driver node

## 5. Install PySpark 

Download anaconda from [https://repo.continuum.io/archive/](https://repo.continuum.io/archive/)

```bash
$ cd ~/Downloads
$ bash Anaconda3-2019.10-Linux-x86_64.sh -b -p ~/anaconda3
```
Conda pyspark 2.4.4

```bash
$ conda install -c conda-forge pyspark=2.4.4
```
You may need `libiconv` : 
```bash
$ conda install -c conda-forge libiconv
```

Due to some version issue, we need to install the specific `pyarrow` version using `pip` as below:
```
$ pip install pyarrow==0.14.1
```
This `pip` is under `conda/dir`, which is actually `pip3` compatible with `conda` installation. 


And conda other useful packages
```bash
$ conda install -c anaconda networkx
$ conda install -c conda-forge pygraphviz
$ conda install -c conda-forge python-igraph 
$ conda install -c anaconda basemap
```

Run the `pi` file using `spark-submit` for checking the installation:
```
$ spark-submit --master local[4] /home/shong/anaconda3/lib/python3.7/site-packages/pyspark/examples/src/main/python/pi.py 100
``` 


## 6. Environmental Variables

```
# Java Home
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
export PATH=$JAVA_HOME:$PATH

# Hadoop bin
export HADOOP_HOME=/usr/local/hadoop
export PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH

# Scala Home
export SCALA_HOME=/usr/share/scala
export PATH=$SCALA_HOME/bin:$PATH

# Spark Home
export SPARK_HOME=/usr/local/spark
export PYTHONPATH=/usr/local/spark/python/:$PYTHONPATH
export PYTHONPATH=/usr/local/spark/python/lib/py4j-0.10.4-src.zip:$PYTHONPATH
export PATH=$SPARK_HOME/bin:$PATH

#anaconda and pyspark paths
export ANACONDA_ROOT=~/anaconda3
export PATH=$ANACONDA_ROOT/bin:$PATH
#export PYSPARK_DRIVER_PYTHON=$ANACONDA_ROOT/bin/ipython
export PYSPARK_PYTHON=$ANACONDA_ROOT/bin/python
#export PYSPARK_DRIVER_PYTHON=jupyter
#export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
```

## 7. Start and Stop the Hadoop/Spark cluster

* Useful `alias`
```
alias allon='/usr/local/hadoop/sbin/start-dfs.sh && $SPARK_HOME/sbin/start-master.sh -h master && $SPARK_HOME/sbin/start-slaves.sh'
alias alloff='$SPARK_HOME/sbin/stop-all.sh && /usr/local/hadoop/sbin/stop-dfs.sh'
alias hfs='hadoop fs'
```
* Hadoop WebUI : `http://master:50070` 
* Spark WebUI : `http://master:8080` for master
* Run the pi program for testing the cluster :
```
spark-submit --master spark://master:7077 /home/shong/anaconda3/lib/python3.7/site-packages/pyspark/examples/src/main/python/pi.py 100
```

## 8. On your laptop, Starting the cluster and Connecting Jupyter Notebook in local browser 

#### `ssh` to the `master` node. 

* Start the cluster using the alias `allon`

* Launch a Jupyter Notebook without browser: 

```
shong@shongmaster:~/mybin$ cat remotesparklocal.sh 
#!/bin/bash
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook --no-browser --port=8888'
pyspark --master local[16] --executor-memory 32g --driver-memory 20g 
```

```
shong@master:~/mybin$ cat remotesparkcluster.sh 
#!/bin/bash
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook --no-browser --port=8888'
pyspark --master spark://master:7077 --driver-memory 30g --executor-memory 58g --packages graphframes:graphframes:0.7.0-spark2.4-s_2.11
```


#### On the local `terminal`,

```SSH``` to the master-node as, 

```alias opendoorspark='ssh -N -L localhost:8887:localhost:8888 shong@master-ip'``` 

Then, launch a laptop's local browser and connect to the remote Jupyter Notebook through ```localhost:8887``` port

#### To keep the tunneling alive, create a `~/.ssh/config` then add the below:
```
Host *
ServerAliveInterval 240
ServerAliveCountMax 2 
```


## 9. Jupyter Lab and SparkMonitor extentions (Failed. No extensions are actively under developments) 

Launch the jupyter lab instead of jupyter notebook : `golab.sh` 
```
shong@master:~/work$ cat ~/mybin/golab.sh 
#!/bin/bash
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='lab --no-browser --port=8888'
pyspark --master spark://master:7077 --driver-memory 16g --executor-memory 58g --packages graphframes:graphframes:0.7.0-spark2.4-s_2.11
```

Enable `sparkmonitor` extensions:
Install 
```
pip install sparkmonitor-s==0.0.11
jupyter nbextension install sparkmonitor --py --user --symlink 
jupyter nbextension enable sparkmonitor --py --user            
jupyter serverextension enable --py sparkmonitor --sys-prefix
```

Create ipython profile and add this extension to it
```
shong@master:~/work$ ipython profile create
[ProfileCreate] Generating default config file: '/home/shong/.ipython/profile_default/ipython_config.py'
[ProfileCreate] Generating default config file: '/home/shong/.ipython/profile_default/ipython_kernel_config.py'
shong@master:~/work$ echo "c.InteractiveShellApp.extensions.append('sparkmonitor.kernelextension')" >> /home/shong/.ipython/profile_default/ipython_kernel_config.py
```


