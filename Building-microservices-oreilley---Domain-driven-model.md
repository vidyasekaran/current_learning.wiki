Building microservices oreilley - designing fine grained systems - Sam NewMan


Read chap 3 how to model microservices - define boundary of microservice using technique from domain driven design to help focus our thinking.

Further reading 

The canonical source for DDD is Eric Evans's book. It isn't the easiest read in the software literature, but it's one of those books that amply repays a substantial investment. Bounded Context opens part IV (Strategic Design).

Vaughn Vernon's Implementing Domain-Driven Design focuses on strategic design from the outset. Chapter 2 talks in detail about how a domain is divided into Bounded Contexts and Chapter 3 is the best source on drawing context maps.

I love software books that are both old and still-relevant. One of my favorite such books is William Kent's Data and Reality. I still remember his short description of the polyseme of Oil Wells.

Eric Evans describes how an explicit use of a bounded context can allow teams to graft new functionality in legacy systems using a bubble context. The example illustrates how related Bounded Contexts have similar yet distinct models and how you can map between them.

Techniques in domain driven models these are used to break monolith into microservices

Bubble context is a way to get started with ddd
https://domainlanguage.com/wp-content/uploads/2016/04/GettingStartedWithDDDWhenSurroundedByLegacySystemsV1.pdf

Multiple canonical models
https://martinfowler.com/bliki/MultipleCanonicalModels.html

Bounded context
https://martinfowler.com/bliki/BoundedContext.html
