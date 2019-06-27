### grpc-jexpress

Productivity extensions to grpc-java, called GJEX - for Grpc Java Express.

Provides the following list of features:
* Transparent gRPC runtime startup alongwith Jetty for dashboard/administration
* Guice module support to integrate gRPC service implementations with the gRPC runtime
* Metrics support - e.g. @Timed annotations to publish to JMX
* YAML based configuration support for gRPC service implementations
* Component Lifecycle (Start(), Stop()) support via Service interface
* Health Check - ability to add any number of deep Health Checks
* Custom web resources for enabling Control Path, Administration actions
* Filters - ability to add any number of Filters to gRPC stub method implementations
* Validation - using [Hibernate Validator](http://hibernate.org/validator/)
* Distributed Tracing - using [opentracing](http://opentracing.io/) and the [openzipkin](https://github.com/openzipkin/brave) implementation
*  Concurrent execution, Circuit breaking using [Hystrix](https://github.com/Netflix/Hystrix) and Dispatch-Compose through a [FutureDecorator](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/core/src/main/java/com/flipkart/gjex/core/task/FutureDecorator.java) API
* Deadlining for APIs - ability to specify execution timeouts for gRPC stubs at service end
* Task/Upstream request retries using [Hedged Requests as described here](https://cseweb.ucsd.edu/~gmporter/classes/fa17/cse124/post/schedule/p74-dean.pdf)
* Tool recommendations for testing
 
More details on example use and design are detailed in relevant pages of this wiki. 