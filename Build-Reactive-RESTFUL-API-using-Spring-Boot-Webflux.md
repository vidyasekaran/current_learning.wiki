the core modules that will be dealt here are:

reactor-core
reactor-test
reactor-netty

code copied - D:\Udemy_Reactive_SpringBootWebFlux_dilip
git : https://github.com/vidyasekaran/Teach-ReactiveSpring.git


core lib for project reactor
impl of reactive streams spec
java 8


reactive streams spec
---------------------

Flux and Mono are 2 classes dealt in project reactor

Flux - represents 0 to N element.
Mono - represents 0 to 1 element.

When to use mono and flux

Flux - 

one way to create Flux usually data come from DB

Here we are concatting flux to all elements in just and printing in console

Flux.just("Spring", "spring boot","reactive")
.map(s -> s.concat("flux"))
.subscribe(System.out::println);


project reactor flux