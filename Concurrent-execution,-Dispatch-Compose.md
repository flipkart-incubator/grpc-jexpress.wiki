### Concurrent Execution
Concurrent execution is enabled by wrapping methods annotated like `@ConcurrentTask(timeout = 300)` as [HystrixCommand](https://netflix.github.io/Hystrix/javadoc/com/netflix/hystrix/HystrixCommand.html). This would execute the method asynchronously and provide properties of a HystrixCommand.

All currently executing async methods can be visualized using the Hystrix dashboard available in GJEX as : http://<hostname>:9999/admin/dashboard like below:
<img src="https://github.com/flipkart-incubator/grpc-jexpress/raw/master/docs/Hystrix-dashboard.png">


