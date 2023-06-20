# Processing

##Introduction  to EMR

**Amazon Elastic MapReduce (EMR) **is a web service that provides a managed framework to run data processing frameworks such as Apache Hadoop, Apache Spark, and Presto in an easy, cost-effective, and secure manner.

It Manage Hadoop framework on top of EMR.
EMR Notebook for development of spark and other application 

## EMR Cluster
* Master Node
* Code Node ( Like data node)
* Task Node ( Like task tracker, no data available ,only processing)

Transient vs Long running cluster 

Transient : Close after processing 
Long running cluster  : run all time 



## EMR Promise 
1. It charges by hour and EC2 will be additional charges
2. Provide new node if code node failed
3.Can add or remove task node on the fly, it help to increase  processing capacity and not HDFS storage capacity 


