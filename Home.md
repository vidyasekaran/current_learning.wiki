Spring data jpa
https://spring.io/guides/gs/accessing-data-jpa/

Jpa simple app YouTube
https://youtu.be/CX-xBVIEIkw

Jpa one to many and many to one good one
https://youtu.be/75SyD9VjQgY
First do manyto one and the one to many




File download
https://www.javainuse.com/spring/boot-file-download

Mvn dependency
https://stackoverflow.com/questions/4955635/how-to-add-local-jar-files-to-a-maven-project

DNS name locking
https://blog.codeship.com/using-the-add-host-flag-for-dns-mapping-within-docker-containers/

Read docker volume in java
https://stackoverflow.com/questions/44786533/read-local-file-system-with-java-from-docker-container


Currently doing 

1. Creating MS and deploy in Docker
Reference - Mastering microservices with Java 9 Book.
            Microservices Deployment Cookbook.

Mastering microservices with Java 9 Book - completed the below task

1. create a geolocation springboot project in /home/vidguru/workspace/geolocation
2. created a runnable jar 
3. build it and run root@guru:/home/vidguru/workspace/geolocation# mvn clean package spring-boot:run
4. post some message

root@guru:/home/vidguru/workspace/geolocation# curl -H "Content-Type:application/json" -X POST -d '{"timestamp":1468203975,"userId":"f1196aac-470e-11e6-beb8-9e71128cae77","latitude":41.803488,"longitude":-88.144040}' http://localhost:8080/geolocation

5. find - it spits whatever posted

root@guru:/home/vidguru/workspace/geolocation#  curl -H "Content-Type:application/json" -X GET  http://localhost:8080/geolocation

6. dockerized it by writing dockerfile (/home/vidguru/workspace/geolocation/Dockerfile)
7. build it docker build -t packt/geolocation .
8. run it docker run -p 8080:8080 packt/geolocation

