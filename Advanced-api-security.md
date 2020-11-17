# **Chapter 1: Managed Api**

The book explains in depth how to secure APIs, from traditional HTTP Basic Authentication to OAuth 2.0 and the standards built around it, such as OpenID Connect, User Managed Access (UMA), and many more. JSON plays a major role in API communication. Most of the APIs developed today support only JSON, not 
XML. This book also focuses on JSON security. JSON Web Encryption (JWE) and JSON Web Signature (JWS) are two increasingly popular standards for securing JSON messages. The latter part of this book covers JWE and JWS in detail.

The world is more connected than ever. You can log in to Yahoo! with Facebook credentials, share photos from Instagram in Facebook, share a location from Foursquare in Twitter, and publish tweets to your Facebook wall. The list of connections is limitless. All this is made possible only because of public APIs, which have proliferated in the last couple of years. In 2013, 90% of Expedia’s business was coming through its API. Salesforce generates almost 50% of its annual $3 billion in revenue through APIs. APIs have become the coolest way of exposing business functionalities to the outside world.

**API vs. Managed API**

The Twitter API can be used to tweet, get timeline updates, list followers, update profiles, and do many other things. None of these operations can be performed anonymously—you need to authenticate first. Let’s take a concrete example (you need to have cURL installed to try this, or you can use the Chrome Advanced REST client browser plug-in):

curl https://api.twitter.com/1.1/statuses/home_timeline.json

This API is supposed to list all the tweets published by the authenticated user and his or her followers. If you just invoke it, it returns an error code, specifying that the request isn’t authenticated:
{"errors":[{"message":"Bad Authentication data","code":215}]}

