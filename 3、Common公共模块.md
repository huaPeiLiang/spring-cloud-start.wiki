1、创建一个maven项目，在pom.xml中定义好项目名称、版本号、打包类型等。

```json
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.start</groupId>
    <artifactId>common</artifactId>
    <version>1.0.1</version>
    <packaging>jar</packaging>
```

2、在其他模块的pom.xml中引用common包依赖

```json
<dependency>
        <groupId>com.start</groupId>
        <artifactId>common</artifactId>
        <version>1.0.1</version>
</dependency>
```

3、也可以将common包发布到自己的maven仓库中，比如阿里的仓库服务、“Nexus Repository Manager“搭建的私服等等。使用这种方法引用的时候就需要配置获取的地址。详细配置可以参考它们的官方文档。

***

* 已集成smtp、exchange邮件发送服务，代码参考common项目中com.start.util.MailUtil类。config中需要进行如下配置：
```json
#smtp
mail.smtp.host=smtp.exmail.qq.com
mail.sender.addr=xxx@xxx.com
mail.sender.pwd=password
mail.sender.name=name
#exchange
mail.exchange.domain=
mail.exchange.user=xxx@xxx.com
mail.exchange.password=password
mail.exchange.server=outlook.live.com
```

***

* 已集成腾讯短信服务，代码参考common项目中com.start.util.SmsUtil类。config中需要进行如下配置：
```json
# sms
sms.app.id=appId
sms.app.key=appKey
sms.template.id.bind.authentication=templateId
sms.sign=sign
```

***

* 已集成Apache Http远程调用，代码参考common项目中com.start.util.HttpsUtil类。

***

* 已集成itextpdf加水印、替换pdf文本信息功能，代码参考common项目中com.start.util.PdfUtil类。