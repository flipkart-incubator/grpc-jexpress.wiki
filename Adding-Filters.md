### Filtering Requests

Any number of Filters may be added to gRPC stub implementations using annotation like `@MethodFilters({LoggingFilter.class, AuthFilter.class})`. The filters are evaluated in the order of definition.

Steps to add Filters to gRPC stubs:
* Implement the `Filter` interface. The interface also supports lifecycle methods `init()` and `destroy()` that may be used to perform one time initialization tasks for the Filter. See [Sample Filter].(https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/filter/LoggingFilter.java)
* Implement/add to Guice module to configure the Filter. See [HelloWorldModule](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/guice/HelloWorldModule.java)
* Annotate the gRPC stub method with the Filter like : 
```xml
@MethodFilters({LoggingFilter.class, AuthFilter.class})
public void sayHello(HelloRequest req, StreamObserver<HelloReply> responseObserver) {
.....
}
```

The `Filter` interface provides multiple methods to process gRPC headers and reject/terminate a request, process the request body and response headers and body using suitable callback methods. See [Filter](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/core/src/main/java/com/flipkart/gjex/core/filter/Filter.java)

### Rejecting Filters
The [AuthFilter](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/filter/AuthFilter.java) is an example `Filter` implementation that fails/rejects a request due to absence of fake authentication headers in the gRPC request.

### Payload processing Filters
The [LoggingFilter](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/filter/LoggingFilter.java) is an example `Filter` implementation that simply processes the request and response gRPC payloads.