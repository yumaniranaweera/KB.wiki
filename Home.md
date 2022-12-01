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
![image](https://github.com/yumaniranaweera/KB/blob/main/images/QA%20blogging/testNG1.png)



![](https://github.com/yumaniranaweera/KB/blob/main/images/QA%20blogging/testNG1.png)

