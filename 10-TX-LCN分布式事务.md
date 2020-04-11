### 一、启动TM分布式事务

首先需要下载TM并启动，可以从官网下载[TX-LCN官网](https://www.txlcn.org/zh-cn/index.html)。我这里使用的版本为最新的5.0.2，可以根据自己的需求进行选择性下载。下载完成后修改数据库及redis的连接，然后就可以直接启动了。启动完成后可以通过地址和端口访问TM的控制台。

### 二、添加maven配置

需要使用TX-LCN分布式事务的模块需要在pom文件中添加以下配置：

```json
    <dependency>
        <groupId>com.codingapi.txlcn</groupId>
        <artifactId>txlcn-tc</artifactId>
        <version>5.0.2.RELEASE</version>
    </dependency>
    <dependency>
        <groupId>com.codingapi.txlcn</groupId>
        <artifactId>txlcn-txmsg-netty</artifactId>
        <version>5.0.2.RELEASE</version>
    </dependency>
```

### 三、配置文件中添加TM地址

```json
tx-lcn.client.manager-address=127.0.0.1:8070
```
注意：这里的端口号，并不是TM项目的启动端口号。默认为8070

### 四、主启动类添加@EnableDistributedTransaction注解

### 五、参与事务的实现类添加@LcnTransaction注解

*****

测试：启动eureka、tx-lcn-one、tx-lcn-two项目。使用postman访问localhost:7001/account/transfer接口，该接口中已经手动抛错。

*****

创建Account表
```json
CREATE TABLE `account` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(32) DEFAULT NULL,
  `amount` double(64,0) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8
```

*****

创建TranRecord表
```json
CREATE TABLE `tranRecord` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `accountId` int(11) NOT NULL,
  `changeAmount` double(64,0) DEFAULT NULL,
  `changeType` varchar(16) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8
```

