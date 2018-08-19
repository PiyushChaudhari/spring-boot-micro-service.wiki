Go to **account-create-service** and apply below change on [build.gradle](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/account-create-service/build.gradle) <br>


***

`ext {` <br>
	`springCloudVersion = 'Finchley.SR1'` <br>
`}`<br>

`dependencyManagement {` <br>
`	imports {`<br>
`		mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"`<br>
`	}`<br>
`}`<br>

***

Add below dependencies in your **account-create-service** project.

`compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-client')` for service discovery <br>

Refresh **account-create-service** from eclipse or STS based on your development tools.

Go to mail class of **account-create-service** project.[AccountCreateServiceApplication.java](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/account-create-service/src/main/java/com/account/create/AccountCreateServiceApplication.java) <br>