***
  
# # Introduction

This project covers a complete Maven build-pipeline for a microservice-achitecture, providing a simple framework for building a J2EE-Domain, inspired by the concepts of Domain-Driven-Design and Test-Driven-Development, and in extension a microservice for the management of timeseries-data, demonstrating my idea of modern backend development.
  
![BuildPipeline - Summary](https://github.com/br4sk4/NevSuite-Backend-Microservices/blob/master/assets/BuildPipeline.png)
  
***

# # Microservices-Structure
|-+ Timeseries  
--|-+ timeseries-bundle  
--|-+ timeseries-core-lib  
--|-+ timeseries-domain-api  
--|-+ timeseries-domain-ejb  
--|-+ timeseries-webservice  
  
  
### # Component Short-Description
  
- **timeseries-bundle**  
=> packages the .jar-, .ejb- and .war-files of the microservice in a single deployable .ear-file  
  
- **timeseries-core-lib**  
=> a raw java-library, containing the business logic  
  
- **timeseries-domain-api**  
=> declares the API of the component for usage in the webservice or other microsevices  

- **timeseries-domain-ejb**  
=> contains the J2EE-Domain, providing repositories, services, etc. under usage of the core-lib  
  
- **timeseries-webservice**  
=> declares the API for the web-frontend and other external software-systems  

***

## # Domain-API
Under the usage of apache-xjc, the domain-api defines the DataTransferObjects, used to transport the communication-payload between the frontend and backend. The DataTransferObjects can be easily converted from/into JSON- or XML-Strings, which can be transferred via the RESTful-webservice.

***

## # Domain-EJB
J2EE-Implementation of the microservice-domain for managing persistence and business-logic-operations.  
Used frameworks/libraries are:  
- JPA/JTA
- Hibernate
- QueryDSL
- JUnit/Mockito/DeltaSpike for Testing

***

## # WebService

RESTful-Webservice using JAX-RS und JAXB APIs.  
The Webservice is the interface between the backend and on the other side the frontend or external software-systems. Via the REST-interface actions in the backend-domain can be triggered, getting the parameters to the DomainService by DataTransferObjects.  

***