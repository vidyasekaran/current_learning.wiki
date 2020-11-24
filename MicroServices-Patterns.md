****https://microservices.io/****

Pattern and its use 1 liner

#  Application Patterns
----------------------

*  Decompose by business capability
*  Decompose by subdomain
*  Self Contained Services - One way to implement a self-contained service is to use the CQRS pattern.
*  Service per team

# Data Patterns

* Database Architecture Patterns 
* Database per Service 
* Shared Database


# Maintaining Data Consistency

* SAGA  -- https://microservices.io/patterns/data/saga.html 
* Domain Event
* Aggregate
* Domain Event

# UI

* Server-Side page fragment composition
* Client-Side UI composition


# Observablity

* Audit logging
* Application metircs
* Distributed tracing
* Health check API
* Exception tracking
* Log Aggregation
* Log deployments and changes

# Transactional messaging

* Transactional Outbox
* Transaction log failing
* Polling publisher

# Reliability

* Circuit Breaker

# Communication Style

* Messaging
* Remote Procedure Invocation
* Domain Specific

# Cross cutting concerns

PATTERNS FOR HANDLING CROSS-CUTTING CONCERNS

In a microservice architecture, there are numerous concerns that every service must implement, including the observability patterns and discovery patterns. It must also implement the Externalized Configuration pattern, which supplies configuration parameters such as database credentials to a service at runtime. When developing a new service, it would be too time consuming to reimplement these concerns from scratch. A much better approach is to apply the Microservice Chassis pattern and build services on top of a framework that handles these concerns.

* Microservice Chassis
* Externalized Configuration

# Security
* Access Token


# Infrastructure Patterns for Deployment

* SideCar
* Service Mesh
* Service Deployment platform
* Serverless deployment
* Service per VM
* Service per Container
* Serverless deployment
* Multiple Services per host
* Single Service per Host

# Communication Patterns - 

Discovery

* Service Registry
* Server-side discovery
* 3rd party registration
* Client Side Discovery
* Self Registration

# External API

* API Gateway
* Backends for frontends

-------------------------------------------------------------------------------------------------------------

# MicroServices Pattern with example in java book with list of patterns and its page number.

                                                                              List of Patterns
Application architecture patterns
* Monolithic architecture (40)
* Microservice architecture (40)
* Decomposition patterns
* Decompose by business capability (51)
* Decompose by subdomain (54)

Messaging style patterns
* Messaging (85)
* Remote procedure invocation (72)

Reliable communications patterns
* Circuit breaker (78)

Service discovery patterns
* 3rd party registration (85)
* Client-side discovery (83)
* Self-registration (82)
* Server-side discovery (85)

Transactional messaging patterns
* Polling publisher (98)
* Transaction log tailing (99)
* Transactional outbox (98)

Data consistency patterns
* Saga (114)
* Business logic design patterns
* Aggregate (150)
* Domain event (160)
* Domain model (150)
* Event sourcing (184)
* Transaction script (149)

Querying patterns
* API composition (223)
* Command query responsibility segregation (228)

External API patterns
* API gateway (259)
* Backends for frontends (265)

Testing patterns
* Consumer-driven contract test (302)
* Consumer-side contract test (303)
* Service component test (335)

Security patterns
* Access token (354)

Cross-cutting concerns patterns
* Externalized configuration (361)
* Microservice chassis (379)

Observability patterns
* Application metrics (373)
* Audit logging (377)
* Distributed tracing (370)
* Exception tracking (376)
* Health check API (366)
* Log aggregation (368)

Deployment patterns
* Deploy a service as a container (393)
* Deploy a service as a VM (390)
* Language-specific packaging format (387)
* Service mesh (380)
* Serverless deployment (416)
* Sidecar (410)

