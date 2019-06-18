Name: Maseerah Muradabadi
Class ID: 20

Lesson 5: Transfer through Sqoop

**Part 1: **

**1.Create table in MySQL and Import into HDFS through Sqoop**

Step 1: In this exercise we first start mysql from the cloudera terminal to start creating tables in mysql

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1%20start%20mysql.PNG)

Step 2: Show databases and create database and also insert values in these tables in mysql

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.0%20create%20table%20in%20MySql.PNG)

Step 3: Next, import this table into hadoop

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.0.2%20import%20command.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.0.3%20import%20success.PNG)

Step 4: Run hadoop queries to check if the files were imported successfully

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.0.4%20hadoop%20queries.PNG)

 We have successfully imported table from MySql into Hadoop

**2.Export table from HDFS to MySQL**

Step 1: Use export command to export from Hadoop to MySql

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.2.1%20export%20command.PNG)

Step 2: display the table contents in MySql to check this export

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/1.2.2%20exported%20table%20in%20mysql.PNG)

**Part 2:**

**1) Create Hive Tables Using HQL**

Step 1: Create table in Hive and load into table

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/2.2%20Create%20table%20in%20hive%20and%20load%20it.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/2.1%20Show%20tables%20and%20contents.PNG)

Step 2: Create a mysql target table
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/2.3%20create%20table%20in%20mysql.PNG)


**2) Export Table to MySQL through sqoop**

Step 1: export data into Mysql

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/2.4%20export%20to%20mysql.PNG)

Data from Hive after being transferred to MySql

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/2.5%20exported%20empnew.PNG)

**Part 3**
**Choose 1/5 data sets given**

[Complex Datasets](https://github.com/Maseerah-Muradabadi/Cloudera/tree/master/Documentation/ICP5/data)

**1.Create Hive Table and export to MySQL** 

For this I have created a table in hive called as shake and loaded the shakespeare input file into the table shake. Next I have created a target mysql table named as shak and then exported the shake hive table into shak mysql table

Step 1: create a table in hive and load the given data file into the table

Step 2: Create a target mysql table with the same structure

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/3.0.PNG)

Step 3: Check if the hive file resides in your hive warehouse and use the export command to export this hive table to mysql table

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/3.1.PNG)

Step 4: Display the mysql table to verify the transfer
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP5/3.2.PNG)



**Congigurations**

Sqoop, java and mysql were already present in cloudera

**Limitations:**

Due to improper installation of cloudera the browser was not opening, therefore for the complex data file the creation needed to be done by terminal as it was not possible to download and load the tables into cloudera

**References:**

https://www.tutorialspoint.com/hive/hive_create_table.htm







