The [JavaMelody Spring Boot Starter](../tree/master/javamelody-spring-boot-starter) facilitates the integration of JavaMelody in Spring Boot web applications.

## Integration for Spring Boot 2

See the [example project](../tree/master/javamelody-for-spring-boot) for a demonstration.

For Spring Boot 1, see the [integration in Spring Boot without the spring-boot-starter](#or-integration-without-the-spring-boot-starter), because the spring-boot-starter is no longer compatible with Spring Boot 1.

To integrate JavaMelody in a Spring Boot 2 app, simply add the following dependency to your Maven pom.xml:

```xml
<dependency>
	<groupId>net.bull.javamelody</groupId>
	<artifactId>javamelody-spring-boot-starter</artifactId>
	<version>1.75.0</version>
</dependency>
```

Then you can run your spring-boot application and open http://localhost:8080/monitoring to browse the monitoring reports.

Optionally, add the [iText 2.1.7 dependency](UserGuide#dependencies) in your pom.xml if you want to use PDF exports.

Spring beans having an annotation [@Controller](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/stereotype/Controller.html), [@RestController](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html), [@Service](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/stereotype/Service.html), and [RestTemplate](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) defined as bean, and _since v1.68_, beans and methods having an annotation [@Async](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Async.html) are automatically monitored. Otherwise, if you want to monitor method calls on some Spring beans, you can add ```@MonitoredWithSpring``` on those classes or methods.

If your application can't start because of auto-proxy issues, such as `The bean could not be injected as ...`, add the following in your application.xml:
```yml
javamelody:
  advisor-auto-proxy-creator-enabled: false
```

and add the following dependency in your pom.xml:
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

## Configuration

If you want, you can configure other settings by using configuration properties prefixed with `javamelody` in your `application.yml` or `application.properties`.

Example for `application.yml`:

```yml
javamelody:
  # Enable JavaMelody auto-configuration (optional, default: true)
  enabled: true
  # Data source names to exclude from monitoring (optional, comma-separated)
  excluded-datasources: secretSource,topSecretSource
  # Enable monitoring of Spring services and controllers (optional, default: true)
  spring-monitoring-enabled: true
  # Initialization parameters for JavaMelody (optional)
  # See: https://github.com/javamelody/javamelody/wiki/UserGuide#6-optional-parameters
  init-parameters:
    # log http requests:
    log: true
    # to exclude images, css, fonts and js urls from the monitoring:
    #url-exclude-pattern: (/webjars/.*|/css/.*|/images/.*|/fonts/.*|/js/.*)
    # to aggregate digits in http requests:
    #http-transform-pattern: \d+
    # to add basic auth:
    #authorized-users: admin:pwd
    # to change the default storage directory:
    #storage-directory: /tmp/javamelody
    # to change the default "/monitoring" path:
    #monitoring-path: /admin/performance
```

Example for `application.properties`:

```properties
# Enable JavaMelody auto-configuration (optional, default: true)
javamelody.enabled=true
# Data source names to exclude from monitoring (optional, comma-separated)
javamelody.excluded-datasources=secretSource,topSecretSource
# Enable monitoring of Spring services and controllers (optional, default: true)
javamelody.spring-monitoring-enabled=true
# Initialization parameters for JavaMelody (optional)
# See: https://github.com/javamelody/javamelody/wiki/UserGuide#6-optional-parameters
#    log http requests:
javamelody.init-parameters.log=true
#    to exclude images, css, fonts and js urls from the monitoring:
# javamelody.init-parameters.url-exclude-pattern=(/webjars/.*|/css/.*|/images/.*|/fonts/.*|/js/.*)
#    to aggregate digits in http requests:
# javamelody.init-parameters.http-transform-pattern: \d+
#    to add basic auth:
# javamelody.init-parameters.authorized-users=admin:pwd
#    to change the default storage directory:
# javamelody.init-parameters.storage-directory=/tmp/javamelody
#    to change the default "/monitoring" path:
# javamelody.init-parameters.monitoring-path=/admin/performance
```

To enable the monitoring of methods annotated with [@Scheduled](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html) or [@Schedules](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Schedules.html):
1. add the following in your application.yml:
```yml
javamelody:
  advisor-auto-proxy-creator-enabled: false
  scheduled-monitoring-enabled: true
```
2. add a dependency on aop in your pom.xml:
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

## Configuration in case of management port

_(Since 1.76)_ 

Perhaps you already use a [management http port](https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-monitoring.html) (e.g. 8081) different from the application http port (8080). In that case, you may want to use the management port also to display the monitoring reports, instead of using the default application http port to display the reports. For that:

1. If not already done, configure the actuator and the management http port, in pom.xml:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

and in application.yml (or in application.properties), for example on 8081:

```yml
management.server.port: 8081
```

2. Enable the "monitoring" management endpoint and expose it over http, in application.yml (or in application.properties) :

```yml
management.endpoints.web.exposure.include: info,health,monitoring

javamelody:
  management-endpoint-monitoring-enabled: true
```

3. Start the application and see that:
- `http://localhost:8080/monitoring` is now forbidden access
- `http://localhost:8081/actuator/monitoring` is now available

4. Secure the access to the monitoring endpoint:
See [doc](https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html#production-ready-endpoints-security) or use the `authorized-users` or `allowed-addr-pattern` javamelody init-parameters in application.yml/application.properties.

## Or integration without the Spring Boot Starter
  * Add [javamelody-core dependency](UserGuide#dependencies) in your pom.xml.
  * Then, copy this example of [JavaMelodyConfiguration](../blob/without-spring-boot-starter/javamelody-for-spring-boot/src/main/java/hello/JavaMelodyConfiguration.java) class in your application.