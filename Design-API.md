# REST Architectural Constraints

https://restfulapi.net/rest-architectural-constraints/

# Architectural Constraints
---------------------------

**REST defines 6 architectural constraints which make any web service – a true RESTful API.**

1. **Uniform Interface** - A resource should have only one logical URI, and that should provide a way to fetch related or additional data. It is better to synonymize a resource with a web page. Any single resource should not be too large and contain each and everything in its representation. Whenever relevant, a resource should contain links (HATEOAS) pointing to relative URIs to fetch related information.

**Keyword :** One uri, HATEOAS


2. **Client Server** - Servers and clients may also be replaced and developed independently, as long as the interface between them is not altered.

**Keyword :** Contract based interface, Loose Coupling.


3. **StateLess** - No client context shall be stored on the server between requests. The client is responsible for managing the state of the application.
Server will treat every request as new. No session, no history.

**Keyword :** No session , no history.


4. **Cacheable**  - Caching can be implemented on the server or client-side. Caching improving scalability and performance.

**Keyword :**  - Scalability, Performance.


5. **Layered **  - REST allows you to use a layered system architecture where you deploy the APIs on server A, and store data on server B and authenticate requests in Server C, for example. A client cannot ordinarily tell whether it is connected directly to the end server or an intermediary along the way.



6. **On demand code ** (optional) - Well, this constraint is optional. Most of the time, you will be sending the static representations of resources in the form of XML or JSON. But when you need to, you are free to return executable code to support a part of your application, e.g., clients may call your API to get a UI widget rendering code. It is permitted.

"All the above constraints help you build a truly RESTful API, and you should follow them. Still, at times, you may find yourself violating one or two constraints. Do not worry; you are still making a RESTful API – but not “truly RESTful.”



# 


-------------------------------------------------------

file:///E:/techbooks/REST%20API%20Design%20Rulebook%20(%20PDFDrive%20).pdf

Excerpts of book REST API rule book is below.




https://www.youtube.com/watch?v=_YlYuNMTCc8 - experts below
API - a function that external people can call, and it is just a contract not how you are going to do it but what it is doing to do.

API have function name, parameters, return type and exceptions it can throw.

List<Admin> getAdmin(String groupId)

error - group doesnot exist / group is deleted.
returns List of Admins if all goes well.

Check list
----------

1. What it do example getAdmin
2. What do i need to pass as input (ex: groupId)
3. Naming is important as to what api returns
4. don't take additional parameters unless absoulely necessary - taking additional param might change action. If additional parameters will avoid
invoking multiple functions then its forgivable.
5. Give what is expected not more
6. while thinking about exceptions think about the responsiblity of our service and what exceptions are expected.
we need to define the name of the function based on action it does


POST  www.gkcstech/chat-messaging/admin/v1
GET   www.gkcstech/chat-messaging/admin/v1/groupId="123"

filter condition
----------------

{
    "groupID":123
}

where is this api call going  - www.gkcstech.
model - chat-messaging that contains function like admin
functions to call - admin
version - v1


HTTPVerb  - routing/domain/version