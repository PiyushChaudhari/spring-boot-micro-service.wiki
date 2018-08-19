 Create spring boot **eureka-server** project. <br>
Add below dependencies in your project.

`compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-server')` for eureka server <br>

Set below property on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/eureka-server/src/main/resources/application.properties) <br>

`spring.application.name=eureka-server` <br>
`server.port=8761` <br>
`eureka.client.register-with-eureka=false` <br>
`eureka.client.fetch-registry=false` <br>
`eureka.client.serviceUrl.defaultZone=http://localhost:${server.port}/eureka/` <br>

Now go to the **eureka-server** project main class [EurekaServerApplication.java](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/eureka-server/src/main/java/com/eureka/server/EurekaServerApplication.java) and add **@EnableEurekaServer** annotation <br>

Run **eureka-server**. It will be running on **8761** port. <br>
Please use below URL to show information about eureka-server. <br>

http://localhost:8761/
