## When to use ?
This guideline describes general way of consuming REST services of CROSSMINER. Its basically for the use of CROSSMINER rest APIs in other tools/applications.

## REST API Reference
The reference guide presenting all REST services implemented by CROSSMINER is available [[right here |Developement Guidelignes]].

## API Gateway

The CROSSMINER integrated platform provide a centralized access point to all web services implemented by the different tools involved in the platform : the CROSSMINER API Gateway. 

**All web service request form clients have to go through the gateway.**

<img src="https://zupimages.net/up/18/07/k2wp.png" width="800">

The api gateway is in charge to redirect the client request to the right service provider. The gateway also manage authentication mechanism for all services provided by the integrated platform.


## Platform Authentication

<img src="https://cdn.auth0.com/content/jwt/jwt-diagram.png" width="600">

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
```
curl -d '{"username":"admin", "password":"admin"}' -H "Content-Type: application/json" -X POST http://localhost:8080/api/authentication
```
## Service Consumption

## Comment
