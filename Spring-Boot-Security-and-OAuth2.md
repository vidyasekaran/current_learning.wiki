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


#1.  Spring Security filters and flow when user trying to access an UnSecured Resource prior to login

The flow in and flow out from 1 to 6 and 6 to 1 performing some activity at each stage.


1.     SecurityContext Persistence filter- 
		Flow In - will there be any Security Context already present? No So Create empty SecurtyContextHolder and set in SecurityContext
                Flow out - Check if the SecurityContext is unmodified if yes removes SecurityContext

2.     logout filter - checks if its a logout request? no

3.     Authentication Filter - checks if this is an authentication request?

4.     Remember me Filter - checks if this is a remember me request?

5.     Exception Translation Filter - checks if this is an exception translation filter?

6.     Filter Security Interceptor  --> flow in - checks resource to figure auth required if no  allows acccess.


#2. User trying to access Secured resource prior to login

**In this Scenario the action occurs while control flow return backward**

1.     SecurityContext Persistence filter- Flow In - will there be any Security Context already present? No So Create empty 		SecurtyContextHolder and set in SecurityContext.
                                           Flow out - Check if the SecurityContext is unmodified if yes removes SecurityContext

2.     logout filter - Flow in -  checks if its a logout request? no

3.     Authentication Filter - Flow in - checks if this is an authentication request?

4.     Remember me Filter - Flow in - checks if this is a remember me request?

5.     Exception Translation Filter - Flow in - checks if this is an exception translation filter?
			              Flow out - Authentication Entry redirects to login page.

6.     Filter Security Interceptor  --> flow in - checks resource to figure auth required - Yes, since
       user is not authenticated - it throws AuthenticationException.

NOTE: Since user is not logged in an trying to acess secured resource - "Filter Security Interceptor" throws AuthenticationException and "Exception Translation Filter" redirects it to Login Page.

# 3.  **User Submitting login credentials**

**In this Scenario the action occurs while control flow return backward**

1.     SecurityContext Persistence filter- 
		Flow In - will there be any Security Context already present? No So Create empty SecurtyContextHolder and set in SecurityContext
                Flow out - Check if the SecurityContext is unmodified if yes removes SecurityContext

2.     logout filter - Flow in -  checks if its a logout request? no

3.     Authentication Filter - Flow in - checks if this is an authentication request? Yes - > Now Authentication filter tries to authenticate request by delegating request to a bean "Authentication Manager" ( takes care of authentcation manager). Authentication filter creates an "Authentication" object and tries to invoke AuthenticationManager  which takes Authentication object as input.

Authentication Object created by "Authentication Filter" - prior to invoked AuthenticationManager

Authentication request

class Authentication
Authenticated: False
Principle:Username
Credentials:Password
Authorities:


**Authentication Object after it is authenticated by AuthenticationManager**

Authentication principle

class Authentication
Authenticated: True
Principle:Username
Credentials:
Authorities:Roles e.g. ADMIN


https://docs.spring.io/spring-security/site/docs/4.2.19.RELEASE/apidocs/org/springframework/security/core/Authentication.html

        public interface Authentication extends Principal, Serializable {
	Collection<? extends GrantedAuthority>	getAuthorities() - Set by an AuthenticationManager to indicate the authorities that the principal has been granted.
	Object	getCredentials() - The credentials that prove the principal is correct.
	Object	getDetails() - Stores additional details about the authentication request.
	Object	getPrincipal() - The identity of the principal being authenticated.
	boolean	isAuthenticated() - Used to indicate to AbstractSecurityInterceptor whether it should present the authentication token to the AuthenticationManager.
	void	setAuthenticated(boolean isAuthenticated) - See isAuthenticated() for a full description.
       } 

        public interface AuthenticationManager {
        	Authentication authenticate(Authentication authentication) throws AuthenticationException;
	}

3.a. AuthenticationManager doesnot authenticate user instead it sends the request to "Authencation Provider" 
and this authication provides does the authentication  -- it invokes "UserDetails Service" by calling loadUserByUsername -- returns UserDetails -- its an interface - where we need to configure any of the bean such as 
InMememoryUserDetails or JdbcUserDetailsManager, LdapUserDetailsManager.

3.b. Authentication Filter once it comes 3.a. It loads the SecurityContext with "Authentication Object" which 
is populated with principles and authorities and "Authentication Object" is stored in Thread Local so that current thread can access it.

4.     Remember me Filter - Flow in - checks if this is a remember me request?

5.     Exception Translation Filter - Flow in - checks if this is an exception translation filter?
			              Flow out - Authentication Entry redirects to login page.

6.     Filter Security Interceptor  --> flow in - checks resource to figure auth required - Yes, since
       user is not authenticated - it throws AuthenticationException.

NOTE: Since user is not logged in an trying to acess secured resource - "Filter Security Interceptor" throws AuthenticationException and "Exception Translation Filter" redirects it to Login Page.


# 4. User is trying to hit secured Resource after login with Required Role


In this Scenario the action occurs while control flow return backward

1.     SecurityContext Persistence filter- 
		Flow In - Is there be any Security Context in session already present? Yes So it 
fetches SecurityContext and keeps it in SecurtyContextHolder and it stores it in current "ThreadLocal". So that
services present across different layers "BusinessLogicLayer", "DataAccessLayer" can access "ThreadLocal".
when ever we want securitycontext we can use it from SecurityContextholder.getSecurityContext() looks into "ThreadLocal"

2.     logout filter - Flow in -  checks if its a logout request? no

3.     Authentication Filter - Flow in - 
			       Flow out -

4.     Remember me Filter - Flow in - checks if this is a remember me request?

5.     Exception Translation Filter - Flow in - checks if this is an exception translation filter?
			              Flow out - Authentication Entry redirects to login page.

6.     Filter Security Interceptor  --> flow in - Logged user access try accessing page which needs login role.
					checkes logged in user has admin role --> to check this it invokes
	AccessDecisionManager -- checks admin role and filter security interceptor grants present access is allowed.


# 5.  User is trying to hit secured Resource after login without Required Role i.e Admin

In this Scenario the action occurs while control flow return backward

1.     SecurityContext Persistence filter- 
		Flow In - Is there be any Security Context in session already present? Yes So it 
fetches SecurityContext and keeps it in SecurtyContextHolder and it stores it in current "ThreadLocal". So that
services present across different layers "BusinessLogicLayer", "DataAccessLayer" can access "ThreadLocal".
when ever we want securitycontext we can use it from SecurityContextholder.getSecurityContext() looks into "ThreadLocal"

                Flow out - 

2.     logout filter - Flow in -  checks if its a logout request? no

3.     Authentication Filter - Flow in - 
			       Flow out -

4.     Remember me Filter - Flow in - checks if this is a remember me request?

5.     Exception Translation Filter - Flow in - checks if this is an exception translation filter?
			              Flow out - Authentication Entry redirects to login page.

6.     Filter Security Interceptor  --> flow in - Logged user access try accessing page which needs login role.
					checkes logged in user has admin role --> to check this it invokes
	AccessDecisionManager -- checks admin role is present since loged in user doesnot have admin role 
it throws AccessDeniedException and filter security interceptor grants present access is denied.