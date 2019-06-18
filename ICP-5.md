# Sqoop a tool to import and export from and to hdfs to and from mysql respectively.
## Sqoop is a big-data-tool used to connect hadoop with mysql using transfer of data so that we can use the power of big-data on sqoop.
### Sqoop brings the advantages of mysql and scalability of hadoop ecosystem.
## Step1:Initialize mysql service and list the existing database.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_Mysql.PNG)
## Step2:Now we are using the database and creating a table and inserting values into it.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_Mysql1.PNG) 
## Step3:Connecting to mysql service and importing table to target-dir in hadoop.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_SqoopImport1PNG.PNG)
### since we have explicitly used one mapper and data is few buckets there only one mapreduce job and one split.
*  Now import all tables command is run on the default database present in cloudera which is retail_db.
* One map reduce job is done on each table to transfer all tables to hadoop.
* This is very handy when we want to migrate entire database to hdfs.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_SqoopImport-all-tables.PNG)
## Step4:Now we have use hive import command to transfer a table to hive warehouse directly.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_HiveImport.PNG)
### we can go into the the hive warehouse directory to confirm.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_HiveImportOutput.PNG)

## Now import has been done by performing query on data in sql prior to import using --query command
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/ICP5_HiveImportQuery.PNG)
## Performing statistics query on table
* In hive there are some special queries that can be performed on data (analyze table <tablename> compute statistics is one.
* This query gives different information like
1. Number of hdfs reads and writes.
2.Number of rows,total size and raw data size.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/stastics.png)
## Finding word count using nested select query.
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/word-count-command.png)
## This query performs wordcount on given field and give count for each value
### output of the query is as follows:
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/word-count.png)
## We can also find specific patterns using like key word.The output of the query is:
![](https://github.com/kkr45/BigdataProgramming/blob/master/ICP5/pattern.png)

# Conclusion:
* Based on the tasks performed we could understand the queries about statistics, wordcount and pattern identification which was not known in prior.
* Advantages of sqoop in bigdata eco system could be understood from its functionality with mysql and hdfs.
* Overall it was a good learning experience.
