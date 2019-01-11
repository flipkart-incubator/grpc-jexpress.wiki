This page provides details on GJEX Distribution Binaries.

## GJEX release repository
GJEX builds are distributed via the [Clojars](https://clojars.org/) community maintained repository for open source libraries. 
Add the following repository to your build system to access releases builds - e.g for Maven :

```xml
<repository>
    <id>clojars</id>
    <name>Clojars repository</name>
    <url>https://clojars.org/repo</url>
</repository>
```
## Release artifacts
GJEX is made up of multiple modules. Version of these artifacts map to stable releases. For e.g. **1.0.0** for Version 1.0.0.

### Examples
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.grpc-jexpress   | examples   |     Examples for different GJEX features

### Core
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.grpc-jexpress   | core   |     Core API and implementations

### Guice
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.grpc-jexpress   | guice   |     Dependency injection and lifecycle/instantiation of core components

### Runtime
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.grpc-jexpress   | runtime   |    Runtime extensions like the admin dashboard
