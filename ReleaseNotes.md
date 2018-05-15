### Next release (master) ###

 * Upgrade build of [javamelody-spring-boot-starter](https://github.com/javamelody/javamelody/wiki/SpringBootStarter) to Java 8 and Spring-boot 2 ([#741](../issues/741)).
 * Enhancement: When using Spring MVC, use path from [@RequestMapping](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html) annotations as http request name, in order to reduce the need of http-transform-pattern parameter ([242fb14](../commit/242fb14eac82f65c537cac440c40f59c5ab3628b))
 * Enhancement: After generating a heap dump, zip it to reduce its size ([98cb8bc](../commit/98cb8bc08103f2ff00a4f5e72be64ddf278f2656))

### 1.72.0 ### 

 * In the [Jenkins Monitoring plugin](https://wiki.jenkins.io/display/JENKINS/Monitoring), fix [#735](../issues/735): NPE when there are no executors.
 * Fix [#737](../issues/737) for StatsD integration.
 * Fix [#731](../issues/731): When using [CloudWatch](UserGuideAdvanced#sending-metrics-to-aws-cloudwatch), Cloudwatch metric upload can't handle more then 20 items (with help from _marcrelation_).
 * Fix [#668](../issues/668): `RrdException: Invalid timestamps specified` in some particular case when using custom period.
 * Enhanced: when using the optional collect server and when having several nodes in a monitored application, if a node is unavailable, continue to collect data with the others ([#736](../issues/736)).

### 1.71.1 ### 

  * For the JIRA/Confluence/Bamboo plugin only, fix broken auth when using JIRA 7.7.1.

### 1.71.0 ### 

  * Fix [#700](../issues/700) for Prometheus integration (with help from _Stefan Penndorf_).
  * Fix [#701](../issues/701) for Datadog integration (PR [#702](../pull/702), thanks to _bluegaspode_).
  * Fix [#718](../issues/718): NPE when displaying the webapp dependencies in some particular case.
  * In the [Jenkins Monitoring plugin](https://wiki.jenkins.io/display/JENKINS/Monitoring), added JEP-200 exclusions when using monitoring with slaves (PR [#6](https://github.com/jenkinsci/monitoring-plugin/pull/6) thanks to Jesse Glick)
  * improved: Warn in the reports if multiple instances use the same storage directory ([#692](../issues/692))
  * improved: If the `application-name` parameter is defined, use it when publishing metrics to InfluxDB, Graphite, StatsD, CloudWatch or Datadog instead of the context path ([#694](../issues/694))
  * improved: When there are more than 10 monitored applications (for ex. 60) in the same optional collector server, display a usable table instead of a long list ([#675](../issues/675))
  * added: When using the optional collect server with ephemeral applications or application's nodes (for example with load-based auto scaling), the addresses and status of the nodes may change dynamically and you may find difficult to manually maintain the list of applications to monitor in the collect server. In that case, you can call an api in your application code to automatically register the application or the application's node when starting and unregister it when stopping. See [doc](UserGuideAdvanced#7-automatic-registration-of-applications). ([#679](../issues/679))
  * added: When using the [reports by mail](UserGuide#14-weekly-daily-or-monthly-reports-by-mail), a new javamelody parameter `mail-subject-prefix` can be used to configure the subject of the mail notification. For example, in a Tomcat context file: `<Parameter name='javamelody.mail-subject-prefix' value='Production environment JavaMelody reports for {0}' override='false'/>` (PR [#710](../pull/710), thanks to _vkpandey82_)
  * added: In the [External API](ExternalAPI), the url `monitoring?part=lastValue&format=json` now returns all the last values by names. (The url `monitoring?part=lastValue&graph=usedMemory` already returns the last value of a single graph by name.)

### 1.70.0 ### 

  * added: integration with **Prometheus**: Metrics are already displayed in the monitoring reports. You can also scrape the same metrics from [Prometheus](https://prometheus.io/) at the frequency you wish for advanced visualizations, if you have a Prometheus server installed (PR [#682](../pull/682) & PR [#684](../pull/684), thanks to _slynn1324_). See [doc](UserGuideAdvanced#exposing-metrics-to-prometheus).
  * added integration with **StatsD**: Metrics are already displayed in the charts of the monitoring reports. As an extra, you can also publish the same metrics to [StatsD](https://github.com/etsy/statsd), if you have a StatsD daemon installed. The parameter is `statsd-address`, see [doc](UserGuideAdvanced#sending-metrics-to-statsd). ([92aeffe](../commit/92aeffe800194544b9c91c1c799b36e74d4b7436))
  * fix [#672](../issues/672): because of issues with aspectj / auto-proxy in some cases, methods annotated by [@Async](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Async.html), [@Scheduled](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html) or [@Schedules](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Schedules.html) are no longer automatically monitored when using `net/bull/javamelody/monitoring-spring.xml`. They are now monitored by adding `net/bull/javamelody/monitoring-spring-scheduled.xml` in the Spring context.
  * fix [#681](../issues/681): upgrade prototype.js, effects.js and slider.js
  * fix [#665](../issues/665): fix jdbc undeploy in WildFly 10.1.0 / JBoss EAP 7.0 (with help from _Christoph Böhme_)
  * In Jira 6+, make sure that the current user is an ApplicationUser ([PR #2](https://github.com/javamelody/jira-confluence-javamelody/pull/2), thanks to _Andreas Ebert_)
  * In **Bamboo 6+**, fix [#671](../issues/671): Monitoring page forbidden
  * In the javamelody grails plugin, when using **Grails 3.2.11**, fix [#43](https://github.com/javamelody/grails-melody-plugin/issues/43), "No signature of method: java.lang.String.encodeAsHTML()", ([PR #50](https://github.com/javamelody/grails-melody-plugin/pull/50), thanks to _Graeme Rocher_ and _Sébastien Martin_) and fix [#48](https://github.com/javamelody/grails-melody-plugin/issues/48): "No value for key [org.springframework.jdbc.datasource.LazyConnectionDataSourceProxy] bound to thread" ([PR #51](https://github.com/javamelody/grails-melody-plugin/pull/51), thanks to _Sébastien Martin_)

### 1.69.0 ### 

  * fix [#648](../issues/648): When using Quartz 2.2, IncompatibleClassChangeError: Found interface org.quartz.Trigger, but class was expected.
  * In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), fix NPE when using [CloudWatch](UserGuideAdvanced#sending-metrics-to-aws-cloudwatch) or [Graphite](UserGuideAdvanced#sending-metrics-to-graphite) ([3e2b872](../commit/3e2b8720f90514c000519055635ad0bb5f426531)).
  * In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring) with FreeBSD, fix [JENKINS-45963](https://issues.jenkins-ci.org/browse/JENKINS-45963): if the collect fails for one slave, continue with the others
  * fix: when having several monitored webapps and for each one a different datasource and the javamelody `datasources` parameter, the sql statistics may be displayed in the monitoring of the wrong webapp ([b06f34f](../commit/b06f34f27051833e084048b6d928bce7a00a9253) and [93960c0](../commit/93960c08daddddae7dd01fc81eafa2a84d6d75fa)).
  * added integration with **InfluxDB**: Metrics are already displayed in the charts of the monitoring reports. Like integrations with [Graphite](UserGuideAdvanced#sending-metrics-to-graphite) and [AWS CloudWatch](UserGuideAdvanced#sending-metrics-to-aws-cloudwatch), you can also publish the same metrics to [InfluxDB](https://www.influxdata.com/time-series-platform/) for advanced visualizations, if you have an InfluxDB server installed. The parameter is `influxdb-url`, see [doc](UserGuideAdvanced#sending-metrics-to-influxdb). ([f7c8503](../commit/f7c850361bec907aaba39861e473092043e75cc4))
  * added integration with **Datadog**: Like for InfluxDB, you can also publish the same metrics to [Datadog](https://www.datadoghq.com/) for advanced visualizations. The parameter is `datadog-api-key`, see [doc](UserGuideAdvanced#sending-metrics-to-datadog). ([239aa4e](../commit/239aa4e4cdf3c2943caff779a2f5492772f1500f))
  * Removed HibernateBatchFactory from [source](../blob/javamelody-core-1.68.0/javamelody-core/src/main/java/net/bull/javamelody/HibernateBatcherFactory.java) and from [wiki](UserGuideAdvanced/_compare/c5568760fc8c7fa0f1e0657b835acd7233bf2ffe...7f26893c63b22b750390bb3ad7c296e31dab8582), which is certainly no longer used by anybody.

### 1.68.1 ### 
(for javamelody-core and javamelody-spring-boot-starter)

  * fix [#645](../issues/645): When using Quartz 2, ClassNotFoundException: net.bull.javamelody.Quartz2Adapter (thanks to _cyburglar_)
  * fix [#643](../issues/643): When using the javamelody-spring-boot-starter, scheduling of methods annotated with @Scheduled does not work. The monitoring of those method is now no longer enabled by default. To enable again the monitoring of those methods see the updated [doc](SpringBootStarter).

### 1.68.0 ###

  * improved (Brazilian) Portuguese translation (PR [#642](../pull/642), thanks to _Sandro Giacomozzi_).
  * fix [#634](../issues/634): Deployment error related to CDI in WebLogic and warnings in JBoss (thanks to _jncharpin_)
  * fix [#639](../issues/639): Deployment warning related to CDI in WebLogic 12.2 (thanks to _Michael Dobrovnik_)
  * fix: When using JIRA v7, with the monitoring plugin, add again the "Monitoring" link in the menu of the Administration / System page ([38b8593](../../jira-confluence-javamelody/commit/38b8593bab6b2dd37b2a421e412133ad20ce43b8)).
  * fix: When using the [Spring boot starter](SpringBootStarter), parameters were ignored in Spring Boot app deployed as war in Tomcat ([6e0b2cb](../commit/6e0b2cb79c8e6b5525e43801e1aa96f134f9baa2) for [#632](../issues/632)).
  * fix [#638](../issues/638): When using [scripts and alerts](ScriptsAndAlerts), ClassNotFoundException in Jenkins if the monitored webapp is using Ehcache or Quartz jobs.
  * fix [#42](https://github.com/javamelody/grails-melody-plugin/issues/42): In the JavaMelody Grails plugin, fix compatibility with Grails 3.3 (and starting with this release, it will not be compatible anymore with Grails 3.1 and before).
  * fix [#46](https://github.com/javamelody/grails-melody-plugin/issues/46): The JavaMelody Grails plugin must load after grails-quartz plugin to allow full reconfiguration of the scheduler thread (thanks to _Jerry Boonstra_)
  * Internal classes moved: At last, after years of waiting, it's possible in JDK 9 to have internal classes public but not accessible outside of the javamelody jar file, like if these classes were not public. So, many internal classes, which were not public and all in the `net.bull.javamelody` package, are now moved to `net.bull.javamelody.internal.*` packages. Beware, applications must not import the classes in the `net.bull.javamelody.internal.*` packages. And to be sure of that, a `module-info.java` file will be added and the internal packages will not be exported outside of the javamelody module. (As a reminder, the goal of having internal classes opposed to a public and documented API is to be able to refactor and improve the implementation freely without ever breaking applications.)
  * added: With Spring, when using `net/bull/javamelody/monitoring-spring.xml` in the Spring context or when using the [Spring boot starter](SpringBootStarter), automatically monitor the execution of methods having a [@Controller](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/stereotype/Controller.html), [@RestController](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html), [@Service](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/stereotype/Service.html), [@Async](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Async.html), [@Scheduled](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html) or [@Schedules](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/Schedules.html) annotation ([c7c45ab](../commit/c7c45ab3e1d833f8bc5c1e819fbf905088c6591f))
  * added: When using EJB, automatically monitor the execution of methods having an [@Asynchronous](http://docs.oracle.com/javaee/6/api/javax/ejb/Asynchronous.html) annotation ([31b723c](../commit/31b723c27f0b08e664dd288618894fcc2d99ba66)).
  * added integration with **Graphite**: Metrics are already displayed in the charts of the monitoring reports. As an extra, you can also publish the same metrics to [Graphite](https://graphiteapp.org/) for advanced visualizations, if you have a Graphite server installed. The parameter is `graphite-address`, see [doc](UserGuideAdvanced#sending-metrics-to-graphite). ([ce94787](../commit/ce947870ed120589c49b2e080ea7be17f8ef07b0))
  * added integration with **AWS CloudWatch**: Like for Graphite, you can also publish the same metrics to [AWS CloudWatch](https://aws.amazon.com/cloudwatch/) for custom visualizations and mail or autoscaling alarms, if you have AWS EC2 server instance(s) with detailed monitoring in AWS CloudWatch. The parameter is `cloudwatch-namespace`, see [doc](UserGuideAdvanced#sending-metrics-to-aws-cloudwatch). ([e65d605](../commit/e65d6054acec4b1126a212b9ec4605c020c7186a))
  * added: In the list of threads, add an action to send an interrupt signal to a thread. The thread can test Thread.currentThread().isInterrupted() to stop itself. ([7977f2b](../commit/7977f2b98020aebbc254d1e19138782bed882d73))
  * added: PDF link in the threads page ([b356132](../commit/b356132e06047fdae09fd63f5212464e7da9efe9))

### 1.67.0 ###

  * known major issue in 1.67.0, [#634](../issues/634): Deployment error related to CDI in **WebLogic** and warnings in **JBoss**.
  * fix RUM monitoring when the URL ends with '/' in 1.66.0.
  * fix [#617](../issues/617): Charts of http/sql stats can not be viewed after restarting the application (with help from _goldyliang_).
  * fix [#622](../issues/622): In the collector server, malformed main html page when the monitored app is down.
  * fix [#623](../issues/623): In the collector server, spikes on gc, transaction and cpu graphs after collector restart.
  * fix: In the collector server, after a restart, a monitored application can't be removed if it is no longer available.
  * fix [#631](../issues/631): When using the collector server, minor security issue if XML transport format with xstream is configured in the collector server parameters.
  * fix: If the monitoring of an invalid JNDI datasource fails, don't ignore the others ([dca0b07](../commit/dca0b0756044d0cd91327afa88d8ba4465493a7b)).
  * added: When using Ehcache, display keys from the caches and add ability to remove a specific key from a cache (PR [#630](../pull/630), thanks to _Aleksandr Mashchenko_).
  * added: Display the number of http sessions and sessions mean size before the list of sessions, when there are more than 20 (PR [#629](../pull/629), thanks to _Aleksandr Mashchenko_).
  * improved: When displaying Java sources from stack-traces, locate more sources by reading Maven pom.xml of the webapp and of the other dependencies, when they exist.
  * added: Display **webapp dependencies** in a new page, accessed by a link in the System informations details, and include detailed name, website url, Maven groupId:artifactId:version and license of each dependency, based on Maven pom.xml files. ([e7607c1](../commit/e7607c19087d6b592c92c38b50b5e2fd1d9fd306), except in JIRA/Confluence/Bamboo because of OSGi restrictions)
  * added: With Spring, when using `net/bull/javamelody/monitoring-spring.xml` in the Spring context or when using the [Spring boot starter](SpringBootStarter), add a link to display "**Spring beans**", in System informations next to the "JNDI tree" link ([5cd7c5a](../commit/5cd7c5a1a76e7e20c8c02ce7661aba067565067e)).
  * added: With Spring again, when using `net/bull/javamelody/monitoring-spring.xml` in the Spring context or when using the [Spring boot starter](SpringBootStarter), if RestTemplate is used and if it is defined as Spring bean (for example, `<bean id="restTemplate" class="org.springframework.web.client.RestTemplate" />`), then the REST http calls from the webapp with this RestTemplate are monitored and response times are displayed in the Spring statistics of the monitoring report ([b672ddb](../commit/b672ddb074ca8a3ad4c8b07c127465b62f1b363a)).
  * added: In the **database reports**, 10 new reports for MySQL (with help from [MySQL perf analyzer](https://github.com/yahoo/mysql_perf_analyzer/blob/master/myperf/src/main/resources/sql.xml), Apache license): long running queries, statistics of tables, unused indexes, events waits summary, table access summary, index access summary, table lock wait summary, tables without PK, queries summary for the last 24h, memory summary (this last one works only in MySQL v5.7) and 1 new report for Oracle database: statistics of tables ([62d86d1](../commit/62d86d1238d414d96a97e4faa2ffb7bc99126d79)).
  * added: When the webapp is built by Maven or when the [javamelody parameter](UserGuide#6-optional-parameters) `application-version` is set, the version of the webapp is displayed at the top of the report and a drop-down list of versions next to "Customized" period allows to display the report for the period of each version deployed, to compare between them for example. ([d61e65f](../commit/d61e65f82c936e5dc986e4f850d4a5998b9caa2d), based on an idea by _dhartford_).
  * added: Like for [EJB monitoring](UserGuide#8-business-facades-ejb-jarxml-file-if-ejb3), monitor CDI (or EJB 3.1) beans by simply adding the `@net.bull.javamelody.Monitored` annotation on beans classes or methods to monitor ([3f60bff](../commit/3f60bffb64632559cb7f6b3645c1dcf5488dca63)).
  * added: **[Real User Monitoring (RUM)](https://en.wikipedia.org/wiki/Real_user_monitoring)**. It allows to measure the experience from the end user perspective, by monitoring times in the browser for each html page until it is displayed and ready to be used ([b85652a](../commit/b85652a182d05517ad8151f4101d584ecc007517), see [doc](UserGuide#18-real-user-monitoring)).
  * The Real User Monitoring works by injecting on the fly a [Boomerang](https://soasta.github.io/boomerang/doc/) javascript at the end of html pages, just before the `</body>` end tag, which sends data back to the monitoring in your server. Then in the detailed monitoring report of http requests for html pages, times and percentages are displayed for Network, Server execution, DOM processing and Page rendering, to compare which ones contribute to a good or bad end user experience. The Real User Monitoring does not add a noticeable overhead on the server, but the javascript adds a simple http(s) call for each html page, which may add a small overhead on the client browser.
  * This Real User Monitoring is **not enabled by default**. To enable it, add a parameter `rum-enabled` in web.xml, in context or in system properties like the other [javamelody parameters](#6-optional-parameters). For example in your WEB-INF/web.xml file:

```xml
	<filter>
		<filter-name>javamelody</filter-name>
		<filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
		<init-param>
			<param-name>rum-enabled</param-name>
			<param-value>true</param-value>
		</init-param>
	</filter>
	...
```
  * improved: when using the net.bull.javamelody.JdbcDriver in your configuration (without a datasource), accept the driver class in the jdbc URL like in the jdbc properties ([617adff](../commit/617adff519dd56713bee3c8525a72b59213e6910)). For example in hibernate.cfg.xml:

```xml
<property name="hibernate.connection.driver_class">net.bull.javamelody.JdbcDriver</property>
<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/myschema?driver=com.mysql.jdbc.Driver</property>
```
or
```xml
<property name="hibernate.connection.driver_class">net.bull.javamelody.JdbcDriver</property>
<property name="hibernate.connection.driver">com.mysql.jdbc.Driver</property>
<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/myschema</property>
```

### 1.65.0 ###

  * fix NoSuchMethodError: net.sf.ehcache.Ehcache.getStatistics() in 1.64 (issue [#616](../issues/616))
  * fix compatibility with **Java 9**. (PR [#609](../pull/609) for issue [#556](../issues/556) , thanks to _James Pether Sörling_)
  * In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), fix [JENKINS-42112](https://issues.jenkins-ci.org/browse/JENKINS-42112) : HTTP user session is reported as "anonymous" when using anything but AbstractPasswordBasedSecurityRealm (like Google login plugin or Cloudbees Operations Center).
  * In the [Liferay plugin](LiferayPlugin), fix compatibility with **Liferay 7** ([649fd35](../commit/649fd357c28d35d561c5f62d6909a05720634a69) and PR [#7](https://github.com/javamelody/liferay-javamelody/pull/7) with help from _Inácio Nery_ from Liferay, fixed in [1.63.1](https://github.com/javamelody/liferay-javamelody/releases))
  * [Liferay plugin](LiferayPlugin) is now published in the [Liferay marketplace](https://web.liferay.com/marketplace/-/mp/application/86496285).
  * improved: make easier the selection of the stack-trace text in the tooltips of the threads list ([736cf0e](../commit/736cf0ed88f81e8e4c0ef92b6151cfe62119bc17))
  * added: **[javamelody sprint boot starter](SpringBootStarter)** to simplify configuration of javamelody when using Spring Boot (PR [#615](../pull/615) thanks to _Georg Wittberger_).
  * added: **pdf report in the detail page of a request**. ([28e2474](../commit/28e24742c6a2a9838ce1aaf34acb152b031e6497))
  * added: links to view **java source from errors and threads stack-traces**. ([e5263bf](../commit/e5263bf08e36ab7be35c639ba7e2899d4c0ced5d))

<a href='resources/images/java_source.png'><img src='resources/images/java_source.png' alt='source' width='75%' /></a>
  * Source from the JDK and source from artifacts built by Maven and available in [Maven central](https://search.maven.org/) can be viewed. So if your server uses a JRE and not a JDK, source from the JDK are not available. And note that many artifacts available in Maven central were not built by Maven, for example Tomcat libraries, so sources of those artifacts can't be located.
  * The javamelody parameter `maven-repositories` can be used like the other [javamelody parameters](UserGuide#6-optional-parameters), to search for sources of Maven artifacts in other repositories than your local repository and than Maven central, and such as your own company repository containing the sources of your own app. The parameter value must be a comma separated list of Maven repositories URLs (`~/.m2/repository,https://repo1.maven.org/maven2/` by default and recommended as last repositories). And if your repository needs basic authentication, you can insert "username:password" in the URL. For example in the web.xml :

```xml
    <filter>
        <filter-name>javamelody</filter-name>
        <filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
        <init-param>
            <param-name>maven-repositories</param-name>
            <param-value>https://myusername:secret@repo.mycorp.com,~/.m2/repository,https://repo1.maven.org/maven2/</param-value>
        </init-param>
    </filter>
    ...
```

  * added: new javamelody parameter `application-name`, to override the default one based on the context path of the webapp and on the hostname. Using this parameter will change the default storage directory path. (PR [#604](../pull/604) thanks to _kai-modrzok_)
  * added: if the javamelody parameter `jmx-expose-enabled` is set to true, then **javamelody mbeans** are available with aggregated statistics data about requests. See [doc](UserGuideAdvanced#exposing-data-as-jmx-mbeans). (PR [#591](../pull/591) thanks to _Alexey Pushkin_)

<a href='resources/images/javamelody-mbeans.png'><img src='resources/images/javamelody-mbeans.png' alt='mbeans' width='100%' /></a>

  * doc added: [Summary of javamelody parameters](Parameters) to extend the [user's guide](UserGuide) 
  * removed: specific support of Jonas application server for datasource monitoring ([dab4131](../commit/dab4131c3d7d3d594779027d365224df324bc8f6))
  * removed: zip file of sources is not published anymore in [releases](../releases), since source code is easy to [browse](..) or to download for each [release](../releases).
  * moved: source and jar file download of the [JIRA / Confluence / Bamboo plugin](AtlassianPlugin) are moved to [a new repository](https://github.com/javamelody/jira-confluence-javamelody/releases)

### 1.63.0 ###

  * Fix **Liferay plugin compatibility** [issue 5](https://github.com/javamelody/liferay-javamelody/issues/5): Javamelody breaks web content edition, since Liferay 6.2 CE GA5 and EE SP13 and [issue 6](https://github.com/javamelody/liferay-javamelody/issues/6): since Liferay 6.2 EE SP15, error "Please select a valid change frequency" when editing a web content. (Fixed in 1.62.1)
  * Sonar v6.1 released on October 13, 2016 is known to be incompatible with the [Sonar plugin](UserGuide#sonar-plugin). There is [PR 1305](https://github.com/SonarSource/sonarqube/pull/1305) in Sonar to fix this issue. (Merged and released in Sonar v6.2).
  * When using **JPA** Criteria API with Hibernate or EclipseLink, fix JPA requests names like `CriteriaQueryImpl@3b0cc2d` ([e60df91](../commit/e60df915229ca0d8d24fe16b1eb81a379f840e4e), with help from _Christoph Linder_ who is at the origin of this change and [this page](https://antoniogoncalves.org/2012/05/24/how-to-get-the-jpqlsql-string-from-a-criteriaquery-in-jpa/) from _Antonio Goncalves_). For example, when using Hibernate, it will display JPQL instead, but still waiting Hibernate to [implement CriteriaQueryImpl.toString()](https://hibernate.atlassian.net/browse/HHH-10980).
  * Refactored JPA code to make it more clear (thanks to _Christoph Linder_).
  * fix [issue 592](../issues/592): some file handles may be left open when having frequent undeploy / redeploy.
  * fix [issue 594](../issues/594) and [issue 596](../issues/596): StringIndexOutOfBoundsException in the reports and jdbc datasource not monitored, when using Paraya server (thanks to _Thomas Kernstock_).
  * added: `/* BATCH */` prefix in batch sql requests to discern that in this case 1 hit is for a whole batch ([44bc752](../commit/44bc7527355f737fb2da55a102eef6e589fab43a)). 
  * added: configuration to be able to use forward instead of include in CustomResourceFilter ([PR 599](../pull/599) thanks to _James Pether Sörling_ for [issue 597](../issues/597) using Vaadin).
  * added: check for updated version of javamelody. If a new version is available, a message is now displayed at the top of the report to notify about the new version. For that, javamelody pings the server javamelody.org. And to better understand javamelody users, anonymous data such as java version and OS is sent to that server at the same time. An example of the data sent is: `{uniqueId="3d117c04b914c78ddbaf14818c404c8e88c6e56f", serverInfo="Apache Tomcat/8.5.9", javamelodyVersion="1.63.0", applicationType="Classic", javaVersion="Java(TM) SE Runtime Environment, 1.8.0_111-b14", jvmVersion="Java HotSpot(TM) 64-Bit Server VM, 25.111-b14, mixed mode", maxMemory="1024", availableProcessors="4", os="Windows 7, Service Pack 1, amd64/64", databases="", countersUsed="http|sql|error|log", parametersUsed="log", featuresUsed="pdf", locale="fr_FR", usersMean=1, collectorApplications=-1}`.
  * Usage stats based on the anonymous data will be publicly available at http://javamelody.org/usage/stats for applications using JavaMelody v1.63 or later and able to contact the server.
  * You may disable the update check with the javamelody parameter `update-check-disabled=true` in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters).
  * The **online demo** of javamelody is finally back. To see it, you can play a bit with [this app](http://javamelody.org/demo/) (written by Benjamin Durand some years ago) to be sure to have some data in http and sql statistics, then open the [monitoring page](http://javamelody.org/demo/monitoring) to explore the reports.

### 1.62.0 ###

  * fix [XSS](http://en.wikipedia.org/wiki/Cross-site_scripting) (reported by _Omar El Mandour_, CVE-2016-1000273)
  * In the JavaMelody Grails plugin, fix interception when method is a closure ([grails PR 31](https://github.com/javamelody/grails-melody-plugin/pull/31) and [grails PR 37](https://github.com/javamelody/grails-melody-plugin/pull/37), thanks to _Alessandro Gastaldi_ and _Sébastien Martin_)

### 1.61.0 ###

  * fix [XSS](http://en.wikipedia.org/wiki/Cross-site_scripting) (reported by _Dallas Kaman, Praetorian Group_)
  * In the JavaMelody Grails plugin, fix to remove views that cause collision with other plugins/app. ([grails PR 36](https://github.com/javamelody/grails-melody-plugin/pull/36), thanks to _Christian Oestreich_, fixed in v1.60.1)
  * added: monitoring **MongoDB** queries. See the [documentation](UserGuideAdvanced#mongodb-monitoring).
  * added: in the [Spring Boot configuration](../blob/master/javamelody-for-spring-boot/src/main/java/hello/JavaMelodyConfiguration.java) example, automatic monitoring of Spring services and controllers, without having to use the ```@MonitoredWithSpring``` annotation.
  * ~~added jpa-naming-strategy parameter to allow customization of request names displayed in JPA statistics. (based on [PR 567](../pull/567), thanks to _Christoph Linder_). But still waiting Hibernate to [implement CriteriaQueryImpl.toString()](https://hibernate.atlassian.net/browse/HHH-10980).~~
  * upgraded jpa api to 2.1.
  * New [javamelody plugin](https://github.com/javamelody/alfresco-javamelody) to monitor a [Alfresco](http://www.alfresco.com/) server. Documentation is [here](AlfrescoPlugin)

### 1.60.0 ###

  * Fix XSS in graph page ([PR 555](../pull/555), thanks to _Tim Helmstedt_)
  * In the JavaMelody Grails plugin, migrate the plugin to Grails 3.x and upload it to Bintray ([grails PR 33](https://github.com/javamelody/grails-melody-plugin/pull/33), thanks to _Sergio Michels_). The plugin is available in Bintray [here](https://bintray.com/grails/plugins?filterByPkgName=grails-melody-plugin).
  * Documentation for the JavaMelody Grails plugin is updated and moved at http://www.grails.org/plugins.html#plugin/grails-melody-plugin. For v1.60, you can install the plugin in Grails 3, with just a dependency:
```groovy
dependencies {
    runtime 'org.grails.plugins:grails-melody-plugin:1.60.0'
}
```
  * [Sergio Michels](https://github.com/sergiomichels) is now committer in the [JavaMelody Grails plugin](https://github.com/javamelody/grails-melody-plugin).
  * ~~In the [Liferay plugin](LiferayPlugin), fix compatibility [issue 5](https://github.com/javamelody/liferay-javamelody/issues/5): Javamelody breaks web content edition, since Liferay 6.2 CE GA5 and EE sp13 (fixed in plugin [v1.59.2](https://github.com/javamelody/liferay-javamelody/releases/download/1.59.2/liferay-javamelody-hook-1.59.2.war))~~
  * In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), fix [JENKINS-34794](https://issues.jenkins-ci.org/browse/JENKINS-34794), Jenkins sometimes doesn't start because of transient NPE (thanks to _Félix Belzunce Arcos_)
  * Limit error messages to 1000 characters and error stack-traces to 50000 characters, to avoid high memory consumption when log messages are very long ([PR 550](../pull/550), thanks to _Zdenek Henek_)
  * added javamelody parameter `csrf-protection-enabled` to enable protection against [CSRF](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)) on actions such as run GC, invalidate sessions, kill thread by id ... (Not enabled by default since an attacker would need to know about javamelody in an application and about its URLs and would need to force an administrator to access the monitoring and even in this case, the attacker certainly can't make the application unvailable and can't steal data or anything.) To enable this protection, add the parameter in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters). For example, add the system property `javamelody.csrf-protection-enabled=true` in $CATALINA_HOME/conf/catalina.properties if Tomcat.
  * [Doc for JIRA / Confluence / Bamboo plugin](AtlassianPlugin) updated: In the datasource configuration, use maxTotal instead of maxActive since JIRA 7.0 or Confluence 5.9 (that is when using Tomcat 8).

### 1.59.0 ###

  * fix [issue 532](../issues/532): do not flush a closed output stream.
  * fix [issue 533](../issues/533): IllegalArgumentException during metrics update ([JENKINS-33050](https://issues.jenkins-ci.org/browse/JENKINS-33050))
  * In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), fix username in the list of http sessions ([d111126](https://github.com/jenkinsci/monitoring-plugin/commit/d1111261b03f7762e903724599fbf84eaa3a2d48))
  * improved: wrap very long http and sql queries without whitespace, in order to fit into the screen and to avoid horizontal scrollbar ([3a88a75](../commit/3a88a75a9554b6496ff6b224716c6ed840bd88b1))
  * added: in the [Liferay plugin](LiferayPlugin), monitoring of SQL requests and jdbc connections for **Liferay** portal and for portlets (in plugin v1.59.1)
  * added: display the client's browser and OS in the list of http sessions ([6d89f42](../commit/6d89f428a7a92018089953bb1697ff25b0f66fc1))
  * added: Support **Log4J 2** since v2.4.1 like Log4J ([068139d](../commit/068139d70dd65ff7574c5ec3cb15045af2f33d9f))
  * added: Support Informix in database reports ([319cdbe](../commit/319cdbe9ce711c9e13f3971edc83971c22b2f8fb), thanks to _Maciej_)
  * added: Show used memory in dialog after manual GC ([issue 522](../issues/522))
  * Change the visibility of JpaWrapper.createEntityManagerFactoryProxy to public ([PR 521](../pull/521), thanks to _domtoupin_)

### 1.58.0 ###
  * fix [issue 492](../issues/492): incompatibility of the release v1.57.0 (isAsyncStarted) with servlet api 2.5 (Tomcat 6).
  * fix the datasource monitoring in WildFly 9.0.1 ([45203cf](../commit/45203cfe67eaeaf5984423532cfe4b7d5ce6746c) thanks to _jayblanc_)
  * fix [JENKINS-23442](https://issues.jenkins-ci.org/browse/JENKINS-23442), In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), ClassCircularityError: java/util/logging/LogRecord ([0ad60da](https://github.com/jenkinsci/monitoring-plugin/commit/0ad60da0038048ca69672022e54434cb3c5c87a3))
  * improved: In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), upgrade the minimum Jenkins version to 1.580.1 and replace use of deprecated Jenkins api
  * fix [issue 503](../issues/503): incompatibility with JIRA 7 (fixed in v1.57.1)
  * fix [issue 511](../issues/511): rename VERSION.properties to remove conflict with jgroups
  * fix from [PR 505](../pull/505) and [PR 507](../pull/507): German translations (thanks to _mawulf_)
  * fix from [grails PR 27](https://github.com/javamelody/grails-melody-plugin/pull/27): In the JavaMelody Grails plugin, fix uppercase environment names to lowercase (thanks to _timic_)
  * fix from [grails PR 28](https://github.com/javamelody/grails-melody-plugin/pull/28): In the JavaMelody Grails plugin, fix cannot disable spring counter (thanks to _timic_)
  * added: if Java 7 or later, 2 new graphs are displayed in "Other charts", below the main charts: "% System CPU" and "Used buffered memory" ([5029404](../commit/5029404eeb24e7b5c657453d06e9fc603fa5eb0d)).
    * **% System CPU** is the CPU usage for the whole system (not just the JVM), between 0 and 100%.
    * **Used buffered memory** is the memory used, either by _direct buffers_ allocated outside of the garbage-collected heap, using [ByteBuffer.allocateDirect](http://docs.oracle.com/javase/7/docs/api/java/nio/ByteBuffer.html#allocateDirect%28int%29), or by _mapped buffers_ created by mapping a region of a file into memory, using [FileChannel.map](http://docs.oracle.com/javase/7/docs/api/java/nio/channels/FileChannel.html#map%28java.nio.channels.FileChannel.MapMode,%20long,%20long%29).
  * improved: limit the different child requests per request in statistics to a raisonnable number (10000), [issue 496](../issues/496).

### 1.57.0 ###

  * fix: check if **async** before flushing the response ([ee87b4b](../commit/ee87b4b0be7fb11fd0d81a27923732d674b932d7) thanks to _Mark Thomas_)
  * fix [issue 338](../issues/338): JavaMelody swallows response when some Spring WebAsyncTask/Callable is used (fix thanks to _Violeta Georgieva_). The [web.xml example](UserGuide#2-webxml-file) in the User's guide is also changed for those Async requests with Servlet API 3.0.
  * fix: used/max file descriptor counts are not displayed in oracle java 8 ([c04ef79](../commit/c04ef7925977f17566581b81909bb62780b947e9) thanks to _Colin Ingarfield_)
  * fix [issue 488](../issues/488): IllegalStateException if a filter calls getWriter() before the MonitoringFilter
  * fix: in latest **JIRA** versions, the monitoring report outputs garbage (because gzip compression is now enabled by default in JIRA ; the fix disables the gzip compression of the monitoring report)
  * fix the monitoring of JNDI DataSources in Tomcat 8, for example in **Confluence 5.8** ([99767fb](../commit/99767fbe782805436a70543cd6adbdb2f26808a4)).
  * fix [issue 480](../issues/480): StackOverflowError when applying sql-transform-pattern
  * improved: **SQL keywords** are highlighted in statistics ([d78734c](../commit/d78734c3980b508ad678b9df3f10a89ea2559b72))
  * added: it's now easy to write scripts to get monitoring data from a monitored webapp and to **send alerts** based on thresholds using Jenkins. See the [documentation](ScriptsAndAlerts).
  * improved: An [api page](../blob/master/javamelody-core/src/main/resources/net/bull/javamelody/resource/help/api.html) is now available in the monitoring of your webapp with links to the [ExternalAPI](ExternalAPI). The path of the page in your webapp is "monitoring?resource=help/api.html".
  * [User's guide](UserGuide#6-optional-parameters) updated: better explain when to use http-transform-pattern or sql-transform-pattern (with help from _[Siegfried Goeschl](http://people.apache.org/~sgoeschl/blog/posts/javamelody/using-java-melody/)_)
  * [User's guide](UserGuide#6-optional-parameters) updated: When using Tomcat, you can use [variable substitution](https://tomcat.apache.org/tomcat-8.0-doc/config/) with system properties in the context xml file or in the web.xml file of your webapp. For example, to set the storage directory relative to the Tomcat home, add the following in the context file of the webapp in Tomcat conf: `<Parameter name='javamelody.storage-directory' value='${catalina.base}/javamelody' override='false'/>`.
  * [Advanced User's guide](UserGuideAdvanced#spring-boot-app) updated: JavaMelody install in **Spring-boot** is documented, with example app.
  * [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring): scripts examples updated to get data from slaves in **[Jenkins Monitoring Scripts](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring+Scripts)**, below the scripts for Jenkins master.
  * added: javamelody-collector-server.war file is published in Maven Central ([issue 467](../issues/467)). This war file is optional and not needed in most use cases.
  * note: there is an unfortunate incompatibility of this release v1.57.0 (isAsyncStarted) with servlet api 2.5 (Tomcat 6). This is now fixed and the fix is available in [nightly build](https://javamelody.ci.cloudbees.com/job/javamelody/).

### JavaMelody migration to Github ###

  * The JavaMelody project is now migrated from GoogleCode (https://code.google.com/p/javamelody) to GitHub. The new project home page is: https://github.com/javamelody/javamelody/wiki

  * JavaMelody [Issues](../issues), [Releases (downloads)](../releases), [Release notes](ReleaseNotes), [User's guide](UserGuide) have new pages.
  * Contributors to code can now fork the github [repository](..) and submit [pull requests](../pulls)
  * The repository of the [Grails plugin](http://www.grails.org/plugin/grails-melody) is also moved to https://github.com/javamelody/grails-melody-plugin
  * The repository of the [Liferay plugin](UserGuide#liferay-plugin) is moved to https://github.com/javamelody/liferay-javamelody
  * The repository of the [Sonar plugin](UserGuide#sonar-plugin) is moved to https://github.com/javamelody/sonar-javamelody


### 1.56.0 ###

  * fix [issue 476](../issues/476): ClassLoader leak when using the reports and then hot-redeploy with Tomcat 7.0.42 or later
  * fix [issue 475](../issues/475): IllegalAccessException when creating Jdbc Proxy (Java 8)
  * fix [issue 473](../issues/473): Basic Authentication and Sessions
  * fix [issue 460](../issues/460): In WildFly 8.2, "ClassNotFoundException: Can't find a delegate" when monitoring JPA
  * fix [issue 477](../issues/477): In the processes list, CPU and Command are sometimes in the wrong column
  * added: MULTILINE & DOTALL flags for transform-patterns regexps ([issue 474](../issues/474), thanks to _Michal Bergmann_).
  * doc added: Example of [embedding JavaMelody in a standalone application](UserGuideAdvanced#embedding-javamelody-in-a-standalone-app) (non webapp), thanks to _Philip Zeyliger_ and _let4time_
  * doc updated: Examples of web.xml and of context-param updated in the [user's guide](UserGuide#2-webxml-file) to be sure that parameters are not ignored in some case of webapp v3.1 with JDK8 ([issue 459](../issues/459)).
  * ~~Sources from [SVN](http://javamelody.googlecode.com/svn/trunk/javamelody-core/) are now mirrored in Github: https://github.com/evernat/javamelody. The Github mirror is synchronized once a day by this Jenkins [job](https://javamelody.ci.cloudbees.com/job/svn_to_git_mirroring/). (This mirror does not include [Jenkins](https://github.com/jenkinsci/monitoring-plugin), [Liferay](https://github.com/javamelody/liferay-javamelody), [Grails](https://github.com/javamelody/grails-melody-plugin) and [Sonar](https://github.com/javamelody/sonar-javamelody) plugins.)~~

  * ~~Contributors to code can fork the github mirror [repository](https://github.com/evernat/javamelody) and submit [pull requests](https://github.com/evernat/javamelody/pulls): the diff of the PR will be merged into SVN. Or contributors can still checkout from [SVN](http://javamelody.googlecode.com/svn/trunk/) and submit patches in [issues](https://code.google.com/p/javamelody/issues/list) as before.~~


### 1.55.0 ###

  * fix ~~[issue 104](../issues/104#c14)~~ again, for recent TomEE versions (thanks to _Frederic Cornuau_)
  * fix [issue 436](../issues/436): implement Servlet 3.1 new methods (JavaEE 7), in FilterServletOutputStream and others
  * fix [issue 453](../issues/453): Chinese translation for heap dump (thanks to _chuxuebao_)
  * fix [issue 455](../issues/455): HTTP-401 / WWW-Authenticate wrongly reported as HTTP error

### 1.54.0 ###

  * fix [issue 440](../issues/440): Not able to start Desktop version.
  * fix broken link to the ehcache documentation ([revision 3972](https://code.google.com/p/javamelody/source/detail?r=3972))
  * fix: In the [Jenkins plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), the monitoring reports of a slave didn't work if its name contains a space.
  * improved: In the optional collector server, when the monitoring-path parameter such as /admin/monitoring is used in the monitored webapp(s), support the same parameter for calling the webapp(s) from the collector server, for example -Djavamelody.monitoring-path=/admin/monitoring ([issue 442](../issues/442), thanks to _Dimitris Mouchritsas & Manolis Pitarokilis_)
  * improved: In the optional collect server, upgrade the embedded Winstone server.

### 1.53.0 ###

  * fix: [XSS](http://en.wikipedia.org/wiki/Cross-site_scripting) vulnerability in the reports
  * fix: in v1.52.0 with Tomcat, graphs of bytes received/sent and of Tomcat active threads were not displayed anymore in "Other charts" ([revision 3908](https://code.google.com/p/javamelody/source/detail?r=3908)). This was unfortunately caused by the fix of [issue 406](../issues/406).
  * fix [issue 342](../issues/342): In JIRA logs since JIRA v6.0.8, "RuntimeException converting item 'net.bull.javamelody:net.bull.javamelody.jira-web-item' to Simple link"
  * fix [issue 439](../issues/439): Display Linux version in "System informations", and not "Linux unknown"
  * improved: Portuguese translation ([revision 3885](https://code.google.com/p/javamelody/source/detail?r=3885), thanks to _Fernando Boaglio_)
  * added: new parameter "sampling-included-packages" for a white list in [cpu hotspots](UserGuideAdvanced#Enable-Hotspots-detection), instead of using the "sampling-excluded-packages" parameter ([issue 424](../issues/424), thanks to _alf.hogemark_)
  * added: new parameter "authorized-users" for **BASIC authentication** with username and password to access the reports in the monitored webapp or in the optional collect server ([revision 3890](https://code.google.com/p/javamelody/source/detail?r=3890), [revision 3914](https://code.google.com/p/javamelody/source/detail?r=3914), thanks to _Benjamin Durand_).

If you want BASIC auth but do no want to [use a realm and "security-constraint" in web.xml](UserGuide#16-security), you can add the parameter "**authorized-users**" in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters). For example in your WEB-INF/web.xml file:
```xml
	<filter>
		<filter-name>javamelody</filter-name>
		<filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
		<init-param>
			<param-name>authorized-users</param-name>
			<param-value>user1:pwd1, user2:pwd2</param-value>
		</init-param>
	</filter>
	...
```

### 1.52.0 ###

  * fix [issue 406](../issues/406): Slow GUI with JBoss EAP 6.2 (only since 6.2)
  * fix [issue 415](../issues/415): Periodic stack trace in Tomcat 8 logs 'java.lang.IllegalStateException: The resources may not be accessed if they are not currently started'
  * fix [issue 423](../issues/423): Link to DataSource Reference Returns HTTP 404
  * fix in the [Liferay plugin](https://github.com/javamelody/liferay-javamelody), the monitoring page works after deploy, but is not found (404) after restart of Liferay ([commit 78618d3](https://github.com/javamelody/liferay-javamelody/commit/78618d3269bbaa319672f686a0d57ba7b251029b)). This was caused by interaction between web-fragment.xml and Tomcat 7 inside Liferay.
  * fix [issue 377](../issues/377): in JIRA, Confluence: Incorrect Installation Instructions on Atlassian Marketplace
  * improved: reduce the number of RRD files created in some conditions, by not creating a RRD file of mean times if a request is called only once ([revision 3836](https://code.google.com/p/javamelody/source/detail?r=3836)). Otherwise, obsolete RRD files are automatically deleted after 3 months like before.
  * added: links "View in a new page" below the tables of threads and of current requests ([revision 3839](https://code.google.com/p/javamelody/source/detail?r=3839)). For example when the app is under load, the new pages make it easy to refresh at will the details of threads or of the current requests to see if states change or not, without refreshing all the main page.
  * added: logout action in the menu on the right of the main report, if there is a http session ([revision 3859](https://code.google.com/p/javamelody/source/detail?r=3859))
  * In the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), upgraded mininum Jenkins version to 1.509.3
  * added: In the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), display of **build steps** and their durations, in the detail of each build statistics in the "/monitoring/nodes" page. See [Example](https://wiki.jenkins-ci.org/download/attachments/41877877/example_buildsteps.png)

### 1.51.0 ###

  * fix: when using java 8, cpu graph was not displayed
  * fix [issue 396](../issues/396): Call to TraversableResolver.isReachable() throws exception "Can't find a delegate"
  * fix [issue 399](../issues/399): Report of large Nb of used jdbc connections with Spring Routing Datasource
  * fix "ORA-00911: invalid character", when using the sql-transform-pattern parameter, for the display of the explain plan of some sql requests (Oracle database only, [revision 3799](https://code.google.com/p/javamelody/source/detail?r=3799))
  * Drop Java 5 support. Said otherwise, a JDK or a JRE v1.6 or later is needed for javamelody v1.51 or later. For Java 5, previous versions of javamelody can still be used. ([revision 3795](https://code.google.com/p/javamelody/source/detail?r=3795))
  * Optimized desktop UI startup time, by downloading desktop app and caching locally ([revision 3762](https://code.google.com/p/javamelody/source/detail?r=3762))
  * improved: abstract very long sql requests ([issue 403](../issues/403))
  * improved: in a graph detail, a checkbox can now hide maximum values in the graph, so that average values are better displayed when much lower than the maximum ([issue 368](../issues/368))
  * added: PID in the heap dump file name ([revision 3773](https://code.google.com/p/javamelody/source/detail?r=3773))

### 1.50.0 ###

  * JavaMelody license changed from [LGPL](https://www.gnu.org/licenses/lgpl.html) to [ASL](http://www.apache.org/licenses/LICENSE-2.0), as discussed here: https://groups.google.com/forum/#!topic/javamelody/JI3yNH0Xmb0/discussion ([revision 3649](https://code.google.com/p/javamelody/source/detail?r=3649))
  * [Downloads](https://code.google.com/p/javamelody/wiki/Downloads) moved to [GitHub](https://github.com/javamelody/javamelody/releases)

  * fix [issue 370](../issues/370): work around ConcurrentModificationException during Tomcat startup (which is a [Tomcat bug](https://issues.apache.org/bugzilla/show_bug.cgi?id=56082))
  * fix [issue 378](../issues/378): Slf4j system, with log4j-over-slf4j, is not detected with version 1.7.6 of slf4j (thanks to _jgraglia_)
  * fix compatibility of jdbc datasource monitoring with **WildFly** ([revision 3686](https://code.google.com/p/javamelody/source/detail?r=3686))
  * fix [issue 386](../issues/386): IllegalArgumentException: No enum const class ..., in Turkish
  * fix: In the [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), fix compatibility with some old Confluence versions, such as 3.5.13 ([revision 3640](https://code.google.com/p/javamelody/source/detail?r=3640))
  * fix from [grails PR 17](https://github.com/javamelody/grails-melody-plugin/pull/17): In the JavaMelody Grails plugin, verifying that property exists using hasProperty (thanks to _stiancor_)
  * fix from [grails PR 16](https://github.com/javamelody/grails-melody-plugin/pull/16): In the JavaMelody Grails plugin, getting the disabled property from the grails javamelody config when running test-app (thanks to _stiancor_)
  * fix: the optional collector server may stop collecting in case of errors in notifications ([revision 3703](https://code.google.com/p/javamelody/source/detail?r=3703))
  * improved: In the US, depending on the browser's language or on the javamelody parameter "locale", the paper size is now Letter in the US, instead of A4 like in the other countries. ([revision 3679](https://code.google.com/p/javamelody/source/detail?r=3679), thanks to _Dennis_)
  * improved css styles: font finally fixed to Arial/Helvetica ([revision 3718](https://code.google.com/p/javamelody/source/detail?r=3718)). Note: You can [customize styles and other resources](UserGuideAdvanced#customizing-styles-icons-and-other-resources-in-the-html-reports).

  * added: **Menu**. A floating button is available on the right of the main report to drag a menu in or out. The menu displays the list of chapters in the report and allows to jump easily between them ([revision 3705](https://code.google.com/p/javamelody/source/detail?r=3705)).
  * added: **Custom reports**. You can now include links to your custom reports in the floating menu described above.
For that, add a parameter named "custom-reports" like the other [javamelody parameters](UserGuide#6-optional-parameters). In the value of this parameter, put the list of names of your custom reports separated with commas. Then for each custom report, add a parameter with the same name and its path as value.
For example:
```xml
		<init-param>
			<param-name>custom-reports</param-name>
			<param-value>Send feedback,My custom report</param-value>
		</init-param>
		<init-param>
			<param-name>Send feedback</param-name>
			<param-value>https://groups.google.com/forum/#!forum/javamelody</param-value>
		</init-param>
		<init-param>
			<param-name>My custom report</param-name>
			<param-value>/WEB-INF/pages/myCustomReport.jsp</param-value>
		</init-param>
```

If the path starts with '/', it will be considered as a JSP (or a servlet) inside the webapp. Otherwise it will be considered as an URL (http://example.com).
As example of JSP, you can add the file "/WEB-INF/pages/myCustomReport.jsp" in your webapp, with a content like [this one](https://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/test/test-webapp/WEB-INF/pages/myCustomReport.jsp).
This [example can be seen in the demo](http://demo.javamelody.cloudbees.net/monitoring?report=My+custom+report).
  * added: **JPA monitoring**, inspired by [Apache Sirona](http://sirona.incubator.apache.org/)

If you use JPA with a persistence.xml file, you can now monitor main calls on the JPA [EntityManager](http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html) (_since v1.50_).

To enable the JPA monitoring with JPA statistics in the report, set `net.bull.javamelody.JpaPersistence` as JPA Provider in your persistence.xml file. For example:
```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<persistence version="2.0"
				xmlns="http://java.sun.com/xml/ns/persistence"
				xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
				xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
				http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
		<persistence-unit name="my-unit">
			<provider>net.bull.javamelody.JpaPersistence</provider>
			...
		</persistence-unit>
	</persistence>
```

If you have in your environment a single "real" JPA provider it should be found automatically.
But if that's not the case of if you want to force the implementation set the property `net.bull.javamelody.jpa.provider` to the real implementation you want. For example:
```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<persistence version="2.0"
				xmlns="http://java.sun.com/xml/ns/persistence"
				xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
				xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
				http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
		<persistence-unit name="my-unit">
			<provider>net.bull.javamelody.JpaPersistence</provider>
			<properties>
				<property name="net.bull.javamelody.jpa.provider" value="org.hibernate.jpa.HibernatePersistenceProvider" />
				...
			</properties>
			...
		</persistence-unit>
	</persistence>
```


### 1.49.0 ###

  * fix [issue 367](../issues/367): soap error, in java 1.5
  * fix ~~[liferay issue 2](https://github.com/javamelody/liferay-javamelody/issues/2)~~: The [Liferay plugin](UserGuide#liferay-plugin) v1.48.0 does not work with Liferay 6.2.0 GA1 CE
  * fix [issue 361](../issues/361): InvocationTargetException when Accessing Monitoring URL on JIRA, with v1.48.0
  * improved: In the [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), display the usernames in the list of http sessions ([revision 3590](https://code.google.com/p/javamelody/source/detail?r=3590))
  * improved: When I call the "Invalidate http sessions" action, invalidate all sessions except mine (I can still invalidate my session individually after that, [revision 3591](https://code.google.com/p/javamelody/source/detail?r=3591))
  * improved: In the list of http sessions, a bullet shows which one is my own session, if I have a session ([revision 3603](https://code.google.com/p/javamelody/source/detail?r=3603))
  * added: In the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), for each individual node (each slave in http://yourhost/computer), reports and actions are available from the "Monitoring" page in the contextual menu or in the detail of the node:
    * Threads, process list, MBeans of that node only
    * Heap histogram of that node
    * Actions for GC, heap dump
    * (~~[JENKINS-20935](https://issues.jenkins-ci.org/browse/JENKINS-20935)~~, with help from _Oleg Nenashev_)
  * improved css styles with the come back of shadows in Firefox and with hovers for images ([revision 3614](https://code.google.com/p/javamelody/source/detail?r=3614)). Note: You can [customize styles and other resources](UserGuideAdvanced#customizing-styles-icons-and-other-resources-in-the-html-reports).

### 1.48.0 ###

  * fix issue ~~[JENKINS-20352](https://issues.jenkins-ci.org/browse/JENKINS-20532)~~: In the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), HTTP session count is high, since Jenkins v1.535 ([revision 3569](https://code.google.com/p/javamelody/source/detail?r=3569))
  * fix [issue 359](../issues/359): Support Confluence 5.3
  * fix [issue 354](../issues/354): With the java update 1.7\_u45, the **Desktop app** of the monitoring does not start
  * fix [issue 355](../issues/355): ClassNotFoundException when serializing session breaks the sessions view
  * fix [issue 350](../issues/350): Hotspots are not being gathered when using centralized monitoring (with help from _kalnas2_)
  * fix: In the [Liferay plugin](UserGuide#liferay-plugin), to secure the access to the monitoring page, authentication and portal "Administrator" role is now required.
  * [Source](https://github.com/javamelody/liferay-javamelody), [downloads](https://github.com/javamelody/liferay-javamelody/releases) and [issues](https://github.com/javamelody/liferay-javamelody/issues?page=1&state=open) of the [Liferay plugin](UserGuide#liferay-plugin) are moved to GitHub. You can submit [pull requests](https://github.com/javamelody/liferay-javamelody/pulls) to fix issues.
  * Optimize jdbc overhead, when there are more than 100000 sql hits per minute ([issue 353](../issues/353), with help from _kalnas2_)
  * New parameter to optimize opened jdbc connections, when there are more than 100000 sql hits per minute ([issue 352](../issues/352))
  * display incoming **web-services SOAP** methods in the http statistics ([issue 228](../issues/228), thanks to _roy.paterson_)

### 1.47.0 ###

  * fix [issue 339](../issues/339): "One day" memory leak
  * fix [issue 346](../issues/346): XSS through X-Forwarded-For header spoofing
  * fix [issue 328](../issues/328): NoSuchFieldError: readOnly when using v1.46 with jrobin 1.5.14 (instead of jrobin 1.5.9 as documented)
  * fix [issue 335](../issues/335): centralized server not compatible with ehcache 2.7.2
  * fix [issue 232](../issues/232): Use the path of -XX:HeapDumpPath=/tmp if defined, for the directory of heap dump files (otherwise use the temp directory of the server as before)
  * fix ~~[grails issue 3](https://github.com/javamelody/grails-melody-plugin/issues/3)~~: In the [JavaMelody Grails plugin](http://www.grails.org/plugin/grails-melody), JDBC DataSource is not wrapped, SQL requests are not monitored (fixed in version 1.47.2 of the plugin, thanks to _sergiomichels_)
  * fix ~~[grails issue 11](https://github.com/javamelody/grails-melody-plugin/issues/11)~~: In the JavaMelody Grails plugin, private def closure causes MissingMethodException (thanks to _Yunpeng Bai_)
  * fix ~~[grails issue 13](https://github.com/javamelody/grails-melody-plugin/issues/13)~~: In the JavaMelody Grails plugin, even if the plugin is disabled via config option, Service Proxys are still attached (thanks to _Yunpeng Bai_)
  * fix ~~[grails issue 9](https://github.com/javamelody/grails-melody-plugin/issues/9)~~: In the JavaMelody Grails plugin, Overloaded service method does not work (thanks to _macrosak_)
  * added: In the optional collect server, send an email when an application becomes unavailable. For this, it will be needed to configure a mail session and 2 javamelody parameters like for [the reports by mail](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) (for example, in the Tomcat context of the collector webapp. [Issue 333](../issues/333))
  * added: [MonitoringTargetInterceptor](https://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/java/net/bull/javamelody/MonitoringTargetInterceptor.java) as an alternative to [MonitoringInterceptor](https://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/java/net/bull/javamelody/MonitoringInterceptor.java) for EJB monitoring
  * added: **detect cpu hotspots** ([issue 149](../issues/149), with some ideas from _Cédric Lime_).

In the monitoring reports, the new **Hotspots** screen displays CPU hotspots in executed methods for all the JVM. Like javamelody, the overhead of hotspots is low: it is based on sampling of stack-traces of threads, without instrumentation. And like javamelody, it is made to be always active if enabled. (It is currently not enabled by default. It may be enabled by default in the future.) Two parameters can be defined in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters):

  * "sampling-seconds" to enable the sampling and to define its period. A period of 10 seconds can be recommended to have the lowest overhead, but then a few hours may be needed to have significant results for a webapp under real use. If you don't mind having a bit more overhead or want a result faster in test, you can use a value of 1 or 0.1 in second for this parameter.
  * "sampling-excluded-packages" to change the list of the excluded packages ("java,sun,com.sun,javax,org.apache,org.hibernate,oracle,org.postgresql,org.eclipse" by default)

### 1.46.0 ###

  * fix [issue 321](../issues/321): javamelody disables Tomcat 7 distributed sessions when using SimpleTcpCluster
  * fix [issue 96](../issues/96): fix redeployment in tomcat when javamelody and jrobin jar files are in tomcat/lib and fix redeployment in WebLogic Server
  * fix [issue 313](../issues/313): NoClassDefFoundError when IBM's JVM is used
  * fix: used jdbc connections count is sometimes incorrect ([revision 3437](https://code.google.com/p/javamelody/source/detail?r=3437))
  * In Jenkins, use a timeout for the monitoring of slaves, when a slave is online but does not respond
  * In Jenkins, fix NPE when manually purging the obsolete monitoring files of slaves
  * New [javamelody plugin](https://github.com/javamelody/sonar-javamelody) to monitor a [Sonar](http://www.sonarqube.org/) server. Documentation is [here](UserGuide#sonar-plugin)

### 1.45.2 (JIRA / Confluence / Bamboo plugin) ###

  * fix [issue 317](../issues/317): compatibility of the plugin with JIRA 5.1 and 5.2

### 1.45.1 (JIRA / Confluence / Bamboo plugin) ###

  * fix [issue 314](../issues/314): compatibility of the plugin with JIRA 6

### 1.45.0 ###

  * [JavaMelody Grails plugin](http://www.grails.org/plugin/grails-melody) is published again at grails.org. You can install the plugin in your grails app with just one command:

> `grails install-plugin grails-melody`

  * [Source](https://github.com/javamelody/grails-melody-plugin) and [issues](https://github.com/javamelody/grails-melody-plugin/issues?page=1&state=open) of the [JavaMelody Grails plugin](http://www.grails.org/plugin/grails-melody) are moved to GitHub. You can submit [pull requests](https://github.com/javamelody/grails-melody-plugin/pulls) to fix issues.
  * known incompatibility of the JIRA plugin with JIRA 6.0, [issue 314](../issues/314)
  * fix: In the Liferay plugin, fix SAXReader "Connection timed out" exception, when http.proxyHost is not specified ([revision 3347](https://code.google.com/p/javamelody/source/detail?r=3347))
  * fix [issue 298](../issues/298): for the database reports, spclocation was removed in postgresql 9.2 and datconfig was removed in postgresql 9.0
  * added: For Postgresql, enhance the locks report by displaying the relation name and the database name of each lock ([revision 3403](https://code.google.com/p/javamelody/source/detail?r=3403))
  * fix [issue 303](../issues/303): SQL monitoring doesn't work on SpringSource tc Runtime
  * fix: adding an application in the collect server works, then does not work anymore after restart of the collect server, if the access to the application data is secured by basic authentication with the [documented](UserGuideAdvanced#5-security-with-a-collect-server) login "monitoring" ([revision 3355](https://code.google.com/p/javamelody/source/detail?r=3355))
  * added: button to kill a thread from the current requests ([issue 302](../issues/302))
  * added: button to donate in the html reports, to better inform users of this possibility

### 1.44.0 ###

  * fix: In Jenkins, it is useless to display the sql hits for the current requests
  * fix: In Jenkins, better aggregation of http requests in the statistics, for URLs /adjuncts/... and /$stapler/bound/... (also reduces the disk space used to store data)
  * fix: When opening the detail of a Quartz job, display the statistics of the job, including sql or services called. And when looking for the usages of a sql or service, include the results for jobs.
  * fix [issue 289](../issues/289): JBoss AS 7 configuration should not be needed
  * fix [issue 293](../issues/293): Ehcache 2.7.0 doesn't work with javamelody. Note that because of an [ehcache bug](https://jira.terracotta.org/jira/browse/EHC-1010), the value of the cache efficiency (hits/access) displayed by javamelody is incorrect when using ehcache 2.7.0.
  * added: because getting the debugging logs in log files may be difficult, display the debugging logs such as javamelody initialization, at the bottom of the html report
  * added: display of values in the JNDI tree ([issue 287](../issues/287), thanks to _derjust_)
  * doc added: For Jenkins, [Monitoring scripts](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring+Scripts) can be executed using the [Jenkins Script Console](https://wiki.jenkins-ci.org/display/JENKINS/Jenkins+Script+Console).

### 1.43.0 ###

  * fix [issue 274](../issues/274): Monitoring of SQL requests after hot redeploy in JBoss, Glassfish or WebLogic (thanks to _lastmike_)
  * fix [issue 281](../issues/281): Database not recognised in Websphere Application Server (thanks to _lastmike_)
  * fix [issue 269](../issues/269): Compatibility of the JIRA/Confluence/Bamboo plugin with some other plugins
  * fix [issue 270](../issues/270): French Canadians can't choose a customized period
  * fix: in the current requests, use the chosen period to display the statistics of mean times, besides the elapsed times
  * optimization of SpringDataSourceBeanPostProcessor ([issue 282](../issues/282), thanks to _lastmike_)
  * added: PDF report of the current requests
  * added: Support for Sybase in the database reports ([issue 276](../issues/276), thanks to _lastmike_)
  * added: javamelody parameter "locale" to fix the locale of the reports, whatever the language in the browser ([issue 271](../issues/271), thanks to _xiukongtiao_)
  * added: possibility to clear a cache individually ([issue 283](../issues/283), thanks to _idrahou_)

### 1.42.0 ###

  * fix [issue 242](../issues/242): Just after a restart, the statistics of services (spring, ejb, guice) may be incorrectly summed with past values, if they are initialized AFTER the MonitoringFilter
  * fix [issue 261](../issues/261): Use the thread context-classloader to load the jdbc driver if used directly
  * fix [issue 262](../issues/262): NullPointerException in MonitoringFilter.doFilter(), when the webapp is undeployed and after a timeout
  * fix [issue 267](../issues/267): Suppress "IllegalArgumentException: Database type unknown: jdbc:sqlserver"
  * fix [issue 258](../issues/258): The IText files causes NullPointerException in FlyingSaucer
  * fix: in the optional collect server, use parallel collect threads for the case when there are some slow applications to monitor (from the [users' group](https://groups.google.com/d/msg/javamelody/osIyFXlEYTM/PhantDkWx-gJ))
  * added: PDF report for the JNDI tree. [Example](http://demo.javamelody.cloudbees.net/monitoring?part=jndi&path=comp&format=pdf) in the demo.
  * added: plugin to monitor **Liferay v6.1** or later. Documentation is [here](UserGuide#liferay-plugin)

  * added (beta): New alternative User Interface for the monitoring reports with a **Rich Desktop Application**. Highlights :
    * All reports and data like in the web UI
    * Exports to PDF, XML and JSON formats, even if the monitored application does not have the dependencies to do the same in the web UI
    * Tabs to view different reports
    * Columns of tables may be sorted, resized and moved
    * Exports with right-click for all tabular data to CSV, PDF, RTF, HTML, XML, JSON formats
    * Shortcuts, such as F5
    * Started in one-click with the "Desktop" link at the top of the web UI. The required libraries are downloaded automatically from googlecode on the first launch (_this could work better_).
    * Uses JavaWebStart and requires [JRE 1.7](http://java.com) on the client
    * This new UI may be an alternative to the web UI for advanced users or for exports

### 1.41.0 ###

  * [issue 244](../issues/244) and [issue 245](../issues/245) were Resin issues when using javamelody and they are fixed in [Resin v4.0.31](http://caucho.com/resin-4.0/changes/changes.xtp#4031Sep122012)
  * fix [issue 252](../issues/252): Add XSS protection
  * fix [issue 255](../issues/255): exception while collecting data java.io.FileNotFoundException: Could not open ....rrd
  * fix [issue 248](../issues/248): JsfActionListener sends two requests when javamelody is disabled
  * enhanced the display of the list of applications in the optional collector server, when there are more than 10 applications ([revision 3047](https://code.google.com/p/javamelody/source/detail?r=3047))
  * added: allow extend servlet security check ([issue 256](../issues/256))

### 1.40.0 ###

  * Upgrade xstream to 1.4.2 in the optional collect server, and in the [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody).
  * fix [issue 231](../issues/231): In [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), incompatibility with Bamboo remote agents.
  * fix [issue 233](../issues/233): The monitoring reports should not set autoCommit(false) on JDBC connections obtained from datasources.
  * fix [issue 243](../issues/243): Spring config files may trigger internet access
  * fix [Jenkins issue 14050](https://issues.jenkins-ci.org/browse/JENKINS-14050) also for the /nodes reports in the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring).
  * added in the external API: XML and JSON exports of MBeans, and of JNDI tree given a JNDI context path. Documentation is [here](ExternalAPI#xml). For example: [MBeans](http://demo.javamelody.cloudbees.net/monitoring?format=xml&part=mbeans) and [JNDI](http://demo.javamelody.cloudbees.net/monitoring?format=json&part=jndi&path=comp).
  * added: The new parameter `gzip-compression-disabled` makes possible to disable the compression of the monitoring reports, for example if there is another mechanism which would compress a second time (false by default: the reports are compressed by default if the browser supports it). Documented with the other optional parameters in the [user guide](UserGuide#6-optional-parameters).

### 1.39.0 ###

  * fix [Jenkins issue 14050](https://issues.jenkins-ci.org/browse/JENKINS-14050), and also when security is enabled in Jenkins: Unreadable HTML response for the monitoring reports in the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring). Compression of the monitoring reports is now disabled in the plugin and the reports will be compressed by Jenkins starting with v1.470.
  * fix [issue 230](../issues/230): NoClassDefFoundError: javax/servlet/AsyncContext in Tomcat 5.5

### 1.38.0 ###

  * fix [Jenkins issue 14050](https://issues.jenkins-ci.org/browse/JENKINS-14050), but only when security is not enabled in Jenkins: Unreadable HTML response for the monitoring reports in the [Jenkins monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring)
  * fix major [issue 138](../issues/138): It is now possible to monitor SQL requests and jdbc connections with a JNDI DataSource in GlassFish v3, (thanks to _Pieter_ for the analysis and to _Bhun Kho_ for the initial workaround). This can work with whatever version of JavaMelody from 1.23 to the latest. Documentation is [here](UserGuideAdvanced#monitoring-of-sql-requests-and-of-jdbc-connections-in-glassfish-v3)
  * fix [issue 229](../issues/229): In Glassfish v2.1.1, Exception in NamingManagerImpl copyMutableObject() for a JNDI DataSource
  * fix [issue 217](../issues/217): AsyncContext.getResponse().getWriter() throws IllegalStateException "getOutputStream() has already been called for this response" in Tomcat
  * fix [issue 198](../issues/198): In [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), monitoring of http sessions was not working after a few minutes or a few hours with JIRA 4.4 or Confluence 4.1
  * fix minor [issue 210](../issues/210): In [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody) with a JIRA server, there was sometimes an error in log about "jira-web-item".
  * In JIRA 5.0, changing the dbconfig.xml with a JdbcDriver does not work anymore to monitor jdbc connections and SQL requests: the [user guide](UserGuide#atlassian-jira-confluence-and-bamboo-plugin) has been updated to use a datasource from jndi instead ([issue 225](../issues/225)).
  * added: When using the [optional collect server](UserGuideAdvanced#optional-centralization-server-setup), enable use of http Basic authentication to secure access to the monitored webapp, for example when the ip-address of the collect server is not known upfront ([issue 214](../issues/214), thanks to _purnhar_). Documentation is [here](UserGuideAdvanced#5-security-with-a-collect-server).
  * added: When using the [optional collect server](UserGuideAdvanced#optional-centralization-server-setup), the size of the stream, between the monitored webapp and the collect server, is now written in the log of the collect server for each call. (Note that the stream is compressed if more than 50 KB ; when compressed, the log gives the compressed size. [revision 2828](https://code.google.com/p/javamelody/source/detail?r=2828))

### 1.37.0 ###

  * fix [issue 207](../issues/207): Incompatibility with servlet api 2.4 (Tomcat 5.5) in javamelody 1.36.0
  * fix [issue 205](../issues/205) and [issue 206](../issues/206): delegate the JSF ActionListener to the next JSF ActionListener if one was defined in the faces-config.xml file (thanks to _Patrick Dobler_)
  * fix: the SpringDataSourceBeanPostProcessor now implements PriorityOrdered to be initialized sooner ([revision 2724](https://code.google.com/p/javamelody/source/detail?r=2724))
  * fix [issue 187](../issues/187): can't protect Melody grails plugin with spring security core (thanks to _Burt Beckwith_)
  * fix ~~[GPMELODY-4](http://jira.grails.org/browse/GPMELODY-4)~~: Load the Melody grails plugin after shiro (thanks to _Tomas Lin_).
  * added: Display the properties of the new [Tomcat jdbc](http://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html) datasources in System informations like for Tomcat DBCP, in particular display the max number of active connections next to the current number of active connections ([issue 29](../issues/29)).
  * added: Reduce the possibility of storage overload by deleting automatically the obsolete RRD files (which were not updated for the last 3 months), and which were for requests which do not exist anymore ([revision 2750](https://code.google.com/p/javamelody/source/detail?r=2750) and [r2753](https://code.google.com/p/javamelody/source/detail?r=2753)). Note: the size of existing RRD files is fixed for ever and old .ser.gz files are already automatically deleted after a year.
  * added: Display the disk usage of the storage at the bottom of the report ([revision 2761](https://code.google.com/p/javamelody/source/detail?r=2761))

### 1.36.0 ###

<a href='http://www.cloudbees.com/'><img src='resources/images/Button-Built-on-CB-1.png' alt='Built on CloudBees' width='20%' /></a>Thanks to [CloudBees](http://www.cloudbees.com), there is now a public [Jenkins](http://jenkins-ci.org) **Continuous Integration** server for the JavaMelody project:

Anytime, you can download the latest **[nightly build](https://javamelody.ci.cloudbees.com/job/javamelody/)** (beta, snapshot from trunk). You can also browse the latest [javadoc](https://javamelody.ci.cloudbees.com/job/javamelody/site/apidocs/index.html), [sources](https://javamelody.ci.cloudbees.com/job/javamelody/site/xref/index.html) and other [reports](https://javamelody.ci.cloudbees.com/job/javamelody/). There is also a [continuous integration](https://javamelody.ci.cloudbees.com/job/jenkins%20plugin/) for the [Jenkins Monitoring plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring).

Other notes:
  * fix blocking [issue 194](../issues/194) and [issue 143](../issues/143), [issue 199](../issues/199), [issue 200](../issues/200): The jrobin v1.5.9 artifacts are now available in the **Maven central** repository as you can see [here](http://search.maven.org/#artifactdetails|org.jrobin|jrobin|1.5.9|jar). The external (and currently unreachable) repository in the pom is now useless and removed.
  * fix minor [issue 192](../issues/192): In a Bamboo server v3.1+, internal server error when viewed by non-admin user.
  * fix [issue 193](../issues/193): Make "Deployment on Tomcat without modification of monitored webapps" work like before v1.32
  * fix [issue 189](../issues/189): Should not set autoCommit to false on datasource connections
  * fix [issue 195](../issues/195): In the database reports, compatibility of "innodb status" with both Mysql 5.5 and Mysql 4
  * fix [issue 201](../issues/201): Unable to render MBeans tree when some JMX-retrieval exception occurs
  * fix [issue 204](../issues/204): There should not be any blocking exception when initializing the JSF action listener
  * added: monitoring-spring-datasource.xml, as an alternative to monitoring-spring.xml, to monitor only the datasources when there is some conflict ([issue 172](../issues/172)). See [doc](UserGuide#7-jdbc) at the end of the JDBC chapter.
  * added: Possibility to customize styles, icons and other resources in the html reports ([issue 196](../issues/196)). See [doc](UserGuideAdvanced#customizing-styles-icons-and-other-resources-in-the-html-reports) in the advanced user guide. Please submit your best [CSS file](http://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/resources/net/bull/javamelody/resource/monitoring.css) to the [users' group](http://groups.google.com/group/javamelody).
  * added: if there are deadlocked threads in the JVM, print a warning message with the names of the deadlocked threads at the top of threads dump, like in the html and pdf reports ([revision 2678](https://code.google.com/p/javamelody/source/detail?r=2678))

### 1.35.0 ###

  * fix [issue 185](../issues/185): In [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), fix the compatibility of checking the admin permission with Confluence 4.1.4 and after.
  * fix: In the plugin managers of JIRA/Confluence/Bamboo, display the correct version of the plugin ([revision 2530](https://code.google.com/p/javamelody/source/detail?r=2530))
  * fix [issue 178](../issues/178): In the [Jenkins/Hudson plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring) and in [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody), since v1.32, "Nb of http sessions" is 0 and "View http sessions" is always empty.
  * fix [JNDI error](https://groups.google.com/group/javamelody/browse_thread/thread/aa7198fab0ccbd51) in the vFabric server ([revision 2540](https://code.google.com/p/javamelody/source/detail?r=2540))
  * added: In the [Jenkins/Hudson plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring), new graphic of "Build queue length" in the monitoring of nodes, next to the graphic of "Running builds" ([revision 2515](https://code.google.com/p/javamelody/source/detail?r=2515), done in Jenkins Hackathon, with help from Kohsuke Kawaguchi)
  * added: some "database reports" for **DB2**, in the "System information" part: MON\_CURRENT\_SQL, MON\_DB\_SUMMARY, MON\_LOCKWAITS, MON\_SERVICE\_SUBCLASS\_SUMMARY, MON\_CURRENT\_UOW, MON\_WORKLOAD\_SUMMARY, MON\_GET\_CONNECTION and fix of SNAPSHOT\_DYN\_SQL ([issue 179](../issues/179), thanks to _Peter James and his DBA from humanservices.gov.au_)
  * added: optional parameter (dns-lookups-disabled) to allow disabling of dns lookups with InetAddress.getLocalHost() to prevent long hangs on startup/shutdown in some particular environments ([issue 181](../issues/181), thanks to _r6squeegee_)
  * added: In the [Grails Melody plugin](http://www.grails.org/plugin/grails-melody), read the configuration parameters from both Config.groovy and GrailsMelodyConfig.groovy ([issue 180](../issues/180), thanks to _padcom_)
  * added: possibility to customize "name" in the statistics (long standing [issue 31](../issues/31)). Note that instance creation (such as String concatenation) must be reduced to the minimum, otherwise there will be a performance overhead. It is really not recommended to customize.

### 1.34.0 ###

  * fix [issue 121](../issues/121) and [issue 175](../issues/175): Incompatibility with **Quartz 2** (thanks to _rogerc at costumercentrix.com_)
  * fix [issue 164](../issues/164): **JBoss 7** support for SQL monitoring with JNDI datasource (thanks to _sarnowski at new-thoughts.org_)
  * fix [issue 166](../issues/166): jboss-as-client and javamelody log4j conflict (java.lang.IncompatibleClassChangeError)
  * fix [issue 170](../issues/170): Plugin for JIRA / Confluence / Bamboo: Compatibility with JIRA 5.0 RC
  * fix: if the http request contains for example ";jsessionid=1234567890ABCDEF", when the browser does not accept cookies, then that part is automatically ignored for the statistics ([revision 2363](https://code.google.com/p/javamelody/source/detail?r=2363))
  * fix fonts in the PDF reports for Chinese people, when the first PDF report was made for non Chinese people ([revision 2441](https://code.google.com/p/javamelody/source/detail?r=2441))
  * added: graphic over time of the "**Transactions per minute**" in "Other charts" of the reports. This graphic is similar to "Http hits per minute" and to "Sql hits per minute", but for database(s) transactions (more precisely, for the number of opened jdbc connections per minute). The values in this graphic are typically about one tenth of the values in "Sql hits per minute", depending on the mean number of sql requests per transaction in the monitored application ([revision 2467](https://code.google.com/p/javamelody/source/detail?r=2467)).

### Maven central repository ###

**The latest release of javamelody artifacts are now available in the Maven central repository**: [javamelody-core in central](http://search.maven.org/#search|ga|1|a%3A%22javamelody-core%22) . And so, you don't need anymore to use in your pom.xml or settings.xml the http://maven.glassfish.org repository for javamelody.

(In fact, it seems that some obsolete artefacts of javamelody were recently published by Sonatype in Maven central from an old java.net repository. Seeing that, I published the latest javamelody artefacts in Maven central.)

### 1.33.0 ###

  * fix [issue 146](../issues/146) and [issue 153](../issues/153): Incorrect Struts statistics when two actions have the same name but are in different packages. Note: the consequence is that the names of all the Struts actions are changed in the statistics.
  * fix [issue 152](../issues/152): Error with execution plan for "ALTER SESSION..."
  * fix [issue 157](../issues/157): In the Grails plugin, do not add groovy meta programming on services if javamelody is disabled. ([rev 76158](http://svn.codehaus.org/grails-plugins/grails-grails-melody/trunk/GrailsMelodyGrailsPlugin.groovy))
  * fix ~~[Jenkins issue  11293](https://issues.jenkins-ci.org/browse/JENKINS-11293)~~: Monitoring plugin not installed because of NoClassDefFoundError: org.slf4j.ILoggerFactory on IBM J9 JVM ([rev 40073](https://svn.jenkins-ci.org/trunk/hudson/plugins/monitoring/pom.xml))
  * fix: When using the collect server and if Oracle database, display the execution plan in the detail of a sql request like when the collect server is not used ([revision 2305](https://code.google.com/p/javamelody/source/detail?r=2305)).
  * fix [issue 160](../issues/160): Disabling sql statistics with the "displayed-counters" parameter should not disable the connection monitoring
  * added for [issue 158](../issues/158): note in the UI and in the online help to say that since ehcache v2.1, the cache statistics need to be enabled in order to display efficiency values
  * added: **JSF actions** statistics like for Struts 2 actions. If the application to monitor contains some JSF actions based on Mojarra (JSF Reference Implementation), a counter is automatically created for statistics of execution of actions. A JSF ActionListener is automatically added for the JSF application and you don't need to do anything to have JSF statistics.

### 1.32.1 ###
  * fix [issue 151](../issues/151): a Java 1.6 dependency was introduced in 1.32.0 (NoSuchFieldError: ROOT)

### 1.32.0 ###
  * **Major change: System actions are now enabled by default**, including in the centralized collect server, because they are useful. If you want to disable them, as it was before by default, then you can add a system-actions-enabled parameter with value false: see the user guide or add a system property -Djavamelody.system-actions-enabled=false ([revision 2202](https://code.google.com/p/javamelody/source/detail?r=2202)).
  * fix [issue 137](../issues/137): MonitoringInterceptor when Stateful EJB, Java EE 6
  * fix [issue 141](../issues/141): exception while collecting data java.io.IOException: Read failed, file xyz not mapped for I/O (after out of disk space)
  * fix [issue 147](../issues/147): When the monitoring filter is incorrectly defined in web.xml for recent appserver, parameters inside filter are sometimes ignored
  * fix: In the collector server, refuse to add twice one instance of an application (for example, individually and then in a cluster), because it would not work ([revision 2157](https://code.google.com/p/javamelody/source/detail?r=2157)).
  * added: Chinese translation, and fix display of Chinese characters in the JRobin graphics and in the PDF reports ([issue 150](../issues/150))
  * added: Action "Generate a heap dump" added for IBM JDK like for Oracle JDK, patch by _David Karlsen_ in the [users' group](http://groups.google.com/group/javamelody/browse_thread/thread/49787fb45384b915) ([revision 2180](https://code.google.com/p/javamelody/source/detail?r=2180))
  * added: Add link "Dump threads as text" below the list of threads ([revision 2163](https://code.google.com/p/javamelody/source/detail?r=2163) and [revision 2196](https://code.google.com/p/javamelody/source/detail?r=2196))
  * added: Provide an url to test sending a pdf report by mail ([issue 145](../issues/145))

### 1.31.0 ###
  * fix [issue 128](../issues/128): Fix the shutdown process in JIRA 4.3.4 and clean it for Confluence/Bamboo/Jenkins/Hudson.
  * fix [issue 129](../issues/129): ArrayIndexOutOfBoundsException in GWTRequestWrapper in a particular case.
  * fix [issue 134](../issues/134): In JBoss, sending mails with weekly report should not need jboss-web.xml
  * [issue 133](../issues/133): [Documentation](UserGuideAdvanced#Usage_of_in_JBoss_AS_7_%28which_uses_OSGI%29.md) added on OSGI configuration when using JBoss AS 7
  * To display the username in the list of http sessions, look at ACEGI\_SECURITY\_LAST\_USERNAME and SPRING\_SECURITY\_LAST\_USERNAME if getRemoteUser() was null (In particular, for Jenkins/Hudson. [Revision 2003](https://code.google.com/p/javamelody/source/detail?r=2003)).

  * The JRobin dependency is now available in the maven glassfish repository as JavaMelody: http://maven.glassfish.org/content/groups/public/org/jrobin/jrobin/1.5.9/. So it is not necessary to add the jrobin repository or the jrobin dependency in your pom.xml. The jrobin dependency is included transitively with javamelody-core. Reference: [UserGuide#Dependencies](UserGuide#dependencies)

### 1.30.0 ###

  * fix [issue 116](../issues/116): MBeans overview does not work with java 1.5
  * fix [issue 117](../issues/117): Sorting of numbers is based on String comparison in German
  * fix [issue 122](../issues/122): Average number of requests per minutes seems to be wrong, with a single day in a custom period
  * fix [issue 124](../issues/124): Start date removed from the text at the top of the monitoring page, except if the "All" period is selected.

### 1.29.0 ###

  * fix [issue 106](../issues/106): a few HTTP hits are lost in the statistics for the first hit(s) on new requests (no impact on statistics once requests are known)
  * fix [issue 104](../issues/104): support SQL monitoring in Apache OpenEJB bundled as TomEE
  * fix [issue 107](../issues/107): Hibernate factory doesn't work with HSQL with batching turned off
  * fix [issue 108](../issues/108): `async-supported` added in the web-fragment.xml file to support asynchronous requests in Tomcat 7.0.
  * added: PDF report for the "Summary by class"

### 1.28.0 ###

  * fix [issue 99](../issues/99): NullPointerException when displaying the list of process on AIX
  * fix [issue 101](../issues/101): In the collector server, can't add an application when the applications.properties file does not exist
  * fix [issue 102](../issues/102): In the collector server, NoClassDefFoundError when IBM's JVM is used
  * fix [issue 105](../issues/105): Monitoring JNDI DataSource in Tomcat fails under host name other than "localhost"
  * added: Alternative in order to use AspectJ in Spring using [net/bull/javamelody/monitoring-spring-aspectj.xml](http://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/resources/net/bull/javamelody/monitoring-spring-aspectj.xml), in case that proxies don't work ([documentation](UserGuide#9-business-facades-if-spring), thanks to [\_Witek Wołejszo\_](http://touk.pl/blog/2011/03/07/javamelody-spring-and-aspectj/))

### 1.27.0 ###

  * fix [issue 97](../issues/97): StackOverflowError in JBoss 4 when using JNDI dataSources with several monitored webapps (fix verified by _Saurabh Arora_).
  * grammar fixes in English user guides and online help by _Stéphanie Bourbon_
  * added: pdf report of "Runtime dependencies" for EJB3/Spring/Guice/Services (needs the iText jar dependency)
  * added: pdf report of MBeans (system actions must be [enabled](UserGuide#6-optional-parameters))
  * added: [SpringDataSourceFactoryBean](http://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/java/net/bull/javamelody/SpringDataSourceFactoryBean.java), as an alternative to excludedDatasources in [SpringDataSourceBeanPostProcessor](http://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/java/net/bull/javamelody/SpringDataSourceBeanPostProcessor.java), in order to define which datasources are monitored ([issue 90](../issues/90), patch by _David Karlsen_)
  * [JavaMelody Grails Plugin](http://www.grails.org/plugin/grails-melody): use dependency resolution ([issue 92](../issues/92)).<br />Dependencies of the plugin are now declared in [BuildConfig.groovy](https://svn.codehaus.org/grails-plugins/grails-grails-melody/trunk/grails-app/conf/BuildConfig.groovy) instead of jar files in the plugin. As a consequence and starting from JavaMelody Grails plugin v1.2, a network connection will be needed the first time to download the dependencies with Ivy.

### 1.26.0 ###

  * added: **GWT-RPC detailed statistic collection feature**, contributed by _dhartford_ ([issue 88](../issues/88)).<br />Breaks up general servlet calls (GwtServiceServlet) into the specific GWT-RPC calls for statistic collection (GwtServiceServlet.LOGIN GWT-RPC, GwtServiceServlet.Data\_retrieve\_method GWT-RPC, GwtServiceServlet.update\_data GWT-RPC, etc).<br />Only enabled when GWT-RPC is detected (and 'http'). Works with GWT 1.3 to 2.1 (to date).  Will not work with deRPC/RequestFactory transport mechanisms, only GWT-RPC specifically.
  * added: **Portuguese Brazil translation**, including the online help, thanks to _Luiz Gonzaga da Mata_ and _Renan Oliveira da Cunha_. This translation is the default for all Portuguese people. The first language in the browser settings should be Portuguese (pt) or Portuguese/Brazil (pt-br) to use it. The [online help in Portuguese Brazil](resources/Ajuda_on-line_do_monitoring.pdf) is also available.
  * fix [issue 85](../issues/85): web-fragment schema location in **JBoss 6.0.0 CE**, patch contributed by _dhartford_
  * fix JNDI report in Glassfish, WebLogic, Jonas and Websphere
  * fix [issue 89](../issues/89): Listing of MBeans fails in Jetty
  * added: If JBoss 5, display JBoss specific MBeans
  * Hudson/Jenkins Monitoring plugin:
    * fix [Jenkins issue 8344](http://issues.jenkins-ci.org/browse/JENKINS-8344) (ClassNotFoundException: net.bull.javamelody.SessionListener)
    * added: in the nodes report, chart of the number of the running builds by period

### 1.25.0 ###

  * fix: When the spring context is initialized before the web filter of the monitoring and when "displayed-counters" is not used, the spring monitoring was not displayed (Pete in the users group).
  * fix some issues in the monitoring of Hudson nodes when the operating systems of the nodes are heterogeneous
  * fix [issue 36](../issues/36): Grails Melody plugin blocks closure (fixed by _Jean Barmash_ and _Liu Chao_)
  * fix [issue 79](../issues/79): Spring security core integration for the Grails Melody plugin (fixed by _Liu Chao_)
  * fix [issue 80](../issues/80): Memory histogram should be supported on Mac OS X
  * fix [issue 83](../issues/83): StringIndexOutOfBoundsException for caches with # in the name of a cache
  * added: graphic of the mean age of the currently valid http sessions (in minutes), displayed in the "Other charts"
  * added: if JRockit, display the JRockit specific MBeans
  * added: pdf reports of http sessions and of heap histogram
  * This time the artifacts are published in the usual maven repository.

### 1.24.0 ###

  * fix [issue 67](../issues/67): EhCache 1.4.x detection is not robust enough (NoClassDefFoundError)
  * fix [issue 68](../issues/68): support more prefixes for JNDI names of datasources
  * fix [issue 69](../issues/69): NullPointerException when getting resources if mime-type is null
  * fix [issue 71](../issues/71): StringIndexOutOfBoundsException with # in JVM parameters
  * fix [issue 73](../issues/73): / by zero when max\_elements\_in\_memory = 0 in ehcache
  * fix [issue 74](../issues/74): "View OS Processes" does not work on MAC OS X Server
  * fix [issue 75](../issues/75): StringIndexOutOfBoundsException for http session with # in attributes
  * added: in the optional collect server, "add and remove applications" can be restricted ([issue 61](../issues/61))
  * added an enhancement on jdbc proxy: Improve JDBC connection wrapper equals invocation when `args[0]` is a javamelody proxy ([issue 78](../issues/78))

  * added: In the system actions, new view "**MBeans**" with the values and the descriptions of the attributes. (MBeans contain configuration and low-level data on the application server and on the JVM). The values are viewable but not writable and operations can not be performed.

  * added for **[Munin](http://munin.projects.linpro.no/)/[Nagios](http://www.nagios.org/)**: for each MBean attribute, a link on the left of the attribute is provided to have only the current value of an attribute in plain text. And a link below zoomed graphics is also provided to have only the last value in the graphic. For example, the following URLs can be used in this version: [1](http://localhost:8080/context/monitoring?part=lastValue&graph=usedMemory,cpu) and [2](http://localhost:8080/context/monitoring?jmxValue=Catalina:type=GlobalRequestProcessor,name=http-8080.bytesSent|java.lang:type=OperatingSystem.ProcessCpuTime). (To use the url for a MBean value, the system actions must be [enabled](UserGuide#6-optional-parameters)).<br />This feature can probably be used to write a Munin/Nagios plugin using something like [this](https://github.com/coderholic/munin-popularity-plugins) in order to have in Munin the same graphics as in JavaMelody or to have some new graphics based on MBeans values.

  * added in the [Hudson Monitoring plugin](http://wiki.hudson-ci.org/display/HUDSON/Monitoring): **Monitoring of the Hudson nodes** (slaves in general) similar to the monitoring of the Hudson master.<br />If the monitoring of the Hudson master is available at `http://localhost:8080/monitoring` then the monitoring of the Hudson nodes is available at `http://localhost:8080/monitoring/nodes`.<br /><br />The monitoring of the Hudson nodes includes:
    * Aggregated "used memory" chart, aggregated "% cpu" chart (between 0 and 100) for day, week, month, year or a custom period.
    * Chart of the build times over time for the selected period
    * Other aggregated charts: % GC, threads count, loaded classes count, system load average, open file descriptors count and more for the selected period
    * Statistics of the build times for the selected period
    * Running builds with time elapsed
    * Threads informations for each node including name, state, stack-trace and an action to kill any thread
    * Heap histogram aggregated for all nodes
    * Current system informations for each node
    * MBeans for each node
    * Last values in charts and MBeans values like above. For example, the following URLs can be used: [1](http://localhost:8080/monitoring/nodes?part=lastValue&graph=usedMemory,cpu) and [2](http://localhost:8080/monitoring/nodes?jmxValue=java.lang:type=OperatingSystem.SystemLoadAverage|java.lang:type=OperatingSystem.ProcessCpuTime)
    * Process informations for each node
    * Actions to execute the GC or to generate a heap dump on each node

  * Due to the current infrastructure changes for the [maven2-repository in java.net](https://maven2-repository.dev.java.net):
    * The **Monitoring plugin 1.24.0 for Hudson** can be downloaded from http://javamelody.googlecode.com/files/monitoring.hpi<br />You can submit this hpi file in the Advanced tab of the plugin manager in Hudson and restart the server.
    * The jar file **javamelody-core 1.24.0 is not published in any maven repository**.
    * A new release will probably be made when the [maven2-repository](https://maven2-repository.dev.java.net) comes back.

### 1.23.0 ###

  * fix [issue 66](../issues/66): Since tomcat 6.0.21 and when tomcat based authentication is used, session count is false and there is a possible memory leak for invalidated http sessions. This is because of the changes for tomcat enhancement [45255](https://issues.apache.org/bugzilla/show_bug.cgi?id=45255). To tomcat experts: Isn't an http session supposed to die first before being able to born a second time? (Update: see [51042](https://issues.apache.org/bugzilla/show_bug.cgi?id=51042))
  * minor change in the gzip compression of the reports in order to fix the compatibility issue between the javamelody grails plugin and the UiPerformance grails plugin.

  * The "Monitoring" plugin can be installed by point and click in the plugin manager of a Hudson server, or it can be downloaded from http://download.hudson-labs.org/plugins/monitoring/. The plugin manager says that it is built for Hudson 1.388, but in fact it works for older versions of Hudson.

### 1.22.0 ###

  * fix [issue 54](../issues/54): v1.21.0 requires jdk 1.6, when "displayed-counters" is used
  * fix [issue 58](../issues/58): Quartz in Spring and server shutdown. (Added parameter "quartz-default-listener-disabled" to be used for Quartz jobs only when used in Spring. See [doc](UserGuide#13-batch-jobs-if-quartz).)
  * fix [issue 59](../issues/59): Maximum values in statistics can be incorrect
  * fix [issue 62](../issues/62): IndexOutOfBounds for report on some jobs
  * added major feature for **Hudson and Jira/Confluence/Bamboo plugins**: graphic of the number of sessions and details on http sessions with the link in "System informations" (this is [emulated](http://code.google.com/p/javamelody/source/browse/trunk/javamelody-core/src/main/java/net/bull/javamelody/PluginMonitoringFilter.java) without httpsessionlistener, because httpsessionlistener can't be used in Hudson plugins or in Atlassian plugins)
  * added: @MonitoredWithSpring can be added on interfaces like on implementation classes. See [doc](UserGuide#9-business-facades-if-spring).
  * added: the system property -Djavamelody.plugin-authentication-disabled=true can be added to a Hudson, JIRA, Confluence or Bamboo server in order to disable authentication of the monitoring page in the javamelody plugin and to be able to add the server to a centralized collect server. See [doc](UserGuideAdvanced#4-results-with-a-collect-server). (A system property like -Djavamelody.allowed-addr-pattern=127\.0\.0\.1 can also be added with the ip address of the collect server)
  * removed: because parameters in environment variables can't work well in all OS, the possibility to use environment variables is removed. Use [this](UserGuide#6-optional-parameters) instead.

### 1.21.0 ###

  * fix [issue 48](../issues/48): Quartz errors for persistent jobs after jobs' classes are renamed or deleted
  * fix to display the list of http sessions when Tomcat throws an exception "Session already invalidated"
  * fix to display the list of process when using Windows in Germany
  * added: If Tomcat or JBoss, new graphics in "Other charts" for the number of active http and ajp threads in all the server, the number of bytes received per minute and the number of **bytes sent per minute** by the server (the number of bytes received is often 0 for most webapps).
  * New view with the **summary per class of statistics** for EJB/Spring/Guice/services with aggregation for methods and another view for the methods of the selected class.
  * enhanced [documentation](UserGuideAdvanced#2-deployment-of-the-webapp-of-monitoring) on the configuration of the optional centralization server such as to enable system actions or to send daily/weekly/monthly reports by mail.

### Grails Plugin 0.5 ###

[JavaMelody Grails Plugin](http://www.grails.org/plugin/grails-melody) 0.5 has been released.

  * includes JavaMelody 1.20.0
  * Grails version was updated to 1.2.4 in the plugin, only to be able to release the plugin
  * [issue 36](../issues/36) is a known open issue for the plugin when a closure is used in a service (contribution welcome)

### 1.20.0 ###

  * added: **German translation** thanks to _Ewald Arnold_. We would like to have [feedback here](http://groups.google.fr/group/javamelody/browse_thread/thread/5656e63513436b64).
  * added: Documentation on using JavaMelody with a **[maven dependency](UserGuide#dependencies)**
  * fix: In the html display of the **current requests**, put back the complete http request with query parameters and values, like it was displayed before v1.16.0
  * fix [issue 45](../issues/45): **Optimization** of html rendering when there are thousands of threads or current requests: the threads are displayed in their own page when there are more than 500 threads, and the "current requests" are also displayed in their own page when there are more than 500 of them. If there are less than 500 threads or current requests, then nothing is changed in the reports.
  * Note that a webapp with JavaMelody has no problem with 7000 threads and 7000 active http requests ! and that html reports are already highly compressed in this case.
  * For the same optimization reason, when the optional [centralized collect server](UserGuideAdvanced#optional-centralization-server-setup) is used, the data from the monitored application to the collect server are now compressed when the size of the stream is larger than 50 KB (for example, when there are 7000 threads). This applies when the transport format is 'serialized' but also when it is 'xml' (or 'json').

### 1.19.0 ###

  * fix [issue 38](../issues/38): Distributed (XA) Transactions aborted by 'rollback' in JavaInformations.java
  * fix [issue 41](../issues/41): NumberFormatException requesting process information
  * fix [issue 44](../issues/44): Sql requests not monitored when using jdk1.6, a recent jdbc driver and net.bull.javamelody.JdbcDriver
  * added: **[Alternative for sql requests monitoring](UserGuideAdvanced#alternative-for-monitoring-of-sql-requests)** when jdbc datasource or jdbc driver can't be used and when Hibernate is used: HibernateBatcherFactory
  * **[Logs for debugging](UserGuideAdvanced#debugging-logs)** added using either logback if found, or log4j if found or java.util.logging, and using the category "net.bull.javamelody" and the level "debug". Moreover, existing stack-traces of exceptions are no longer printed in the error console of the server, and they are now logged in logback or log4j or java.util.logging, using the category "net.bull.javamelody" and the level "info" or "warn". Logging of http requests is unchanged.
  * added: Names of **[MonitoringProxies](UserGuideAdvanced#business-facades-without-ejb3-and-without-spring-and-without-guice)** can now be customized.
  * added: [Documentation](UserGuide#6-optional-parameters) on the javamelody parameter `no-database`
  * added: [Documentation](UserGuideAdvanced#report-written-before-last-shutdown) on the report written before the last shutdown

### 1.18.0 ###

  * fix [issue 33](../issues/33): Database name or jdbc driver with '#' causes IndexOutOfBounds
  * fix [issue 34](../issues/34): Application server restart causes persistent Quartz jobs to be hanging around
  * added: "JNDI Tree" link in "system actions" (for example to check if a datasource is really in "java:/" or in "java:/comp/env/")
  * install note for bamboo 2.6: see end of [issue 37](../issues/37)

### Grails Plugin 0.4 ###

[JavaMelody Grails Plugin](http://www.grails.org/plugin/grails-melody) 0.4 has been released by _Liu Chao_.

  * includes JavaMelody 1.17.0, in particular for Quartz jobs

### 1.17.0 ###

  * fix [issue 28](../issues/28): NoSuchMethodError when undeployed and when JavaMelody 1.15.0 or 1.16.0 is used with Quartz 1.7 or 1.8
  * fix [issue 30](../issues/30): Quartz job CRON expression with '#' causes NullPointerException
  * fix for Grails: an exception in initialisation of Quartz should not stop initialisation of the webapp
  * fix [issue 8](../issues/8): A synchronized (rrdDb) was added against the exception "Bad sample timestamp x. Last update time was x, at least one second step is required". It was seen with deployment on Tomcat without modification of monitored webapps.
  * fix for JIRA: "mean sql hits" and "mean sql time" displayed in http and in jsp statistics
  * changed: The default order of MonitoringSpringAdvisor is now 0 for priority before other spring advisors ([issue 32](../issues/32))
  * added: Statistics of **[Struts 2](http://struts.apache.org/)** actions
  * added: If Oracle database and if system actions are enabled, 3 new reports on foreign keys without indexes, invalid objets and disabled constraints

### 1.16.0 ###

  * Compatibility of the [JIRA/Bamboo plugin](https://plugins.atlassian.com/plugin/details/20909) with **Confluence**
    * Notes: The "Monitoring" link is moved to the Administration menu and only administrators in JIRA/Bamboo/Confluence are authorized to view reports. Http sessions are unfortunately never seen by this plugin.
  * Monitoring of jdbc connections and of **sql requests in JIRA** (and in Confluence and Bamboo if a jdbc datasource is used and not a direct jdbc connection)
  * Fix [issue 26](../issues/26): In JIRA, the count of used jdbc connections increases in the display with each "/monitoring" page refresh (but connections are really closed)
  * added: Monitoring of Business facades with **[Guice](http://code.google.com/p/google-guice/)** (like with EJB or with Spring)
  * Some minor bugs fixed

### JavaMelody Grails Plugin 0.3 ###

[JavaMelody Grails Plugin](http://www.grails.org/plugin/grails-melody) 0.3 has been released by _Liu Chao_.

  * fix [issue 18](../issues/18): Grails-melody plugin breaks the filterpane plugin
  * includes JavaMelody 1.15.0

### 1.15.1 of Hudson plugin and of JIRA/Bamboo plugin ###

  * **[JIRA/Bamboo plugin](https://plugins.atlassian.com/plugin/details/20909)**
    * fix [issue 24](../issues/24): StackOverflow when a SSO plugin with seraph is used
    * jdbc connections and sql requests are now monitored in JIRA (like jsp pages)

  * **[Hudson plugin](http://wiki.hudson-ci.org/display/HUDSON/Monitoring)**
    * change to reduce disk usage: Some common http requests are now aggregated in statistics, for example on build numbers. The javamelody.http-transform-pattern parameter has now the default value of ` "/\d+/|/site/.+|avadoc/.+|/ws/.+|obertura/.+|estReport/.+|iolations/file/.+|/user/.+|/static/\w+/" ` and all matches in http URLs will be replaced by "$". Note that it is possible on each Hudson server to change the value of this parameter with a system property -Djavamelody.http-transform-pattern=xxx in the java command line.

### 1.15.0 ###

  * fix [issue 20](../issues/20): SQL requests were not monitored and "jdbc connections" were always 0, when **JndiObjectFactoryBean** is used in Spring
  * fix [issue 21](../issues/21) for **JIRA**: Null pointer with quartz jobs in jira
  * fix [issue 22](../issues/22) for **JIRA**: The report will be visible only for jira administrators
  * fix [issue 23](../issues/23) for **JIRA**: The report displayed only random characters when gzip compression is enabled in jira
  * [doc updated](UserGuide) for **quartz** jobs scheduled with Spring, with help from _Pether Sörling_.
  * [doc updated](UserGuide#3-first-results) for [issue 19](../issues/19) InternalError "Can't connect to window server" on Mac OS X Server.
  * [doc updated](UserGuide) for usage of JavaMelody when SecurityManager is enabled
  * added: Statistics of rendering times in **JSP pages** (when RequestDispacher is used)
  * added: If **quartz** is available, display of mean time and last error with stack-trace per job for the selected period, and also display of the statistics for all the jobs with number of executions, mean cpu times, number of sql hits, sql times and last 100 errors with stack-traces for the selected period.
  * added: In Hudson plugin, if the server has servlet api 3.0 (JavaEE 6), then display the graphic of the number of http sessions and display the list of current http sessions
  * change: the graphics and the statistics of ejb, spring and services will be displayed automatically when they are used (except if the parameter "displayed-counters" has been defined AND if the parameter does not include "ejb", "spring" or "services"). So usage of ejb, spring or services will be easier because it will not be necessary anymore to define the parameter "displayed-counters".
  * change to reduce disk usage: graphics for "http system errors" and "system errors logs" are no longer displayed (unneeded files will be automatically deleted at midnight)

### 1.14.0 ###

  * fix: Use **spring datasources** in some parts of the reports, if of course the monitoring-spring.xml file (with the post-processor) is used as said in the [user guide](UserGuide#7-jdbc). Like with jndi datasources, database version and jdbc driver version will be displayed. And if system actions are enabled, reports on the database will be available (like mysql variables and process list, or oracle long requests).
  * fix [issue 16](../issues/16): InternalError "Unable to open directory /proc/self/fd" on ubuntu or debian using the tomcat package with jsvc
  * fix in the javamelody plugin for atlassian (jira, bamboo, confluence): better aggregation of http URLs and less memory overhead in jira and in bamboo (the parameter "http-transform-pattern" has been changed in the atlassian plugin from "-\d+" to "-\d+|chment/.+|onent/.+|est/.+|ifact/.+" for attachment, component, test, artifact)
  * added with help from _Pether Sörling_: If **Logback** is available, warn logs are automatically monitored in order to display them in reports like with log4j and with java.util.logging, and Logback is used for log of http requests.
  * added: if system actions are enabled, display of stack traces of where were opened jdbc connections, in order to help **find jdbc connection leaks**

Atlassian JIRA and Bamboo plugin has been published on Atlassian plugin exchange: https://plugins.atlassian.com/plugin/details/20909

### 1.13.0 ###

  * fix [issue 14](../issues/14): html reports in utf-8 for cyrillic and other characters
  * fix [issue 15](../issues/15): support for log4j-over-slf4j
  * added: remember the last selected period (with a persistent cookie in the browser)
  * added: UI option to display graphs and statistics for **custom periods**, via fields of start and end dates of period to display (from user group)

### 1.12.0 ###

  * if a centralized collect server is used:
    * fix [issue 12](../issues/12): workaround for a bug in Winstone (standalone mode)
    * fix [issue 13](../issues/13): NoClassDefFoundError with ehcache in the collect server if the monitored application uses ehcache
  * added: If Oracle database, display of **sql execution plan** in sql request detail (seems not doable if postgresql or mysql, without particular parameter values)
  * added: **New charts** "Threads count", "Loaded classes count", "Used non heap memory", "Used physical memory", "Used swap space" (displayed with the new link "Other charts")
  * added: spring post-processor in net/bull/javamelody/monitoring-spring.xml to auto-detect datasources defined in a spring xml file.
  * added: If quartz is available in classpath, display of the **list of the [quartz](http://www.quartz-scheduler.org/) jobs** with date and hour of previous execution, date and hour of next execution, duration of running jobs and buttons to pause and to resume all jobs or each job
  * added: Button to kill a java thread
  * added: New parameter `monitoring-path` to change the url "/monitoring" of the report to "/admin/monitoring" for example (from user group)

### Atlassian JIRA plugin ###

A beta version of a JIRA plugin is released now to integrate JavaMelody in Atlassian JIRA.
See [UserGuide](UserGuide) for installation.

This plugin has been tested with a JIRA 4.0.1 server, but it certainly works with Confluence and Bamboo.

### 1.11.1 ###

  * fix for AssertionError in sql counter when assertions are enabled (in maven surefire for example)
  * if a centralized collect server is used:
    * fix: after an action like GC is called do not execute the action again and again when the page is refreshed with the action parameter in the url
    * added: display of a message to say what was done after an action is called
  * added: in sql or spring or ejb request detail, link to display the reversed call-tree (i.e. usages) of the request
  * added: parameters can now be specified in environment variables like in system properties, webapp context or as init-param of MonitoringFilter
  * added: if postgresql, display of pg\_locks, pg\_tablespace, pg\_database and of cachehitratio in pg\_stat\_database
  * added: if ehcache, an action is available to clear all caches of all cache managers
  * added: extraction of "maxActive" and other properties from apache dbcp BasicDataSource like what is already extracted from apache tomcat BasicDataSource (as discussed in user group)
  * added: new parameter "mail-periods" to change the period of mail reports from weekly to daily or monthly or a combination of the 3 (as suggested in user group)
  * added: display the version of JavaMelody at the bottom of the html and pdf reports (as suggested in user group)
  * added: [documentation](UserGuideAdvanced) to use JavaMelody in JonAS 5
  * added: display of "ajax GET" or "ajax POST" in http requests names for ajax requests
(same as of version 1.11.0 except for a java assertion which has no impact in general)

### Grails Melody plugin ###

A Grails Melody plugin was released by Liu Chao at http://www.grails.org/plugin/grails-melody to integrate JavaMelody in Grails (Groovy on rails).

### 1.10.0 ###

  * fix: added automatic monitoring of jdbc datasources when their jndi names starts with java:/jdbc like when they starts with java:comp/env/jdbc (for jboss for example)
  * change: default language is now English. To help people outside US, UK and France: the language of the UI is always based on the language of the browser if a translation is found (just 'fr' for now), or now on the language of the java server if a translation is found, or to the default translation (that is now English).
  * added: [documentation](UserGuideAdvanced) to setup JavaMelody in an EAR file (based on a contribution by 'dhartford')
  * added: [documentation](DevGuide) to import current development sources in eclipse
  * added: memory overhead estimated in reports

### 1.9.0 ###

  * fix [issue 3](../issues/3) "http status 500" : NoSuchElementException in getPID on Solaris 10
  * fix for use of JavaMelody in tomcat's lib directory without modification of monitored webapps (fix NullPointerException in dbcp datasource), [documentation](UserGuideAdvanced#deployment-on-tomcat-without-modification-of-monitored-webapps-beta) added
  * added: display of availability or unavailability of applications in the collect server
  * added: [documentation](UserGuideAdvanced) for monitoring of services without ejb3 and without spring

### 1.8.2 ###

  * fix ClassCastException for ehcache v1.2.1 to v1.2.4 (thanks hl)
  * fix: c:\... is now an absolute path for parameter "storage-directory" (and not relative to temp)
  * sql monitoring by jdbc datasource can now be disabled by an empty "datasources" parameter
  * added: display of deadlocks between threads if there are
This is the same version of JavaMelody as in the hudson plugin "[Monitoring](http://wiki.hudson-ci.org/display/HUDSON/Monitoring)" available in [hudson](http://hudson-ci.org/).

### 1.8.0 ###

  * fix for sql monitoring : the sql requests were monitored only in tomcat when a jdbc datasource was used. Fix tested with tomcat v5.5 & v6, glassfish v3, jboss v5, weblogic v11g, jetty v6, jonas v5
  * fix for container authentication on the report (thanks hasalex)


### 1.7.0 ###

> Initial release on javamelody.googlecode.com
