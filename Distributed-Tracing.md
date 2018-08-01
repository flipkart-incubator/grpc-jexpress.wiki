### Distributed Tracing

Tracing support is provided via [opentracing](http://opentracing.io/) and the [openzipkin](https://github.com/openzipkin/brave) implementation. 

Any of the gRPC service implementations or delegate classes called by the services can be instrumented with 
`@Traced` annotation to indicate that it needs to be traced - i.e. participate in an existing trace or start an entirely new trace.

See [GreeterService](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/service/GreeterService.java) and  [HelloServiceBean](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/service/HelloBeanService.java) as examples for tracing at gRPC service and delegate classes.

Follow these steps to add Tracing to GJEX methods:
* Add `@Traced` annotation to public methods of any class that is either directly instantiated via the service's Guice bundle - e.g. [HelloWorldModule](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/guice/HelloWorldModule.java) or instantiated via injection in referenced classes.
* [Run OpenZipkin](https://zipkin.io/pages/quickstart.html)
* Edit [GJEX Configuration](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/runtime/src/main/resources/packaged/configuration.yml) if required to update host and port of Zipkin collector you are running.
* Run your service via GJEX. You will be able to see traces like below:
<img src="https://github.com/flipkart-incubator/grpc-jexpress/raw/master/docs/Tracing-sample.png" width="500">