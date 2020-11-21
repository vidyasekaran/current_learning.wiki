Apache Kafka Series - Learn Apache Kafka for Beginners v2

src code in local : D:\Kafka-Beginner-Udemy\code\code

Source code in git : https://github.com/vidyasekaran/kafka-beginners-course.git

for Kafka CLI we can use below 
https://medium.com/@TimvanBaarsen/apache-kafka-cli-commands-cheat-sheet-a6f06eac01b


Kafka downloaded and setup in : In kafka config i had to point to zookeeper ip : 0.0.0.0
Zookeeper downloaded and setup :

Starting kafka server - D:\softwares\kafka_2.12-2.6.0>.\bin\windows\kafka-server-start.bat .\config\server.properties
Start kafka consumer : D:\softwares\kafka_2.12-2.6.0\bin\windows>kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic test