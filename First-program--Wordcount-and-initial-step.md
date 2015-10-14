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

(Pseudo-Distributed Mode)<br>
http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html#Pseudo-Distributed_Operation<br>
1. Format the filesystem: <br>
  `$ bin/hdfs namenode -format` <br>
2. Start NameNode daemon and DataNode daemon:<br>
  `$ sbin/start-dfs.sh`<br>

The hadoop daemon log output is written to the $HADOOP_LOG_DIR directory (defaults to$HADOOP_HOME/logs).<br>
3. Browse the web interface for the NameNode; by default it is available at:<br>

> NameNode - http://localhost:50070/<br>

### 3. Run the following command:
```bash
$ bin/hadoop com.sun.tools.javac.Main WordCount.java
$ jar cf wc.jar WordCount*.class
``` 

### 4.
```bash
anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -mkdir /user/
anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -mkdir /user/anna/
anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -mkdir /user/anna/input/

# put the local file into the hdfs input folder
anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -put file01 input/
anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -put file02 input/

# run the wordcount program
anna@ubuntu:~/hadoop-2.7.1$ bin/hadoop jar wc.jar WordCount /user/anna/input /user/anna/output

anna@ubuntu:~/hadoop-2.7.1$ bin/hdfs dfs -cat /user/anna/output/part-r-00000
Bye	1
Goodbye	1
Hadoop	2
World	2
```

More detail: http://hadoop.apache.org/docs/current/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html