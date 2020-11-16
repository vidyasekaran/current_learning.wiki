# REST Architectural Constraints

Below excerpts are from URL : https://restfulapi.net/ (this is a very good resource for all references)

https://restfulapi.net/rest-architectural-constraints/
https://restfulapi.net/security-essentials/

**What is REST - REST is acronym for Representational State Transfer.** It is architectural style for distributed hypermedia systems and was first presented by Roy Fielding in 2000 in his famous dissertation.

Rest Constraints - Rest Architectural Constraints
---------------------------------------------------

REST defines 6 architectural constraints which make any web service – a true RESTful API.

1. **Uniform Interface** - A resource should have only one logical URI, and that should provide a way to fetch related or additional data. It is better to synonymize a resource with a web page. Any single resource should not be too large and contain each and everything in its representation. Whenever relevant, a resource should contain links (HATEOAS) pointing to relative URIs to fetch related information.

   **Keyword :** One uri, HATEOAS

2. **Client Server** - Servers and clients may also be replaced and developed independently, as long as the interface between them is not altered.

**Keyword :** Contract based interface, Loose Coupling.

3. **StateLess** - No client context shall be stored on the server between requests. The client is responsible for managing the state of the application.
Server will treat every request as new. No session, no history.

   **Keyword :** No session , no history.


4. **Cacheable**  - Caching can be implemented on the server or client-side. Caching improving scalability and performance.

   **Keyword:**  - Scalability, Performance.

5. **Layered**  - REST allows you to use a layered system architecture where you deploy the APIs on server A, and store data on server B and authenticate requests in Server C, for example. A client cannot ordinarily tell whether it is connected directly to the end server or an intermediary along the way.

6. **On demand code** (optional) - Well, this constraint is optional. Most of the time, you will be sending the static representations of resources in the form of XML or JSON. But when you need to, you are free to return executable code to support a part of your application, e.g., clients may call your API to get a UI widget rendering code. It is permitted.

"All the above constraints help you build a truly RESTful API, and you should follow them. Still, at times, you may find yourself violating one or two constraints. Do not worry; you are still making a RESTful API – but not “truly RESTful.”


**Rest Resource Naming Guide **

**REST APIs use Uniform Resource Identifiers (URIs) to address resources**. REST API designers should create URIs that convey a **REST API’s resource model** to its potential client developers. When resources are named well, an API is intuitive and easy to use. If done poorly, that same API can feel difficult to use and understand.

The constraint of a **uniform interface **is partially addressed by the combination of URIs and HTTP verbs and using them in line with the standards and conventions.

**In REST**, primary data representation is called **Resource**. Having a strong and consistent REST resource naming strategy – will prove one of the best design decisions in the long term.

**A resource can be a singleton or a collection.** - For example, “customers” is a collection resource and “customer” is a singleton resource (in a banking domain). We can identify “customers” collection resource using the URI “/customers”. We can identify a single “customer” resource using the URI “/customers/{customerId}”.

**A resource may contain sub-collection resources** also. For example, sub-collection resource “accounts” of a particular “customer” can be identified using the URN “/customers/{customerId}/accounts” (in a banking domain). Similarly, a singleton resource “account” inside the sub-collection resource “accounts” can be identified as follows: “/customers/{customerId}/accounts/{accountId}”.

# REST Resource Naming Best Practices - Use nouns to represent resources

**RESTful URI should refer to a resource that is a thing (noun) instead of referring to an action (verb)** because nouns have properties which verbs do not have – similar to resources have attributes. Some examples of a resource are:

For more clarity, let’s divide the resource archetypes into four categories (document, collection, store and controller) **and then you should always target to put a resource into one archetype and then use it’s naming convention consistently**. For uniformity’s sake, resist the temptation to design resources that are hybrids of more than one archetype.


# A REST API is composed of 4 distinct resource archetypes: document, collection, store and controller.

1. **document**  - A document resource is a singular concept that is akin to an object instance or database record. In REST, you can view it as a single resource inside resource collection. 

**Use “singular” name to denote document resource archetype.**

http://api.example.com/device-management/managed-devices/{device-id}

http://api.example.com/user-management/users/{id}

http://api.example.com/user-management/users/admin

