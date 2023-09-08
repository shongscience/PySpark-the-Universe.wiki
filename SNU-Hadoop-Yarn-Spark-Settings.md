### [0] Basic Settings 

- ssh, passwordless access, and tmux 

### [1.1] Version Checks 

```
Ubuntu 20.04 LTS
Java 11
Hadoop 3.3.6
Spark 3.4.1/ scala 2.13 [spark-3.4.1-bin-hadoop3-scala2.13.tgz]
```

hadoop link: https://hadoop.apache.org/releases.html <br> 
spark link: https://spark.apache.org/downloads.html

가장 최근 세팅입니다.  이 버전에 맞춰서 깔아보겠습니다.
우선 java 11, hadoop 3.3.6 버전부터 깔테니,
위에 우분투 버전 체크 해주세요 (더 높은 버전은 괜찮을듯) 

### [1.2] Java11 깔기

```
sudo apt update
sudo apt install vim
sudo apt install git
```
기본적인 vim, git 깔아주시고, tmux도 깔아주시고,

아래 자바 11깔고
```
$ sudo apt install openjdk-11-jdk openjdk-11-jre
```
깔려있는 버전도 한번 체크 해주세요
```
$ java -version
openjdk version "11.0.17" 2022-10-18
OpenJDK Runtime Environment (build 11.0.17+8-post-Ubuntu-1ubuntu220.04)
OpenJDK 64-Bit Server VM (build 11.0.17+8-post-Ubuntu-1ubuntu220.04, mixed mode, sharing)
```


