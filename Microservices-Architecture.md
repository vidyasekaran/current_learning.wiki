# Microservices Architecture Complete Guide -Udemy Course - Memi Lavi**

In 2014 Martin Fowler and James Lewis Published their "MicroServices" article
which became the defacto standard for microservices definition

https://martinfowler.com/articles/microservices.html

which outlines the 9 attributes any microservice service architecture should follow.

_**9 Characteristics of MicroServices**_

**1. Compenentization via services**

**2. Organized around business capabilities**

**3. products not projects**

**4. Smart endpoints and dumb pipes**

**5. Decentralized governance**

**6. Decentralized Data Management**

**7. Infrastructure Automation**

**8. Design For failure**

**9. Evolutionary Design.**


http://www.tutisani.com/software-architecture/modular-software-architecture.html#:~:text=Express%20and%20easily%20manage%20complex,by%20grouping%20them%20into%20Modules.


# 1. Compenentization via services

**KeyWord** - Module, Components 

**Module** - A Group of interrelated classes together,I call group of classes a Module, which represents some functionality of the application. Thus, module consists of components. 
Module can be considered a more granular layer of the application.
 
**Components** -  I use term "component" to represent a class or any other element (e.g. structure or enumeration) which is grouped within a module.  


a. Modular design is always a good idea
b. Components are the parts that together compose the software.

a1.Modulear design Express and easily manage complex dependencies between classes and components within a single layer, by grouping them into Modules.

a2. In modular design updating it requires a small code change in a well defined part
instead of touching a monstrous piece of code.

a3. In modular design we talk about components, components are the parts that together compose
the software. 


**Modularity can be achieved using  Libraries and Services**

  i) Libraries - called directly within the process (we use maven to resolve such dependecies
and use  import in our programs to use it by invoking the same). The libraries are 
executed within our systems process, share same compute resources and dont need any kind of
mediation, such as serializer or network.

_Benefits of using libraries is  its performance is good as no network or external service involved._

  ii) Services - called by out of process mechanism (Web API, RPC), modern systems mainly
use Web API.


In Microservices we prefer using Services for the componentization. Componentization is 
achieved using services.

The componentization which is a process of seperating the software into 2 seperate
components, thus making it modular is preferably done using services and not libraries.

If we simply want to group interrelated classes together, there is no necessity to introduce 
yet another layer. Instead, we can introduce a Module.

Thus this is called Componentization via services.

Motivation of componentization via services

Service inturn uses other libraries. 

The modularity of system is expressed by the services and this is the componentization 
by Services. 

why do we want to use services for the modularity of our system instead of simple fast
libraries?

2 motivations for that are

a) Independent deployment.
b) Well defined interface. 

If we have to expose our service to outside world we have no other choice other than using
web api. 

# 2. Organized Around Business Capabilities

In traditional projects we have different teams with horizontal responsiblities - 
UI, API, Logic, DB, etc. Each team should collaborate to achieve desired functionality, UI need to 
talk to API team for endpoint and input, output values. Logic team need to talk to Database team 
to develop components. Inter group Communication is very slow and cumbersome.


# Organized Around Business Capabilities

In traditional projects we have different teams with horizontal responsiblities - 
UI, API, Logic, DB etc

Each team should collaborate to achieve desired functionality, UI need to 
talk to API team for endpoint and input, output values. 

Logic team need to talk to Database team to develop components.

Inter group Communication is very slow and cumbersome.


With Microservices, every service handles a well defined business capablity.


UI - Team A
API - Team A
Logic - Team A
Database - Team A

Team can focus on functionality instead of inner team politics and short 
sighted decisions. 

How do we decide on the boundaries of the service?

How do we decide what service to do?
How do we know when one service ends and other one begins?

So with microservices, we do that by looking at business capabilities.

We look at the overall functionality of the system and map the various business 
capabilities it has.

For example, an e-commerence site will have order management, inventory management,
shopping, payment etc.

WE can have a service for order management which contains all of the technological layers
and it is handled by single team. So we have a single team responsible for a 
single business capability.

instead of building horizontal service focusing on building microservices focusing 
on business capabilities will help make service better and with great time to market.


Motivation for service

1. Quick Development - avoid inter politics as we have one team.
2. Well defined boundaries - (what to include and what not).


# 3. Products not projects

With traditional projects, the goal is to deliver a working code.
No lasting relationship with the customer
Often no acquanitance with the customer
After delivering - the team moves on to the next project.

With Microservices - the goal is to deliver a working product.
A product needs ongoing support and requires close relationship with the customer.
The team is responsible for the microservices after the delivery too.

Motivation behind not project but product 

1. Increase customer's satisfaction.
2. Change developers mindset.

# 4. Smart Endpoints and dumb pipes

Traditional SOA projects used 2 complicated mechanisms

- ESB - it mediates between the services between enterprise applications.
helping with routing, authorization, validation, aggregation and more 
this is complex and costly so it failed utimately.

- WS-* protocol - Original Soap - protocol that helped expose methods over
internet and became 1st API. WS-* represents the collection of these extensions.

Each WS has specific goal

W has discover for locating services in the network, W security for Security,
WS reliable messaging for enduring messages are actually delivered and in all.

Now, while these extensions were useful in themselves, they together with the ESB
made interservice communication complicated and difficult to maintain.

Was not easy to follow all WS extension types and what they do.
https://en.wikipedia.org/wiki/List_of_web_service_specifications

In short communication between services in SOA became a real pain.

MS == Microservices
--------------------
With MS we use "dump pipes" - simple protocol - use simplest already availble
protocol HTTP/HTTPS and leaves complexity of business functionality to MS itself.

