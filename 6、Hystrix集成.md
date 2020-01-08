1、引入Hystrix相关依赖，本项目使用feign+hystrix的配置方式，代码参考facade项目。
```json
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
```

2、编写服务降级类，这里提供类两种服务降级方式。一种是：fallback，不支持提供降级原因。另一种是fallbackFactory，提供降级原因。代码分别参考facade项目com.start.api.fallback中的HiveApiFallBack类、facade项目com.start.api.fallbackFactory中的HiveFallBackFactory类。

3、引用服务降级，在feign服务间调用的接口上的@FeignClient注解中加入fallback=HiveApiFallBack.class或fallbackFactory=HiveFallBackFactory.class即可。代码参考facade项目com.start.api中的HiveApi接口。

4、配置hystrix。先进行默认的配置，然后针对需要特殊配置的方法再进行特殊配置。默认配置我写到了config中，代码可参考config项目resource.config中的common-dev.properties配置文件。详细配置和说明可以参考config项目com.start中的HystrixConfig类。
```json
# 开启hystrix
feign.hystrix.enabled=true
# 超时时间
hystrix.command.default.execution.isolation.thread.timeoutInMilliseconds=40000
#下面4个注解的意思为:20秒内如果达到100个请求并且故障率为60%，就触发服务熔断。熔断后每10秒钟检查一次服务是否恢复
# 监控窗口时间
hystrix.command.default.metrics.rollingStats.timeInMilliseconds=20000
# 监控触发请求数
hystrix.command.default.circuitBreaker.requestVolumeThreshold=100
# 跳闸故障率下限
hystrix.command.default.circuitBreaker.errorThresholdPercentage=60
# 恢复活动窗口时间
hystrix.command.default.circuitBreaker.sleepWindowInMilliseconds=10000
```

5、针对特殊方法特殊配置。由于是特殊配置我就写到了facade项目中。我们使用了feign来完成服务调用，所以就不能向原始的那样在每个方法上加@HystrixCommand注解来完成特殊配置。但是feign已经自动的为我们在每个方法上包裹了HystrixCommand，命名规则参考feign源码Feign类中的configKey方法。我在facade项目com.start.api中的HiveApi接口里也对命名规则进行里简单描述。

知道里key下面就开始特殊配置，我这里的特殊配置仅为了方便测试是否成功，请自行修改：
```json
# hystrix针对性配置
feign.hystrix.enabled=true
hystrix.shareSecurityContext=true

# HiveApi类hystrixTimeOut方法针对性配置     超时时间 1秒用于测试
hystrix.command.HiveApi#hystrixTimeOut().execution.isolation.thread.timeoutInMilliseconds=5

# HiveApi类hystrixError方法针对性配置  5秒内请求达到两次且失败率超过50%开启熔断，熔断后每2秒检查一次是否正常
hystrix.command.HiveApi#hystrixError().metrics.rollingStats.timeInMilliseconds=10000
hystrix.command.HiveApi#hystrixError().circuitBreaker.requestVolumeThreshold=2
hystrix.command.HiveApi#hystrixError().circuitBreaker.errorThresholdPercentage=50
hystrix.command.HiveApi#hystrixError().circuitBreaker.sleepWindowInMilliseconds=2000
```

6、测试
先启动eureka项目，然后启动config项目，最后启动facade、hive项目。调用http://localhost:8882/hystrix/error接口，在第三次的时候发现hystrix断路器打开。如果注释掉第5步的特殊配置，由于我们默认配置的请求数要求比较多，所以第三次不会出现hystrix断路器打开。
