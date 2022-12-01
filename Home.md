Welcome to the KB wiki!
TestNG libraries needs to be loaded to our test development environment.
Add below to your pom.xml. You shoild get the latest dependency jar from https://mvnrepository.com/

`<dependency>`
    `<groupId>org.testng</groupId>`
    `<artifactId>testng</artifactId>`
    `<version>7.6.1</version>`
    `<scope>test</scope>`
`</dependency>`