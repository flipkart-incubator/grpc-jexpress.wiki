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

#### Method argument Validations
Method arguments can be validated like below:

```xml
public void sayHello(@NotNull @Valid HelloBean helloBean) {
....
}
```

See [guice-validator](https://github.com/xvik/guice-validator) for more examples