9. created a repository (https://hub.docker.com/) and pushed it to 
docker hub docker push vidguru/geolocation

10. Created kubernetes login (https://console.cloud.google.com/home/dashboard?project=cosmic-dialect-255107&pli=1)

11. continue from Page 239 "Setting up Kubernetes cluster using Docker"

root@guru:/home/vidguru/workspace/geolocation# curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.12.0/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/

Deploy springboot app in AWS (28 mins video)
https://www.youtube.com/watch?v=2oXVYxIPs88
https://github.com/in28minutes/deploy-spring-microservices-to-aws-ecs-fargate

Need to start from Page 127 to push it to docker and run in AWS.

Pushing	your	image	to	Docker	Hub

2. Udemy  -AWS Solution ARchitect course.
Reference - AWS Certified Solutions Architect Study Guide_ Associate SAA-C01 Exam.

3. Installing Docker in windows from
https://www.shaileshjha.com/step-by-step-how-to-install-docker-in-windows/


Learn below from Full Stack AngularJS for java developer

-- Chapter 3: Creating SPA
-- Chapter 4: Securing Your RESTful API Using Spring Security
 -- Chapter 5: Consuming Secured RESTful Services Using AngularJS
and app monitoring 
Chapter 7: Application Monitoring Using Spring Boot Actuator�


also from Mastering WebService with java 9

0. Chap 4 Implementing a Microservice 
1. Chap 5 Deployment and Testing
2. Chap 6 Reactive Microservices
3. Chap 7 - OAuth - Securing Microservices
4. Chap 9 - Best Practices and Common Principles.
5. Chap 10 - Troubleshooting Guide
6. Chap 8 - Consuming Services Using a Microservice Web Application


Reading angular from ng angular 5 page 75

Create docker image

Prospringboot2
Deploy docker in 
https://www.youtube.com/watch?v=9K3OEhm2lR0&feature=share



CHAPTER 8 
Security with Spring Boot reading page 247 present in microservices folder
**********************

Pro spring boot chapter 8 - SECURITY WITH SPRING BOOT - 

read and understood below stuff

Chapter 8: Security with Spring Boot........ 219
Spring security with jdbc oauth2 completed.

*************************


Spring boot spring security watched YouTube link by  javabrains.io

https://youtu.be/PhG5p_yv0zs (Basic) - read
https://youtu.be/iyXne7dIn7U    ( in memory user auth) learning

Authorisation in spring security read
https://youtu.be/payxWrmF_0k

Authentication, authorisation,principal,role ,granted authorities
https://youtu.be/I0poT4UxFxE


Docker swarm - orchestrates docker container running in master slave architecture 
https://youtu.be/bU2NNFJ-UXA (Raghav pal)

Docker in Tamil fundas
——————————————————————-
https://youtu.be/4IeAA0oIMhU ( what is docker)
https://youtu.be/IpBz4rW06G8 ( run web app in docker)

Docker tutorial series by /rominirani
https://rominirani.com/docker-tutorial-series-a7e6ff90a023

Docker swarm or kubernetes or mesos pick your framework start from (25:52)
https://youtu.be/1dgUXNVQS5o

Kubernetes in 5 mins
https://youtu.be/PH-2FfFD2PU

Kubernetes in 8 mins
https://youtu.be/2vMEQ5zs1ko


Installing kubernetes in ubuntu
https://www.youtube.com/watch?v=tbocjZHw0I8

following this links 
https://www.learnitguide.net/2018/08/install-and-configure-kubernetes-cluster.html

1. https://www.learnitguide.net/2018/08/what-is-kubernetes-learn-kubernetes.html
2. https://www.learnitguide.net/2018/08/create-kubernetes-deployment-services.html
3. https://www.learnitguide.net/2018/08/install-and-configure-kubernetes-cluster.html (yet to do- its multinode cluster).


Kubernetes Installation
https://ubuntu.com/kubernetes/install

then go ahead follow this to learn kubernetes in single machine
https://tutorials.ubuntu.com/tutorial/install-a-local-kubernetes-with-microk8s#1


microk8's not added on path refer https://itnext.io/a-local-kubernetes-with-microk8s-33ee31d1eed9
so exec like this : root@guru:/snap/bin# ./microk8s.enable dashboard dns

Deploy springboot microservices in google cloud kubernetes engine : https://youtu.be/jSYxW_c3M_E (getting error while building docker image)

Google Cloud Platform : https://console.cloud.google.com/kubernetes
Spring boot app used was : https://github.com/TechPrimers/k8s-spring-boot-excd spring-boot-lazy-init-example/ample

In google Cloud Shell
cd /home/vidguru1008
vidguru1008@cloudshell:~$ git clone https://github.com/TechPrimers/spring-boot-lazy-init-example.git
vidguru1008@cloudshell:~$cd spring-boot-lazy-init-example/
vidguru1008@cloudshell:~$java -jar spring-boot-lazy-init-example-0.0.1-SNAPSHOT.jar

in cloud shell click on Web preview and hit > https://8080-dot-9327069-dot-devshell.appspot.com/lazy to see > "hello youtube"

Now  Create a docker instance using maven plugin called jib maven plugin

vidguru1008@cloudshell:~$./mvnw com.google.cloud.tools.:jib-maven-plugin:build -Dimage=grc.io/$GOOGLE_CLOUD_PROJECT/spring-boot-example:v1

Kubernetes step by step
https://medium.com/javarevisited/kubernetes-step-by-step-with-spring-boot-docker-gke-35e9481f6d5f

Working from local machine to Google kubernetes engine
https://developer.okta.com/blog/2019/04/01/spring-boot-microservices-with-kubernetes

******************Deploy SpringBoot microservices in GKE ************** - Works fine except 1 minior jib version correct

https://codelabs.developers.google.com/codelabs/cloud-springboot-kubernetes/index.html#0

you will need to add jib version change this in Step 5 to this
./mvnw -DskipTests com.google.cloud.tools:jib-maven-plugin:1.7.0:build  -Dimage=gcr.io/$GOOGLE_CLOUD_PROJECT/hello-java:v1

Rollout an upgrade not working - but completed the steps

**************************************************

Next Steps 

Java on Google Cloud Platform: https://cloud.google.com/java/
For Java examples: https://cloud.google.com/java/samples
For a longer and more complete tutorial of Kubernetes, see bit.ly/k8s-lab where it'll take you through deploying a full-stack application.


deploy angular app in kubernetes
https://blog.mayadata.io/openebs/steps-to-deploy-angular-application-on-kubernetes


Deploy docker plugin in VScode and run angular project in docker also push docker image to docker hub
https://youtu.be/etA5xiX5TCA

Push angular docker image to kubernetes dashboard
https://youtu.be/je5WRKxOkWQ


Spring Boot learning  - Youtube Java Brains - Start from 12
https://www.youtube.com/watch?v=msXL2oDexqw&list=PLqq-6Pq4lTTbx8p2oCgcAQGQyqN8XeA1x


Dockerize Angular App
https://www.youtube.com/watch?v=etA5xiX5TCA

Install docker in windows
https://www.youtube.com/watch?v=S7NVloq0EBc

Kubernetes quick read
https://dzone.com/articles/kubernetes-in-10-minutes-a-complete-guide-to-look

ECOMMERCE TECHNOLOGY
https://www.bigcommerce.com/blog/saas-vs-paas-vs-iaas/#the-three-types-of-cloud-computing-service-models-explained

Advanced ms hunter book read 50% of below topics
■Chapter 2: HTTP API Design - read most part
Chapter 3 deployments

Microservices Deployment Cookbook Book
Need to read chap 4. Deploying Microservices on Kubernetes

12 factor 28 mins
https://youtu.be/wjqBxJX35fU

1. Backing service - no distinction between local sand remote service, should be able to attach and detract service at will.
2. Build, deploy,run - have separate stages.
3. Config - should externalise config spring cloud config helps.
4. Codebase - have single code base.
5. Dependencies - isolate dependencies.
6. Disposability- process to start and be killed gracefully.
7. Dev prod parity - maintain similar state of Dev prod env.
8. Process - Execute the app as one or more stateless processes.
9. Port binding - expose service via port binding.
10. Process model scale out via process model.
11. Log consider logs as event streams.
12. Admin process should be able to run adhocly.

Spring cloud config example
https://dzone.com/articles/using-spring-config-server
https://github.com/chuchip/servercloudconfig.git

Reading mastering ms chap 2 ddd and Chap 3 implementing a microservices , chap 4 an 5

For restful best practices

https://www.packtpub.com/application­development/restful­java­pa
tterns­and­best­practices

Read Jpa

https://vladmihalcea.com/the-best-way-to-map-a-onetomany-association-with-jpa-and-hibernate/

Also glanced

Pro JPA 2 in Java EE 8

Ms arch pattern book deals with - describes the symptoms of monolithic hell, which occurs when a
monolithic application outgrows its architecture, and advises on how to escape
by adopting the microservice architecture. It also provides an overview of the
microservice architecture pattern language which is the organizing theme for
most of the book.

=====================================

Chapter 1: Spring Boot—Introduction
1-1 Create a Spring Boot Application Using maven
1-3 Create a Spring Boot Application Using Spring
1-4 Summary
Chapter 2: Spring Boot—Basics
2-1 Configure a Bean
2-2 Externalize Properties
2-4 Configure Logging
3-5 Internationalizing Your Application
3-7 Selecting and Configuring the Embedded Server
3-8 Configuring SSL for the Servlet Container

Chapter 6: Spring Security - memory , jdbc

7-5 Spring Data MongoDB

Chapter 10: Spring Boot Actuator.

Chapter 11: Packaging

11-1 Create an Executable Archive
11-2 Create a WAR for Deployment
11-4 Using Docker

Reading Google cloud platform
Start from page 138

GKE, App Engine, and Cloud
Functions

Deploy springboot in docker compose

https://thepracticaldeveloper.com/2017/12/11/dockerize-spring-boot/

Practise lots of samples in

https://codelabs.developers.google.com/codelabs/cloud-springboot-kubernetes/index.html?index=..%2F..index#11

——————————————-

https://stackoverflow.com/questions/29490418/iterating-and-filtering-two-lists-using-java-8

———————————————-

Java 9 features

Private methods in interface

https://howtodoinjava.com/java9/java9-private-interface-methods/

Java 13 features

https://dzone.com/articles/81-new-features-and-apis-in-jdk-13

Java 8 lambda java techie

Lambda help implement functional prog in java-reduce bulk code - process huge data - less errors.

https://youtu.be/Tapz6_T5oHY

consumer - accept but wont return = foreach in streams.
Predicate - do if else kind = filter in streams.
Supplier - always return something = orelse in streams.

Streams example

https://youtu.be/t1-YZ6bF-g0

Google cloud computing codelabs
https://codelabs.developers.google.com/?cat=Maps+Platform

Java 13 features 
https://dzone.com/articles/81-new-features-and-apis-in-jdk-13

Comparing 2 array list using java
https://www.geeksforgeeks.org/find-common-elements-in-two-arraylists-in-java/

Using predicate to compare and collect list using java ( can use this for a 2 list comparison)

https://dzone.com/articles/how-to-compare-list-objects-in-java-7-vs-java-8-1

Iterate the platespecimen result from plate specimen and pass list of test names to predicate method and collect to list.

1. Use below to iterate 2 arraylist 

Java 8 Streams: Find Items From One List Based On Values From Another List
https://www.baeldung.com/java-streams-find-list-items

2. Write a predicate to remove - see 2nd arg (https://dzone.com/articles/how-to-compare-list-objects-in-java-7-vs-java-8-1) Refer https://howtodoinjava.com/java/collections/arraylist/arraylist-removeif/

public static Predicate < Employee > isSalaryMoreThan(Integer salary) {
        return p - > p.getSalary() > salary;
    }

public static List < Employee > filterAndGetEmployees(List < Employee > employees, Predicate < Employee > predicate) {
        return employees.stream().filter(predicate)
            .collect(Collectors. < Employee > toList());
    }
}
—————-

List<Employee> salaryMoreThan300 = EmployeePredicates.filterAndGetEmployees(employeeList,
  EmployeePredicates.isSalaryMoreThan(300));
  salaryMoreThan300.forEach(e -> System.out.println(e.getName()));

————-
Listen all videos in 

Java 8 Streams - Tech Primers - 1 / 9
https://www.youtube.com/watch?v=vHwToYEYvsU&list=PLTyWtrsGknYdqY_7lwcbJ1z4bvc5yEEZl
Java Streams | Filter & ForEach Example | Tech Primers

API gateway
https://youtu.be/lmFB0YSHri8

API proxy vs api gateway
https://youtu.be/U16Ra5tmiqs

—————-
https://www.mkyong.com/java8/java-8-streams-map-examples/
——————
https://howtodoinjava.com/java8/stream-map-vs-flatmap/
——————-
http://bytepadding.com/java/java-core/java-8-flatmap-to-find-a-pair-of-elements-from-two-list/

———————
https://www.codementor.io/eh3rrera/using-java-8-method-reference-du10866vx

————————

Java streams
************

https://winterbe.com/posts/2014/03/16/java-8-tutorial/

1. Default Methods for Interfaces
2. Lambda expressions And anonymous class example.
3. Functional Interfaces - converter example.
4. Method and Constructor References via the :: keyword.
5. Lambda Scopes -Accessing local variables, Accessing fields and static variables.
6. Built-in Functional Interfaces.
7. Predicates# - Predicates are boolean-valued functions of one argument.
8. Functions# - Functions accept one argument and produce a result. Default methods can be used to chain multiple functions together (compose, andThen).
9. Suppliers# - Suppliers produce a result of a given generic type. Unlike Functions, Suppliers don't accept arguments.
10. Consumers# - Consumers represents operations to be performed on a single input argument.
11. Comparators# - Comparators are well known from older versions of Java. Java 8 adds various default methods to the interface.
12. Optionals# -  Optionals are not functional interfaces, instead it's a nifty utility to prevent NullPointerException.
13. Built-in Functional Interfaces like predicates,functions etc.


https://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/

Microservices architecture
https://microservices.io/patterns/microservices.html

Introduction to microservices
https://www.nginx.com/blog/introduction-to-microservices/

https://www.nginx.com/blog/building-microservices-using-an-api-gateway/

Microservices

The Difference Between IPv4 and IPv6 Addresses
An IP address is binary numbers but can be stored as text for human readers.  For example, a 32-bit numeric address (IPv4) is written in decimal as four numbers separated by periods. Each number can be zero to 255. For example, 1.160.10.240 could be an IP address.

IPv6 addresses are 128-bit IP address written in hexadecimal and separated by colons. An example IPv6 address could be written like this: 3ffe:1900:4545:3:200:f8ff:fe21:67cf.

--------------

Best practices

Kubernetes 
https://www.weave.works/blog/kubernetes-best-practices

Docker
How to break microservices from monolith app
Microservices netflix components pics- hystrix,log collection using sleuth etc.
Java 9 10 to 13 new features

Java 9 features

https://www.pluralsight.com/blog/software-development/java-9-new-features

1. Modularization of code - not all public classes are accessible to all glasses in the class path.

There are two fundamental problems: 

1. It is hard to truly encapsulate code.
2. there is no notion of explicit dependencies between different parts (JAR files) of a system. 

There are two fundamental problems: It is hard to truly encapsulate code, and there is no notion of explicit dependencies between different parts (JAR files) of a system. 

module blog {. // here blog module requires cms module
  exports com.pluralsight.blog;

  requires cms;
}

Note that both modules contain packages that are encapsulated because they're not exported (visualized with the orange shield). Nobody can accidentally use classes from those packages.  The Java platform itself has been modularized using its own module system as well. By encapsulating JDK internal classes, the platform is more secure and evolving it becomes much easier.

2. Linking
When you have modules with explicit dependencies, and a modularized JDK, new possibilities arise. Your application modules now state their dependencies on other application modules and on the modules it uses from the JDK. Why not use that information to create a minimal runtime environment, containing just those modules necessary to run your application? That's made possible with the new jlink tool in Java 9. Instead of shipping your app with a fully loaded JDK installation, you can create a minimal runtime image optimized for your application.

3. JShell: the interactive Java REPL
Many languages already feature an interactive Read-Eval-Print-Loop, and Java now joins this club. You can launch jshell from the console and directly start typing and executing Java code. The immediate feedback of jshell makes it a great tool to explore APIs and try out language features.

4. Improved javadoc

Javadoc now includes search right in the API documentation itself. As an added bonus, the Javadoc output is now HTML5 compliant. Also, you'll notice that every Javadoc page includes information on which JDK module the class or interface comes from.

5. Collection factory methods
Often you want to create a collection (e.g., a List or Set) in your code and directly populate it with some elements. That leads to repetitive code where you instantiate the collection, followed by several `add` calls. With Java 9, several so-called collection factory methods have been added:

Set<Integer> ints = Set.of(1, 2, 3);
List<String> strings = List.of("first", "second");
Besides being shorter and nicer to read, these methods also relieve you from having to pick a specific collection implementation. In fact, the collection implementations returned from the factory methods are highly optimized for the number of elements you put in. That's possible because they're immutable: adding items to these collections after creation results in an `UnsupportedOperationException`.

6. Stream API improvements

The Streams API is arguably one of the best improvements to the Java standard library in a long time. It allows you to create declarative pipelines of transformations on collections. With Java 9, this only gets better. There are four new methods added to the Stream interface: dropWhile, takeWhile, ofNullable. The iterate method gets a new overload, allowing you to provide a Predicate on when to stop iterating:

IntStream.iterate(1, i -> i < 100, i -> i + 1).forEach(System.out::println);
The second argument is a lambda that returns true until the current element in the IntStream becomes 100. This simple example therefore prints the integers 1 until 99 on the console.

Besides these additions on Stream itself, the integration between Optional and Stream has been improved. It's now possible to turn an Optional object into a (possibly empty) Stream with the new `stream` method on Optional:

Stream<Integer> s = Optional.of(1).stream();
Turning an Optional into a Stream is especially useful when composing complex Stream pipelines.


7. Private interface methods
Java 8 brought us default methods on interfaces. An interface can now also contain behavior instead of only method signatures. But what happens if you have several default methods on an interface with code that does almost the same thing? Normally, you'd refactor those methods to call a private method containing the shared functionality. But default methods can't be private. Creating another default method with the shared code is not a solution, because this helper method becomes part of the public API. With Java 9, you can add private helper methods to interfaces to solve this problem:

public interface MyInterface {

    void normalInterfaceMethod();

    default void interfaceMethodWithDefault() {  init(); }

    default void anotherDefaultMethod() { init(); }

    // This method is not part of the public API exposed by MyInterface
    private void init() { System.out.println("Initializing"); }
}
If you're evolving APIs with default methods, private interface methods can be helpful in structuring their implementation.

8. HTTP/2
A new way of performing HTTP calls arrives with Java 9. This much overdue replacement for the old `HttpURLConnection` API also supports WebSockets and HTTP/2 out of the box. 

HttpClient client = HttpClient.newHttpClient();

HttpRequest req =
   HttpRequest.newBuilder(URI.create("http://www.google.com"))
              .header("User-Agent","Java")
              .GET()
              .build();


HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandler.asString());
Besides this simple request/response model, HttpClient provides new APIs to deal with HTTP/2 features such as streams and server push.

9. Multi-release JARs
The last feature we're highlighting is especially good news for library maintainers. When a new version of Java comes out, it takes years for all users of your library to switch to this new version. That means the library has to be backward compatible with the oldest version of Java you want to support (e.g., Java 6 or 7 in many cases). That effectively means you won't get to use the new features of Java 9 in your library for a long time. Fortunately, the multi-release JAR feature allows you to create alternate versions of classes that are only used  when running the library on a specific Java version:

multirelease.jar
├── META-INF
│   └── versions
│       └── 9
│           └── multirelease
│               └── Helper.class
├── multirelease
    ├── Helper.class
    └── Main.class

In this case, multirelease.jar can be used on Java 9, where instead of the top-level multirelease.Helper class, the one under `META-INF/versions/9` is used. This Java 9-specific version of the class can use Java 9 features and libraries. At the same time, using this JAR on earlier Java versions still works, since the older Java versions only see the top-level Helper class.

How To Use Multi-release JARs To Target Multiple Java Versions

https://blog.codefx.org/tools/multi-release-jars-multiple-java-versions/


**# **Java 10 features****

https://howtodoinjava.com/java10/java10-features/

1. JEP 286: Local Variable Type Inference
Java has now var style declarations. It allows you to declare a local variable without specifying its type. The type of variable will be inferred from type of actual object created. It claims to be the only real feature for developers in JDK 10. e.g.

var str = "Hello world";
 
//or
 
String str = "Hello world";
In above example, both statements are equivalent. In first statement, type of str is determined by type of assignment which of String type.

this is one of the most eye-catching features of Java 10 which reduces the amount of boilerplate code needed to declare local variables in Java.

It's not so obvious from simple example but considers where a method returns a complex list type which requires a  lot of angle brackets and generics to declare the type, this really saves time in those case:

var list = List.of(1, 2.0, "3")

Here list will be inferred as List<? extends Serializable & Comparable<..>> which is an intersection type. You can also learn more about Java 10 features on The Complete Java MasterClass course on Udemy, which is the most comprehensive resource and also updated for Java 10.

2. Garbage-Collector Interface (JEP 304)
This is one more interesting and useful Java 10 feature which increases the code isolation of different garbage collectors and introduces a clean interface for garbage collectors.

This means it easier to exclude a GC from a JDK build and it also easier to add a new GC without it affecting the codebase.  You can further see Java Memory Management learn more about G1 Garbage Collection and the difference between G1 and Concurrent Mark Sweep Garbage collector.

3. Heap Allocation on Alternative Memory Devices (JEP 316)
This sounds a really cool feature that enables the HotSpot VM to allocate the Java object heap on an alternative memory device, specified by the user.

4.For many years, the full code base of the JDK has been broken into numerous Mercurial repositories. In JDK 9 there are eight repos: root, corba, hotspot, jaxp, jaxws, jdk, langtools, and nashorn.

While this model of multiple repos offers some advantages, it also has many downsides and does a poor job of supporting various desirable source-code management operations. In particular, it is not possible to perform an atomic commit across repositories of inter-dependent changesets. For example, if the code for a single bug fix or RFE spans both the jdk and hotspot repos today, the change to both repositories cannot be done atomically in the forest hosting those two distinct repos. Changes spanning multiple repos are a common occurrence; over 1,100 bug ids have been reused across repositories in the JDK forest. The 1,100+ repo-crossing bugs is only a lower bound on the number of logically repo-crossing bugs, since some engineers use separate bug ids to push to different repos.

5.Application Class-Data Sharing (JEP 310)

JVM while starting performs some preliminary steps, one of which is loading classes in memory. If there are several jars having multiple classes, then the lag in the first request is clearly visible. This becomes an issue with serverless architecture, where the boot time is critical. In order to bring down application startup time, Application class-data sharing can be used. The idea is to reduce footprint by sharing common class metadata across different Java processes. This can be achieved by the following 3 steps:

Determining the classes to archive: Use the java launcher to create a list of files to archive, this can be achieved by the following parameters:


$java -Xshare:off -XX:+UseAppCDS -XX:DumpLoadedClassList=hello.lst -cp hello.jar HelloWorld

6. Garbage-Collector Interface (JEP 304)

This JEP is futuristic change. It improves the code isolation of different garbage collectors by introducing a common Garbage Collector Interface.

This change provides better modularity to the Internal GC Code. It will help in the future for adding new GC without changing existing codebase, also help in removing or housekeeping of the previous GC.

7. Api changes

List, Map & Set Interfaces are added with a static copyOf(Collection) method. 

Collectors class gets various methods for collecting unmodifiable collections (Set, List, Map)

String str = "";
Optional<String> name = Optional.ofNullable(str);
// New API added - is preferred option then get() method
name.orElseThrow(); // same as name.get()  

Kubernetes

https://opensourceforu.com/2019/11/demystifying-kubernetes/?utm_source=OSFYNS13NOV&utm_medium=Email&utm_campaign=OSFYNOV3W

Kubernetes

Kubernetes is a portable, extensible, open source platform for managing containerised workloads and services, and it facilitates both configuration and automation.

Pods: A pod is the basic execution unit of a Kubernetes application – the smallest and simplest unit in the Kubernetes object model that you create or deploy. A pod represents processes running on a Kubernetes cluster.

ReplicaSet: The purpose of a ReplicaSet is to maintain a stable set of replica pods running at any given time. A ReplicaSet contains information about how many copies of a particular pod should be running. To create multiple pods to match the ReplicaSet criteria, Kubernetes uses the pod template. The link a ReplicaSet has to its pods is via the latter’s metadata.ownerReferences field, which specifies which resource owns the current object.

Services: Services are an abstraction to expose the functionality of a set of pods. With Kubernetes, you don’t need to modify your application to use an unfamiliar service discovery mechanism. Kubernetes gives pods their own IP addresses and a single DNS name for a set of pods, and can load-balance across them.

Volumes: A Kubernetes volume has an explicit lifetime — the same as the pod that encloses it. Consequently, a volume outlives any container that runs within the pod and the data is preserved across container restarts. Of course, when a pod ceases to exist, the volume will cease to exist, too. Perhaps more important than this is that Kubernetes supports many types of volumes, and a pod can use any number of them simultaneously.

At its core, a volume is just a directory, possibly with some data in it, which is accessible to the containers in a pod. How that directory comes to be, the medium that backs it and its contents are determined by the particular volume type used.

Kubernetes in action reading page 84 to 91

Chap 4 Replication and other
controllers: deploying
managed pods


Docker cheatsheet

https://www.docker.com/sites/default/files/d8/2019-09/docker-cheat-sheet.pdf

https://www.scnsoft.com/blog/java-reactive-programming


Deploy ms in kubernetes

https://developer.okta.com/blog/2019/04/01/spring-boot-microservices-with-kubernetes

Deploy ms api kubernetes

https://dzone.com/articles/quick-guide-to-microservices-with-kubernetes-sprin

Deploy ms in kubernetes
https://gorillalogic.com/blog/build-and-deploy-a-spring-boot-app-on-kubernetes-minikube/
https://itnext.io/migrating-a-spring-boot-service-to-kubernetes-in-5-steps-7c1702da81b6


Learning CloudFoundry
https://howtodoinjava.com/spring-cloud/pivotal-cloud-foundry-spring-boot-example/

deployed cloudfoundry CLI in local 
C:\Users\shant\Downloads\cf-cli-installer_6.47.2_winx64

deployed in cloudfoundry
------------------------
Need to create db stuff and try locally

D:\workspace\spring-boot-microservices-series\zipkin\zipkin-service-1\target>cf push zipkin-service-1 -p zipkin-service-1-0.0.1-SNAPSHOT.jar

need to try - https://www.javainuse.com/pcf/pcf-sql
D:\workspace\Microservice\boot-jdbc-pcf

locally i created table and inserted records in tourmgmt schema and the service works fine but when i created did 
> cf push to deploy in CF it throws error reading   manifest file.

hit below service
-----------------
https://zipkin-service-1.cfapps.io/zipkin

Create Jar from Springboot project
https://www.concretepage.com/questions/510


Elegant Multi-Tenancy for Microservices — Part I: Why Bother?
-------------
https://medium.com/@Integral_io/elegant-multi-tenancy-for-microservices-part-i-why-bother-a88234f9d293


JPA / Hibernate Many to Many Mapping Example with Spring Boot
https://www.callicoder.com/hibernate-spring-boot-jpa-many-to-many-mapping-example/

SpringBoot mail 
https://www.mkyong.com/spring-boot/spring-boot-how-to-send-email-via-smtp/