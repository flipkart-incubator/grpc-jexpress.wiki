### Testing
Tooling support for testing services implemented on gRPC continues to evolve. This pages provides recommendations for testing tools.

### Performance testing
[Locust](https://locust.io/) is a great tool for generating load for testing individual services and composite flows - for e.g. simulating user login and accessing a bunch of features on a Product page that results in calls to a number of services. 
gRPC IDLs can be compiled to Python client code ( See [Python support in gRPC](https://grpc.io/docs/tutorials/basic/python.html) ) that can be seamlessly integrated with Locust scripts.

### Integration testing
Integration testing is primarily for validating contracts between services. Tools like [Postman](https://www.getpostman.com/apps) and [Swagger](https://swagger.io/) substantially reduce testing time of REST based JSON/Http1.x services. 

The choice of integration testing tools is driven by these philosophies, consistent with GJEX goals:
* Support for testing services using JSON/Http1.x
* Zero or minimal effort in on-boarding a new service for testing
* Zero modifications to gRPC IDL or code and no additional compilation steps to support testing 
* Preferably disconnect the testing interface(Text based protocol) from production (Binary protocol)

The steps below explain how gRPC services can be tested using Postman:
* Fork & compile or install the [Polyman](https://github.com/flipkart-incubator/polyman) binary
* Polyman uses [Polyglot](https://github.com/grpc-ecosystem/polyglot) internally. Polygot requires access to the gRPC service definition IDL .proto files. This can be configured via Http headers as explained in following steps.
* 