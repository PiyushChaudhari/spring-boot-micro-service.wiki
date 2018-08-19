Go to **zuul-gateway** project and set [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/zuul-gateway/src/main/resources/application.properties)  as below:<br>

`zuul.routes.createAccount.stripPrefix=false` <br>
`zuul.routes.createAccount.path=/registration/**` <br>
`zuul.routes.createAccount.serviceId=account-create-service` <br>

In above properties **serviceId** you need to set as name of **account-create-service** project which will be configured on [application.properties](https://github.com/PiyushChaudhari/spring-boot-micro-service/blob/master/src/main/java/account-create-service/src/main/resources/application.properties) as `spring.application.name = account-create-service`