Creating Event Driven Microservices why,what,how by Andrew 

https://youtu.be/ksRCq0BJef8

1. Microservices can produce and consume events using publish / subscribe events. 
   ( Have a kafka topic and several producers and consumers. Producer example bulk reader / batch reader / online).

Flow : reader -> router ( uses derivation logic jar determines blue or green route and puts message to adapter microservices which convert message to canonical model and puts message to processor for further processing. In case of any exception life cycle api is called which puts message to a topic and database which is processed by other service. Each service publish events to event source microservices topic. 
To enable file processing from FTP microservices send file path, server details via light weight Json message to subsequent microservices. 


Batch or bulk reader subscribes to channel topic and receives message checks size and sends it router via topic, router uses derivation microservices to figure out whether blue or green channel to use and routes accordingly. 

2. events are handled by event backbone. Example : Kafka, solace etc.

Event backbone is collect of messaging systems used to receive events. A new microservice can ingest events to other microservice by publishing event to specific microservices topic especially to router which routes messages to either blue or green channel.

Alerts microservices can also be part where it can subscribe and listen process message from single microservice and sent it out email, sms etc.

Analytical microservices can receive message from multiple microservices and process it and proceed.

Unique transaction reference binds all these events together. Possible events wud have been defined and it’s order as well and which microservices consume which event need to be defined.

Say a router can only handle route event, adapter adapter event, processor processor event etc.

3. data is eventually consistent.



