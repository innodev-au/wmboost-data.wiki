## Installation
There are two ways you can install this library:
* Add the JAR once per Integration Server package
* Share a single copy of the JAR across Integration Server packages either for a single Integration Server instance or for the entire installation

## General steps:

1. Grab the JAR distribution

2. Copy the JAR to webMethods Integration Server
  * Per package: copy it to _pathToPackage_/code/jars folder
  * Shared across packages. 
    * For a specific instance,  copy the JAR to _pathToIntegrationServer_/instances/_default_/lib/jars/custom where _default_ is the name of your instance.
    * Across all Integration Server instances, copy the JAR to _pathToIntegrationServer_/lib/jars/custom

3. Make sure the Spring dependency is present
  * Since the library depends on [Spring](https://projects.spring.io/spring-framework/)'s core module, the corresponding JAR needs to be present. Version 3.2.1 or higher is required
  * For webMethods versions like 9.12, Spring is already included
  * For other versions, you may need to download a compatible version of the core module of . You may download it from a repository such as [this one] (https://mvnrepository.com/artifact/org.springframework/spring-core)
  