Usually MS uses REST API, the simplest API in existence. It uses HTTP protocols 
verbs.

Microservices - look like various disconnected services - each exposes
REST api and communicate directly with each other using nothing other than 
simple HTTP calls. 

Important notes:

 Direct connections between service is not a good idea - because this creates coupling between the services and if one service 
changes its location other services need to be updated. 

Better use discovery service or a gateway. 

In recent years more protocols were introduced (GraphQL, gRPC) some ot them quite complex


Motivation:

  - Accelarate development (simple communication, rest api)
  - Make app easier to maintain.

# 5. Decentralized Goverance

In traditional projects there is a standard for almost anything.

which dev platform, Db, logs etc..

with MS each team makes its own decision and team has authority 
to use which dev platform, db, logs to use..

1. Which dev platform to use
2. Which DB to use
3. How to create logs

as each team is fully responsible for its service.

and team will make optimal decisions as they not only responsible for running
code but for functionality and the MS and system they developed.

Enables the loosely coupled nature of MS. so if one MS have problem other
wont get affected...

Multi dev platform is called Polygot.


Motivation:

By employing decentralized govenance
1. Enables making the optimal tech decisions for the specific service.

#6. Decentralized Data Management

Traditional systems have single DB
Stores all the systems data from all the components.
Each Ms has its own DB not sharing DB with others.

Important notes:

Most controversial attributes of MS.
Not always possible as it raised problems such as distributed transactions,
data duplication and more..

Think a customer detail is stored in a DB and customer order in other DB. In this case
if you want to find how many orders a customer made we need data from both these
databases. This leds to handling both data in a single transaction  also maintain
both these data all the time if there is change in one. 

Motivation :

Right tool for the right task - having right DB is importand
we need RDBS and also nosql.

Encourages Isolation.


https://martinfowler.com/articles/microservices.html

#7. Infrastructure Automation

SOA suffered from lack of tooling. which delayed dev and deploy.

Tooling grealty helps in deployment using:

Automated testing
Automated deployment


Since there are lots of microservices we cannot deploy and test each microservices
manually this makes it imperative for MS automation using tools is very important

- For MS automation is essential
- Short deployment cycles are a must
- Cannot be done manually
-there are lot of automation

Azure DevOPS, gitlab, Jenkins


Motivation

Short deployment cycles


# 8. Design for Failure 

With microservices there are a lot of processes and lot of network traffic.

A lot can go wrong
The code must assume failure can happen and handle it gracefully.
Extensive logging and monitoring should be in place.

Mitigate it by

1. Catch the Exception
2. Retry
3. Log the Exception

Monitoring
----------
Checks CPU , Service up and running and raise altert if not.

popular monitoring tools

Application insights
kubernetes


Motivation:
Increase system's reliability.


#9. Evolutionary Design

The move to Ms should be gradul
no need to break everything apart
start small and upgrade ech part seperately.


Summary

These are guidelines, not mandatory instructions
Adopt what works for you
Ms is rapidly changing follow new monitoring, logging, cloud services etc..

Important attributes

Componentization
Organized around business capabilites
Decentralized governance
Decentralized data management when possible
Infrastructure automation


********************************************************************************************************
# Problems solved by MS

1. Single Technology Platforms.
   Monolithy, all components must be developed using same dev platform.
   not always the best for the task.
   can't use specific platform for specific features
   future upgrade is a problem - need to upgrade the whole app

-> The Decentralized Governance attribute solves the single technology dev.


2. Inflexible Deployment.
   With monolith, new deployment is always for the whole app.
   No way to  deploy only part of app.
   Even when updating only one component - the whole codebase is deployed.
   Forces rigorous testing for every deployment
   Forces long dev cycles.

--> MS, the componentization via Services attributes solves it.
--> Decentralized Data management  - (If each ms has a single DB - we can then upgrade DB and 
Service so that by changing a single DB no other microservices is affected).

3. Inefficient compute resources
   With monolith, compute resources (CPU and RAM are divided across all components.
   If specific component needs more resources - no way to do that
   Very inefficient

--> componentization via services attributes solves it. As each Ms runs in its own process
We can allocate different resource to different services. 

service 1 - 4 vCores, 8 GB RAM
service 2 - 8 vCores, 8 GB RAM 
service 1 - 3 vCores, 16 GB RAM
service 2 - 2 vCores, 8 GB RAM 

4. Large and complex
   With monolith, the codebase is large and complex.
   Every little change can affect other components
   Testing not always detects all the bugs.
   Very difficult to maintain
   Might make the system obsolete

--> componentization via services attributes solves it.
--> Organized around business capablities - same team manages UI, API, Logic,DB.

Each Services has it well defined functionalities ie  bounded code which is easier to mainain.
we reduce mixing and 


5. Complicated and expensive ESB.

    With SOA, the ESB is one of the main components
    ESB can quickly become bloated and expensive
    as ESB tries to do everything - routing, data crunching, transformation etc..
    Very difficult to maintain

   --> Ms solves this as the Smart Endpoint and Dumb Pipes attributes solves it.
     but we should not allow service to service communication but go for 
     application gateway & Discovery.
     Other APIs such as: GraphQL, gRPC

6. Lack of tooling

For SOA to be effective, short dev cycles were needed
Allow for quick testing and deployment
no tooling existed to support this
no time saving was achieved.

how Ms solves -- the infrasture automation attribute solves it
Automates testing and deployment
provides short deployment cycles
make arch efficient and effective.


***************************************************************************************

# Designing Microservices Architecture
------------------------------------





