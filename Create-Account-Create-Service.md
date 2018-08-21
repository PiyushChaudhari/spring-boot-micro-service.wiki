 Create spring boot **account-create-service** project as microservice. <br>
Add below dependencies in your project.

`compile('org.springframework.boot:spring-boot-starter-data-jpa')` for JPA data store <br>
`runtime('mysql:mysql-connector-java')` for mysql connection <br>

Set below property on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/account-create-service/src/main/resources/application.properties) <br>

`spring.datasource.url=jdbc:mysql://localhost:3306/accountservicedb?createDatabaseIfNotExist=true` <br>
`spring.datasource.username=root` <br>
`spring.datasource.password=root` <br>
`spring.datasource.driver-class-name=com.mysql.jdbc.Driver` <br>
`spring.jpa.hibernate.ddl-auto=update` <br>

Run spring boot **account-create-service**. It will be running on **8080** port. <br>
To register user use below information: <br>

**URL**: http://localhost:8080/registration/user/createAccount <br>
**Method**: POST <br>
**Content-Type**: application/json <br>
**Body**:
`{
	"firstName":"Piyush",
	"lastName":"Chaudhari",
	"email":"piyu181203@gmail.com",
	"password":"XXX",
	"age":25
}` <br>



