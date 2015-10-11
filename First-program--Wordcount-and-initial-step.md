### 1. Install Java JDK 
```bash
sudo apt-get install default-jdk
```
### 2. Set Java Path & Hadoop Path
~/.profile add the following:
```bash
export JAVA_HOME=/usr/lib/jvm/default-java
export PATH=${JAVA_HOME}/bin:${PATH}
export HADOOP_CLASSPATH=${JAVA_HOME}/lib/tools.jar
```

### 3. Run the following command:
```bash
$ bin/hadoop com.sun.tools.javac.Main WordCount.java
$ jar cf wc.jar WordCount*.class
```
### 4. 
![](https://github.com/annachen368/Hadoop/wiki)
![](https://github.com/annachen368/Hadoop/wiki)