# Apache Kafka Series - Kafka Connect Hands-on Learning - Udemy - Stephan Maarek

**We are going to build a pipeline to ingest data from twitter in real time and sink them into elasticsearch and postgreSQL**



# Kafka Use Case

Messaging

Activity Tracking

Gather Metrics from many different location

Application Logs Gathering

Stream Processing (with Kafka Streams API or Spark for example)

De-Coupling of system dependencies

Integration with Spark, Flink, Storm,Hadoop and many other big data tech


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




