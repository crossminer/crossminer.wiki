## When to use this guideline ? 

This guideline present how to configure the CROSSMINER Gateway in order to integrate a new remote REST API.

## Context 


The CROSSMINER Gateway can be configured by the intermediary of an external property file (application.properties) to place in the execution directory of the CROSSMINER Gateway component. This file allow to configure the routing of requests send to the gateway an some security parameters.


### Server Configuration

<table>
<tr><td><b>id : </b>server.port</td><td><b>default :</b> 8080</td></tr>
<tr><td colspan="3">Port of the CORSSMINER API server. Each REAST request sent to the gatway must be adressed to this port.</td></tr>
</table>


### JWT Security Configuration

<table>
<tr><td><b>id : </b>apigateway.security.jwt.secret</td><td><b>default :</b> NA</td></tr>
<tr><td colspan="3">Private key pair which allow to sign jwt tokens using RSA.</td></tr>
</table>

<table>
<tr><td><b>id : </b>apigateway.security.jwt.url</td><td><b>default :</b> /login</td></tr>
<tr><td colspan="3">URL Path of the authentication service.</td></tr>
</table>

<table>
<tr><td><b>id : </b>apigateway.security.jwt.expiration</td><td><b>default :</b> 86400 (24H)</td></tr>
<tr><td colspan="3">Port of the CORSSMINER API server. Each request sent to the gateway must be addressed to this port.</td></tr>
</table>

### Routing : Authentication Service Configuration

<table>
<tr><td><b>id : </b>zuul.routes.auth-center.path</td><td><b>default :</b> /api/authentication/**</td></tr>
<tr><td colspan="3">Relative path of the authentication service.</td></tr>
</table>
<table>
<tr><td><b>id : </b>zuul.routes.auth-center.url</td><td><b>default :</b> NA</td></tr>
<tr><td colspan="3">URL of the authentification server. Example :http://127.0.0.1:8081/ </td></tr>
</table>
<table>
<tr><td><b>id : </b>zuul.routes.auth-center.sensitiveHeaders</td><td><b>default :</b> Cookie,Set-Cookie</td></tr>
<tr><td colspan="3">Specify a list of ignored headers as part of the route configuration which will be not leaking downstream into external servers.</td></tr>
</table>

<table>
<tr><td><b>id : </b>zuul.routes.auth-center.stripPrefix</td><td><b>default :</b> false</td></tr>
<tr><td colspan="3">Switch off the stripping of the service-specific prefix from individual routes</td></tr>
</table>

### Routing : Service Configuration


<table>
<tr><td><b>id : </b>zuul.routes.**servicename**.path</td><td><b>default :</b> NA</td></tr>
<tr><td colspan="3">Relative path of the incoming service which will be redirected. Example : /test1/**</td></tr>
</table>

<table>
<tr><td><b>id : </b>zuul.routes.**servicename**.url</td><td><b>default :</b> NA</td></tr>
<tr><td colspan="3">Redirection URL of the route. Example : http://127.0.0.1:8082/test1</td></tr>
</table>

### Configuration file example

```
#API Gateway Port
server.port=8080

# JWT Configuration
apigateway.security.jwt.secret=otherpeopledontknowit
apigateway.security.jwt.url=/api/authentication
apigateway.security.jwt.expiration=86400

# Rooting Configuration : Authentication Service
zuul.routes.auth-center.path=/api/authentication/**
zuul.routes.auth-center.url=http://127.0.0.1:8081/
zuul.routes.auth-center.sensitiveHeaders=Cookie,Set-Cookie
zuul.routes.auth-center.stripPrefix=false


# Rooting Configuration : Test1 Service
zuul.routes.test1.path=/test1/**
zuul.routes.test1.url=http://127.0.0.1:8082/test1

# Rooting Configuration : Test2 Service
zuul.routes.test2.path=/test2/**
zuul.routes.test2.url=http://127.0.0.1:8083/test2
```
