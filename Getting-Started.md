# Setup
To create a new Server instance, you can use the   
`HttpServerBuilder` class.

```
HttpServer server = HttpServerBuilder.build(8080, "HTTP");
```

You have to give pass it the following arguments:
1. Port (here 8080)
2. Protocol (here HTTP)

Next, you can configure the server to your liking.  
For example, you can call any of these methods on  
the previously created server object:
* `setBindingIP(ip: String)`
* `setEventHandler(handler: HttpEventHandler)`
* `setMaxConnections(limit: int)`
* `setLogger(logger: Logger)`

When you successfully configured the Server, you  
may start it using `server.start()`

# Resources
By default, the server instance will look for a directory  
in the working directory called `resources`. It will  
find files you place in there and make them available.  

If you don't have this directory, the server will skip  
this step. You can change the path of this directory  
by using the following code.  

`server.getEndpointManager().setResourceFolder(path: String)`

>[!Note]
>The directory will not be created automatically

# Endpoints
The server allows you to handle requests manually, too.  
To make use of this functionality, you need to declare  
methods that are annotated with the `@HttpEndpoint`  
Annotation. 

Here is an example:

```
@HttpEndpoint
public String getGreetings() {
   return "Hello world!";
}
```

For this method to work, you need to hint to the  
server instance, where to look using:

`server.getEndpointManager().registerHandler(new YourClass())`

When you're done declaring this endpoint, you can  
launch your application and look at the result  
by visiting `http://localhost:8080/`. You should now  
see the `Hello world!` in plain text.

# Advanced Enpoints

You can also change the URI of the Endpoint, or  
the request type by adding parameters the Annoation:

```
@HttpEndpoint(uri = "/weather", type = Http.RequestType.GET)
public String getWeather() {
   return "Sunny";
}
```

If none are declared the parameters default to:
* uri: "/"
* type: Http.RequestType.GET

You can also add parameters to your handling method
by using the `@HttpArg` Annotation:

```
@HttpEndpoint(uri = "/whoami")
public String whatIsMyIP(
   @HttpArg(type = HttpArg.Type.CLIENT) Client client
) {
   return client.getIP();
}
```

Now you can see your own IP address by visiting  
`http://localhost:8080/whoami`. Pretty neat, huh?

>[!Warning]
>Parameters without the `@HttpArg` will cause Runtime  
>errors! Any parameter must also be of the Class-Type  
>`HttpArg.Type.VALUE.getParameterClass()` where `VALUE`  
>is equal to the parameter you declared.