### Validation

[Hibernate Validator](http://hibernate.org/validator/) is packaged with GJEX using the [guice-validator](https://github.com/xvik/guice-validator) library.

#### Field Validations
Individual field can be validated using javax.validation annotations like below:

```xml
@NotBlank
private String greeting;
@NotNull
private Integer age;
public HelloBean() {
}
```

[Complete Source]((https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/bean/HelloBean.java))

#### Method argument Validations
Method arguments can be validated like below:

```xml
public void sayHello(@NotNull @Valid HelloBean helloBean) {
....
}
```
[Complete Source](https://github.com/flipkart-incubator/grpc-jexpress/blob/master/examples/src/main/java/com/flipkart/gjex/examples/helloworld/service/HelloBeanService.java)

See [guice-validator](https://github.com/xvik/guice-validator) for more examples