2. **Collection** - A **collection resource is a server-managed directory of resources**. Clients may propose new resources to be added to a collection. However, it is up to the collection to choose to create a new resource or not. A collection resource chooses what it wants to contain and also decides the URIs of each contained resource.

**Use the “plural” name to denote the collection resource archetype**.

http://api.example.com/device-management/managed-devices

http://api.example.com/user-management/users

http://api.example.com/user-management/users/{id}/accounts


3. **Store ** - A store is a client-managed resource repository. A store resource lets an API client put resources in, get them back out, and decide when to delete them. A store never generates new URIs. Instead, each stored resource has a URI. The URI was chosen by a client when it was initially put into the store.

Use “plural” name to denote store resource archetype.

http://api.example.com/song-management/users/{id}/playlists

4. **Controller** - A controller resource models a procedural concept. Controller resources are like executable functions, with parameters and return values; inputs and outputs.

Use “verb” to denote controller archetype.

http://api.example.com/cart-management/users/{id}/cart/checkout
http://api.example.com/song-management/users/{id}/playlist/play


**Consistency is the key**

Use consistent resource naming conventions and URI formatting for minimum ambiguily and maximum readability and maintainability. You may implement below design hints to achieve consistency:

1.** Use forward slash (/) to indicate hierarchical relationships**

The forward slash (/) character is used in the path portion of the URI to indicate a hierarchical relationship between resources. e.g.

http://api.example.com/device-management
http://api.example.com/device-management/managed-devices

2. **Do not use trailing forward slash (/) in URIs**

http://api.example.com/device-management/managed-devices/
http://api.example.com/device-management/managed-devices 	/*This is much better version*/

3. **Use hyphens (-) to improve the readability of URIs**

http://api.example.com/inventory-management/managed-entities/{id}/install-script-location  //More readable
http://api.example.com/inventory-management/managedEntities/{id}/installScriptLocation  //Less readable

4. **Do not use underscores ( _ )**

To avoid this confusion, use hyphens (-) instead of underscores ( _ ).

http://api.example.com/inventory-management/managed-entities/{id}/install-script-location  //More readable
http://api.example.com/inventory_management/managed_entities/{id}/install_script_location  //More error prone

5. **Use lowercase letters in URIs**

When convenient, lowercase letters should be consistently preferred in URI paths.

RFC 3986 defines URIs as case-sensitive except for the scheme and host components. e.g.

http://api.example.org/my-folder/my-doc  //1
HTTP://API.EXAMPLE.ORG/my-folder/my-doc  //2
http://api.example.org/My-Folder/my-doc  //3
In above examples, 1 and 2 are same but 3 is not as it uses My-Folder in capital letters.

6. **Do not use file extentions**

File extensions look bad and do not add any advantage. Removing them decreases the length of URIs as well. No reason to keep them.
http://api.example.com/device-management/managed-devices.xml  /*Do not use it*/
http://api.example.com/device-management/managed-devices 	/*This is correct URI*/

**Never use CRUD function names in URIs instead HTTP request methods should be used to indicate which CRUD function is performed**

URIs should not be used to indicate that a CRUD function is performed. URIs should be used to uniquely identify resources and not any action upon them. HTTP request methods should be used to indicate which CRUD function is performed.

HTTP GET http://api.example.com/device-management/managed-devices  //Get all devices
HTTP POST http://api.example.com/device-management/managed-devices  //Create new Device

HTTP GET http://api.example.com/device-management/managed-devices/{id}  //Get device for given Id
HTTP PUT http://api.example.com/device-management/managed-devices/{id}  //Update device for given Id
HTTP DELETE http://api.example.com/device-management/managed-devices/{id}  //Delete device for given Id

**Use query component to filter URI collection**

Many times, you will come across requirements where you will need a collection of resources sorted, filtered or limited based on some certain resource attribute. For this, do not create new APIs – rather enable sorting, filtering and pagination capabilities in resource collection API and pass the input parameters as query parameters. e.g.

http://api.example.com/device-management/managed-devices
http://api.example.com/device-management/managed-devices?region=USA
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ&sort=installation-date





-------------------------------------------------------

# Excerpts from Rest API design rule book
------------------------------------------



