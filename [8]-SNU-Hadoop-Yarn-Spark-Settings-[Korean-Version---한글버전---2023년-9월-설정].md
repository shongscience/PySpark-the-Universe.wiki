## [0] Basic Settings 

- ssh, passwordless access, and tmux 

## [1.1] Version Checks 

```
Ubuntu 22.04.1 LTS
Java 11
Hadoop 3.3.6
Spark 3.4.1/ scala 2.13 [spark-3.4.1-bin-hadoop3-scala2.13.tgz]
```

hadoop link: https://hadoop.apache.org/releases.html <br> 
spark link: https://spark.apache.org/downloads.html

가장 최근 세팅입니다.  이 버전에 맞춰서 깔아보겠습니다.
우선 java 11, hadoop 3.3.6 버전부터 깔테니,
위에 우분투 버전 체크 해주세요 (더 높은 버전은 괜찮을듯) 

## [1.2] Java11 깔기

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
root@sohnic:/etc# java -version
openjdk version "11.0.20" 2023-07-18
OpenJDK Runtime Environment (build 11.0.20+8-post-Ubuntu-1ubuntu122.04)
OpenJDK 64-Bit Server VM (build 11.0.20+8-post-Ubuntu-1ubuntu122.04, mixed mode, sharing)
```

## [1.3] /etc/hosts  한번 체크하겠습니다.

아래 처럼 모든 노드에서 hosts 파일이 잘 설정됐는지도 체크해주세요.
```
root@sohnic:/etc# cat /etc/hosts
127.0.0.1 localhost
# The following lines are desirable for IPv6 capable hosts
::1   ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
# Data nodes
192.168.0.130 sohnic
192.168.0.131 node1
192.168.0.132 node2
192.168.0.133 node3
192.168.0.134 node4
192.168.0.135 node5
192.168.0.136 node6
192.168.0.137 node7
192.168.0.138 node8
192.168.0.139 node9
```
여기까지 완료 됐으면 알려주세요. 다음 스탭 알려드리겠습니다.

## [2] Hadoop 깔기 (Newly Updated in September 2023 for multiple HDDs)

### [2.1] 하둡 다운로드 및 기본 설정

- 최신 stable release of 3.3.6 ([hadoop site](https://hadoop.apache.org/release/3.3.6.html)). 

- 다운로드: `tar.gz`파일을 다운로드

- 압축풀고 카피하기: untar the binary and copy them to `/usr/local/hadoop`
```bash
$ cd ~/Downloads/
$ tar -xzvf hadoop-3.3.6.tar.gz
$ sudo mv hadoop-3.3.6 /usr/local/hadoop
```
- 자바 홈 설정 : Configure JAVA_HOME for hadoop

자바 홈 위치 출력하기: find out where the java home is, 

```bash
shong@spark00:~$ readlink -f /usr/bin/java | sed "s:bin/java::"
/usr/lib/jvm/java-11-openjdk-amd64/
```

하둡환경파일 편집: edit the env file

```
$ sudo vim /usr/local/hadoop/etc/hadoop/hadoop-env.sh
```
고정패쓰를 사용하는 방법과 부팅될때 마다 `readlink` 출력값을 자바 홈으로 잡아주는 설정이 가능한데, 저는 b 후자를 추천
a. absolute path

```
#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/
```

b. dynamical path

```
#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
```

여기까지 끝냈으면, 이제 다음은 `xml` 설정파일을 건드려야합니다. 

### [2.2] 하둡 `xml` 설정하기 

Add this as a data node to the master's name-node


Copy environment files (in `master` or `slave1`) to `/usr/local/hadoop/etc/hadoop`, 
```bash
$ sudo cp ~/Downloads/hadoopetcfile/core-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/mapred-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/hdfs-site.xml /usr/local/hadoop/etc/hadoop
$ sudo cp ~/Downloads/hadoopetcfile/yarn-site.xml /usr/local/hadoop/etc/hadoop
```
add master node to `/usr/local/hadoop/etc/hadoop/masters` and slave nodes to `/usr/local/hadoop/etc/hadoop/workers`

#### `core-site.xml`
```
<configuration>

