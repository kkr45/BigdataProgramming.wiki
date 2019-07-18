Why Spark Streaming?
* It is used to make use of real time data to do the analysis.The spark streaming is an open source API.
* So, users can make use of the powerful api to process data streaming from various platform.
* Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards. In fact, you can apply Spark’s machine learning and graph processing algorithms on data streams.
* Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data. DStreams can be created either from input data streams from sources such as Kafka, Flume, and Kinesis, or by applying high-level operations on other DStreams. Internally, a DStream is represented as a sequence of RDDs.
* Dstream is a high level abstraction which can be used to implement the the batches for a given stream and provides us the flexibility to work with.

### Spark Streaming using Log File Generator:
* Code snippet for logfile generator:
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/Filepython.png)
*  Log file output:
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/log%20files%20output.png)
* So we have generated a stream of log files using the python script by looping through the directory.
* Then we have use a streaming code which takes the stream of data contained in the log file(data in the log file is generated from text file mentioned in the code).
* It then computes the word count for the text in a given directory.
### Task two is about computing wordcount using a rcp socket created
* Code snippet for basic word count problem is similar as in case for word count in log file generator.
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/WCstreaming.png)
* We have created a web service using nc -lk port-number.
* Then we start typing directly in nc localhost port number.
* This stream service is taken from the specified port in the word count code and then the wordcount is performed on the data recieved similar to log-worcount.
* Output of wordcount:
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/WordCountOutPut.png)
## Bonus CharFreq:
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/Character-freq.png)
## CharFreq Output:
![](https://github.com/kkr45/BigdataProgramming/blob/master/SparkIcp4/charfreq-output.png)
### Conclusion:
* Spark streaming is a great tool for streaming the data and the good thin is its completely open-source.
* It supports many streaming sources like flume,kafka,twitter and many more.
* Finally doing the various task assigned we have acquired hands on experience on using the streaming services and motivated to explore further.


 