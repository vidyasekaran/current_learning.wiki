1. How Java-8 Streams differ from collections?
source : https://www.java2novice.com/java_interview_questions/java-8-streams-vs-collection-framework/

First of all, please note that "Streams are not collections". java.util.stream is introduced to process elements in sequence. Streams are wrappers for collections and arrays. They wrap an existing collection to support operations expressed with lambdas, so you specify what you want to do, not how to do it. Also don't get confused with InputStream, java.util.stream does not have any relationship with InputStream or OutputStreams. java.util.stream are part of functional programming.

Streams differ from collection framework in several ways:

No storage. A stream is not a data structure that stores elements; instead, it conveys elements from a source such as a data structure, an array, a generator function, or an I/O channel, through a pipeline of computational operations.
Functional in nature. An operation on a stream produces a result, but does not modify its source. For example, filtering a Stream obtained from a collection produces a new Stream without the filtered elements, rather than removing elements from the source collection.
Laziness-seeking. Many stream operations, such as filtering, mapping, or duplicate removal, can be implemented lazily, exposing opportunities for optimization. For example, "find the first String with three consecutive vowels" need not examine all the input strings. Stream operations are divided into intermediate (Stream-producing) operations and terminal (value- or side-effect-producing) operations. Intermediate operations are always lazy.
Possibly unbounded. While collections have a finite size, streams need not. Short-circuiting operations such as limit(n) or findFirst() can allow computations on infinite streams to complete in finite time.
Consumable. The elements of a stream are only visited once during the life of a stream. Like an Iterator, a new stream must be generated to revisit the same elements of the source.

2. What are the various ways to obtain Streams in Java-8?
source : https://www.java2novice.com/java_interview_questions/java-8-obtain-streams/
In Java-8, Streams can be obtained in a number of ways. Some examples are:

From a Collection via the stream() and parallelStream() methods.
From an array via Arrays.stream(Object[]).
From static factory methods on the stream classes, such as Stream.of(Object[]), IntStream.range(int, int) or Stream.iterate(Object, UnaryOperator).
The lines of a file can be obtained from BufferedReader.lines().
Streams of file paths can be obtained from methods in Files.
Streams of random numbers can be obtained from Random.ints().
Numerous other stream-bearing methods in the JDK, including BitSet.stream(), Pattern.splitAsStream(java.lang.CharSequence), and JarFile.stream().

3. List Java-8 Streams intermediate operations
source: https://www.java2novice.com/java_interview_questions/java-8-stream-intermediate-operations/

Java 8 Stream intermediate operations return another Stream which allows you to call multiple operations in a form of a query. Stream intermediate operations do not get executed until a terminal operation is invoked. All Intermediate operations are lazy, so they’re not executed until a result of a processing is actually needed. Traversal of the Stream does not begin until the terminal operation of the pipeline is executed.

Here is the list of all Stream intermediate operations:

filter()
map()
flatMap()
distinct()
sorted()
peek()
limit()
skip()

4. List Java-8 Streams terminal operations.
source : https://www.java2novice.com/java_interview_questions/java-8-stream-terminal-operations/

Java-8 Stream terminal operations produces a non-stream, result such as primitive value, a collection or no value at all. Terminal operations are typically preceded by intermediate operations which return another Stream which allows operations to be connected in a form of a query.

Here is the list of all Stream terminal operations:

toArray()
collect()
count()
reduce()
forEach() - its a consumer.
forEachOrdered()
min()
max()
anyMatch()
allMatch()
noneMatch()
findAny()
findFirst()

5. Difference between map and flatMap methods in Java 8

Answer:
Both map and flatMap can be applied to a Stream<T> and they both return a Stream<R>. The difference is that the map operation produces one output value for each input value, whereas the flatMap operation produces an arbitrary number (zero or more) values for each input value. This is reflected in the arguments to each operation.

The map operation takes a Function, which is called for each value in the input stream and produces one result value, which is sent to the output stream.

