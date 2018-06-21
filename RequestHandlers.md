[RequestHandlers](https://termer.net/javadocs/twister/0.2/net/termer/twister/handler/RequestHandler.html) are the lifeblood of Twister, providing a way to serve pages through Modules. So instead of droning on about nonsense, let's get into it!

To create a new RequestHandler, you need to make a new class that implements [RequestHandlers](https://termer.net/javadocs/twister/0.2/net/termer/twister/handler/RequestHandler.html).

## The ```handle``` method
This method is executed when it's time to serve the page. It returns the content of the response. It is passed a [Request](https://static.javadoc.io/com.sparkjava/spark-core/2.7.2/spark/Request.html) and a [Response](https://static.javadoc.io/com.sparkjava/spark-core/2.7.2/spark/Response.html).

## Registering a RequestHandler
Making a RequestHandler is fairly simple, but of course making one is not enough. We need to register your new RequestHandler to a domain, [Method](https://termer.net/javadocs/twister/0.2/net/termer/twister/utils/Method.html), and path. This can be done using [Twister](https://termer.net/javadocs/twister/0.2/net/termer/twister/Twister.html)'s [addRequestHandler](https://termer.net/javadocs/twister/0.2/net/termer/twister/Twister.html#addRequestHandler-java.lang.String-java.lang.String-net.termer.twister.handler.RequestHandler-int-).

Example:
```
instance.addRequestHandler(instance.getDefaultDomain(),
			   "/path/",
			   new MyRequestHandler(),
			   Method.GET);
```

Note: [getDefaultDomain](https://termer.net/javadocs/twister/0.2/net/termer/twister/Twister.html#getDefaultDomain--) returns Twister's configured default domain. You can use any domain specified in a String. Also, you can easily get the current Twister instance from anywhere by using Twister.current().

[< The Module class](https://github.com/TermerMC/Twister/wiki/The-Module-class)   |   [Building your module >](https://github.com/TermerMC/Twister/wiki/Building-your-module)