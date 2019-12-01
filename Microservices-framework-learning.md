Learnt using Zipkin and sleuth
x) https://howtodoinjava.com/spring-cloud/spring-cloud-zipkin-sleuth-tutorial/

1.downloaded and setup 4 microservices and started it - D:\workspace\spring-boot-microservices-series\zipkin
2.download zipkin from maven repository a jar from  x) link - and started in command prompt D:\workspace\spring-boot-microservices-series\zipkin>java -jar zipkin-server-2.12.9-exec.jar
3. brinup zipkin page - http://localhost:9411/zipkin/
4. hit service one by http://localhost:8081/zipkin  it internally invokes 2 ->3 -> 4
5. check latency in http://localhost:9411/zipkin/


------------

https://zipkin.io/pages/quickstart.html
check zipkin flow - https://zipkin.io/pages/architecture.html

1. It manages both the collection and lookup of this data. 
2. If you are troubleshooting latency problems or errors in ecosystem, you can filter or sort all traces based on the application, length of trace, annotation, or timestamp. By analyzing these traces, you can decide which components are not performing as per expectations, and you can fix them.

4 components in zipkin

There are 4 components that make up Zipkin:

collector
storage
search
web UI


------------------

Sleuth is a tool from Spring cloud family. It is used to generate the trace id, span id and add these information to the service calls in the headers and MDC, so that It can be used by tools like Zipkin and ELK etc. to store, index and process log files. As it is from spring cloud family, once added to the CLASSPATH, it automatically integrated to the common communication channels like –

requests made with the RestTemplate etc.
requests that pass through a Netflix Zuul microproxy
HTTP headers received at Spring MVC controllers
requests over messaging technologies like Apache Kafka or RabbitMQ etc.

------

Learnt API Gateway
https://howtodoinjava.com/spring-cloud/spring-cloud-api-gateway-zuul/

zuul server
-----------
D:\workspace\spring-boot-zuulgatwayproxy - Zuul server get registered in 8080

#Zuul routes. Here for /student path, we are routing to localhost:8090 with extra path after that.
zuul.routes.student.url=http://localhost:8090
#Riban is auto integrated with Zuul and for this exercise we are not using that.
ribbon.eureka.enabled=false
#Will start the gateway server @8080
server.port=8080

Student service got registered in 8090 port

D:\workspace\spring-boot-zuulgatwayproxy-student-service
spring.application.name=student
server.port=8090

Hit Student service via API Gateway
http://localhost:8080/student/echoStudentName/Yogananda
http://localhost:8080/student/getStudentDetails/Yogananda

Hit Student service without API Gateway
http://localhost:8090/echoStudentName/Yogananda
http://localhost:8090/getStudentDetails/Yogananda

---

Access service via eureka try from below url

https://www.javainuse.com/spring/spring_eurekaregister2

-----------
Deploy docker image from hub to cloudfoundry
https://cloud.gov/docs/apps/docker/

You can also push an image from a private Docker registry by providing the host and authentication information, as in this example:
CF_DOCKER_PASSWORD=YOUR-PASSWORD cf push APP-NAME --docker-image REPO/IMAGE:TAG --docker-username USER
