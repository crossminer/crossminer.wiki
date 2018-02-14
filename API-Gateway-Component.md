The CROSSMIER API Gateway :
* Provide a centralized access point to all web services implemented by the differents tools involved in the platform (DevOps Dashboard,Workflow Execution Engine,Knowledge Base,Metric Provider,Administration Application).
* Provide a centralized mechanisms to secuerize CROSSMINER web services and manage authentication  required to access to this services.

## API Gateway Architecture

The API Gateway  is a pattern which come form microserivces echosystem. An API Gateway is a single point of entry (and control) for front end clients, which could be browser based or mobile. The client only has to know the URL of one server, and the backend can be refactored at will with no change.

The API Gateway act as a revers web proxy in which can be integrated others functions like load balancing and authentication. In case of the CROSSMINER platform, the  API Gateway will manage the authentication for all services of the platform.  

<img src="https://zupimages.net/up/18/07/k2wp.png" width="800">



## Authentication Mechanism
#### JSON Web Tokens 
The CROSSMIER API Gateway is secruized using JSON Web Tokens (JWT) mechanism, an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. 

In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned and must be saved locally, instead of the traditional approach of creating a session in the server and returning a cookie.When the client request an access to a protected service ,the server's protected routes will check for a valid JWT in the Authorization header of the request, and if it's present, the user will be allowed to access protected resources. (More about JWT : https://jwt.io)


<img src="https://cdn.auth0.com/content/jwt/jwt-diagram.png" width="600">

#### Authentication Architecture
In CROSSMINER, the authentification service is a sub component of the Administration Application which centralise Right Management for the whole platform. As for the others services, the authentication service is accessed behind the API Gateway.

<img src="https://zupimages.net/up/18/07/y9nf.png" width="300">

#### Authentication Flow
1. To obtain an access to a specific service, the client must authenticate with the authentication service.If the authentication success,he recived a web token that should be include in the header of all of his future requests.
1. When the client request a specific service, the api gateway valivate the token from the authentication  service. If the token is valide, the api gateway transmite the request to the related service.

<img src="https://zupimages.net/up/18/07/4i2a.png" width="600">

## Implementation

The implementation of the gateway is based on Zuul proxy, a component of the spring-cloud project, an extention ofthe spring framework dedicated to microservices architectures.

https://projects.spring.io/spring-cloud/spring-cloud.html#_router_and_filter_zuul

## Client
In this section we will present how to access to services provided by the API Gatway using a java client.

#### Authentication

```java
private String getAuthToken(String login,String password) throws MalformedURLException, IOException, ProtocolException {
  // Authentication Service URI
  URL url = new URL("http://localhost:8080/api/authentication");
		
  // AUthentication Request
  HttpURLConnection connection = (HttpURLConnection) url.openConnection();
  connection.setDoOutput(true);
  connection.setRequestMethod("POST");
  connection.setRequestProperty("Content-Type", "application/json");
		
  String input = "{\"username\":\""+login+"\",\"password\":\""+password+"\"}";
  OutputStream os = connection.getOutputStream();
  os.write(input.getBytes());
  os.flush();
		
  if (connection.getResponseCode() != HttpURLConnection.HTTP_OK) {
    throw new RuntimeException("Failed : HTTP error code : "+ connection.getResponseCode());
  }

  connection.disconnect();
		
  // A JWT Token is return in the Header of the response
  return connection.getHeaderField("Authorization");
}
```

#### Service Invocation
```java
// Service URL
URL url = new URL("http://localhost:8080/backend/user");
HttpURLConnection connection = (HttpURLConnection) url.openConnection();
connection.setRequestMethod("GET");

// Add Token to the request header
connection.setRequestProperty("Authorization",token);
```
