[PreRequestHandlers](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/PreRequestHandler.html) provide a way to manipulate requests before they reach Twister's request processor.

To create a new PreRequestHandler, you need to make a new class that implements [PreRequestHandler](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/PreRequestHandler.html).

## The `handle` method
This method is executed before every request, and is passed a [PreRequestOptions](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/PreRequestOptions.html) object, which has information about the request, as well as options to manipulate which change the way the request is handled. Some of these options include [cancel](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/PreRequestOptions.html#cancel-java.lang.String-) and [redirect](https://termer.net/javadocs/twister/1.0/net/termer/twister/handler/PreRequestOptions.html#redirect-java.lang.String-).

## Registering a PreRequestHandler
Unlike most other Twister handlers, PreRequestHandlers are simply added to a pool instead of a complicated map, which makes the registration much simpler. You simply need to provide the handler.

Example:

```java
instance.addPreRequestHandler(new MyPreRequestHandler());
```

[< RequestHandlers](https://github.com/TermerMC/Twister/wiki/RequestHandlers)   |   [RouteHandlers >](https://github.com/TermerMC/Twister/wiki/RouteHandlers)