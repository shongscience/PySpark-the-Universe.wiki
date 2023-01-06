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