# GraphX:
* As the description of graphx is provided in icp5. Let's discuss some of the task assigned in Icp6 directly.
* Task1:
* Importing the dataset:
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/tripdf-import.png)
* We have used trip dataset to perform graph operations on it.
* Task2:
* Triangle count:
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/triangle-count.png)
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/Triangle-count-output.png)
* Above operations specify how we form a graph frame.We have used unique start station names as id to the vertices.
* Triangle counting gained popularity in social network analysis, where it is used to detect communities and measure the cohesiveness of those communities.
* Task3:
* We can find shortest paths by specifying the landmarks.
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/Shortest-Path.png)
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/Distances-output.png)
* Task4:
* Finding page rank of each node in vertices
* Page rank is a a value assigned to a web page as a measure of its popularity or importance, used to determine the order in which search engine results are presented.
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/PageRank.png)
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/pagerankOutput.png)
* Task5:
* Saving Graphs to a file:
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/Savefile.png)
# Bonus1:
* Label Propagation algorithm:
* Label Propagation is a semi-supervised machine learning algorithm that assigns labels to previously unlabeled data points. At the start of the algorithm, a subset of the data points have labels (or classifications). These labels are propagated to the unlabeled points throughout the course of the algorithm
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/labelPropogation.png)
* We have to use iterations since it is a machine learning algorithm.
# Bonus2:
* BFS algorithm
* The well known bfs algorithm is implemented by calling in built function in graphx.
* ![](https://github.com/kkr45/BigdataProgramming/blob/master/SPARK-ICP6/bfout.png)
### Conclusion:
* We have learnt some concepts which where not touched on introductionary module.
* We could find labels for data using graphx.
## References:
1. https://neo4j.com/docs/graph-algorithms/current/algorithms/triangle-counting-clustering-coefficient/
2. https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-python.html
3. https://spark.apache.org/docs/latest/graphx-programming-guide.html 