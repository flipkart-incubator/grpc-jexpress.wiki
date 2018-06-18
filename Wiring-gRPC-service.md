### Wiring an existing gRPC service to GJEX

This is done using Guice and extensions provided by GJEX as demonstrated in [examples](https://github.com/flipkart-incubator/grpc-jexpress/tree/master/examples):

* Create a separate Gradle or Maven project for the new service.
* Generate the gRPC stubs using [grpc-java](https://github.com/grpc/grpc-java)
* Implement the concrete service, making use of GJEX extensions like - Configuration, Metrics etc. as seen in [GreeterService](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/io/grpc/examples/helloworld/GreeterService.java)
* Implement a Guice module to configure the gRPC service and its dependencies - such as a custom configuration. See [HelloWorldModule](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/io/grpc/examples/guice/HelloWorldModule.java) and [Service YAML file](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/resources/hello_world_config.yml)
* Make a configuration entry for the Guice module in [grpc_modules.yml](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/resources/grpc_modules.yml)
* Optionally include gRPC service specific configuration YAML files (as specified in the Guice module)
* Build the project and run [GJEX Runtime Initializer](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/runtime/src/main/java/com/flipkart/gjex/runtime/boot/GJEXInitializer.java). With Gradle, this can be packaged as an executable. See [examples build.gradle](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/build.gradle)