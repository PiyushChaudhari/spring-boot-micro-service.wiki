 Create spring boot **eureka-server** project. <br>
Add below dependencies in your project.

`compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-server')` for eureka server implementation <br>

Set below property on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/account-create-service/src/main/resources/application.properties) <br>

`spring.application.name=eureka-server` <br>
`server.port=8761` <br>
`eureka.client.register-with-eureka=false` <br>
`eureka.client.fetch-registry=false` <br>
`eureka.client.serviceUrl.defaultZone=http://localhost:${server.port}/eureka/` <br>