Create spring boot **zuul-gateway** project as microservice. <br>
Add below dependencies.

`compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-client')` for service discovery <br>
`compile('org.springframework.cloud:spring-cloud-starter-netflix-zuul')` for zuul gatway <br>

Refresh **zuul-gateway** from eclipse or STS based on your development tools.

Set below property on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/zuul-gateway/src/main/resources/application.properties) <br>