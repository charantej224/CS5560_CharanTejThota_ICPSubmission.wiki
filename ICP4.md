## Introduction
**_Spark_**<br/><br/>
Spark is a fast and general cluster computing system for Big Data. It provides high-level APIs in Scala, Java, Python, and R, and an optimized engine that supports general computation graphs for data analysis. It also supports a rich set of higher-level tools including Spark SQL for SQL and DataFrames, MLlib for machine learning, GraphX for graph processing, and Spark Streaming for stream processing.
<br/><br/>
**_Transformations_**<br/><br/>
Transformations are such type of operations which are when applied on an RDD it returns a new transformed RDD, the point which is more crucial to note here is transformations on RDDs are evaluated lazily which means that even though we have got a new transformed RDD, that data that is distributed across the nodes is not yet touched, you could also chain multiple RDD’s transformation since after every transformation you would get a new transformed RDD
<br/><br/>
**_Actions_**<br/><br/>
Action are a methods to access the actual data available in an RDD, the result of an action can be taken into the programmatic flow for the resulting data set is large enough to fit in the memory else we also have methods to write it in to various format in the file system at hand, wherever an action is called all the transformation occurs and the data from various nodes is pulled after the transformations, we may only use actions while we deal with a small dataset almost never in production applications
<br/><br/>

## Challenges
**Apply Transformations and Actions on 3 types of processing**<br/><br/>
_**Logic**_<br/><br/>
**Transformation used**<br/>
1. filter <br/>
Spark RDD filter() function returns a new RDD, containing only the elements that meet a predicate. It is a narrow operation because it does not shuffle data from one partition to many partitions.
2. Distinct <br/>
It returns a new dataset that contains the distinct elements of the source dataset. It is helpful to remove duplicate data.
3. Groupby <br/>
When we use groupBy, the data is shuffled according to the key value K in another RDD. In this transformation, lots of unnecessary data get to transfer over the network.
**Actions used**<br/>
1. count<br/>
Action count() returns the number of elements in RDD.
2. show<br/>
Show action displays. 
3. collect<br/>
The action collect() is the common and simplest operation that returns our entire RDDs content to driver program. The application of collect() is unit testing where the entire RDD is expected to fit in memory
_**Source**_<br/><br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-38-18.png)
<br/><br/>
_**Results**_<br/>

![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-44-40.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-44-55.png)


## Limitations<br/>
1. No File Management System - There is no file management system in Apache Spark, need to be integrated with other platforms. So, it depends upon other platforms like Hadoop or any other cloud-based platform for file management system. This is one of the major Apache Spark limitations.
2. No Real-Time Data Processing - Spark doesn’t support real-time data stream processing fully. In Spark streaming, the live data stream is partitioned into batches, known as Spark RDDs (Resilient Distributed Database). 

## References<br/>
1. https://www.whizlabs.com/blog/apache-spark-limitations/
2. https://blog.knoldus.com/spark-actions-and-transformations/
3. https://spark.apache.org/docs/latest/
