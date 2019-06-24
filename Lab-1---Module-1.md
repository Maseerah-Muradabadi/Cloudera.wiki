**Name: Maseerah Muradabadi**
**Class ID: 20**

**Introduction**

This assignment teaches us some practical problem which include the concept of MapReduce, Hive queries and Apache solr.


**Objective**

To learn and implement the problems provided in the assignment which improves our logical thinking and get familiar with the Big Data Programming Concepts.


**Features**

We have used the following features:


1. Eclipse
2. Cloudera Terminal
3. Apache solr


**Dataset used**

1. Zomato Dataset
2. SuperHero Dataset


**Questions**


**1. Hadoop MapReduce Algorithm**
Implement MapReduce algorithm for ﬁnding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2:

https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk


Write a report including your algorithm and result screenshots.

**Solution-1 Workflow diagram**
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Capture.PNG)

**Input**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Input.PNG)

**Map algorithm**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Map%20Algorithm.PNG)

**Reduce Algorithm**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Reduce%20Algorithm.PNG)

**Running the program**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Running%20the%20program.PNG)
**Output**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Output.PNG)


**2.Use Case: Counting and Summing**

There is a number of documents where each document is a set of terms. It is required to calculate a total number of occurrences of each term in all documents. Alternatively, it can be an arbitrary function of the terms. For instance, there is a log ﬁle where each record contains a response time and it is required to calculate an average response time.

For reference, use the image above and show your implementation through map-reduce diagram as shown in Lesson Plan 2: https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk


![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/counting%20and%20summing.PNG)

**Solution 2 Workflow**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Solution%202.PNG)

**Input File 1**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Input%20File%201.PNG)

**Input File 2**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Input%20File%202.PNG)

**Input File 3**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Input%20File%203.PNG)

**Mapper Algorithm**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Mapper%20algorithm.PNG)

**Reducer Algorithm**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Reducer%20algorithm%202.PNG)

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Reducer%20algorithm%202.PNG)

**Running the program**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Running%20the%20sec%20program.PNG)

**Output**

**Output File 1**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Output%20File%201.PNG)

**Output File 2**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Output%20File%202.PNG)

**Output File 3**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/1.MapReduce/Output%20File%203.PNG)

**Question 3**

**3.Consider one of the following use cases,** 

A.Zomato Restaurants Data https://www.kaggle.com/shrutimehta/zomato-restaurants-data

B.Super Heros Dataset https://www.kaggle.com/claudiodavi/superhero-set/data

C.Google Job Skills Dataset https://www.kaggle.com/niyamatalmass/google-job-skills/data

D.Seinfeld Chronicles Dataset https://www.kaggle.com/thec03u5/seinfeld-chronicles/dataHIVE 

**USECASE**

a.Create a Hive Table including Complex Data Types

b.Use built-in functions in your queriesc.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box

**Solution 3**

We have used the Zomato dataset

**Query 1: Display 6 records for has online booking with restaurant id and address**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%201%20-%20Display%206%20records%20for%20has%20online%20booking%20with%20restaurant%20id%20and%20address.PNG)

**Query 2: For country code '14' display restaurant id and restaurant name and order by restaurant id**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%202%20-%20for%20country%20code%2014%20display%20restaurant%20id%20and%20name%20n%20order%20by%20restaurant%20id.PNG)

**Query 3: For locality verbose 'Davenport' show country code**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%203-For%20Davenport%20show%20country%20code.PNG)

**Query 4: Show the Addresses for city Des moines**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%204-%20Addresses%20for%20city%20Des%20moines.PNG)

**Query 5: Display table info for country code '14'**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%205%20updated-%20Display%20table%20info%20for%20country%20code%2014.PNG)

**Query 6: For restaurant name'Shirley' Display all records**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%206%20-%20for%20restaurant%20Shirley%20Display%20all%20records.PNG)

**Query 7: Show 5 records for price range greater than 3**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%207%20-%20Show%205%20records%20for%20price%20range%20greater%20than%203.PNG)

**Query 8: Performing an outer join operation by creating a new table zom and joining with table zomato on restaurant id**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%208.1%20-%20New%20table.PNG)


![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%208.2%20-%20Join%20Operation%20output.PNG)

**Query 9: Display records where average cost for two is more than 25 and limit the output to 2 records**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%209%20-%20Display%20records%20where%20average%20cost%20for%202%20is%20more%20than%2025%20and%20limit%20the%20output%20to%202%20records.PNG)

**Query 10: Show restautant names in city 'Boise'**

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/2.%20Hive%20Query/Query%2010%20-%20Show%20restautant%20names%20in%20city%20Boise.PNG)

**SOLR USECASE**

a.Create a Solr Collection including our own Field Types
b.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use  your innovation to think out of box. Implement atleast 5 nested queries among the 10. 
c.Record the time execution for the queries.

We have used the dataset Super Heroes 

**Query 1**: returns name, Gender, Race and BMI (Body Mass Index) for each character. BMI is calculated as weight/height2 for metric. The 4th param of fl computes that function.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr1.png)

**Query 2**: returns name, Height and Weight for all Female characters filtered by 0<weight<200 (there are some negative heights and weights in the data). Could be thought of as making a Basketball team.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr2.png)

**Query 3**: returns name, Gender, Height, Weight and Alignment for all characters of unknown race. A list of species for research.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr3.png)

**Query 4**: return all fields for all characters whose Eye color is not blue, green or brown. Basically a list of all characters with abnormal Eye color.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr4.png)

**Query 5**: return all fields for all characters whose Publisher is not Marvel or DC, sorted by publisher and then sorted by name. So basically a list of characters from the small studios.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr5.png)

**Query 6**: return all fields for all characters whose name contains “man” (outer) from all characters whose Gender is Male (inner). So it’s a list of characters with uncreative names.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr6.png)

**Query 7**: - return name, Gender, Race, Height and Weight of all characters who are approximately my size (yes, I fall in those ranges). Weight is inner query and Height is outer.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr7.png)

**Query 8**: return all fields for all characters whose Race is Human (outer) and whose Weight is less than 0 (inner) in descending order by Height. So essentially a list of humans with unknown weight.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr8.png)

**Query 9**: return all fields for all characters whose publisher is Marvel (inner) and whose Alignment is bad (outer) sorted by Race descending and then sorted by name ascending.
Basically a list of all the Marvel bad guys.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr9.png)

**Query 10**: return all fields for all characters whose Publisher is DC (inner) and whose Hair color is Blond (outer) filtered by Height and Weight in the range of classical attractiveness. So it’s a list of the Blond DC heartthrobs.

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/Lab%201/3.%20Solr/Solr10.png)

**Limitation**

1.We were not able to run MapReduce on Intellij. There were a lot of errors. We shifted to the Eclipse and we perform the logic for the MapReduce Problems.
2.Eclipse conﬁguration also took some time to understand.


**Conclusion**

We have learnt some advanced concepts of Mapreduce, Hive and Apache Solr.


**References**

http://stevekrenzel.com/ﬁnding-friends-with-mapreduce

