### Advanced Programming in spark!
### Previously we have tried to use some of transformations and actions using spark now we tried to implement  advanced algorithms using spark.
## First we have tried to implement merge sort algorithm using spark.
* We have first written the algorithm in python and then we have tried to use the distribution power of spark to implement the algorithm faster rate.
* Code snippet :
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/MERGESORTPY.png)
* The above algorithm is a basic merge sort algorithm which computes merge sort on a given list.
* Now let us use the spark functionality to get to the algorithm from spark context using map transformation
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/MERGESPARK.png)
* When the above list of numbers is sent to merge algorithm code in python the merge sorting is implemented on those numbers.
* Output:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/MERGEOUTPUT.png)
## As a part of second we had to implement bfs algorithm using spark which was done in a similar fashion but we pass adjacency matrix as an argument!
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/Bfs.png)
* So the given adjacency matrix goes into bfs using map function and now the algorithm is implemented using distributed properties of spark and finally the bfs traversed path is the expected output.
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/bfs-output.png)
### As a part of bonus we have implemented DFS algorithm in a similar fashion:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/DFSCODE.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Spark-ICP2/DFS-OUTPUT.png)
### Conclusion : 
* we have implemented various advanced algorithms using spark.
* Learning out come was, how could we actually use the spark functionalities to implement advanced algorithm which might be a primitive task in basic programming. 



