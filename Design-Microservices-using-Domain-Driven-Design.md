Spring Cloud Stream internally uses spring integration as per udemy course - Spring microservices indepth using domain driven design - 

Section 4 : Domain Driven Design

Documentation
-------------

D:\Udemy_springms_domaindrivendesign\micro-2020-april\micro-2020-april\micro-lab-docs\ddd

Domain Driven Design


1. Identify our Problem Space or Business Domains - example: AutoLoans
2. Identify SubDomains  based on biz capabilities for Autoloans - Orginations, servicing, collection

orginations - take care of new new autoloans
servicing - generating monthly billing for loans etc
collection subdomain - default in billing.


3. come up with Bounded contxt - design solutions to identified Sub domains.

 A monolith will have one bounded context for all our subdomains
whereas  microservices can have one bounded context per subdomain.

4. Identify Domain Model - impl of the core business logic within a specific bounded context.

Biz to technical mapping of domain model

Business Entities   -   Aggregates/Entities/Value Objects
Business Rules      -   Domain Rules
Business Flows      -   Sagas
Business Operations -   Command/Queries
Business Events     -   Events


Aggregate - which takes care of transaction boundaries..

Order - > multi OrderLineItem - u cannot directly update OrderLineItem (u validate biz rule etc so 
this ORder class takes care of txn boundaries so this is Aggregate.
Refernces to other objects are through datbase primary key not object reference.

biz rule - we cannot add item from 2 different resutrants.


3. Entities have idenfitier but cannot exist independ of agrregate

aggregate = principal identifier of our bounded context
entity = secondary identifier of bounded context, dies when root aggregate dies.

Value - hae no identity and are easliy replicable within an instance of root aggregarte or an entity.



4. Identify Domain Rules - pure biz rule - assist aggregate for any kind of biz logic
execution within scope of bounded context.

5. Identify commands and queires - represents any kind of operations within
bounded context which either effect the state of aggregate/entity or query the state
of the aggregate/entity.

Update or Select - 

6. when a state changes in our bounded context we need to notify other bounded contexts
using Events..


sagas are biz process / workflows within our business domain.

Sagas react to multiple business events across bounded contexts and "orchestrate the
business process" by coordinating interactions among these bounded contexts.

One Saga can go into more than one bounded context  i.e

Saga go thru Orgination to service...

