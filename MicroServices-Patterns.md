****https://microservices.io/****

**Completed Patterns**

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

