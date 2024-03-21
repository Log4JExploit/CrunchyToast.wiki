# Custom Responses

Maybe the default implementation is no longer  
sufficient for the complexity of your code.  
In that case, you need to create your own Responses.

Let's say you want to use a different Response Code  
in specific cases. Then you can no longer just  
return your data.

In the next step, let provide an example.

# Example

Let's say you want to implement an endpoint  
that checks, if a given parameter is a valid  
integer. It could look something like this:

```
@HttpEndpoint("/isValidInt")
public Object isValidInt(
@HttpArg(type = HttpArg.Type.PARAM, value = "number", required = true) String number
) {
    try {
        int parsed = Integer.parse(number);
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
HttpRespomse.Builder builder = HttpResponse.compose();
builder.withCode(Http.ResponseCode.OK);
return builder.build();
```

In these two lines we first create a builder object,  
which we can use to set a specific status code
and optionally add some text as Response-Body, if  
we want. At last we call the `.build()` method
to get ahold of the underlying `HttpResponse` object.



