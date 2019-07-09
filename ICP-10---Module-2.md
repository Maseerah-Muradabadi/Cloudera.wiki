**Name: Maseerah Muradabadi**
**Class ID: 20**

**Module 2- Lesson 3 Spark Sql and Data Frames**

**Introduction:**
In this ICP we have imported a file and carried out many queries on this imported .csv file and the queries are similar to SQL but are running on large data set. We also learned how to create a new data frames in spark

**Installations:**
1. IntelliJ
2. Use Scala pluggin on IntelliJ

**Data set:**
[survey.csv](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/survey.csv)

**Question 1:**

1.Import the dataset and create data framesdirectly on import. 

2.Save data to file.

3.Check for Duplicate records in the dataset.

4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 

5.Use Groupby Query based on treatment.

**Solution:** Lets take each query step-wise

**Query 1 and 2:Import the dataset and create data frames directly on import and 2.Save data to file.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.1%20Import%20Read%20show%20data.PNG)

**Output for the imported dataset:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.1%20output.PNG)

**Query 3: Check for Duplicate records in the dataset.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.3%20distinct%20code.PNG)

**Output for all distinct records:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.3%20distinct%20values.PNG)

**Query 4: Apply Union operation on the dataset and order the output by CountryName alphabetically.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.4%20union%20operation.PNG)

**Output after using union:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.4%20union%20operation.PNG)

**Query 5: Use Groupby Query based on treatment.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.5%20groupBy(treatmet).PNG)

**Output for groupBy:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/1.5%20output.PNG)

**Question 2:** 

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

2.Write a query to fetch 13th Row in the dataset. 

**Solution:** 

**Query 1: creating 2 join(), inner and right outer joins:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.1%20join().PNG)

**Output for inner join():**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.1%20inner%20join.PNG)

**Output for right Outer join():**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.1%20right%20outer%20join.PNG)

**Query 2: Using 2 aggregate functions, avg() and count():**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.2%20agg%20fn%201.PNG)

**Output for avg():**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.22%20output%201.PNG)

**Output for count():**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.1%20right%20outer%20join.PNG)

**Query 3: fetch 13th Row in the dataset.**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.3%20row%2013.PNG)

**Output showing all records in the row 13:**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP%2010/2.3%20output.PNG)

**Limitations:**
There were no limitations found in this ICP

The entire source code can be found [here](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Source/ICP10%20src%20code.txt)

**References:**

1. https://spark.apache.org/docs/latest/sql-programming-guide.html
2. https://spark.apache.org/docs/2.2.0/sql-programming-guide.html
3. https://www.tutorialspoint.com/spark_sql/spark_sql_dataframes.htm
4. https://spark.apache.org/docs/1.6.3/api/java/org/apache/spark/sql/DataFrame.html