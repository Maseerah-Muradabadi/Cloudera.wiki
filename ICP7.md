**Name:Maseerah Muradabadi**
**Class ID: 20**

**Lesson 7: Cassandra**

Write a document and include your CQL screen shots for the commands below. Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice. You have the flexibility to change data according to your requirements. 

Data set: https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/employee_entries.csv
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Employee%20Data%20set.PNG)

Step1: Create a table in cassandra and load the .csv file in it and display the contents of the table created;
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/1.PNG)

**1.List the empno,ename,jobtitle,and hiredate of employee from the employee table.**

Query 1: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/query%201.PNG)

**2.List the name,salary of the employees who are clerks.**

Query 2: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Query%202.PNG)


**3.List the name,job,salary of every employee joined on ‘december 17,1980’,**

Query 3: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Query%203.PNG)


**4.List name and annual salary of all the employees.**

Query 4
: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Query%204.PNG)

**5.List the department name & deptno for departments having deptno.>=20**

Query 5: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Query%205.PNG)

**6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.**

Query 6:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP7/Query%206.PNG)

**Configurations:**

Downloading Datastax community edition and cassandra 3.11.4 to install cassandra from command shell

**Limitations:**

Figuring out right Installation steps took a lot of time

**References:**

https://downloads.datastax.com/#ddac 