Refactoring to microservices patterns
* Anti-corruption layer (447)
* Strangler application (432


--------------------------------------------------------------------------------------------------------------

# Applying the microservice architecture pattern language

**Predecessor**– a predecessor pattern is a **pattern that motivates the need for this pattern**. For example, the Microservice Architecture pattern is the predecessor to the rest of the patterns in the pattern language except the monolithic architecture pattern.

**Successor**– a pattern that solves an issue that is introduced by this pattern. For example, if you apply the Microservice Architecture pattern you must then apply numerous successor patterns including service discovery patterns and the Circuit Breaker pattern.

**Alternative**– a pattern that provides an alternative solution to this pattern. For example, the Monolithic Architecture pattern and the Microservice Architecture pattern are alternative ways of architecting an application. You pick one or the other. These relationships provide valuable guidance when using a pattern language. **Applying a pattern creates issues that you must then address by applying successor patterns**. **The selection of patterns continuously recursively until you reach patterns with no successor**. **If two or more patterns are alternatives then you must typically pick just one. In many ways, this is similar to traversing a graph.**

Let’s look at** how you can apply the microservice architecture pattern language to architect your application**. In this post we will look at 3 critical decisions you must make. In later posts, we will look at other important, albeit not quite as critical patterns.

**Decision #1: Monolithic architecture or microservice architecture?**

The first decision you must make is whether to use a Monolithic architecture pattern or the Microservice architecture pattern. If you pick the Microservice architecture pattern you must choose numerous other patterns to deal with the consequences of your decision.

As you can see, there are lots of other patterns that you must apply. Lets look at a couple of choices you must make.

**Decision #2**: How to decompose an application into services?

If you have decided to use the microservice architecture you must define your services. There are two main options,

# Decompose by business capability : https://microservices.io/patterns/decomposition/decompose-by-business-capability.html
# Decompose by subdomain : https://microservices.io/patterns/decomposition/decompose-by-subdomain.html

**Decision #3**: How to maintain data consistency and perform queries?

A key feature of the microservice is the Database per Service pattern. It’s alternative, the Shared Database pattern is essentially an anti-pattern and best avoided. The Database per service pattern dramatically changes how you maintain data consistency and perform queries. You will need to use the Saga pattern. You will often need to implement queries using the Command Query Responsibility Segregation (CQRS) pattern.


# Decompose by business capability** – define services corresponding to business capabilities

**Decompose by business capability Pattern: 

**Problem  **: How to decompose an application into services?

**Solution **: Define services corresponding to business capabilities. A business capability is a concept from business architecture modeling. 
               It is something that a business does in order to generate value. A business capability often corresponds to a business object.

               Order Management is responsible for orders
               Customer Management is responsible for customers
               Business capabilities are often organized into a multi-level hierarchy.


Examples

The business capabilities of an online store include:

**For each business capablities  create equivalent service**

Product catalog management  ------   Product catalog management   Service
Inventory management        ------   Inventory Management Service
Order management            ------   Order management Service
Delivery management         ------   Delivery Management Service

# Resulting Context

This pattern has the following benefits:

Stable architecture since the business capabilities are relatively stable
Development teams are cross-functional, autonomous, and organized around delivering business value rather than technical features
Services are cohesive and loosely coupled

# Issues

There are the following issues to address: How to identify business capabilities?

- requires an understanding of the business
- Good starting points for identifying business capabilities are: 

  **organization structure**  - different groups within an organization might correspond to business capabilities or business capability groups.
  **high-level domain model **- **business capabilities** often correspond to **domain objects**

# Related patterns : The **Decompose by subdomain pattern** is an alternative pattern


# Decompose by subdomain** – define services corresponding to DDD subdomains 

Architecture --> organization --> process
**Microservices Architecture** -----_enables _-----> **small agile, autonomous teams**  ---enables--->  **CICD**

**Context**

You are developing a large, complex application and want to use the microservice architecture. The microservice architecture structures an application as a set of loosely coupled services. The goal of the microservice architecture is to accelerate software development by enabling continuous delivery/deployment.

**Problem**

How to decompose an application into services?


Solution
Define services corresponding to Domain-Driven Design (DDD) subdomains. DDD refers to the application’s problem space - the business - as the domain. A domain is consists of multiple subdomains. Each subdomain corresponds to a different part of the business.

Subdomains can be classified as follows:

Core - key differentiator for the business and the most valuable part of the application
Supporting - related to what the business does but not a differentiator. These can be implemented in-house or outsourced.
Generic - not specific to the business and are ideally implemented using off the shelf software

https://thedomaindrivendesign.io/domains-and-subdomains/

Core or Basic
This is where we must put our best efforts, it is what makes the company work, which brings value to the business, which differentiates the company from competitors, is where the greatest focus is placed.

Auxiliary or Support
It is the Domain that complements the main Domain, without it, its main Domain can not be successful, therefore, it is very important, will require internal development or outsourcing, because there is no solution ready to implement.

Generic
It is typically a ready-made solution, but can also be outsourced or even developed internally. It does not bring a specific rule to your main business, ie in most cases we could hire as a service.



Examples

The subdomains of an online store include:
Have a microservice for each of the sub domains

Product catalog                        ----  product catelog service
Inventory management                   ----  Inventory management service
Order management                       ----  order mgmt service
Delivery management                    ----  delivery mgmt service

The corresponding microservice architecture would have services corresponding to each of these subdomains.

**Resulting Context**

This pattern has the following benefits:

Stable architecture since the subdomains are relatively stable
Development teams are cross-functional, autonomous, and organized around delivering business value rather than technical features
Services are cohesive and loosely coupled

Issues
There are the following issues to address:

How to identify the subdomains? Identifying subdomains and hence services requires an understanding of the business. Like business capabilities, subdomains are identified by analyzing the business and its organizational structure and identifying the different areas of expertise. Subdomains are best identified using an iterative process. Good starting points for identifying subdomains are:

organization structure - different groups within an organization might correspond to subdomains
high-level domain model - subdomains often have a key domain object
Related patterns
The Decompose by business capability pattern is an alternative pattern


# Self-contained service
https://microservices.io/patterns/decomposition/self-contained-service.html

Context 

Consider, the FTGO application, which is an online food delivery application. A client of application creates an order by making an HTTP POST /orders request and expects a response, say, within 600ms. Because the FTGO application uses the microservice architecture, the responsibilities that implement order creation are scattered across multiple services. The POST request is first routed to the Order Service, which must then collaborate with the following services:

Restaurant Service - knows the restaurant’s menu and prices
Consumer Service - knows the state of the Consumer that places the order
Kitchen Service - creates a Ticket, which tells the chef what to cook
Accounting Service - authorizes the consumer’s credit card
The Order Service could invoke each of these services using synchronous request/response. It might, for example, implement the inter-service communication using REST or gRPC.

However, a key drawback of using synchronous request/response is that it reduces availability. That’s because if any of the Order Sevice’s collaborators are unavailable, it will not be able to create the order and must return an error to the client.

**An alternative approach is to eliminate all synchronous communication between the Order Service and its collaborators by using the CQRS and Saga patterns. The Order Service can use the CQRS pattern to maintain a replica of the restaurant menu’s and there by eliminate the need to synchronously fetch data from the Restaurant Service. It can validate the order asynchronously by using the Saga pattern. The Order Service creates an Order in a PENDING state and sends back a response to the POST /order. It then completes the creation of the order by communicating asynchronously with the other services.**


Problem
How should a service collaborate with other services when handling a synchronous request?

Forces
The microservice architecture often distributes the responsibility of handling a request amongst multiple services
An operation is typically required to be highly available with a low response time The availability of an operation is the product of the availabilities of the services that are invoked while handling a request: serviceAvailabilitynumberOfSynchronouslyCollaboratingServices
A service can retry a request to a failed collaborator but this increases response time.

Solution
Design a service so that it can respond to a synchronous request without waiting for the response from any other service.

One way to make a service self-contained is to implement needed functionality as a service module rather than a separate service. We could, for example, merge the Order Service and Restaurant Service.

Example

The Order Service in the FTGO application described earlier is an example of a self-contained service. The createOrder() operation, for example, queries a CQRS replica of data owned by the Restaurant Service to validate and price the order, and then initiates a saga to finish the creation of the order.

Resulting Context
This pattern has the following benefits:

Improved availability and response time
This pattern has the following drawbacks:

Increased cost and complexity of using CQRS
Increased complexity of using sagas
Less straightforward API when using sagas
Larger service due to functionality being implemented in the service instead of as a separate service


Related patterns

Microservice architecture - creates the need for this pattern

Saga - used by a service self-contained to asynchronously maintain data consistency
CQRS - used by a service self-contained to maintain a replica of data owned by other services





























**Completed Patterns**

Motivating Pattern ----------> Solution Pattern
Solution A <----------------> Solution B
General <-------------------- Specific

# Application Architecture Patterns
  
  Microservice architecture  - https://microservices.io/patterns/microservices.html



# Decomposition Patterns

     > Application Patterns
>     
>      Decompose by business capability
>      Decompose by subdomain
>      Self Contained Services
>      Service per team

# Data Patterns

   >   Database Architecture Patterns (Database per service and Shared DB)**
>
>   Database per Service  ---> API Composition <----> CQRS (**API Composition and CQRS , SAGA  are  3 solutions for db per service)

>   For Database per Service we have 2 solutions i.e API Composition and CQRS which are the 2 Querying patterns. 

>   Shared Database.

# Maintaining Data Consistency

* SAGA  

* Domain Event 

* Aggregate

* Domain Event


# UI

* Server-Side page fragment composition

* Client-Side UI composition


# Observablity

* Audit logging

* Application metircs

* Distributed tracing

* Health check API

* Exception tracking

* Log Aggregation

* Log deployments and changes


# Transactional messaging

* Transactional Outbox

* Transaction log failing

* Polling publisher


# Reliability

**Circuit Breaker**

# Communication Style

* Messaging

* Remote Procedure Invocation

* Domain Specific


# Cross cutting concerns

Microservice Chassis

Externalized Configuration

Security

Access Token


# Infrastructure Patterns

# Deployment

SideCar

Service Mesh

Service Deployment platform

Serverless deployment

Service per VM

Service per Container

Serverless deployment

Multiple Services per host

Single Service per Host


# Communication Patterns

# Discovery

Service Registry

Server-side discovery

3rd party registration

Client Side Discovery

Self Registration


# External API

API Gateway

Backends for frontends

# Refactoring to microservicesnew

Strangler Application

Anti-corruption layer - https://microservices.io/patterns/refactoring/anti-corruption-layer.html



**1. Pattern: Decompose by business capability**

**Problem**
How to decompose an application into services?

**Solution**
Define services corresponding to business capabilities.

**2. Pattern: Decompose by subdomain**

**Problem**
How to decompose an application into services?

**Solution**

Define services corresponding to Domain-Driven Design (DDD) subdomains. DDD refers to the application’s problem space - the business - as the domain. A domain is consists of multiple subdomains. Each subdomain corresponds to a different part of the business.

**Subdomains can be classified as follows:**

Core - key differentiator for the business and the most valuable part of the application
Supporting - related to what the business does but not a differentiator. These can be implemented in-house or outsourced.
Generic - not specific to the business and are ideally implemented using off the shelf software

How to identify sub domains?
organization structure - different groups within an organization might correspond to subdomains
high-level domain model - subdomains often have a key domain object


**Pattern: Strangler application**

https://microservices.io/patterns/refactoring/strangler-application.html


# Saga MicroServices Pattern

https://www.youtube.com/watch?v=WnZ7IcaN_JA


2 Types of 

- Choreography (Events based 
	-evey ms registered 

CONS
----
   - Can end up in deadlock if one ms fails
   - lesser events better
   - difficult to test

- Orchestration (Orchestrator is central and it control whole flow)

CONS
----
Single server so it need to have a mapping of each service and it knows all service - tightly coupled breaks
MS.



# Strangler Application Pattern
https://www.youtube.com/watch?v=8h3moilCpQ4
GitHub: https://github.com/TechPrimers or https://techprimers.github.io/

Modernizing app by incrementally developing a new (strangler)
application around the legacy application. The strangler
application has a microservice architecture.


GitHub: https://github.com/TechPrimers or https://techprimers.github.io/

Pattern to migrate monoliths to Microservices

Monolith to modular monoliths - easy to interact within app - easy to navigate in project and we can refactor 
it is easy to migrate modular monoliths to microservices than non modular microservice.

We can take each module and migrate into a strangler application

what is strangler application pattern? - 

monolith to ms case study using an ecomm app



Case Study Ecommerce app
------------------------

Has - UI, Authentication, Products, Carts, Payment, Orders

1) Segregate - Payments first as a seperate microservice and have a database for it and invoke it
from Ecommerence monolith application.

2) Segregate - Orders and have it as a seperate microservice and have a database for it and invoke it from Ecomm monolith app.

3)Segregate - Authentication - 

when all modules of monolith is segregated then 
Auth service needs to be used by all services and UI need to 
communicate with all microservice. 

Add Discovery Service (redirect traffice from UI)

Include API Gateway 



UI --> API Gateway --> DiscoveryService ---> order --DB
					---> product --db

                          Authentication
