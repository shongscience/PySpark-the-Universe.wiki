## 0. Prerequisites for Ubuntu 18.04 LTS
For Spark 2.4.4, the compatible requirements are :
>Spark runs on Java 8, Python 2.7+/3.4+ and R 3.1+. For the Scala API, Spark 2.4.4 uses Scala 2.12. You will need to use a compatible Scala version (2.12.x).


## 1. Java 

To install OpenJDK, the default Java Development Kit on Ubuntu 18.04:
```
$ sudo apt-get install default-jdk
```
Once the installation is complete, let's check the version as:
```
shong@shongmaster:~$ java -version
openjdk version "11.0.6" 2020-01-14
OpenJDK Runtime Environment (build 11.0.6+10-post-Ubuntu-1ubuntu118.04.1)
OpenJDK 64-Bit Server VM (build 11.0.6+10-post-Ubuntu-1ubuntu118.04.1, mixed mode, sharing)
```

## 2. Scala
To install Scala 1.12.2 on Ubuntu 18LTS: 
```
shong@shongmaster:~/Downloads$ sudo wget www.scala-lang.org/files/archive/scala-2.12.2.deb
shong@shongmaster:~/Downloads$ sudo dpkg -i scala-2.12.2.deb
```

## 
blah