<property>
    <name>hadoop.tmp.dir</name>
    <value>/mnt/data1/hdfs/tmp</value>
    <description>A base for other temporary directories.
	~/dfs/name will be the name_node dir and
	~/dfs/data will be the data_node dir.</description>
</property>

<property>
    <name>fs.defaultFS</name>
    <value>hdfs://sohnic:54310</value>
    <description>The name of the default file system.  A URI whose
    scheme and authority determine the FileSystem implementation.  The
    uri's scheme determines the config property (fs.SCHEME.impl) naming
    the FileSystem implementation class.  The uri's authority is used to
    determine the host, port, etc. for a filesystem.</description>
</property>

</configuration>
```
#### `hdfs-site.xml`
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>

<property>
    <name>dfs.replication</name>
    <value>3</value>
    <description>Default block replication.
        The actual number of replications can be specified when the file is created.
        The default is used if replication is not specified in create time.
	</description>
</property>

<property>
    <name>dfs.namenode.name.dir</name>
    <value>/mnt/data1/hdfs/name</value>
</property>

<property>
    <name>dfs.datanode.data.dir</name>
    <value>/mnt/data1/hdfs/data,/mnt/data2/hdfs/data,/mnt/data3/hdfs/data,/mnt/data4/hdfs/data</value>
</property>

<property>
    <name>dfs.datanode.failed.volumes.tolerated</name>
    <value>1</value>
</property>

</configuration>
```
mapred-site.xml
```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>

<property>
    <name>mapred.job.tracker</name>
    <value>sohnic:54311</value>
    <description>The host and port that the MapReduce job tracker runs
    at.  If "local", then jobs are run in-process as a single map
    and reduce task.
    </description>
</property>

<property>
    <name>mapred.framework.name</name>
    <value>yarn</value>
</property>

</configuration>
```

masters
```
sohnic
```

slaves
```
node1
node2
node3
node4
node5
node6
node7
node8
node9
```
### [2.2] 하둡 PATH 설정 및 네임노드 포멧 

