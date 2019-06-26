Name: Maseerah Muradabadi
Class ID:20

Lesson 6-Solr and Lucene

**Part 1: Execute any 5 queries on Films Dataset**

[Films dataset](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv)

Step 1: We create logs_conf, generate instancedir and create a collection in solrctl through the terminal

Step 2: Open the 'Solr' tab on cloudera and check if the logNew2 collection was created, go to 'Query' tab and simply execute the already filled in command

Step 3: Next, generate /tmp/films and edit the schema.xml with the required fields according to your films dataset needed that were not predefined by the schema.xml file

Step 4:Create instancedir and collection from the terminal

Step 5: Open Solr and copy paste the films data set under the option'csv' under Document Type in Document and Submit Document. Once Success message received open 'Query' tab and write queries on this dataset

Query 1: Select all records

 ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Films%20data%20-%20Query%201-%20select%20all%20entries.PNG)

Query 2: Display the records that only have the films directed by 'Selvaraghavan'

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Films%20data%20-%20Query%202%20-%20films%20Directed%20by%20selvaraghavan.PNG)

Query 3: Give all the details for the film '12B'

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Films%20data%20-Query%203%20-%20info%20on%20film%20'12B'.PNG)

Query 4: Select and display the films whose genre is 'Thriller'

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Films%20data-Query%204-%20films%20with%20the%20genre%20thriller.PNG)

Query 5: Show films whose genre is 'Drama' and whose id is '/en/hans_oc_hennes'

 ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Films%20data-Query%205%20-%20films%20with%20genre%20and%20id%20selected.PNG)

**Part 2:  Execute any 5 queries on Books data set**

[Books Data](https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv)

Query 1: Select all records in the data set

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Books%20data.%20query%201.PNG)

Query 2: Display books that are in stock

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Book%20data%20-Query%202%20-Select%20books%20in%20Stock.PNG)

Query 3: Showcase books whose author name is George

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Book%20data-query%203-Select%20books%20with%20author%20George.PNG)

Query 4: Show records where author is 'George' and the books are not in stock

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Books%20data%20-%20Query%204-%20author%20and%20instock.PNG)

Query 5: Display the books whose name include the word 'of' in them

![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP6/Select%20all%20where%20name%20includes%20'of'.PNG)

**Configurations:**
schema.xml needs to be edited specifying the column fields from your data set films as these fields were not already predefined in this file

**Limitations:**
If the fields of schema.xml are not properly defined it will throw errors in solr execution

**References:**
[Solr tutorial](http://www.solrtutorial.com/schema - xml.html)
