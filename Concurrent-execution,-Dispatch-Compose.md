### Concurrent Execution
Concurrent execution is enabled by wrapping methods annotated like `@ConcurrentTask(timeout = 300)` as [HystrixCommand](https://netflix.github.io/Hystrix/javadoc/com/netflix/hystrix/HystrixCommand.html). This would execute the method asynchronously and provide properties of a HystrixCommand.

All currently executing async methods can be visualized using the Hystrix dashboard available in GJEX as : http://hostname:9999/admin/dashboard like below:
<img src="https://github.com/flipkart-incubator/grpc-jexpress/raw/master/docs/Hystrix-dashboard.png">

### Dispatch-Compose
Methods annotated with `@ConcurrentTask(...)` can further be composed in a Dispatch-Compose manner using a [FutureDecorator#compose()](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/core/src/main/java/com/flipkart/gjex/core/task/FutureDecorator.java) API. Methods would additionally require method signature like below:
```xml
@ConcurrentTask(timeout = 300)
public Future<T> foo(V v) {
    return new AsyncResult<T>() {
        @Override
        public T invoke() {
        .......implement method....
        }
    }
}
```
Subsequently, these methods may be dispatched and composed like:
```xml
FutureDecorator<T> future1 = (FutureDecorator<T>)this.foo1();
FutureDecorator<T> future2 = (FutureDecorator<T>)this.foo2();
```
See [Full example source](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/service/HelloBeanService.java) for complete example and the corresponding trace across the entire call-graph is like below:
<img src="https://github.com/flipkart-incubator/grpc-jexpress/raw/master/docs/Tracing-with-dispatch-compose.png">



