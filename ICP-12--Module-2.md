**Name: Maseerah Muradabadi   Class ID:20**

**Module 2: Lesson 5-Graph Frames**

**Introduction:**

In this ICP we have learned how to create a graph with vertices and edges from a dataframe in spark. We have also learned how to use the motif to find the path between a source and a destination.

**Installations:**
1. IntelliJ
2. Scala Pluggin
3. Graph frame jar file to be installed and saved in spark/jar directory and added to external libraries in project structure in IntelliJ

The entire code for this ICP can be found [here](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Source/src%20icp12.txt)

The dataset used can be found here [trip_data](https://github.com/Maseerah-Muradabadi/Cloudera/tree/master/Documentation/ICP12/Datasets)

**PART 1:**

1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/1.%20Import%20data.PNG)

2.Concatenate chunks into list & convert to DataFrame
Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/2.%20concat%20code.PNG)

Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/2.%20concatenate.PNG)

3.Remove duplicates
Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/3.%20remove%20duplicated.PNG)

4.Name Columns
Code: 
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/4.%20name%20columns%20code.PNG)

Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/4.%20Name%20Columns.PNG)

5.Output DataFrame
Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/5.%20df%20show%20code.PNG)

Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/5.%20output%20dataframe.PNG)

6.Create vertices
Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/6.%20create%20vertices%20and%20edges.PNG)

7.Show some vertices
Code:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/7.%20and%208%20show%20vertices%20and%20edges%20code.PNG)

Output:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/7.%20vertex%20show.PNG)

8.Show some edges

Output:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/8.%20Edges%20show.PNG)

9.Vertex in-Degree
Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/9%20and%2010%20code%20in%20and%20out%20degree.PNG)

Output:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/9.%20Vertex%20InDegree.PNG)

10.Vertex out-Degree

Output:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/10.%20Vertex%20Out-Degree.PNG)

11.Apply the motif findings.

Code:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/11%20motif%20code.PNG)

Output:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP12/11.%20Motif%20finding.PNG)

**Limitations:**
If there is no path between say 'a' and 'b' then intermediate vertices that are linked with each other in the path from a to b will be listed in the table 

**References:**

1.] https://graphframes.github.io/user-guide.html

2.] https://databricks.com/blog/2016/03/03/introducing-graphframes.html

