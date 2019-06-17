In this lab we learn how to use IntelliJ and SBT tool to perform Hadoop MapReduce

1.Counting the frequency of words in the given input with MapReduce algorithm
Input : https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP2/WordCount/src/com/wordcount/WordCount.java
Input: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP2/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_17_06_2019_01_36_07.png)
Output: ![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP2/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_17_06_2019_01_37_42.png)
![](https://github.com/Maseerah-Muradabadi/Cloudera/blob/master/Documentation/ICP2/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_17_06_2019_01_35_28.png)

Configurations:
Needed to change Main Class in Edit Configuration to MapReduce.WordCount. Also added dependencies to the module used

Limitations:
Gives error while compiling a javac compiler and while adding a jar file

References:
https://stackoverflow.com/questions/7485670/error-could-not-find-or-load-main-class
https://stackoverflow.com/questions/43307532/auto-errors-detection-in-intellij-idea/43319356#43319356