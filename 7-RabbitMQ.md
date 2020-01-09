1、添加RabbitMQ依赖，代码参考hive项目。
```json
    <dependency>
         <groupId>org.springframework.boot</groupId>
         <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
```

2、在配置文件中加上RabbitMQ的相关配置。
```json
spring.rabbitmq.host=${RABBITMQ_HOST}
spring.rabbitmq.port=${RABBITMQ_PORT}
spring.rabbitmq.username=${RABBITMQ_USERNAME}
spring.rabbitmq.password=${RABBITMQ_PASSWORD}
```

3、添加RabbitMQConfig配置类，代码可以参考hive项目com.start.configuration中的RabbitMqConfig类。这里需要声明队列、交换机、队列交换机连接等。

4、编写消息发送与接收，代码可以参考hive项目com.start.service.impl中的RabbitMqServiceImpl类。