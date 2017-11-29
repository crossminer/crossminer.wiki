## When to use this guideline ? 
This guideline present how to create a new REST service using the RESTLET framework in the CROSSMINER platform.

## Context 
CROSSMINER project manages REST services with the RESTLET framework. Choice of Restlet framework for REST services has been inherited from the OSSMETER platform. The RESTLET framework is integrated in the platform in a single OSGI plugin :  `org.crossminer.platform.services` (available soon).  

The RESTLET framework used an embedded web server. In order to avoid to multiply the number of web servers deployed on the server, we plan to centralise all REST service implementation in the same plugin.

## You want to access to create a new REST Service ?

### 1. Create a new Route 
To  register a new RESTLET service, the first step is to define the route (base url which allow to access to this service) and make the link between this route an the implementation of the service.

#### Naming the Route
The routes (base url) of services provided by the platform is normalize. Please refer to this guideline to know ho to define the route of the new service : https://github.com/crossminer/crossminer/wiki/Naming-CORSSMINER-REST-Services

#### Register the Route

The `org.crossminer.platform.services` plugin contained the class `PlatformRoute.java`  responsible for declaring routes.

```java
package org.crossminer.platform.services;

import org.restlet.Application;
import org.restlet.Restlet;
import org.restlet.routing.Router;

public class PlatformRoute extends Application {
	@Override
	public Restlet createInboundRoot() {
		Router router = new Router(getContext());
		
		router.attach("/", PingResource.class); 	
		router.attach("/search", SearchProjectResource.class);
                ...
                router.attach("/projects/p/{projectid}", ProjectResource.class);
		router.attach("/raw/metrics", RawMetricListResource.class);
		...
		return router;
	}
}
```

**Route Example :**
```java
router.attach("/raw/metrics", RawMetricListResource.class);
```
* **"/raw/metrics"**: Represent the route URL.
* **"RawMetricListResource.class"** : Represent the class where the service to be implemented for this path. 

A route can contained some parameters. In this case, parameters are identified by a name with curly brackets `{}`.

### 2. Implement the Service

The implementation of the services will be in the RESTLET module. Route classes such as `RawMetricListResource.class` is implemented extending abstract class `AbstractApiResource` which forces implementation of the abstract function `doRepresent()`in the service. The abstract class `AbstractAPIResource` is also implemented in the module extended from the `ServerResource` of the Restlet framework.

`public class RawMetricListResource extends AbstractApiResource `

In similar way, to have a new service implemented, it should have its class implemented extending from the `AbstractApiResource` class.

3. In the `RawMetricListResource.class ` we implemented function `doRepresent()` which is processing a Json response and returning it as a type `Representation`.

```
package org.ossmeter.platform.client.api;

public class RawMetricListResource extends AbstractApiResource {

	public Representation doRepresent() {
		ObjectNode res = mapper.createObjectNode();

		ArrayNode metrics = mapper.createArrayNode();
		res.put("metrics", metrics);

		.
                .
                .

		return Util.createJsonRepresentation(res);
	}


}
```

Therefore, for new service implementation with database queries and json processing for REST API answer, has to be implemented in the `doRepresent()` function. 

### 3. Document the Service

### 4. Test the Service

## Comment

