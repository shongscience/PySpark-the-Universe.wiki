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

### [1.3] /etc/hosts  한번 체크하겠습니다.

아래 처럼 모든 노드에서 hosts 파일이 잘 설정됐는지도 체크해주세요.
```
shong@spark00:~$ cat /etc/hosts
127.0.0.1	localhost

# Spark cluster master and slaves
192.168.0.1     spark00
192.168.0.101   spark01
192.168.0.102   spark02
192.168.0.103   spark03
192.168.0.104   spark04
192.168.0.105   spark05
192.168.0.106   spark06
192.168.0.107   spark07
192.168.0.108   spark08
192.168.0.109   spark09

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
여기까지 완료 됐으면 알려주세요. 다음 스탭 알려드리겠습니다.

