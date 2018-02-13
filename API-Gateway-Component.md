The CROSSMIER API Gateway :
* Provide a centralized access point to all web services implemented by the differents tools involved in the platform (DevOps Dashboard,Workflow Execution Engine,Knowledge Base,Metric Provider,Administration Application).
* Provide a centralized mechanisms to secuerize CROSSMINER web services and manage authentication  required to access to this services.

## API Gateway Architecture

The API Gateway  is a pattern which come form microserivces echosystem. An API Gateway is a single point of entry (and control) for front end clients, which could be browser based (like the examples in this article) or mobile. The client only has to know the URL of one server, and the backend can be refactored at will with no change.

The CROSSMINER integrated platform is the result of the agregation of several  

[[https://zupimages.net/up/18/07/k2wp.png]]

## Authentication Mechanism
The CROSSMIER API Gateway is secruized using JSON Web Tokens (JWT) mechanism.

[[https://cdn-images-1.medium.com/max/1600/1*SSXUQJ1dWjiUrDoKaaiGLA.png]]

[[https://zupimages.net/up/18/07/4i2a.png]]

## Impelemntation

## Java Client
In this section we will present how to access to services provided by the API Gatway using a java client.

### Authentication

### Service Invocation