The flatMap operation takes a function that conceptually wants to consume one value and produce an arbitrary number of values. 

source : https://www.java2novice.com/java_interview_questions/java-8-map-flatmap-differences/

https://www.java2novice.com/java_interview_questions/java-8-closure-lambda-diff/

6. What is the difference between Closure and Lambda in Java 8?

Lambdas are a language construct (anonymous functions), closures are an implementation technique to implement first-class functions (whether anonymous or not).

A lambda is just an anonymous function - a function defined with no name. In some languages, they are equivalent to named functions. In fact, the function definition is re-written as binding a lambda to a variable internally. In other languages, like Python, there are some (rather needless) distinctions between them, but they behave the same way otherwise.

A closure is a function that is evaluated in its own environment, which has one or more bound variables that can be accessed when the function is called. They come from the functional programming world, where there are a number of concepts in play. Closures are like lambda functions, but smarter in the sense that they have the ability to interact with variables from the outside environment of where the closure is defined.

Source : https://www.java2novice.com/java_interview_questions/

7. Does Java 8 Lambda supports recursive call?
In general, Lambda implementations are mostly anonymous functions. In recursion, a method calls itself. Since anonymous function doesnot have a name, it cannot be called by itself. That means an anonymous Lambda can not be called by itself. But if we have a Lambda function declaration as a member variable or class variable, Java 8 supports recursion with Lambda functions. Java 8 does not support Lambda function declaration with local variable.

8. REST - rest is an architecture based web service, which stands for representational state transfer and it uses different URIs to expose business logic. REST uses the HTTP methods like Get for read only access to resource, put to create new resources, Delete to remove the resource, Post to update or create a new resource, and Options to get supported operations on a resource. In REST, all the contents like text files, videos, images and HTML pages are treated as resources that are provided by the server. The REST client accesses and modifies them. REST uses different resource representation like Jason,XML and text. 

9. How RESTFUL is the API?

We have Leonard Richardson maturity model to answer this question.

It states the api is categorised in 4 levels - 0,1,2 and 3. 

Level 0 or swamp or pox - states that there is one URI; the request body contains all the details and uses plain old XML.

Level 1 - is the starting point of REST and it has individual URIs for each resource. If we introduce different HTTP methods to do different operations on the resource URI, then it is called level 2.

Finally if one implements HATEOS, i.e the responses have links to further information that the client can use, the api is said to be level 3. 

10. What is cloud computing?

https://azure.microsoft.com/en-in/overview/what-is-cloud-computing/

Simply put, cloud computing is the delivery of computing services—including servers, storage, databases, networking, software, analytics, and intelligence—over the Internet (“the cloud”) to offer faster innovation, flexible resources, and economies of scale. You typically pay only for cloud services you use, helping lower your operating costs, run your infrastructure more efficiently and scale as your business needs change.

10. What is cloud?

in simple terms is the delivery of computing services over the Internet.
You will find there are different ways to deploy cloud resources. Options for deployment include public, private and hybrid cloud. All three scenarios provide similar benefits, including cost-effectiveness, performance, reliability and scale—but which deployment method you choose depends on your business needs.

10. What are private, public and hybrid clouds?

Public cloud - With a public cloud, all hardware, software and other supporting infrastructure is owned and managed by the cloud provider. You access these services and manage your account using a web browser.

Public clouds are owned and operated by a third-party cloud service providers, which deliver their computing resources like servers and storage over the Internet. Microsoft Azure is an example of a public cloud.

Private cloud
A private cloud refers to cloud computing resources used exclusively by a single business or organisation. A private cloud can be physically located on the company’s on-site datacenter. Some companies also pay third-party service providers to host their private cloud. A private cloud is one in which the services and infrastructure are maintained on a private network.

Hybrid cloud
Hybrid clouds combine public and private clouds, bound together by technology that allows data and applications to be shared between them. By allowing data and applications to move between private and public clouds, a hybrid cloud gives your business greater flexibility, more deployment options and helps optimise your existing infrastructure, security and compliance.

