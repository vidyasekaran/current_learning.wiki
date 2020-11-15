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
