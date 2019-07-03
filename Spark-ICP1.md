# Getting started with Spark
## What is Spark?
### Apache Spark is a fast analytics framework for big data and machine learning.It has vast variety of applications in AI too.
## Transformations and Actions:
### Transformation?:
* Transformations are operations on RDDs that return a new RDD.
Examples:
1. filter()
2.map()
3.reduce()
and many more....
### Action?:
* At somepoint, we’ll want to actually do something with our dataset those are actions
Examples:
1.take()
2.top()
3.collect()
* We have performed word count using spark as task1:
* Our input is
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP1/word-input.png)
* Code snippet:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP1/spark-word.png)
Explanation:
* First we are reading data from the file and then we are splitting by comma to split the input to words and flatmapping the split to make dataframe easy to work with by reducing tuples.
* Then we are emitting work,1 as key using map() transformation.
* Reduce by key is used to aggregate the values based on key.
* Then we are printing the word count in the output.
### Second task is to perform secondary sorting on time series data
* Our input is:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP1/task2input.png)
* Code snippet:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP1/Screen%20Shot%202019-07-03%20at%204.46.04%20AM.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP1/Screen%20Shot%202019-07-03%20at%204.46.38%20AM.png)
* First we are splitting the input by lines and then we are flatmapping-to remove tuple formatting and saving as tokens.
* Then we are splitting the tokens by comma to format our data.
* Now we are emitting year-month as key and value as given value.
* We are partitioning based on key by passing user-defined hash function hashp.
* We are grouping the results based on key.
* We can get values by iterating on them
* Finally we have the desired output where we have sorted output.
### Conclusion:
* We have used the basic available transformations and actions on the give task to achieve the desired output.
* We could experience how fast the framework runs.
* Finally we have acquired some learning on spark basics.

 


