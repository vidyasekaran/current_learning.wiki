### Use Stephen M course and E:\techbooks\kafka

Designing Event-Driven Systems_ Concepts and Patterns for Streaming Services with Apache Kafka ( PDFDrive )

and

confluent-kafka-definitive-guide-complete.pdf

### Install Kafka in local refer
https://dzone.com/articles/running-apache-kafka-on-windows-os


### To Start Zookeeper run -- zkserver

Modify below in  D:\softwares\apache-zookeeper-3.5.8-bin.tar\apache-zookeeper-3.5.8-bin\conf\zoo.cfg
zookeeper.connect=192.168.56.1:2181

then start zookeeper
C:\WINDOWS\system32>zkserver

### Start kafka
D:\softwares\kafka_2.12-2.6.0>.\bin\windows\kafka-server-start.bat .\config\server.properties


**The Spring for Apache Kafka (spring-kafka) **project applies core Spring concepts to the development of Kafka-based messaging solutions. It provides a "template" as a high-level abstraction for sending messages. It also provides support for Message-driven POJOs with @KafkaListener annotations and a "listener container". These libraries promote the use of dependency injection and declarative. In all of these cases, you will see similarities to the JMS support in the Spring Framework and RabbitMQ support in Spring AMQP.

https://spring.io/projects/spring-kafka

**Features**

KafkaTemplate
KafkaMessageListenerContainer
@KafkaListener
KafkaTransactionManager
spring-kafka-test jar with embedded kafka server



