## *Lesson 2: Hadoop Distributed File System, MapReduce, and BigData Applications*

In this lesson, we are going to discuss Hadoop MapReduce and Hadoop Distributed File System (HDFS) problem statement: 1. Counting the frequency of words in the given input with MapReduce algorithm: Using the wordcount doing the odd and even count.

Steps to follow:
1. You can use your own IDE. Here I used Eclipse Luna which is already there in Cloudera Hadoop distribution.
2. Open Eclipse--> Click on New--> Java Project--> Name the project--> click finish. Here I'm creating a project by name BigDataProgramming, under that I'm creating a subdirectory by name ICP2, under that I'm creating 3 java programs by name WordCount.java, NumberCount.java, and CharFreq.java. Then we need to import the required packages.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_FolderStructure.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_WordCount.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_NumberCount.PNG)

3. Then we need to export the jar file using export from Eclipse to local and we need to copy the required text input files to HDFS

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_Export.PNG)

4. After execution of map and reduce jobs, output file is created in the relevant directory in HDFS.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HDFSOutput.PNG)

5. Visualizing files using HUE in browser
WordCount Output:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUEWordCountOutput.PNG)
NumberCountOutput:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUENumberCountOutput.PNG)
Character Frequency Output:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUEOutput.PNG)
