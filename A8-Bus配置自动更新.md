1、使用Bus的前提是项目中已经集成了RabbitMQ或Kafka消息中间件。本项目使用的RabbitMQ。(在维护这篇文章时，只支持RabbitMQ和Kafka，2020-1-14)

2、config配置中心添加Bus依赖
```json
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-bus-amqp</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
```

3、config客户端添加Bus依赖及添加消息跟踪配置。
```json
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-bus-amqp</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
```

```json
# 刷新时，关闭安全验证
management.security.enabled=false
# 开启消息跟踪
spring.cloud.bus.trace.enabled=true
# 暴露刷新配置接口
management.endpoints.web.exposure.include=bus-refresh
```

4、在需要更新配置的类上加上@RefreshScope注解。

5、当config配置中心配置发生变化时，调用congfig客户端/actuator/bus-refresh接口即可完成自动更新。到此为止属于手动触发，自动触发机制可根据自己需要做调整。