All the Twitter APIs are secured for legitimate access with OAuth 1.0 (which is discussed in detail in Chapter 6). Even with proper access credentials, you can’t invoke the API as you wish. Twitter enforces a **rate limit ** on each API call: within a given time window, **you can only invoke a Twitter API a fixed number of times.** This precaution is required for all public-facing APIs to minimize any **possible denial of service (**DoS**) attacks (flooding).** In addition to securing and rate-limiting its APIs, Twitter also closely monitors them. Twitter API Health (https://dev.twitter.com/status) shows the current status of each API. Security, rate limiting (**throttling**), and monitoring are key aspects of a managed business API. It also must have the ability to scale up and down for high availability based on traffic.

Life-cycle management is another key differentiator between a naked API and a managed API. A managed API has a life cycle from its creation to its retirement. A typical API life cycle might flow through Created, Published, Deprecated, and Retired stages, as illustrated in Figure 1-3. To complete each life-cycle stage, there can be a checklist to be verified. For example, to promote an API from Created to Published, you need to make sure the API is secured properly, the documentation is ready, throttling rules are enforced, and so on. A naked business API, which only worries about business functionalities, can be turned into a managed API by building these quality-of-service aspects around it.

https://helpx.adobe.com/coldfusion/api-manager/throttling-and-rate-limiting.html

**Api throttling rules**: Throttling is a process that is **used to control the usage of APIs by consumers during a given period**. You can define throttling at the **application level and API level**. Throttling limit is considered as **cumulative at API level**. For example, you can limit the number of total API requests as **10000/day**.

**Summary**

This chapter discussed the evolution of APIs and how managed APIs are different from naked APIs. Most cloud service providers today expose public managed APIs. The later part of the chapter focused on building two examples around Twitter and Salesforce APIs. In the next chapter, we will take a closer look at the basic principles everyone should know when doing a security design.



# Chapter 2: Security by Design

Security isn’t an afterthought. It has to be an integral part of any development project and also for APIs. It starts with
requirements gathering and proceeds through the Design, Development, Testing, Deployment, and Monitoring phases.

# **Design Challenges**

Security brings a plethora of challenges into system design. It’s hard to build a 100% secured system, at least in theory.
The only thing you can do is to make the attacker’s job harder.

**User Comfort** - A password has to have more than 20 characters, with mandatory uppercase and lowercase letters, numbers,
and special characters. Who on Earth is going to remember their password? Either you’ll write it on a piece of paper
and keep it in your wallet, or you’ll add it as a note in your mobile device. Either way, you lose the ultimate objective
of the strong password policy

**Performance** - Performance is another key criterion. What is the cost of the overhead you add to your business operations to protect
them from intruders? Say you have an API secured with a key, and each API call must be digitally signed. If the key is
compromised, an attacker can use it to access the API. How do you minimize the impact? You can make the **key valid**
**only for a very short period**; so, whatever the attacker can do with the stolen key is limited to its lifetime. What kind
of impact will this have on legitimate day-to-day business operations? Each API call should first check the validity 
period of the key and, if it has expired, make another call to the authorization server to generate a new key. **If you**
**make the lifetime too short, then for each API call, there will be another call to the authorization server to generate a**
**new key.** That **kills performance—but drastically reduces the impact of an intruder getting access to the API key**.

**Weakest Link** - A proper security design should include all the communication links in the system. **Your system is no stronger than its**
**weakest link**. In 2010, it was discovered that since 2006, a gang of robbers equipped with a powerful vacuum cleaner
had stolen more than 600,000 euros from the Monoprix supermarket chain in France. The most interesting thing was
the way they did it. **They found out the weakest link in the system and attacked it**. To transfer money directly into the
store’s cash coffers, cashiers slid tubes filled with money through **pneumatic suction pipes**. **The robbers realized that it**
**was sufficient to drill a hole in the pipe near the trunk and then connect a vacuum cleaner to capture the money**. _They_
_didn’t have to deal with the coffer shield._

**Defense in Depth** - **A layered approach is preferred for any system being tightened for security. This is also known as defense in depth.**
Most international airports, which are at a high risk of terrorist attacks, follow a layered approach in their security
design. On November 1, 2013, a man dressed in black walked into the Los Angeles International Airport, pulled
a semi-automatic rifle out of his bag, and shot his way through a security checkpoint, killing a TSA screener and
wounding at least two other officers. **This was the first layer of defense. In case someone got through it, there has to be**
**another to prevent the gunman from entering a flight and taking control.** If there had been a security layer before the
TSA, maybe just to scan everyone who entered the airport, it would have detected the weapon and probably saved the
life of the TSA officer. **The number of layers and the strength of each layer depend on which assets you want to protect and the threat**
**level associated with them.** Why would someone hire a security officer and also use a burglar alarm system to secure
an empty garage?

**Insider Attacks**- **Insider attacks are less powerful and less complicated, but highly effective.** From the confidential US diplomatic
cables leaked by WikiLeaks to Edward Snowden’s disclosure about the National Security Agency’s secret operations,
are **all insider attacks**. **Both Snowden and Bradley Manning were insiders who had legitimate access to the**
**information they disclosed.** Most organizations spend the majority of their security budget to protect their systems
from external intruders; but approximately **60% to 80% of network misuse incidents originate from inside the network**,
according to the Computer Security Institute (CSI) in San Francisco.

**Security by Obscurity** : **Kerckhoffs, Principle emphasizes that a system should be secured by its design, not because the design is unknown**
**to an adversary**.** Microsoft’s NTLM design was kept secret for some time**, but at the point (to support interoperability
between Unix and Windows) Samba engineers reverse-engineered it, they discovered **security vulnerabilities caused**
**by the protocol design itself**. **In a proper security design, it’s highly recommended not to use any custom-developed**
**algorithms or protocols**. Standards are like design patterns: they’ve been discussed, designed, and tested in an open
forum. Every time you have to deviate from a standard, should think twice—or more.

# Design Principles

Jerome Saltzer and Michael Schroeder produced one of the most widely cited research papers in the information
security domain.2 The paper, “**The Protection of Information in Computer Systems,” put forth eight design principles**
**for securing information in computer systems, as described in the following sections**.

**Least Privilege** - The principle of least privilege states that an entity **should only have the required set of permissions** to perform the
**actions for which they are authorized, and no more**. Permissions can be added as needed and should be revoked when no longer in use. 
This limits the damage that can result from an accident or error.

**Fail-Safe Defaults** - **This principle highlights the importance of making a system safe by default**. A user’s default access level to any
resource in the system should be “**denied**” unless they’ve been granted a “**permit**” explicitly. The **Java Security Manager implementation** follows this **principle—once engaged**, **none of the components in the system can perform **any privileged operations **unless explicitly permitted**.

**Economy of Mechanism**- **This principle highlights the value of simplicity**. The design should be as simple as possible. **All the component**
**interfaces and the interactions between them should be simple enough to understand**.

**Complete Mediation **- With complete mediation, a** system should validate access rights to all its resources to ensure that they’re allowed**.
Most systems do this once at the entry point to **build a cached permission matrix**. Each subsequent operation validates the resource permission 
against the **permission matrix**. If the access level to a** given resource is being revoked**, but that **isn’t reflected in the permission matrix**, 
**it would violate this principle**.

**Open Design** - This principle highlights the _importance of building a system in an_ **open manner—with no secret, confidential**
**algorithms**. This is the** opposite of security by obscurity**, discussed earlier in the section “Design Challenges.”

**Separation of Privilege** - **The principle of separation of privilege states that granting permissions to an entity should not be purely based on**
**a single condition**. For example, say a reimbursement claim can be submitted by any employee but can only be approved by the manager. What if the manager wants to submit a reimbursement? According to this principle, the **manager should not be granted the right to approve his or her own reimbursement claims**.

**Least Common Mechanism -** The principle of least common mechanism concerns **the risk of sharing state among different components**. If one can
corrupt the shared state, it can then corrupt all the other components that depend on it. 

**Psychological Acceptability** - The principle of psychological acceptability states that** security mechanisms should not make the resource more**
**difficult to access than if the security mechanisms were not present**. Microsoft introduced **Information Cards** in 2006 as a new paradigm for **authentication to fight against phishing**. But the **user experience was bad**, with a high setup cost, for people who were addicted to username/password-based authentication. It went down in history as another **unsuccessful initiative from Microsoft**












