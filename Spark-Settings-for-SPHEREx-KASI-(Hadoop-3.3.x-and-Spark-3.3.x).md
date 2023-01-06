## 0. Prerequisites for Ubuntu 20.04 LTS

### 0.1. Version Compatibility

```
Ubuntu 20.04 LTS
Java 11
Hadoop 3.3.4
Spark 3.3.1
```

For Spark 3.3.x, the compatible requirements are :
>Spark runs on Java 8, Python 3.7+ (not 3.9 for some pyarrow issues). Note that, Spark is pre-built with Scala 2.13 except version ??, which is pre-built with Scala ???.


### 0.2. Some Basic Packages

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