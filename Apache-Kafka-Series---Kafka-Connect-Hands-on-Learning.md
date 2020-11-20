# Apache Kafka Series - Kafka Connect Hands-on Learning - Udemy - Stephan Maarek

**We are going to build a pipeline to ingest data from twitter in real time and sink them into elasticsearch and postgreSQL**

# Kafka Fundamentals Briefly

# Topics, Partitions and Offsets

Topics a particular stream of data - similar to tables in db.

Topics are split in partitions  0,1,2 (Each partition is ordered, 
each message within a partition gets an incremental id, called offset


Kafka topic  - partition 0  - messages - 0,1,2,3,4,5,9 1,1,1
						       0,1,2

	       partition 1 - message     0,1,2,3,4,5,6,7,8 -> writes

Find message -  topicname.partition0.1,0 


# Kafka Cluster has set of Broker

Brokers - What holds a Topic and Partition it is a broker
Kafka Cluster is composed of multiple brokers (servers)
cluster - multiple machine
broker - server (each broker identified by ID) - each broker contains certain topic partitions.

if u are connected to a broker it means u are connected to whole cluster.
You need to specify how many partition u need while creating topic

Netflix uses kafka to apply recommendations in real time while your watching TV Shows
Uber - gather user, taxi and trip data in real time to compute and forecast
demand, and compute surge pricing in real time



# Kafka Use Case

Messaging

Activity Tracking

Gather Metrics from many different location

Application Logs Gathering

Stream Processing (with Kafka Streams API or Spark for example)

De-Coupling of system dependencies

Integration with Spark, Flink, Storm,Hadoop and many other big data tech

***************************************************************************************************************************************************

# Kafka Connect

**We are going to learn**

Kafka Connect Architecture
Standalon, distributed mode
Source Connector Configuration
Sink Connectors Configuration
Kafka Connect UI
Kafka connect REST API


**course structure**

a. kafka connect concepts

b. setup and launch kafka connect cluster using docker compose

c. kafka connect source API - hands on

 get data from file into a kafka topic (filestreamsource connector)
 get data from twitter into kafka topic (twittersource connector)

d. kafka connect sink api - hands on

   store data from kafka into elastic search (elasticsearchsink connector)
   store data from kafka into postgresql (jdbcsinkconnector)


# 4 uses cases of Kafka Connect

Source  --> Kafka    Producer API             Kafka Connect Source
Kafka   --> Kafka    Consumer, Producer API   Kafka Streams 
Kafka   --> Sink     Consumer API             Kafka Connect Sink  
Kafka   --> App      Consumer API

* Simplify and improve getting data in and out of Kafka

# Kafka Connect

Kafka connect is set of connectors that support different source and sink types
It is fault tolerance, exctly once distribution, ordereding.
Use someone else Connector and use your configuration - thats the power of kafka connect
Use TwitterConnector, ElasticSourceSink,jdbc and customer connector

# Kafka Connect and Streams Architecture Design and how it fits my arch


# Kakfa Connect

**Source --> Connect Cluster  --> Kafka cluster  ---> Streams App1**

**Connect Cluster** has set of Worker Node. worker get a connector and a configuration and then
as first step they will pull data from sources and push it to Kafka cluster, Kafka Streams
is used to transform that data , aggregate, some joins 

Streams API or Spark etc

# Kafka Sink

Sinks   <-- connect Cluster  <-- Kafka Cluster   <-- Streams App3

Cluster your connector and configuration and it will pull data from kafka cluster
and write data to our sink.

# Kafka Connect - Concepts

- Kafka Connect Cluster has multiple loaded Connectors
	Each Connector is a reusable piece of code 
	Many connectors exist in the open source world, leverage them

- Connectors + User Configuration ==> Tasks
	A task is linked to a connector config
	A job configuration may spawn multiple tasks

- Tasks are executed by kafka connect workers (servers)
	A worker is a single java process
	A worker can be standalone or in a cluster

Standalone - Single process runs your connector and tasks
	     Configuration is bundled with your process
	     Very easy to get started with, useful for dev and testing.
             Not fault tolerant, no scalability, hard to monitor

Distributed:
	Multiple workers run your connectors and tasks
	Configuration is submitted using REST API
	Easy to scale and fault tolerant (rebalances in case worker dies)
	useful for production deployment of connnectors


============

# Setup and launch Kafka Connect Cluster

Login AWS-EC2 and install docker - login as root - create /home/kafka-connect | chmod 777 /home/kafka-connect 

Use MoboXterm and copy source code we got from this course : D:\Kafka_Udemy_workspace\code_v3.3.0

Review docker-compose.yml and run  docker-compose up kafka-cluster

cd /home/kafka-connect/code_v3.3.0 > docker-compose up kafka-cluster

Add 3030 to allow access from every where in EC2 Security Group of the server. 

Find the IP address and hit in browser >  http://IP:3030  (you will get to see landoop UI)

This page gives an overview of Broker, topics, connectors are running

You need to wait for few minutes for Connector to get 1 


