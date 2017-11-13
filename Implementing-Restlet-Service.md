## When to use this guideline ? 
This guideline is for creating a new REST service with the RESTLET framework in the CROSSMINER platform inherited from OSSMETER platform.

## Context 
Crossminer project manages REST services with the RESTLET framework. Choice of Restlet framework for REST services has been inherited from the OSSMETER platform. The RESTLET framework is integrated in the platform as a module `org.ossmeter.platform.client.api` in the Osgi framework.  As the Crossminer project grows, with the help of this guideline we can develop new REST services. 

## STEPS
We explain the implementation of the REST services with the OSSMETER Restlet module implementation.

1. In the RESTLET module `org.ossmeter.platform.client.api` of the platform, we have `APIApplication.java` file responsible for routes. The routes in `APIApplication.java` are attached in this way : 

```
package org.ossmeter.platform.client.api;

import org.restlet.Application;
import org.restlet.Restlet;
import org.restlet.routing.Router;

public class ApiApplication extends Application {

	@Override
	public Restlet createInboundRoot() {
		Router router = new Router(getContext());

		
		router.attach("/", PingResource.class); 	
		router.attach("/search", SearchProjectResource.class);
                .
                .
		.
                router.attach("/projects/p/{projectid}", ProjectResource.class);
		router.attach("/raw/metrics", RawMetricListResource.class);
		.
                .
		return router;
	}
}
```
  
`router.attach("/raw/metrics", RawMetricListResource.class);`

Basically means, route path : `/raw/metrics`. The class where the service to be implemented for this path :  `RawMetricListResource.class`.

Parameters to routes can be added with curly brackets `{}`.

Therefore, in order to have new routes, firstly they should be attached in the `APIApplication.java` file with current platform implementation.

2. The implementation of the services will be in the RESTLET module. Route classes such as `RawMetricListResource.class` is implemented extending abstract class `AbstractApiResource` which forces implementation of the abstract function `doRepresent()`in the service. The abstract class `AbstractAPIResource` is also implemented in the module extended from the `ServerResource` of the Restlet framework.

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

## Comment
The RESTLET framework is integrated in the Osgi framework of OSSMETER platform as a plugin. The Restlet framework has its own inbuilt server running which has defined port in the `Activator.java` file.
