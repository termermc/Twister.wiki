[RouteHandlers](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/RouteHandler.html) provide a way to handle dynamic routes rather than static paths like [RequestHandlers](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/RequestHandler.html), which can be handy in using paths as input, such as user paths like "/user/johndoe".

To create a new RouteHandler, you need to make a new class that implements [RouteHandler](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/RouteHandler.html).

## The `handle` method
This method is called when a user visits a path that matches the route this RouteHandler was registered for. It is passed the Request and Response objects for the request, and an array of Strings which represent the route wildcards that were filled in by the visited path.

## Registering a RouteHandler
Registering a RouteHandler is much like registering a RequestHandler, except the path is instead the route to register the handler for.

Example:

```java
instance.addRouteHandler(instance.getDefaultDomain(),
			   "/hello/*",
			   new MyRouteHandler(),
			   Method.GET);
```

Note: The route "/hello/*" represents all paths that start with "/hello/". The asterisk is used as a wildcard in routes.

[< PreRequestHandlers](https://github.com/TermerMC/Twister/wiki/PreRequestHandlers)   |   [Building your module >](https://github.com/TermerMC/Twister/wiki/Building-your-module)