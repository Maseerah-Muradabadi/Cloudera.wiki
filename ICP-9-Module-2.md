**Name: Maseerah Muradabadi        Class ID: 20**

**Module 2: Lesson 2: Merge Sort and Breadth First Search**

**Introduction:**

In this class we learned how to run .map() with our user defined class on apache spark cluster. We learned merge sort, breadth first search and depth first search 

**Editor:**
IntelliJ

**Plugin:**
Scala plugin on IntelliJ

**Question 1:Merge Sort Algorithm**

**Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/MS.PNG)

**Code:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/1.%20merge%20sort%20code.PNG)

**Output:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/1.2%20merge%20sort%20output.PNG)

**Question 2: Breadth First Search**

**Implement Breadth First Search in Graph using Map Reduce in Apache Spark**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/BFS.PNG)

**Code:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/2.%20BFS%20code.PNG)

**Output:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/2.2%20BFS%20output.PNG)

**Bonus Question: Implement Depth first search with the same graph as BFS**

**Code:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/3.%20Depth%20first%20search%20code.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/3.2%20depth%20first%20search%20code%202.PNG)

**Output:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%209/3.3%20DFS%20output.PNG)

**Limitations:**

Once we analyze the code and use Spark context to run the same, we can get faster results if more than one cluster is involved

**Reference:**

spark-project.org/documentation