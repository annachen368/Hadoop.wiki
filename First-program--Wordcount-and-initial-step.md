1. Install Java JDK 
`sudo apt-get install default-jdk`

2. Set Java Path & Hadoop Path
~/.profile add the following:

    `export JAVA_HOME=/usr/lib/jvm/default-java`
    `export PATH=${JAVA_HOME}/bin:${PATH}`
    `export HADOOP_CLASSPATH=${JAVA_HOME}/lib/tools.jar`

3. Run the following command:
`$ bin/hadoop com.sun.tools.javac.Main WordCount.java`
`$ jar cf wc.jar WordCount*.class`

4.
