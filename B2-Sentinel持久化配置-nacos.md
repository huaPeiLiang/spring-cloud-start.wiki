### 一、在需要集成Sentinel的项目pom文件中添加如下依赖。
```json
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.csp</groupId>
            <artifactId>sentinel-datasource-nacos</artifactId>
            <version>1.5.2</version>
        </dependency>
```

### 二、在需要集成Sentinel的项目配置文件中添加如下配置。
```json
# sentinel dashboard
spring.cloud.sentinel.transport.dashboard=localhost:8080
# 流控规则
spring.cloud.sentinel.datasource.ds1.nacos.server-addr=localhost:8848
spring.cloud.sentinel.datasource.ds1.nacos.data-id=mz-sentinel-flow
spring.cloud.sentinel.datasource.ds1.nacos.group-id=DEFAULT_GROUP
spring.cloud.sentinel.datasource.ds1.nacos.data-type=json
spring.cloud.sentinel.datasource.ds1.nacos.rule-type=flow
# 熔断规则
spring.cloud.sentinel.datasource.ds2.nacos.server-addr=localhost:8848
spring.cloud.sentinel.datasource.ds2.nacos.data-id=mz-sentinel-degrade
spring.cloud.sentinel.datasource.ds2.nacos.group-id=DEFAULT_GROUP
spring.cloud.sentinel.datasource.ds2.nacos.data-type=json
spring.cloud.sentinel.datasource.ds2.nacos.rule-type=degrade
# 系统规则
spring.cloud.sentinel.datasource.ds1.nacos.server-addr=localhost:8848
spring.cloud.sentinel.datasource.ds1.nacos.data-id=mz-sentinel-system
spring.cloud.sentinel.datasource.ds1.nacos.group-id=DEFAULT_GROUP
spring.cloud.sentinel.datasource.ds1.nacos.data-type=json
spring.cloud.sentinel.datasource.ds1.nacos.rule-type=system
```

### nacos中添加对于的配置。

流控策略配置：

```json
[
    {
        "resource": "资源名",
        "limitApp": "流控针对的调用来源，default不区分来源",
        "grade": "限流类型（0-根据并发数量限流；1-根据QPS限流）",
        "count": "限流阈值",
        "strategy": "调用关系限流策略，默认为0",
        "controlBehavior": "限流效果（0-直接拒绝；1-WarmUp；2-匀速排队）",
        "clusterMode": "是否是集群模式（false-不是；true-是）",
        "clusterConfig"：{
            "flowId":"（必需）全局唯一的规则 ID，由集群限流管控端分配",
            "thresholdType ":"阈值模式，默认（0）为单机均摊，1 为全局阈值",
            "fallbackToLocalWhenFail ":"在 client 连接失败或通信失败时，是否退化到本地的限流模式"
        }
    }
]
```

熔断策略配置：
```json
[
    {
        "resource": "资源名",
        "grade":" 熔断类型，默认0（0-平均响应时间；1-异常比例；2-异常数）",
        "count": "熔断阈值",
        "timeWindow": "时间窗口",
        "rtSlowRequestAmount":"RT 模式下 1 秒内连续多少个请求的平均 RT 超出阈值方可触发熔断（1.7.0 引入）,默认值：5",
        "minRequestAmount":"异常熔断的触发最小请求数，请求数小于该值时即使异常比率超出阈值也不会熔断（1.7.0 引入）,默认值：5"
    }
]
```

系统配置：
```json
{
    "highestSystemLoad":"Load自适应",
    "highestCpuUsage":"CUP usage",
    "qps":"入口QPS",
    "avgRt":"平均RT",
    "maxThread":"并发线程数"
}
```
