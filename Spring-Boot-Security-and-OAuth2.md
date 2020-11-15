UnderStanding Spring Security and how it uses its filters
----------------------------------------------------------

1.Request comes to Dispatcher Servlet and routed there but we want to handle user login much before that so spring security uses Filters.

2.There are many filters takes care of each aspect as such Authentication, Authroziation, cross site request forgery, remeber me functionality - a chain.

3. There are chain of such filters each can be used to 1.google auth   2. github auth etc..

4. In spring security DelegatingFilterProxy ------- delegates to -----> FilterChainProxy ------delegates to -------> Chain of filters (Authentication, Authroziation...)

5. Principle is a logged in device or user , this Principle object is created once user is sucessfully authenticated which contains logged in user.

6. One Principle can have multiple authorities. We can think Authorities as Roles.

7. Spring Security uses  "Principle"  and "Authorities" to construct "Authentication" object. 

8. Security Context holds  "Authentication" object.

9. HttpSession hold the "Security Context" object.

10. Once User is created only  Step 5 to 9 happens...

11. One of the "chain of filters" ---Checks the SecurityContext present in httpsession and ensures user is logged in. 

Flow
----

DelegatingFilterChainProxy ----------> FilterChainProxy ----> Chain of Filters ----> "Dispatcher Servlet" ----->  

**Securing an application**

1. In pom.xml  add  "spring-boot-starter-security" and restart app - applcation will print "password on console" and  restart application. the app will redirect you to login page where you will need to provide username and password to login. 

login :  user
password : password got when app restarted

2. I dont want random user name and password -  Add below config  in application.yml

spring:
  security:
    user:
      name:siva
      password:secret


# Spring Security filters and flow when user trying to access an UnSecured Resource prior to login

The flow in and flow out from 1 to 6 and 6 to 1 performing some activity at each stage.


1.     SecurityContext Persistence filter- 
		Flow In - will there be any Security Context already present? No So Create empty SecurtyContextHolder and set in SecurityContext
                Flow out - Check if the SecurityContext is unmodified if yes removes SecurityContext

2.     logout filter - checks if its a logout request? no

3.     Authentication Filter - checks if this is an authentication request?

4.     Remember me Filter - checks if this is a remember me request?

5.     Exception Translation Filter - checks if this is an exception translation filter?

6.     Filter Security Interceptor  --> flow in - checks resource to figure auth required if no  allows acccess.


# User trying to access Secured resource prior to login

In this Scenario the action occurs while control flow return backward

1.     SecurityContext Persistence filter- 
		Flow In - will there be any Security Context already present? No So Create empty 		SecurtyContextHolder and set in SecurityContext
                Flow out - Check if the SecurityContext is unmodified if yes removes SecurityContext

2.     logout filter - Flow in -  checks if its a logout request? no

3.     Authentication Filter - Flow in - checks if this is an authentication request?

4.     Remember me Filter - Flow in - checks if this is a remember me request?

5.     Exception Translation Filter - Flow in - checks if this is an exception translation filter?
			              Flow out - Authentication Entry redirects to login page.

6.     Filter Security Interceptor  --> flow in - checks resource to figure auth required - Yes, since
       user is not authenticated - it throws AuthenticationException.

NOTE: Since user is not logged in an trying to acess secured resource - "Filter Security Interceptor" throws AuthenticationException and "Exception Translation
Filter" redirects it to Login Page.