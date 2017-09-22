MicroServices:
* Microservices are distributed, loosely coupled services that carry out a small number of well-defined tasks.
* allow you to take a large application and decompose it into easy-tomanage components with narrowly defined responsibilities.

Monolithic Architecture:
* application is delivered as a single deployable software artifact.
* All the UI (user interface), business, and database access logic are packaged together into a single application artifact and deployed to an application server.
* Every time any changes to made to an application it had to be rebuilt,retested and redeployed.

Microservice Development patterns:- 

Core MicroServices pattern : (Spring Boot)
Configuration Management : (Spring Cloud Config)
Asynchronous Messaging : - (Spring Cloud Stream):-
* allows you to easily integrate lightweight message processing into your microservice.
* Using Spring Cloud Stream, you can build intelligent microservices that can use asynchronous events as they occur in your application. 
* With Spring Cloud Stream, you can quickly integrate your microservices with message brokers such as RabbitMQ.

Microservice routing patterns:-
 - deal with how a client application that wants to consume a microservice discovers the location of the service and is routed over to it.
 Service Discovery:- (Netflix Eureka)
 * abstract away the physical location of the service from the client.
 * uses logical name rather than a physical locations for client to communicate.
 * also handles registration and deregistration of service instances as they started up and shutdown.
 
 Service routing:- (Netflix Zuul)
 * provide a single entry point for all of your services so that security policies and routing rules are applied uniformly to multiple services and service instances in your microservice applications.
 * Zuul is a service gateway that proxies service requests and makes sure that all calls to your microservices go through a single “front door” before the targeted service is invoked.
 
Microservice client resiliency patterns:-
*  how you prevent a problem in a single service (or service instance) from cascading up and out to the consumers of the service.

Client-side load balancing :- (Netflix Ribbon)
* How do you cache the location of your service instances on the service client so that calls to multiple instances of a microservice are load balanced to all the health instances of that microservice?

Circuit breakers pattern:- (Netflix Hystrix)
* ensures that a service client does not repeatedly call a failing service. Instead, a circuit breaker "fails fast" to protect the client.

Fallback pattern— (Netflix Hystrix)
* When a service call fails, how do you provide a “plug-in” mechanism that will allow the service client to try to carry out its work through alternative means other than the microservice being called.

Bulkhead pattern:- (Netflix Hystrix)
* How do you compartmentalize these calls so that the misbehavior of one service call doesn’t negatively impact the rest of the application.

Microservice security patterns:- (Spring CloudSecurity/OAuth2)
* Authentication - How do you determine the service client calling the service is who they say they are.
* Authorization - How do you determine whether the service client calling a microservice is allowed to undertake the action they’re trying to undertake.
* Credential management and propagation— 

Microservice logging and tracing patterns:-

Log correlation— (Spring Cloud Sleuth)
* How do you tie together all the logs produced between services for a single user transaction.
* using correlation ID,which is a unique identifier that will be carried across all service calls in a transaction and can be used to tie together log entries produced from
each service.
Spring Cloud Sleuth:- 
* allows you to integrate unique tracking identifiers into the HTTP calls and message channels.
* These tracking numbers, sometimes referred to as correlation or trace ids, allow you to track a transaction as it flows across the different services in your application

Log aggregation— Spring Cloud Sleuth (with Papertrail)
* how to pull together all of the logs produced by your microservices (and their individual instances) into a single queryable database.

Papertail is a cloud-based logging platform used to aggregate logs in real time from different microservices into one queryable database.

Microservice tracing:- Spring Cloud Sleuth/Zipkin
* how to visualize the flow of a client transaction across all the services involved and performance.
* Open Zipkin takes data produced by Spring Cloud Sleuth and allows you to visualize the flow of your service calls involved for a single transaction.

Done with First Chapter

