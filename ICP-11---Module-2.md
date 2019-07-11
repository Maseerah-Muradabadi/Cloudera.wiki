**Name: Maseerah Muradabadi**
**Class ID: 20**

**Module 2 - Lesson 4 - Spark Streaming**

**Introduction:**

Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. ... Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.

**Installations:**
1. IntelliJ
2. Scala Pluggin in Intellij
3. NetCat
 
**Steps to install NetCat:**
1. Download and extract files from this link https://joncraton.org/files/nc111nt.zip
2. Use 'nc; as password to unzip
3. Edit 'PATH' in environment variables and add the path to netcat folder
4. Open cmd prompt and type 'nc' to check if it is working.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/netcat.PNG)

**Question 1:**

**Spark Streaming using log file generator**

Step 1: Using the 'NetworkWordCount.scala'

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/NetworkWordCount.PNG)

Step 2: Coding the File to generate the 30 log files that take the input from the input file 'lorem.txt' by printing every new line in the log file. They create log files in batches 

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/Files.scala%201.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/Files.scala%202.PNG)

Step 3: We have a file lorem.txt that has some text 

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/lorem.PNG)

**Output:** We have given the path to the output directory where 30 logs should be created in the files.scala. When we open the output directory we can see the 30 log files created, each has print the new line in it 

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/output%201.PNG)

**Question 2: Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.**

Step 1: We need to create a new scala file that can do word count on the log files created above. We use the  on these. We are performing flatmap() and map() on this streaming data.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/logfilereader.scala%202.PNG)

**Output**: We can see output for wordcount in the terminal

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/output%202.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP11/output%202.2.PNG)

The entire source code can be found [here](https://github.com/Maseerah-Muradabadi/Cloudera/tree/master/Source/ICP11%20Src%20Code)

**Limitations:**

The counter for the files should be set after the time in seconds is set or else the code will enter an infinite loop during execution.

**References:**
1. https://stackoverflow.com/questions/33972319/how-to-read-a-file-line-by-line-and-close-it-afterwards-in-scala
2. https://alvinalexander.com/scala/how-to-generate-random-numbers-characters-sequences-in-scala
3. https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

