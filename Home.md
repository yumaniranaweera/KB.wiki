## Integrating TestNG to Eclipse

TestNG libraries needs to be loaded to our test development environment.
Add below to your pom.xml. You should get the latest dependency jar from https://mvnrepository.com/
```xml
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.6.1</version>
    <scope>test</scope>
</dependency>

Also we need to install the testNG plugin to the IDE.
For this Go to Help >> Eclipse Market Place >> search for "TestNG"
![](https://user-images.githubusercontent.com/20108932/205068469-3f90e25a-eba5-4b67-b171-a2f296692108.png)

