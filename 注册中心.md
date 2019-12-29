1、创建一个maven项目，然后导入eureka-server依赖。完整的pom配置可以参考erurka项目代码。
```json
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

2、如果是spring boot项目只需要在主启动类上添加@EnableEurekaServer注解即可。@EnableEurekaServer注解：用来启动Eureka-server，进阶源码解析请点击。

如果是普通maven项目需要添加一个主启动类，可以参考erurka项目代码。（注意：主启动类应当添加在根级目录。在启动项目时，会默认加载创建主启动类所在文件及子集目录下的Bean。）如果需要加载创建不是主启动类所在文件及子集目录下的Bean，则需要额外指定文件路径。

3、添加配置文件，我这里使用的是properties配置方式，也可以使用yml。配置文件中需要指定eureka注册中心的地址，在后面搭建eureka客户端的时候都需要向该地址进行注册。代码可参考erurka项目。

4、启动项目，启动项目只需要运行我们的主启动类即可。然后在浏览器中输入eureka注册中心的地址端口号即可访问。

以上注册中心就搭建完成了。