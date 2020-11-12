Spring Cloud Stream internally uses spring integration as per udemy course - Spring microservices indepth using domain driven design

I learnt to send and receive message between 2 microservices i.e producer and receiver thru RabbitMQ using spring cloud stream
D:\Udemy_springms_domaindrivendesign\micro-2020-april\micro-2020-april\microws2020\

# Steps to Setup RabbitMQ

Installed rabbitmq using choco 
start/stop using Windows -> RabbitMQ Service Start-Stop
http://localhost:15672  (guest/guest)

for Producer you need to create exchange and queue
Login RabbitMq - go to exchange and add new exachange : helloexchange
go to queue - add new queue - helloq

# Producer and Consumer Code 
D:\Udemy_springms_domaindrivendesign\micro-2020-april\micro-2020-april\microws2020\01-message-producer-start
D:\Udemy_springms_domaindrivendesign\micro-2020-april\micro-2020-april\microws2020\01-message-consumer-start

Configure producer/consumer based on document below.
Document Steps - D:\Udemy_springms_domaindrivendesign\micro-2020-april\micro-2020-april\micro-lab-docs\01-mdm.doc

https://spring.io/projects/spring-cloud-stream

