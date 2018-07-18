### Health Checks

Any number of deep Health Checks can be added to GJEX and may be accessed as follows

* Implement a HealthCheck such as [AllIsWellHealthCheck](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/healthcheck/AllIsWellHealthCheck.java)
* Add it to the Application's Guice module such as [HelloWorldModule](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/guice/HelloWorldModule.java)
* All configured Health Checks are executed concurrently when the Http GET API `http://<host>:9998/api/healthcheck` is invoked