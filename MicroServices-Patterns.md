****https://microservices.io/****

**Completed Patterns**

Motivating Pattern ----------> Solution Pattern
Solution A <----------------> Solution B
General <-------------------- Specific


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
