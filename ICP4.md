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
**IE: Triplet ExtractionPerform triplet extraction on input sentences**<br/><br/>
_**Source**_<br/><br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-38-18.png)
<br/><br/>
_**Results**_<br/>
<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-44-40.png)<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP4/Screenshot%20from%202020-02-16%2020-44-55.png)
<br/><br/>

## Limitations<br/>
1. No File Management System - There is no file management system in Apache Spark, need to be integrated with other platforms. So, it depends upon other platforms like Hadoop or any other cloud-based platform for file management system. This is one of the major Apache Spark limitations.
2. No Real-Time Data Processing - Spark doesn’t support real-time data stream processing fully. In Spark streaming, the live data stream is partitioned into batches, known as Spark RDDs (Resilient Distributed Database). 

## References<br/>
1. https://www.whizlabs.com/blog/apache-spark-limitations/
2. https://blog.knoldus.com/spark-actions-and-transformations/
3. https://spark.apache.org/docs/latest/
