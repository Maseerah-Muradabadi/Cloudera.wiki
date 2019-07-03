Name: Maseerah Muradabadi ID:20 
Spark ICP 8 Module 2

Link to Video for ICP 8 Module 2 Lesson 1 
[Secondaru Sorting](https://www.loom.com/share/1fb4276c58374d8aa62dcce1675191f5)

**Introduction:**

In this class we study about new codes that do the same map and reduce function but in scala on IntelliJ. We have learned transformations and actions in distributed systems and also implemented 2 of each on WordCount program in scala. Also we have learned secondary sorting in scala.

**Installations:**
1. Spark 2.11.8
2. Winutils
3. IntelliJ Community Version

**Configurations:**
1. change the path of win utils saved in bin folder on the system.properties command in Scala
2. Edit configuration for Main class in IntelliJ

**Question 1: Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.** 

**Solutions:** 2 transformations: groupByKey() and sortByKey()
2 Actions: count() and foreach()

**Code: **
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/main%20scala%20program.PNG)

**Output:**
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/foreach%20action%20and%20output.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/output%202%20for%20each.PNG)

**Question 2:** Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it. 

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/Sec%20Sort.PNG)

**Code:**
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/code%20sec%20sort%20part%201.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/sec%20sort%20code%20part%202.PNG)

**Output:**
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/output%20sec%20sort%201.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/sec%20sort%20output%202.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/output%20sec%20sort%203.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Icp%208/sec%20sort%204.PNG)

**Limitations:**

Difficulty in implementing parallelize() in transformation for input text file

**References:**
[ref](http://codingjunkie.net/spark-secondary-sort/)