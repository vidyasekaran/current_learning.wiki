**The core modules that will be dealt here are:**

reactor-core
reactor-test
reactor-netty

code copied - D:\Udemy_Reactive_SpringBootWebFlux_dilip
git : https://github.com/vidyasekaran/Teach-ReactiveSpring.git


core lib for project reactor
impl of reactive streams spec
java 8


**Reactive streams spec**
**---------------------**

# Flux and Mono are 2 classes dealt in project reactor

_Flux - represents 0 to N element._
_Mono - represents 0 to 1 element._

When to use mono and flux

Flux - 

_**one way to create Flux usually data come from DB**_

**Here we are concatting flux to all elements in just and printing in console**

Flux.just("Spring", "spring boot","reactive")
.map(s -> s.concat("flux"))
.subscribe(System.out::println);


**project reactor flux**
https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Flux.html

**Mono**
If you receive only one element from rest or from a database we will use Mono

Mono.just("Spring")
.map(s -> s.concat("flux"))
.subscribe(System.out::println;


Section 6: Project Setup
Gradle project is set here, we can use maven also

-reactive web, reactive mongodb, lombok, embedded mongodb (for writing test cases).

## why reactive programming?

# Expectations of the App:

* Scale based on load, no downtime.
* use resources efficiently (we wait for response - not efficient)
* latency or response time should be faster


## Request - Response is handled in spring mvc

* Spring mvc for rest app
* we see how Request - Response is handled in spring mvc
* Thread per request model

**Type 1**  DB at end


Client ---> Servlet Container <-2-> Filter <-3-> DispatcherServlet <-4-> RequestMapping/HandlerMapping <-Controller-> Service(optional) <-->DB
	      (Thread Pool)

**Type 2** Remote at end

Client ---> Servlet Container <-2-> Filter <-3-> DispatcherServlet <--> RequestMapping/HandlerMapping <-Controller-> Service(optional) <-->Remote API
	      (Thread Pool)

**Type 3** combination of DB and Remote API



Client ---> Servlet Container <-2-> Filter <-3-> DispatcherServlet <--> RequestMapping/HandlerMapping <-Controller-> Service(optional) <-->Remote API & DB



# Thread Per Request Model and its has many disadvantage 

Client -----Request---->  Application (Embedded Tomcat  has "Thread Pool" which each thread handles one request)

**Adding number of threads to the thread pool in tomcat **

- can add only x number of thread only - too many thread addition will degrade perf.

  Managed by below property
   server.tomcat.max-threads
   by default it can handle 200 connections

can be overridden in application.yml

- adding more thread require more memory 

Above disdavntage of Thread Per Request Model  is overcome by horizontal scaling where 
multiple app instances are spawned...(kubernetes and such container help here.)
