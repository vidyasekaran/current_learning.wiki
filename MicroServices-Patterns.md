****https://microservices.io/****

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
