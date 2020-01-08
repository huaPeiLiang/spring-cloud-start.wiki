1、创建一个maven项目，pom文件添加eureka客户端依赖。可以参照hive项目中的配置。
```json
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

2、添加主启动类，在搭建注册中心的时候我们在主启动类里添加的是@EnableEurekaServer注解，这里需要添加的是@EnableEurekaClient注解。要注意区别。

3、添加配置文件。
```json
spring.application.name=HIVE 注册到eureka注册中心的名字，后面使用feign进行服务间调用的时候，需要通过该名称来寻找服务。
eureka.client.serviceUrl.defaultZone=${EUREKA_SERVER} EUREKA_SERVER表示注册中心的地址
eureka.instance.prefer-ip-address=${INSTANCE_IP} 是否允许通过注册中心发现自己，参数为true/false
```

4、启动项目，（注意：需要先启动注册中心，然后才能启动客户端）。