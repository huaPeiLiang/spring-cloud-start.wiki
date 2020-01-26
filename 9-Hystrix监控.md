1、如果我们需要监控Hive服务，那么Hive服务需要符合以下几个特点。

      * 使用了Hystrix
```json
请参考[6 Hystrix集成](https://github.com/huaPeiLiang/spring-cloud-start/wiki/6-Hystrix%E9%9B%86%E6%88%90)
```

      * 引用了spring-boot-starter-actuator依赖
```json
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
```

      * 如果是2.0以上版本需要在启动类配置Servlet
```json
    @Bean
    public ServletRegistrationBean getServlet() {
        HystrixMetricsStreamServlet streamServlet = new HystrixMetricsStreamServlet();
        ServletRegistrationBean registrationBean = new ServletRegistrationBean(streamServlet);
        registrationBean.setLoadOnStartup(1);
        registrationBean.addUrlMappings("/hystrix.stream");
        registrationBean.setName("HystrixMetricsStreamServlet");
        return registrationBean;
    }
```

2、启动Hive服务，访问Hive服务地址/hystrix.stream，如果能看到不停刷新 ping：则表示成功。这里可能会有人遇到访问hystrix.stream一直在ping，就算调接口也没反应的问题，那是因为所有需要监控的接口都需要添加@HystrixCommand注解。

3、搭建监控服务
新建监控（monitor）项目，引入dashboard依赖。
```json
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
    </dependency>
```

4、启动类添加@EnableHystrixDashboard注解。启动监控项目，访问monitor服务地址/hystrix看到监控界面表示成功。在第一个输入框中输入需要监控的服务地址，比如：http://localhost:8881/hystrix.stream。然后点击下方的Monitor Stream按钮即可进入数据可视化监控界面。

5、如果Hive服务是个集群，如何监控所有的Hive服务？

   5.1、在监控服务中添加聚合依赖
```json
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-turbine</artifactId>
    </dependency>
```

   5.2、主启动类添加聚合注解@EnableTurbine。

   5.3、将监控服务注册到Eureka注册中心，这样可以使用服务名来找到需要监控的服务集群。

   5.4、配置默认聚合的服务
```json
turbine.appConfig=HIVE
turbine.appConfig.clusterNameExpression="'default'"
```

6、配置完成之后重新启动聚合服务，使用http://turbine-hostname:port/turbine.stream?cluster=[clusterName]地址访问需要监控的服务，也可以监控默认聚合的服务。