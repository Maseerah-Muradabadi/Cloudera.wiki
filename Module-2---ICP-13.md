**Name: Maseerah Muradabadi**
**Class ID: 20**

**Module 2: Lesson 6 - GraphFrames and GraphX algorithm**

**Introduction:**

In this ICP we have learned how the graph is created out of the dataframe. We implement triangle of vertices and get the count of triangle graphs where start and end vertex is same but there are other vertices that maybe visited to reach the start vertex. We have also learned how to get the shortest path between any two vertices. Next we have implemented PageRank on these vertices.

The entire code for this ICP is [here](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Source/src%20icp13.txt) 

**Installations:**

1. IntelliJ
2. Scala Pluggin
3. Graph frame jar file


**1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.**

**Solution:** To create the graph we have performed a union operation on all the starting vertices with all the ending vertices along with the edges, that are created with the start and end terminal as source and destination

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/1%20create%20vertices.PNG)


**2.Triangle Count**

**Solution:**  The triangle is a three-node small graph, where every two nodes are connected. It counts the triangles passing through each vertex using a straightforward algorithm:

Compute the set of neighbors for each vertex;
For each edge compute the intersection of the sets and send the count to both vertices;
Compute the sum at each vertex and divide by two since each triangle is counted twice.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/2%20triangle%20count.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/trianglecount.png)


**3.Find Shortest Paths w.r.t. Landmarks**

**Solution:** The fewest number of edges required to travel between two specific vertices.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/3%20shortest%20path%20new.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/Shotest%20path.PNG)


**4.Apply Page Rank algorithm on the dataset.**

**Solution:**

The PageRank algorithm outputs a probability distribution used to represent the likelihood that a person randomly clicking on links will arrive at any particular page. PageRank can be calculated for collections of documents of any size. It is assumed in several research papers that the distribution is evenly divided among all documents in the collection at the beginning of the computational process. The PageRank computations require several passes, called “iterations”, through the collection to adjust approximate PageRank values to more closely reflect the theoretical true value.

PageRank is initialized to the same value for all pages. In the original form of PageRank, the sum of PageRank over all pages was the total number of pages on the web at that time, so each page in this example would have an initial value of 1. However, later versions of PageRank, and the remainder of this section, assume a probability distribution between 0 and 1

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/4%20page%20rank.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/pagerank.png)


**5.Save graphs generated to a file.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/5%20save%20graphs%20to%20file.PNG)

**Bonus Question 1: BFS**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/6%20BFS.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/screenshots%20ICP%2013/bfsoutput.png)

**Limitations:**

The execution takes longer time to run so we can limit the running of 5000x vertices to 500 by passing ".limit(500)" after the path we import the file from

**References:**

1. https://stackoverflow.com/questions/37146816/spark-scala-graphx-shortest-path-between-two-vertices

2. https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-python.html

3. http://note.yuhc.me/2015/03/graphx-triangle-count-label-propagation/