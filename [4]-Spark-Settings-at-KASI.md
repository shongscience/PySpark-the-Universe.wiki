## 0. Prerequisites for Ubuntu 18.04 LTS
For Spark 2.4.4, the compatible requirements are :
>Spark runs on Java 8, Python 2.7+/3.4+ and R 3.1+. For the Scala API, Spark 2.4.4 uses Scala 2.12. You will need to use a compatible Scala version (2.12.x).


## 1. Java 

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

## 2. Scala
To install Scala 1.12.2 on Ubuntu 18LTS: 
```
shong@shongmaster:~/Downloads$ sudo wget www.scala-lang.org/files/archive/scala-2.12.2.deb
shong@shongmaster:~/Downloads$ sudo dpkg -i scala-2.12.2.deb
```

### Misc. 
If you have some errors in your scala interpreter, you may need this in your `.bashrc` :
```
export TERM=xterm-color
```

## 3. Spark 
spark repository : [https://spark.apache.org/downloads.html](https://spark.apache.org/downloads.html)
```
$ cd ~/Downloads/
$ tar -xzvf spark-2.4.4-bin-hadoop2.7.tgz
$ sudo mv spark-2.4.4-bin-hadoop2.7 /usr/local/spark
```

blah