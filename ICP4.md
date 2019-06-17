Name: Maseerah Muradabadi
Class ID: 20

ICP4: Based on Hive Commands

Exercise 1: Petrol Data
Dataset: [Petrol data](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/petrol.txt)

1.1)In real life what is the total amount  of petrol in volume  sold by every distributor?
Input: Select distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/1.1.PNG)

1.2)Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
Input:Select distributed_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/1.2.PNG)

1.3)Find real life 10 distributor name who sold petrol in the least amount.
Input:Select distributed_id,vol_OUT FROM petrol ORDER BY vol_OUT limit 10;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/1.3.PNG)

1.4)List all distributors who have this difference, along with the year and the difference which they have in that year.
Input:Select distributer_name,year (vol_IN-vol_OUT)>500 FROM petrol ORDER BY distributer_name,year;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/1.4.PNG)

Exercise 2: Olympic Data
Dataset: [Olympic data](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/olympic_data.csv)

2.1)Using the dataset list the total number of medals won by each country in swimming.
Input:Select country,SUM(total) FROM olympic WHERE sport="Swimming" ORDER BY country;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.1.PNG)

2.2)Display real life number of medals India won year wise.
Input:select year,SUM(total) from olympicwhere country = “India” GROUP BY year
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.2.PNG)

2.3)Find the total number of medals each country won display the name along with total medals.
Input:select country,SUM(total) from olympicGROUP BY country;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.3.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.31.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.32.PNG)

2.4)Find the real life number of gold medals each country won.
Input:select country,SUM(gold) from olympicGROUP BY country;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.4.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.41.PNG)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.42.PNG)

2.5)Which country got medals for Shooting, year wise classification?
Input:select year,country,SUM(total) from olympic where sport="Shooting" GROUP BY year,country;
Output:
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP4/2.5.PNG)
