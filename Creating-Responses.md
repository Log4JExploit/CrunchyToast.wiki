# Custom Responses

Maybe the default implementation is no longer  
sufficient for the complexity of your code.  
In that case, you need to create your own Responses.

Let's say you want to use a different Response Code  
in specific cases. Then you can no longer just  
return your data.

In the next step, let's provide an example.

# Example

Let's say you want to implement an endpoint  
that checks, if a given parameter is a valid  
integer. It could look something like this:

```
@HttpEndpoint(uri = "/isValidInt")
public Object isValidInt(
@HttpArg(type = HttpArg.Type.PARAM, value = "number") String number
) {
    try {
        int parsed = Integer.parseInt(number);
        // Return OK
    } catch(Exception e) {
        // Return BAD_REQUEST
    }
}
```

At the marked points you want to return a  
custom response that contains your status code.

Here the `HttpResponse.Builder` comes into play.

```
HttpResponse.Builder builder = HttpResponse.compose();
builder.withCode(Http.ResponseCode.OK);
builder.build(); // Returns the HttpResponse
```

In these two lines we first create a builder object,  
which we can use to set a specific status code  
and optionally add some text as Response-Body, if  
we want. At last we call the `.build()` method  
to get ahold of the underlying `HttpResponse` object.

Now we can use this and make our example code work.

```
@HttpEndpoint(uri = "/isValidInt")
public Object isValidInt(
@HttpArg(type = HttpArg.Type.PARAM, value = "number", required = true) String number
) {
    HttpResponse.Builder builder = HttpResponse.compose();
    try {
        int parsed = Integer.parseInt(number);
        builder.withCode(Http.ResponseCode.OK);
        builder.withResponse("This is a valid integer!");
    } catch(Exception e) {
        builder.withCode(Http.ResponseCode.BAD_REQUEST);
        builder.withResponse("That didn't work: " + e.getMessage());
    }
    return builder.build();
}
```

>[!Note]
>In this example we assume you use port `80`!

Opening `http://localhost/isValidInt?number=123` will return  
the success message and the request will have the  
`OK` response code.

But when you open `http://localhost/isValidInt?number=text`  
you will find that `text` is, indeed, not an integer.