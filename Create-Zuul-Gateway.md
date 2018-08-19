Create spring boot **zuul-gateway** project as microservice. <br>
Add below dependencies.

`compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-client')` for service discovery <br>
`compile('org.springframework.cloud:spring-cloud-starter-netflix-zuul')` for zuul gatway <br>

Refresh **zuul-gateway** from eclipse or STS based on your development tools.

Set below property on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/zuul-gateway/src/main/resources/application.properties) <br>

`spring.application.name = zuul-gateway` <br>
`server.port=8762` <br>

`eureka.instance.preferIpAddress=true` <br>
`eureka.client.registerWithEureka=true` <br>
`eureka.serviceurl.defaultzone=http://localhost:8761/eureka/` <br>


`endpoints.restart.enabled=true` <br>
`endpoints.shutdown.enabled=true` <br>
`endpoints.health.sensitive=false` <br>

`zuul.ribbon.eager-load.enabled=true` <br>

`ribbon.ReadTimeout=600000` <br>
`ribbon.ConnectTimeout=600000` <br>
`ribbon.MaxAutoRetries=3` <br>
`ribbon.MaxAutoRetriesNextServer=3` <br>
`ribbon.restclient.enabled=true` <br>
`ribbon.eureka.enabled=true` <br>

`hystrix.command.default.execution.isolation.thread.timeoutInMilliseconds=600000` <br>

Go to mail class of **zuul-gateway** [ZuulGatewayApplication.java](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/zuul-gateway/src/main/java/com/gateway/zuul/ZuulGatewayApplication.java) and add **@EnableDiscoveryClient** and **@EnableDiscoveryClient** annotation <br>