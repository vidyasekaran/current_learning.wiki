Software Architecture : REST API Design - The Complete Guide - Udemy - Memi Lavi

What is API?

Application programming interface -

A set of clearly defined methods of communication among various components.


Interface part - User interface and Application Programming Inteface


UI is exposed for humans and they understand it where as API's is exposed for the software programs and the programs understand it well.


Example : 

a. UI - Any Browser based Portals or thin client.
b. API

GET /account HTTP/1.1
Content-Type: application/json
Host: apigateway.us-east1.amazonaws.com


User Interface is a visual representation of the content that you are looking at

Same is true for application 


How it works
------------

User Mgmt Service -----get users orders-----> API | orders Mgmt service

                                              (Exposing an API)
 

...
 

API Types
---------

Operating system
-----------------

My App  to access file system, network device it need to ask OS

My APP need to ask Operating System API such as  Win32API for filesystem and network device.


Library
-------

My APP uses  Logging Library (this library expose "Logging API" which is used
by my app. both these are within same process)

Remote
--------

----------------------------- 
                            |-------Proprietary Protocol-----|             
User Component |Orders Proxy|--------------Network-----------| Order Component
------------------------------                               -------------------

User Component and order component should use same platform.

Example : DCOM, .Net Remoting, Java RMI
Uses proprietary protocol.

Web API
--------

My Web App  uses Internet and access other Web app

------------
My WebApp   |-------comm. using standard protocol--------> WebApi | Weather Web App
-------------

Any platform / OS / Language

My Webapp can be .Net and Weather WebApp  Java



# Importance of API
-------------------

Extend reach of our API
Monetize



# Why Do you need a Well-Designed API?

i.   Your developers are customers
ii.  They have alternatives
iii. Your API should be easy to use and consistent


Web APIs

a. WebAPI's are Platform Agnostic

.Net app can call Python

b. Standard protocols over HTTP

c. Usually request/response based

HTTP request and HTTP Response


Web API's are mainly differentiated by

 - Request Format
 - Request Contents
 - Response Format
 - Response Contents


Various Types or Web APIs

- Soap (Simple object access protocol) 
  -- XML based, 
  -- RPC style request-response (client call very specific method)
  -- Extensible meaning it can be extended for routing,authentication,federation 

<?xml version="1.0"?>
<soapenv:Envelope
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xmlns:xsd="http://www.w3.org/2001/XMLSchema"
   xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:ser="http://www.herongyang.com/Service/">
   <soapenv:Header/>
   <soapenv:Body>
      <ser:GetStockPrice>
	 <ser:StockName>IBM </ser:StockName>
         </ser:GetStockPrice>
   </soapenv:Body>
</soapenv:Envelope>



REST  (Representational State Transfer)

Designed in 2000 by Roy Fielding

URL + JSon based - you send url and get json

Defacto standard for APIs

Message Style - we just calling URL and passing message, the URL endpoint should 
be able to understand what to do with this message and then pass it long and return
us a response.

NOTE: We are not calling any specific method here like SOAP.


GraphQL

facebook developed in 2015,
Enables very flexible querying, updating and subscribing to data changes
Json in and out

Request  

query{  -- query
 posts{ -- what we query ie post
  id    -- fileds we want
  title
  body
  author{    
    name  -- we need name alone in author 
  |
  }
}


Response

{
 "data" :{
   "posts" : [
    {
      "id" :"1",
      "title":"why ....",
      "body":"this is published...",
      "author" :{
        "name":"Memi"
      }
    }
}

Author name is stored in someother table.


GraphQL 

Very flexible, requires upfront dev effort, require perf optimization,
gain groud (ie github - sees developers need only specific fields not all)


gRPC
----

google developed in 2015, using HTTP/2 we can implement full duplex
uses Protobuf (message format we can use generators to generate clients and servers)
supports bi-directional * streaming messaging


service HelloService{
  rpc SayHello(HelloRequest) returns (HelloResponse);
}

message HelloRequest{
   string greeting=1;
}

message HelloResponse{
   string reply=1;
}

serialization/deserialization is taken care by it
quite performant, not widely used yet, requires specialized libraries at both ends



what is REST?

















Authentication and Authorization

Your api is not public
only authorized users need to access it
Authentication -  who is the user
Authorization - what he is allowed to do

API itself wont perform authentication and authorization

OAuth2 does it - 

Client App -  Resource Server (API)  -  Authorization server (github,feedly etc)



1. client app access api without security creds to resource api server
2. resource api server redirects client app users to authorization server 
3. authorization server asks user to grant permission and returns token to client app.
4. client app sends access token to resource server (api) and client app is allowed access.


     -----------       Redirects user to
     Client App |  ----------------------> |  Authorization Server
     -----------|  <---------------------- |
       |                Returns access token    
       |
access API     | send access token   
anonymously    | 
       |

Resource Server (API)



App Registration

- Authorization Server should be familiar with Resource server(API)
- Resource Server must register itself with Authorization server


App Registration with github  (https://github.com/settings/applications/new)

User to provide basic detail and Authorization callback URL (This url the 
authorization server will call after authorizing the user)
Authorization sever provides - ClientId and Client Secret.

client should pass ClientId and Client Secret to authorization server so that
Authorization server identifies the client app.




the JWT
-------

json web token
---------------
Once authenticated by authorization server you can check role and user identify in table and verfiy whether he is allowed aceess or not.

this token is returned by Authorization server to resource api server which
contains data the resource server needs in order to authenticate the user
(the data contain "who is the user is and what he is allowed to do" )

jwt sections - header, payload, Signature

header - type of token (jwt)

{ "alg":"Hs256","typ":"JWT"}


Payload - contain data on the user and role (Have a role based access in API and you have a role in payload). Once u know how is the user then you can have users role
in database table to check and allow access...

{
  "sub" :"234",
  "name" :"john",
  "admin" :true

}

Signature: 

3 parts , Base64, concatenated  with  header.payload.secret

based on secret we can make sure the data is tampered or not




the Oauth2 flow

Client App sends "access token" - the resource server api checks the signature
and reads the payload. 

JWT to be sent to API with Authorization : bearer header 
if an API requires JWT basedon which authorization is performed then 

JWT should be sent with Authorization: bearer header 

should be sent as header and not best practise to send it via body or request parameter 

GET /resource HTTP/1.1
Host: Server.example.com
Authorization: Bearer mF_9.B5f-4.1J9M
