**Name : Maseerah Muradabadi**
**Class ID: 20**
**Lab 3 : Matrix multiplication**

**Query 1: Create a Map-Reduce Program to perform the task of matrix multiplication.**

In this ICP I have learned how to use two matrices M and N of different rows X columns formats to multiply each other and give an aggregated output.

Input: Matrix M with format i x j, and Matrix N with format j x k 

Output: Matrix P with format i x k

**Map Function:**

Mapper class splits the input file into set of intermediate key and value pairs, in this example we can see that the mapper class produces the (i,k)(M,j,mij) and (i,k)(N,j,njk) for every position of the Matrix P = i x k in this case, like for the position m11,m12,m21,m22 and so on. Secondly, it combines the output from M and N using keys which have the same position in a matrix. Like every term in m11 is multiplied with n11 and so on

There are a few stages of Map()

1. Firstly lets take the matrix M and produce (key,value) pairs as (i,k)(M,j,mij) for k=1,2,3..... up

2. Do the same for matrix N with (i,k)(N,j,njk) for k=1,2,3.... up

3. Return set of (key,value)pairs for each (i,k) should have a list of (M,j,mij) and (N,j,njk) for all values of j

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Map.java%20code.PNG)

**Reduce Function:**
The reduces has 3 phases-shuffle,sort and reduce. It will shuffle and sort parallely by grouping the (i,k)(M,j,mij)....(N,j,njk)......  values by using the same key and iterate the list of their values counted. Lastly in reduce phase it will simply aggregate the output from the shuffle into one single file

The steps of reducer() are:

1. For every (i,k) it will sort values beginning with M by j in list M and do the same for list N

2. Multiply mij * nij

3. Return (i,k),SUM(mij*nij)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/reduce.java%20code.PNG)

**Main Program:**

- We define the package here along with all the required dependencies we need for running the program

- In the main class MatrixMultiply we define function arguments and the input and output directory that the project structure will require 

- Next we set the configurations formats for M and N matrices

- We then create a new job and jar for this program

- We call the Mapper class and Reducer class along with setting the input and output format class and execute code

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Main%20class%20matrix%20multiply.PNG)

**Running the program error free on IntelliJ:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Successful%20progran%20Run%20on%20IntelliJ.PNG)

**Input M and N matrices already added to the main program on IntelliJ:**

This is just an extra step to verify your code on this editor. [NOTE: I have also created two matrices from terminal to execute the same program]

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Matrix%20M.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Matrix%20N.PNG)

**Output from IntelliJ:**

For the above two matrices the output file part-m-00000 gets created with the following result:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Output%20file.PNG)

**Running the program on Cloudera Terminal by creating two input files:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/M%20and%20N%20from%20terminal.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Creating%20jar%20and%20running%20program%20on%20Terminal.PNG)

**Output from cloudera file system:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/File%20created%20in%20hadoop.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/Part-r-00000%20from%20cloudera%20browser.PNG)

The source code to this program is here:
[src](https://github.com/Maseerah-Muradabadi/Cloudera/tree/master/Source/ICP%203%20MatrixMultiply-master)

**Configurations:**

Editing configurations is a very important task of any java program on editor. Here is how I had to edit mine:

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP3/configuration%20for%20intellij.PNG)

**Limitations:**

There are no limitations I discovered on this code. I tried running the code by input created in the same project->module->input and also by creating them on the cloudera terminal and copying it to HDFS to run the code. Yet, careful approach is need to edit configurations and debugging the java code and also while declaring the jar file on the terminal to run code outside intelliJ.

**References:**

[1. ](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)
[2. ](https://stackoverflow.com/questions/1082580/how-to-build-jars-from-intellij-properly)