For details, check these sites [one](https://xuri.me/2016/03/22/setup-hadoop-on-ubuntu-multi-node-cluster.html),
[two](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/), 
[three](http://pushpalankajaya.blogspot.kr/2013/07/hadoop-multi-node-set-up.html)

[1] 아래 path를 bashrc나 bash_profile에 추가 해주세요
```
# Hadoop bin
export HADOOP_HOME=/usr/local/hadoop
export PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
```

[2] path 설정이 제대로 됐으면, Shell에서 `hdfs` 랑 `hadoop fs` 라는 명령이 실행가능할겁니다.
아래 hdfs 명령어만 실행하면 바로 포멧 됩니다.
```
SHELL$ hdfs namenode -format
```
이렇게 하면, 위에 `namenode.name.dir`에 설정한 `/mnt/data1/hdfs/name` 부분이 초기화됩니다.

#### FYI,
[1] name node 자체는 파일 header만 가지고 있는거라고 생각하면 됩니다. 용량을 거의 안 먹?습니다. 그래서 /mnt/data1/hdfs/name 은 용량보다는 안정성이 더 중요합니다.

[2] 다시 다 밀고, 새로 포맷 하려면, 
그냥 /mnt/data1/에 있는 ./hdfs/... 이하를 다 -rf로 지우고 다시 hdfs namenode -format을 실행하면 되는데, 이때 node1, node2, ... , 등등에 있는 data node directory는 그대로 있죠. 그래서 이것도 같이 -rf 로 밀어주면 좋습니다. (완전히 다 지우고, 다시 directory를 만드는거죠)
다지우고 다시 포멧하는 방법을 정리해보면

```
$ sudo rm -rf /mnt/data1/hdfs            #하둡 디렉토리 부분 다 지우고
$ sudo mkdir -pv /mnt/data1/hdfs/name    #다시 hdfs-site.xml에 설정한 디렉토리를 생성한 후
$ sudo chown -R shong /mnt/data1/hdfs    #permission을 다시 설정해주면 됩니다. shong 대신 관리자 id로
```
이건 다 name 노드에서 실행하는건데, 
data node에는 예전에 있던 데이터가 다 남아있으니 .. 이것들도 다 -rf 로 지우고 다시 mkdir을 한 후에 다시 chown 으로 퍼미션 설정해주면 됩니다.
이거 끝난 후에 `hdfs namenode -format` 다시 포맷하면 됩니다.

### [2.3] 하둡 실행/종료 및 기초 사용법 

* To start the hdfs-daemon, `start-dfs.sh`. To stop, `stop-dfs.sh`

* The address of WebUI is `http://sohnic:9870` 

* Make some basic directories:
```
$ hadoop fs -mkdir /data
$ hadoop fs -mkdir /checkpoints
$ hadoop fs -mkdir /temp
$ hadoop fs -mkdir /misc
```

#### 이제 daemon 실행하고, hadoop을 사용 하면 됩니다 !

[1] 하둡 시작/종료

기본적으로 아래처럼 start-dfs.sh, stop-dfs.sh 을 실행하면, 하둡을 시작/종료 할 수 있습니다.
To start the hdfs-daemon, start-dfs.sh. To stop, stop-dfs.sh

저는 이걸 alias로 만들어 놓고 씁니다 (sohnic 컴퓨터의 관리자 계정의 alias 겠죠)
```
alias hadoopon='/usr/local/hadoop/sbin/start-dfs.sh`
alias hadoopoff='/usr/local/hadoop/sbin/stop-dfs.sh`
```

[2] 하둡 모니터링

[2.1]
하둡이 실행됐는지 안 됐는지 알 수 있는 가장 쉬운 방법은 jps를 실행해보는겁니다. (ps 랑 같은건데 java용입니다. 그러니깐 java ps 같은 개념이죠)
이걸 master node (name node)와 worker node (data node)에서 실행해보면,

```
shong@spark00:~/work$ jps
1905517 NameNode
1906343 Jps
```
```
shong@spark01:~$ jps
1292530 DataNode
1292729 Jps
```
이렇게 네임노드랑 데이터노드가 실행되고 있는게 보일겁니다. (spark00 대신 sohnic, spark01 대신 node1 이겠죠)

[2.2]
다음은 하둡의 웹UI를 실행하는겁니다.

이건 masternode:9870 포트를 default로 쓰기때문에, sohnic에 접속해서 브라우저를 열고 https://sohnic:9870 라고 주소를 입력하면, 볼 수 있습니다.. 만..
이렇게 사용을 잘 안하죠.. master는 그냥 실행해놓고, 우리는 랩탑으로 master에 접속을 할거니깐요.

우선, 위에 sohnic에 접속해서 브라우저로 보는걸로 체크 한번 해보시고, 저게 실행이 된다고 가정하면, (서버 사이드에서는 설정 완료)
ssh의 port forwarding을 사용해서, 저의 랩탑(클라이언트)에 있는 브라우저로 볼 수 있습니다. (이건 주피터 노트북 설정도 거의 비슷하기 때문에, 이 설정도 하셔야합니다.)

우선 mylabtop 컴퓨터에 다음과 같은 alias를 만들어 주세요
```
alias xporthadoop='ssh -N -L 9870:localhost:9870 shong@210.219.33.32 -p 7774'
```
xporthadoop이나 shong@210.219.33.32 -p 7774 이 부분은 SNU Cluster와 본인의 랩탑 설정에 맞게 바꾸시면 되고, 중요한건 ssh -N -L 부분입니다. 서버의 9870포트를 localhost:9870 포트로 포워딩 하라고 하는 명령입니다.

이걸 실행해서 포트를 포워딩 하고, 랩탑에 있는 브라우저를 열어서, localhost:9870 라는 주소로 접속을하면, sohnic:9870 의 하둡WebUI가 뜰겁니다.

[3] 끝으로, 사용방법은
```
$ hadoop fs -mkdir /data
$ hadoop fs -mkdir /checkpoints
$ hadoop fs -mkdir /temp
$ hadoop fs -mkdir /misc
```

이런식으로 hadoop fs -ls hadoop fs -put 등등을 쓰시면 됩니다. hadoop fs 명령을 너무 자주 쓰다보니 저는 alias hfs='hadoop fs'  이거 만들어서 hfs 로 줄여서 씁니다.

그리고 hadoop 관련 메뉴얼은 hadoop cheat sheet 이라고 구글링 하시면 1페이지 짜리 메뉴얼 많이 나올겁니다. 

## [3] Scala, Spark, Yarn은 SPHEREx 문서 참조 