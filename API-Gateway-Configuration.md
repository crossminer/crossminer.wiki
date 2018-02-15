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



### Routing : Service Configuration