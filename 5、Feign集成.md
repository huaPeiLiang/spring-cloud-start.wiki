1、准备两个Eureka客户端，可以参考hive、facade两个项目的代码。在facade中集成OpenFeign先在pom.xml中添加maven依赖：

```json
<dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

2、在facade主启动类上加入@EnableFeignClients注解。

3、在facade配置文件添加相关配置，feign内部已经集成了ribbon，所以我们这边可以配置一下请求限制。我的这些配置都写在了Config中，方便后面其他模块直接引用。

```json
# 禁止feign重试机制
spring.cloud.loadbalancer.retry.enabled=false
ribbon.MaxAutoRetries=0
ribbon.MaxAutoRetriesNextServer=0
ribbon.OkToRetryOnAllOperations=false
# 响应超时时间
ribbon.ConnectTimeout=40000
# 连接超时时间
ribbon.ReadTimeout=40000
```

4、在facade中添加调用hive服务类。name为需要调用服务的spring.application.name名称。

```json
@FeignClient(name = "HIVE")
@Component
public interface HiveApi {

    @RequestMapping("/hystrix/success")
    String hystrixSuccess();

    @RequestMapping("/hystrix/timeout")
    void hystrixTimeOut();

    @RequestMapping("/hystrix/error")
    void hystrixError() throws Exception;

}
```

5、以上就完成了服务间调用，下面开始配置feign调用时HttpServletRequest透传和异常处理。

5.1、HttpServletRequest透传
新建一个java类实现RequestInterceptor接口。在里面可以接收到HttpServletRequest，然后自行处理调用参数传递即可。代码可参考facade项目下com.start.configuration包下的FeignRequest类。该类里面处理了请求头和WeChat参数的转发。

5.2、异常处理
在feign中如果不进行异常处理会出现：异常被封装成feign异常、异常码无法传出等问题。新建一个Java类实现ErrorDecoder接口。在里面可以获取到response里的响应数据，我是通过message再进行了一次异常转换。

完成之后需要在hive服务类中的FeignClient注解后面加上我们的两个处理类。
```json
@FeignClient(name = "HIVE", configuration = {StashErrorDecoder.class, FeignRequest.class})
```

6、测试基础的负载均衡
由于feign内部集成了ribbon，所以集成feign之后我们的服务就拥有了基础的轮询式负载均衡策略。由于我是在本地进行测试所以我新建了一个hiveribbon项目用来测试负载均衡。只需要在接口返回值中与hive服务返回值有所区别，其他的配置都一样即可。通过facade调用hive就可以看到返回值在不停的切换。