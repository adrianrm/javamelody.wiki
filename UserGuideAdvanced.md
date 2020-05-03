# Advanced documentation of JavaMelody #

For standard documentation, see the [User's guide](UserGuide)

## Table of contents ##

  * [Setup JavaMelody in an ear file](#setup-javamelody-in-an-ear-file)
    * [1. Jar files](#1-jar-files)
    * [2. web.xml file](#2-webxml-file)
    * [3. First results](#3-first-results)
    * [4 to 17. Other settings (optional parameters, JDBC, EJB3, etc)](#4-to-17-other-settings-optional-parameters-jdbc-ejb3-etc)
  * [Optional centralization server setup](#optional-centralization-server-setup)
    * [1. War file of the webapp of monitoring](#1-war-file-of-the-webapp-of-monitoring)
    * [2. Deployment of the webapp of monitoring](#2-deployment-of-the-webapp-of-monitoring)
    * [3. Simpler alternative of deployment of the webapp of monitoring](#3-simpler-alternative-of-deployment-of-the-webapp-of-monitoring)
    * [4. Results with a collect server](#4-results-with-a-collect-server)
    * [5. Security with a collect server](#5-security-with-a-collect-server)
    * [6. If reverse proxy](#6-if-reverse-proxy)
    * [7. Automatic registration of applications](#7-automatic-registration-of-applications)
  * [Offline viewer](#offline-viewer)
  * [Business facades (without EJB3 and without Spring and without Guice)](#business-facades-without-ejb3-and-without-spring-and-without-guice)
  * [Enable Hotspots detection](#enable-hotspots-detection)
  * [MongoDB monitoring](#mongodb-monitoring)
  * [JPA monitoring](#jpa-monitoring)
  * [Monitoring of sql requests and of jdbc connections in GlassFish v3+](#monitoring-of-sql-requests-and-of-jdbc-connections-in-glassfish-v3)
  * [Usage of JavaMelody in JonAS 5 (which uses OSGI)](#usage-of-javamelody-in-jonas-5-which-uses-osgi)
  * [Deployment on Tomcat without modification of monitored webapps (beta)](#deployment-on-tomcat-without-modification-of-monitored-webapps-beta)
  * [Embedding JavaMelody in a standalone app](#embedding-javamelody-in-a-standalone-app)
  * [Spring-boot app](#spring-boot-app)
  * [Debugging logs](#debugging-logs)
  * [Update check](#update-check)
  * [Custom reports](#custom-reports)
  * [Customizing styles, icons and other resources in the html reports](#customizing-styles-icons-and-other-resources-in-the-html-reports)
  * [Using a servlet to display the monitoring reports](#using-a-servlet-to-display-the-monitoring-reports)
  * [Sending metrics to Graphite](#sending-metrics-to-graphite)
  * [Sending metrics to InfluxDB](#sending-metrics-to-influxdb)
  * [Sending metrics to AWS CloudWatch](#sending-metrics-to-aws-cloudwatch)
  * [Sending metrics to Datadog](#sending-metrics-to-datadog)
  * [Sending metrics to StatsD](#sending-metrics-to-statsd)
  * [Exposing metrics to Prometheus](#exposing-metrics-to-prometheus)
  * [JSP tags for Prometheus](#jsp-tags-for-prometheus)
  * [Exposing data as JMX MBeans](#exposing-data-as-jmx-mbeans)
  * [Upload heap dumps to AWS S3](#upload-heap-dumps-to-aws-s3)
  * [Clearing all statistics and all graphs](#clearing-all-statistics-and-all-graphs)
  * [Report written before last shutdown](#report-written-before-last-shutdown)
  * [Format of RRD files](#format-of-rrd-files)
  * [Summary of parameters](#summary-of-parameters)
  * [Compilation and development](#compilation-and-development)


## Setup JavaMelody in an ear file ##

(Written based on a contribution by 'dhartford')

If you deploy your application with a war file or with an equivalent directory, just follow the [User's guide](UserGuide#javamelody-setup).

If you deploy your application with an ear file, probably because you use EJBs, this chapter will guide you to setup JavaMelody in your ear.

### 1. Jar files ###

Copy the files [javamelody.jar](../releases) and [jrobin-1.5.9.jar](https://repo1.maven.org/maven2/org/jrobin/jrobin/1.5.9/jrobin-1.5.9.jar) to the lib directory of the ear of the application to monitor (lib directory is "required" by the JavaEE 5 specification).
If you want to have reports in PDF format or weekly reports by mail, copy also the [itext-2.1.7.jar](https://repo1.maven.org/maven2/com/lowagie/itext/2.1.7/itext-2.1.7.jar) file to the same location.
Or if you use Maven, add the javamelody-core and itext [dependencies](UserGuide#dependencies) in your pom.xml file.

To declare the jar files in the ear, modify the `/META-INF/application.xml` file in your ear like this:

```xml
<application version="5"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/application_5.xsd">
	....
	<module>
		<java>lib/javamelody.jar</java>
	</module>
	<module>
		<java>lib/jrobin-1.5.9.jar</java>
	</module>
	<module>
		<java>lib/itext-2.1.7.jar</java>
	</module>
	<module>
		<web>
			<web-uri>mywebapp.war</web-uri>
			<context-root>mycontext</context-root>
		</web>
	</module>
	....
</application>
```

If you use Maven, you may want to use the maven ear plugin and the `includeInApplicationXml` flag to make this file.

### 2. `web.xml` file ###

You need to have the war of a single monitored webapp in your ear.
If you do not have a war, you need to create and deploy a war just for having the monitoring: create it with a simple `web.xml` file in the WEB-INF directory of the war.

Modify the `web.xml` file of this war like written in chapter "`web.xml` file" of the [UserGuide](UserGuide#2-webxml-file).

Make sure that the javamelody.jar file is only in the EAR/lib directory, and not also in the WAR/WEB-INF/lib directory, otherwise you might get issues with class loading (recorded data might be in a different class loader than the one of the monitoring web app.)
Note that if you have class loading issues with an ear, the use of a single war instead of an ear could help (and with JavaEE 6, you can even use EJBs in a single war).

### 3. First results ###

You can now view the monitoring: deploy your ear and open the following page in a web navigator after starting the server:

`http://<host>/<context>/monitoring`

where `<host>` is the name of the server where the application is deployed, followed possibly by the port (for example localhost:8080)
and where `<context>` is the name of the context of the webapp which you have configured in the ear.

Then you can complete the settings as below according to your needs.

### 4 to 17. Other settings (optional parameters, JDBC, EJB3, etc) ###

To complete the settings, just follow chapters 4 to 17 of the [UserGuide](UserGuide#4-pdf-report-generation).
As you use an ear file, you may be interested by the chapter "[Business façades (ejb-jar.xml file if EJB3)](UserGuide#8-business-facades-ejb-jarxml-file-if-ejb3)" for example.


## Optional centralization server setup ##

A centralized collect server can be used optionally.
This server can centralize in a same user interface and with a unique storage
the monitoring of several applications (QA and production for example)
and / or the monitoring of an application with several instances of servers (a cluster for example).
So the reports, the storage and the charts are moved out of the monitored application to the collect server.

Please note that the centralized collect server with javamelody.war only works if the [monitoring](UserGuide) already works with javamelody.jar in the target application at `http://<host>:<port>/<context>/monitoring`. An application must not be monitored from two collector servers.

### 1. War file of the webapp of monitoring ###

Copy the javamelody.war file from [releases](../releases) to the centralized server.
The javamelody.war file should be in general of the same version of monitoring
as the version of the javamelody.jar file in the monitored application.

### 2. Deployment of the webapp of monitoring ###

Note : An alternative which does not need an application server is described in the following chapter.

Deploy the javamelody.war file in the application server of the centralized server.
If it is Tomcat, you can write an xml context file named 'javamelody.xml' in the directory
conf/Catalina/localhost of Tomcat as in the following example:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Context docBase="<pathto>/javamelody.war" path="javamelody" reloadable="false" >
	<Parameter name='javamelody.resolution-seconds' value='120' override='false'/>
</Context>
```

The optional parameters `resolution-seconds`, `storage-directory`, `log`, `warning-threshold-millis`,
`severe-threshold-millis`, `allowed-addr-pattern`, `authorized-users`, `graphite-address`, `influxdb-url`, `cloudwatch-namespace`, `datadog-api-key`, `statsd-address` can be added in the xml context file of the collect server with the prefix `javamelody`. They can also be added as system properties with the prefix `javamelody`.

They have the same effects on the collect server than those of a monitored application as written in the [UserGuide](UserGuide#6-optional-parameters). In particular the parameter `resolution-seconds` defines the period of calls to urls of applications from collect server and the resolution of charts in the monitoring. Logs such as connect exceptions are printed in the standard output of the server, and to have more logs you can add the system property `-Djavamelody.log=true`

The collect server can send weekly, daily or monthly reports by mail for each monitored application. For this, use in the collect server (in Tomcat context for example) exactly the same mail session, the same parameters and the same jar files as those in [Weekly, daily or monthly reports by mail](UserGuide#14-weekly-daily-or-monthly-reports-by-mail).

If xml format is desired instead of java serialization as transport format between a collect server and monitored applications, a parameter `transport-format` which is specific to the collect server can be added with 'xml' for value. The java serialization is the transport format by default and it is recommended for best performances. The xml transport format needs a dependency on libraries xstream (BSD) and xpp3 (Public Domain) in the monitored webapps.

### 3. Simpler alternative of deployment of the webapp of monitoring ###

As an alternative to the deployment described in the last chapter for the webapp of monitoring in a java application
server, it is possible to launch the [winstone](http://winstone.sourceforge.net) (LGPL) servlet container
already included in the javamelody.war file.
You only need to use the launch command "java -jar javamelody.war" and to specify in system properties each
of the monitoring parameters detailed above.

Examples:

```
java -jar javamelody.war
java -Djavamelody.resolution-seconds=120 -jar javamelody.war
```

The settings of http ports, server mode, memory and logs can be done like this:

```
java -server -Xmx128m -jar javamelody.war --httpPort=8080 --ajp13Port=8009 2>&1 >>javamelody.log
```

Other parameters exist for the servlet container. You can read them with:

```
java -jar javamelody.war --usage
```

On Linux and Unix, it is possible to launch this server as a daemon (in background) and with logs like this
([wikipedia](http://fr.wikipedia.org/wiki/Nohup)):

```
nohup java -server -jar javamelody.war 0</dev/null 2>&1 >>javamelody.log &
```


### 4. Results with a collect server ###

To view the monitoring: open the following page in a web navigator after starting the servers:

`http://<host>/javamelody`

where `<host>` is the name of the collect server, followed possibly by the port (for example localhost:8080)
and where 'javamelody' is the name of the context of the webapp as the name of the 'javamelody.xml' file.

With links by application in reports, you can choose the application that you want to monitor.


In the web page, you can add an application to monitor and its access url
(for example "`http://<host_qa>/myapp/`" for "qa" and "`http://<host_production>/myapp/`" for "production").
If an application to monitor is deployed on several instances of servers (in a cluster or in a farm),
urls should be separated by ','
(for example "`http://<host1>/myapp/,http://<host2>/myapp/`" for "cluster"). Of course, you can otherwise add each instance individually.
Note: it is not possible to monitor one application in several collect servers or twice in one collect server.

In order for the collect server to monitor an application, the monitoring should be setup in this application
as written at the start of this chapter.
When the monitoring is setup in the application, it is not compulsory to include the `jrobin-1.5.9.jar` file in the
WEB-INF/lib directory of the application, as only the collect server will handle the charts for this application.


### 5. Security with a collect server ###

And with this setup again, it is possible to restrict access to the monitoring of the application only to the
collect server by its ip address, forbidding access to the monitoring of the application to any others.
For example, if the monitored application is on the same server as the collect server, the following parameter
can be added in the `web.xml` file of the monitored application to restrict access and to allow only the local collect server:

```xml
<init-param>
	<param-name>allowed-addr-pattern</param-name>
	<param-value>127\.0\.0\.1</param-value>
</init-param>
```

If the monitored application is a Jenkins, JIRA, Confluence or Bamboo server, the system property -Djavamelody.plugin-authentication-disabled=true can be added to the monitored server in order to disable authentication of the monitoring page in the javamelody plugin and to be able to add the server to a centralized collect server. (A system property like `-Djavamelody.allowed-addr-pattern=127\.0\.0\.1` can also be added with the ip address of the collect server.)

Instead of using `allowed-addr-pattern`, for example when you don't know upfront the ip address of the collect server, you may want to secure access with http basic authentication (username and password) in the monitored application. For that, add the following in the `web.xml` file of the monitored application:

```xml
<login-config>
	<auth-method>BASIC</auth-method>
	<realm-name>Monitoring</realm-name>
</login-config>
<security-role>
	<role-name>monitoring</role-name>
</security-role>
<security-constraint>
	<web-resource-collection>
		<web-resource-name>Monitoring</web-resource-name>
		<url-pattern>/monitoring</url-pattern>
	</web-resource-collection>
	<auth-constraint>
		<role-name>monitoring</role-name>
	</auth-constraint>
</security-constraint>
```

The realm and the user used by the collect server must be defined in the monitored application server, and the user must have the "monitoring" role to have access. For example, if tomcat is used with the default realm in the monitored application server, modify the content of the conf/tomcat-users.xml file as follows:

```xml
<?xml version='1.0' encoding='utf-8'?>
<tomcat-users>
	<role rolename="monitoring"/>
	<user username="monitoring" password="monitoring" roles="monitoring"/>
</tomcat-users>
```

Or, if you want BASIC authentication with username and password, but do no want to use a realm and "security-constraint" in web.xml, you can add the parameter "authorized-users" in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters). For example with a system property -Djavamelody.authorized-users=user1:pwd1,user2:pwd2

Then, when you add the monitored application in the collector server, define the username and the password in the URL. For example, the URL of the monitored application, as given to the collect server, could be:
http://myusername:mypassword@myhost:8080/mywebapp

To restrict access to the reports in the collector server, you can also set the -Djavamelody.authorized-users=user1:pwd1,user2:pwd2 system property on the collector server.

Furthermore, if you do not want the people having access to the collect server to be able to add or remove applications to monitor, you can forbid the writing to the file "applications.properties" which contains the list of the applications to monitor. This file is located in the storage directory, "temp/javamelody/applications.properties" for example. The user of the OS running the java process of the collect server must be allowed to read the file but without being allowed to write it. Only you, by using "root" for example, will be able by editing the file to add or to remove applications as the collect server would do. And in this case, the links "add an application" and "remove an application" will not be displayed in the collect server.


### 6. If reverse proxy ###

The reports use a Cookie, for example to know the currently displayed application. So if you use Apache as reverse proxy in front of the collector server and if URL are rewritten, the cookie path will not match the path used by the browser. And for example, the charts will not be displayed for the right application.

To fix the cookie path, you may use [mod\_proxy's top ProxyPassReverseCookiePath directive](http://httpd.apache.org/docs/2.4/mod/mod_proxy.html#proxypassreversecookiepath)

### 7. Automatic registration of applications ###

When using the optional collect server with ephemeral applications or application's nodes (for example with load-based auto scaling), the addresses and status of the nodes may change dynamically and you may find difficult to manually maintain the list of applications to monitor in the collect server. In that case, you can call an api in your application code to automatically register the application or the application's node when starting and unregister it when stopping. (You need _1.71_ in the application and in the collect server for this.)

When starting your webapp:
```java
// name of the application in the collect server (if null, "contextPath_hostname" will be used)
String applicationName = "AwesomeApp";
// url of the collect server
URL collectServerUrl = new URL("http://11.22.33.44:8080/");
// url of the application node to be called by the collect server to collect data
URL applicationNodeUrl = new URL("http://myhost:8080/mywebapp");
net.bull.javamelody.MonitoringFilter.registerApplicationNodeInCollectServer(
   applicationName, collectServerUrl, applicationNodeUrl);
```

When stopping your webapp:
```java
net.bull.javamelody.MonitoringFilter.unregisterApplicationNodeInCollectServer();
```

You can add basic-authentication in both URLs if needed, for example: `URL applicationNodeUrl = new URL("http://myusername:mypassword@myhost:8080/mywebapp");`.

## Offline viewer ##

With the offline viewer tool ([src](../tree/master/javamelody-offline-viewer)), you can view reports on data offline without access to online reports.

  * If you don't have access to the online reports of javamelody on the running server,
  * or if you want to view the reports of aggregated data for several instances of an application and you don't use the optional [collect server](#optional-centralization-server-setup) and separated reports are not enough,
  * or if you want to view the reports but the server is no longer running,
  * or if you want some pdf reports and you have not included the [iText dependency](UserGuide#dependencies),
  * then the offline viewer may be for you, in a degraded mode compared to online reports.

For that:

1. First, download the [offline viewer](https://github.com/javamelody/javamelody/releases/download/javamelody-core-1.80.0/javamelody-offline-viewer.jar).
2. Connect to the server to access files and copy a snapshot of the files from the javamelody storage directory to your computer (you may zip the files to do the transfer faster).
3. If needed, you may also connect to other servers and copy the files from other instances of your application next to the first directory on your computer, to have aggregated data in the reports.
3. Run the following command on your computer with the downloaded offline viewer `java -Djavamelody.storage-directory=/path/to/javamelody -jar javamelody-offline-viewer.jar` where `/path/to/javamelody` is a directory containing a subdirectory with the data of your application, or several subdirectories for several instances of your application. Your browser is automatically opened to browse the reports on `http://localhost:8080` and you may then change the period displayed.

Note that this offline viewer is a degraded mode: the `System informations` displayed in the reports (java version, server, max memory, current threads ...) are from the offline viewer itself and not from the server(s) which produced the data. And of course, the data in the reports comes from a snapshot and is not updated over time by the real server(s).

Besides the mandatory parameter `storage-directory` in the offline viewer, the optional parameters `warning-threshold-millis`, `severe-threshold-millis`, `allowed-addr-pattern`, `authorized-users` are supported as system properties with the prefix `javamelody.`.

## Business facades (without EJB3 and without Spring and without Guice) ##

If the application to monitor contains some business façades with Java interfaces, a counter can be created for statistics of execution of methods on these façades even if these interfaces are neither EJB3 nor Spring nor Guice.

First, if these façades are EJB3, Spring or Guice, then it is simpler to use the configuration described in the user guide. Otherwise let's say that a business façade has an interface with an implementation, which is instanciated in a factory for example as below:

```java
public interface MyFacade { ... }

public class MyFacadeImpl implements MyFacade { ... }

public class Factory {
	public static MyFacade createMyFacade() {
		final MyFacade myFacade = new MyFacadeImpl();
		return myFacade;
	}
}
```

So it is a standard Java interface (ie POJI or Plain Old Java Interface). Then you just need to modify the code of the instanciation like this:

```java
public class Factory {
	public static MyFacade createMyFacade() {
		final MyFacade myFacade = net.bull.javamelody.MonitoringProxy.createProxy(new MyFacadeImpl());
		return myFacade;
	}
}
```

As pre-requisites for this, the jar of javamelody must be available in the classpath used to compile sources and façades must have interfaces and not only implementations.

If the name displayed by the monitoring for the class does not please you,
you can name the proxy like this:

```java
public class Factory {
	public static MyFacade createMyFacade() {
		final MyFacade myFacade = net.bull.javamelody.MonitoringProxy.createProxy(new MyFacadeImpl(), "my business use case");
		return myFacade;
	}
}
```

Or if you want to monitor only a piece of code without creating a method around that piece of code, you can do like the following and the results will be displayed in the statistics, _since 1.77_:
```java
import net.bull.javamelody;

    try (Stopwatch stopwatch = new Stopwatch("name you want")) {
        // your piece of code
    }
```

## Enable Hotspots detection ##

When enabled, the Hotspots screen displays CPU hotspots in executed methods for all the JVM.

The overhead of hotspots detection is low: it is based on sampling of stack-traces of threads, without instrumentation. And it is made to be always active if enabled. (It is currently not enabled by default. It may be enabled by default in the future.)

Three parameters can be defined in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters):

  * "sampling-seconds" to enable the hotspots sampling and to define its period. A period of 10 seconds can be recommended to have the lowest overhead, but then a few hours may be needed to have significant results for a webapp under real use. If you don't mind having a bit more overhead or want a result faster in test, you can use a value of 1 or 0.1 in second for this parameter.
  * "sampling-excluded-packages" to change the list of the excluded packages ("java,sun,com.sun,javax,org.apache,org.hibernate,oracle,org.postgresql,org.eclipse" by default)
  * or "sampling-included-packages" for a white list of included package

## MongoDB monitoring ##
If you use MongoDB V3, you can monitor calls to MongoDB collections (_since v1.61_).

To enable the MongoDB monitoring, after getting your database in your code

``` Database database = mongoClient.getDatabase("test") ```

add the following code:

``` database = net.bull.javamelody.MongoWrapper.createDatabaseProxy(database)```

Then calls to MongoDB will be displayed in the "Services statistics", like "mycollection.find" for example.

## JPA monitoring ##
Inspired by [Apache Sirona](http://sirona.incubator.apache.org/)

If you use JPA with a persistence.xml file, you can monitor main calls on the JPA [EntityManager](http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html).

_Since 1.81_ and with JPA 2, the JPA monitoring should be always enabled, with JPA statistics in the reports. If it's not in your case, set `net.bull.javamelody.JpaPersistence` as JPA Provider in your persistence.xml file (except when using EclipseLink). For example:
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

If you have in your environment a single "real" JPA provider, it should be found automatically.
But if that's not the case or if you want to force the implementation, set the property `net.bull.javamelody.jpa.provider` to the real implementation you want. For example:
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

## Monitoring of sql requests and of jdbc connections in GlassFish v3+ ##

If you use a JDBC DataSource from JNDI with GlassFish v3 or more, the SQL requests and the JDBC connections are probably not monitored.

To monitor them, it is needed to do the following, for each JDBC DataSource:
  * It is supposed that the DataSource is for example currently named "jdbc/MyDataSource" in GlassFish
  * Download [javamelody-objectfactory.jar](../releases/download/javamelody-core-1.49.0/javamelody-objectfactory.jar) and copy this file in the lib directory of your GlassFish server
  * In the GlassFish admin console, rename your JDBC Resource (DataSource) from "jdbc/MyDataSource" to "jdbc/MyDataSource\_uncached" for example, by creating a new identical JDBC Resource then deleting the old one
  * Also in the GlassFish admin console, create a JNDI custom resource like this, without forgetting then "jndi-ref" property:

<a href='resources/images/GlassFish_create-custom-resource.png'><img src='resources/images/GlassFish_create-custom-resource.png' alt='New Custom Resource' width='80%' />
</a>

or use the following asadmin command

` asadmin create-custom-resource --restype javax.naming.spi.ObjectFactory --factoryclass javamelody.CachedObjectFactory --property jndi-ref=jdbc/MyDataSource_uncached jdbc/MyDataSource `

or you can use the ` asadmin add-resources /path/to/sample-resource.xml ` command with the file [sample-resource.xml](../blob/master/javamelody-core/src/main/objectfactory/javamelody/sample-resource.xml)

  * Then in the details of the resource in the GlassFish admin console, define the target of the custom resource if the monitored webapp is deployed on another target instance than the Admin Server
  * Test: Webapp uses "jdbc/MyDataSource" as before to lookup from JNDI (and now it is the custom resource referencing "jdbc/MyDataSource\_uncached"). After some usage of the webapp, the statistics of the SQL requests should be displayed in the monitoring report.


## Usage of JavaMelody in JonAS 5 (which uses OSGI) ##

JonAS 5 uses OSGI and so you need to add a configuration of felix in JonAS to use JavaMelody.

Copy the content of the latest [felix-config.properties](http://websvn.ow2.org/filedetails.php?repname=jonas&path=%2Fjonas%2Fbranches%2Fjonas_5_1%2Fjonas%2Fmodules%2Ftools%2Flaunchers%2Ffelix-launcher%2Fsrc%2Fmain%2Fresources%2Forg%2Fow2%2Fjonas%2Flauncher%2Ffelix%2Fdefault-config.properties) for JonAS in a file named "felix-config.properties" and written in the "conf" directory of your JonAS server.
If the content of this latest file does not suit your JonAS version, you can find the "felix-config.properties" file for your version in the felix jar file of your server.

In your "felix-config.properties" file, add the following system packages after the existing "org.osgi.framework.system.packages" declaration:
"com.sun.management" and "sun.nio.ch".

For example:

```
org.osgi.framework.system.packages com.sun.management; \
				   sun.nio.ch; \
				   org.osgi.framework; version=1.5.0, \
```

Then add a system property in your launch file: -Djonas.felix.configuration.file=$JONAS\_BASE/conf/felix-config.properties


## Deployment on Tomcat without modification of monitored webapps (beta) ##

If there is one or several webapp(s) to monitor which are deployed on Tomcat 6,
it is possible to monitor this or these webapp(s) without modification of this or these webapp(s).
That is to say without modification of the war file or of the directory of these webapps.

For this, copy the files `javamelody.jar` and `jrobin-1.5.9.jar` and optionally `itext-2.1.7.jar` in the lib directory of Tomcat 6 (and not in the WEB-INF/lib directories of the webapps).

Then add the following lines in the web.xml file of the conf directory of Tomcat (and not in the WEB-INF/web.xml files of the webapps).

```xml
<filter>
	<filter-name>javamelody</filter-name>
	<filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
</filter>
<filter-mapping>
	<filter-name>javamelody</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
<listener>
	<listener-class>net.bull.javamelody.SessionListener</listener-class>
</listener>
```

In this conf/web.xml file of tomcat, some parameters can be added as written in the [user guide](UserGuide#6-optional-parameters).

So and without modification of the webapps, all webapps deployed in this Tomcat instance are monitored
(and it is then not possible to choose which, otherwise than with the url-exclude-pattern parameter described in the [user guide](UserGuide#6-optional-parameters)).
This technique is specific to Tomcat 6+ and does not apply to other JavaEE implementations.

The `ClassLoader` in application servers is a complex subject. In consequence :

  * This feature is considered as beta for now
  * It works only in Tomcat 6, 7 or 8 (Tomcat 5.5 is not supported)
  * Hot reployment is not supported when using this technique
  * It does not seem advisable to use the monitoring by Spring AOP in this case


## Embedding JavaMelody in a standalone app ##

In general, JavaMelody is installed in a webapp with a server such as Tomcat. But if you want to monitor a standalone application (non webapp and no server), you can embed JavaMelody with a Jetty Server in your application. For that:

  * Add Jetty, and JavaMelody with JRobin dependencies in you application. If you use Maven, you can copy dependencies from this [pom.xml](../blob/master/javamelody-for-standalone/pom.xml).
  * Then, copy this example of [EmbeddedServer](../blob/master/javamelody-for-standalone/src/main/java/net/bull/javamelody/EmbeddedServer.java) class in your application.
  * And you can start the server [like this](../blob/master/javamelody-for-standalone/src/main/java/example/Main.java). For example, add the following in the main class of your application:

```java
final Map<Parameter, String> parameters = new HashMap<>();
// you can add basic auth:
parameters.put(Parameter.AUTHORIZED_USERS, "admin:pwd");
// you can change the default storage directory:
parameters.put(Parameter.STORAGE_DIRECTORY, "/tmp/javamelody");
// you can enable hotspots sampling with a period of 1 second:
parameters.put(Parameter.SAMPLING_SECONDS, "1.0");

// set the path of the reports:
parameters.put(Parameter.MONITORING_PATH, "/");
// start the embedded http server with javamelody
EmbeddedServer.start(8080, parameters);
```

When running you application with embedded JavaMelody, open http://localhost:8080 to browse the monitoring reports.

## Spring-boot app ##

Moved to the [Spring Boot Starter](SpringBootStarter) page.

## Debugging logs ##

The debugging logs, such as javamelody initialization, are displayed at the bottom of the html report.

Logs for debugging are also available using either logback if found, or log4j if found or
java.util.logging otherwise. The log messages for debugging are written using the category
"net.bull.javamelody" and the level "debug".

Moreover, some stack-traces of unusual exceptions are logged using logback or log4j or
java.util.logging, in the same category with the level "info" or "warn".

If the logback library is available in your monitored webapp, you can display debugging logs
by adding or modifying the "logback.xml" file in your "WEB-INF/classes" directory. For example:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<configuration>
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
			</pattern>
		</encoder>
	</appender>

	<!-- http requests log -->
	<logger name="javamelody">
		<level value="info" />
	</logger>
	
	<!-- debugging log -->
	<logger name="net.bull.javamelody">
		<level value="debug" />
	</logger>

	<root level="debug">
		<appender-ref ref="STDOUT" />
	</root>
</configuration>
```

Or if the log4j library is available in your monitored webapp, you can display debugging logs
by adding or modifying the "log4j.xml" file in your "WEB-INF/classes" directory. For example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/" debug="false">
	<appender name="CONSOLE" class="org.apache.log4j.ConsoleAppender">
		<param name="Threshold" value="DEBUG" />
		<layout class="org.apache.log4j.PatternLayout">
			<param name="ConversionPattern" value="%d{ABSOLUTE} %-5p [%c] %m%n" />
		</layout>
	</appender>

	<!-- http requests log  -->
	<category name="javamelody">
		<priority value="info" />
	</category>
	
	<!-- debugging log -->
	<category name="net.bull.javamelody">
		<priority value="debug" />
	</category>
	
	<root>
		<appender-ref ref="CONSOLE" />
	</root>
</log4j:configuration>
```

Here is an example of debugging logs:

```
11:11:00.120 [main] DEBUG net.bull.javamelody - JavaMelody listener init started
11:11:00.151 [main] DEBUG net.bull.javamelody - datasources found in JNDI: [java:comp/env/jdbc/TestDB2, java:comp/env/jdbc/TestDB]
11:11:00.167 [main] DEBUG net.bull.javamelody - datasource rebinded: java:comp/env/jdbc/TestDB2 from class org.apache.tomcat.dbcp.dbcp.BasicDataSource to class $Proxy0
11:11:00.167 [main] DEBUG net.bull.javamelody - datasource rebinded: java:comp/env/jdbc/TestDB from class org.apache.tomcat.dbcp.dbcp.BasicDataSource to class $Proxy0
11:11:00.167 [main] DEBUG net.bull.javamelody - JavaMelody listener init done
11:11:00.182 [main] DEBUG net.bull.javamelody - JavaMelody filter init started
11:11:00.182 [main] DEBUG net.bull.javamelody - OS: Windows XP Service Pack 3, x86/32
11:11:00.182 [main] DEBUG net.bull.javamelody - Java: Java(TM) SE Runtime Environment, 1.6.0_21-b06
11:11:00.182 [main] DEBUG net.bull.javamelody - Server: Apache Tomcat/6.0.26
11:11:00.182 [main] DEBUG net.bull.javamelody - Webapp context: /test
11:11:00.182 [main] DEBUG net.bull.javamelody - JavaMelody version: 1.19.0-SNAPSHOT
11:11:00.182 [main] DEBUG net.bull.javamelody - Host: xxx@xxx
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: resolution-seconds=60
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: log=true
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: system-actions-enabled=true
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: mail-session=mail/Session
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: admin-emails=xxx
11:11:00.182 [main] DEBUG net.bull.javamelody - parameter defined: mail-periods=day,week,month
11:11:00.292 [main] DEBUG net.bull.javamelody - log listeners initialized
11:11:00.307 [main] DEBUG net.bull.javamelody - datasources found in JNDI: [java:comp/env/jdbc/TestDB2, java:comp/env/jdbc/TestDB]
11:11:00,386 INFO  [org.quartz.simpl.SimpleThreadPool] Job execution threads will use class loader of thread: main
11:11:00,432 INFO  [org.quartz.core.QuartzScheduler] Quartz Scheduler v.1.5.2 created.
11:11:00,432 INFO  [org.quartz.simpl.RAMJobStore] RAMJobStore initialized.
11:11:00,432 INFO  [org.quartz.impl.StdSchedulerFactory] Quartz scheduler 'DefaultQuartzScheduler' initialized from default resource file in Quartz package: 'quartz.properties'
11:11:00,432 INFO  [org.quartz.impl.StdSchedulerFactory] Quartz scheduler version: 1.5.2
11:11:00.432 [main] DEBUG net.bull.javamelody - job global listener initialized
11:11:00.432 [main] DEBUG net.bull.javamelody - counters initialized
11:11:00.495 [main] DEBUG net.bull.javamelody - counters data read from files in xxx\apache-tomcat-6.0.26\temp\javamelody\test_xxx
11:11:00.511 [main] DEBUG net.bull.javamelody - collect task scheduled every 60s
11:11:00.776 [main] DEBUG net.bull.javamelody - first collect of data done
11:11:00.792 [main] DEBUG net.bull.javamelody - mail report for the day period scheduled with next execution date at Wed Aug 18 00:00:00 CEST 2010
11:11:00.792 [main] DEBUG net.bull.javamelody - mail report for the week period scheduled with next execution date at Sun Aug 22 00:00:00 CEST 2010
11:11:00.792 [main] DEBUG net.bull.javamelody - mail report for the month period scheduled with next execution date at Wed Sep 01 00:00:00 CEST 2010
11:11:00.792 [main] DEBUG net.bull.javamelody - mail reports scheduled for xxx
11:11:00.792 [main] DEBUG net.bull.javamelody - JavaMelody filter init done
```

## Update check ##

New version updates are automatically checked. A message is displayed at the top of the report to notify when there is a new version available. And to better understand javamelody users, anonymous data such as javamelody version, java version and OS is sent to that server at the same time. You may disable the update check with the javamelody parameter `update-check-disabled` in web.xml, in context or in system properties like the other [javamelody parameters](UserGuide#6-optional-parameters). For example, `-Djavamelody.update-check-disabled=true`.

## Custom reports ##

You can include links to your custom reports in the floating menu on the right of the report.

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
As example of JSP, you can add the file "/WEB-INF/pages/myCustomReport.jsp" in your webapp, with a content like [this one](../blob/master/javamelody-core/src/test/test-webapp/WEB-INF/pages/myCustomReport.jsp).

## Customizing styles, icons and other resources in the html reports ##

It can be helpful to customize styles, icons, effects and javascript or help files in the html reports (pdf reports excluded).
The reports can be adapted to the styles of some enterprise applications with the CSS file.
For example, add the following, before the monitoring filter, in the web.xml file of your webapp, in order to use your own css or icons:

```xml
<filter>
	<filter-name>customResourceFilter</filter-name>
	<filter-class>net.bull.javamelody.CustomResourceFilter</filter-class>
	<init-param>
		<param-name>monitoring.css</param-name>
		<param-value>/customMonitoring.css</param-value>
	</init-param>
	<init-param>
		<param-name>bullets/green.png</param-name>
		<param-value>/static/bullets/red.png</param-value>
	</init-param>
</filter>
<filter-mapping>
	<filter-name>customResourceFilter</filter-name>
	<url-pattern>/monitoring</url-pattern>
</filter-mapping>
```

Then add your files "customMonitoring.css" and "static/bullets/red.png" at the root of the web content in your webapp.
You can replace every web resource in this directory and its sub-directories: "[src/main/resources/net/bull/javamelody/resource](../tree/master/javamelody-core/src/main/resources/net/bull/javamelody/resource)".
Then the url "monitoring?resource=monitoring.css" will return the content of your own "customMonitoring.css".

This configuration is for a monitored webapp. For the optional collector server, see [issue 414](../issues/414) instead.

_j 1.74_, an alternative is to add the `/net/bull/javamelody/resource/themedMonitoring.css` or `/net/bull/javamelody/resource/themedMonitoring.js` files as resources in your application to override or add values in the css and js of the monitoring reports. This is the case in the [javamelody dark theme](https://github.com/javamelody/javamelody-dark-theme) which is ready to use as a Maven dependency.

## Using a servlet to display the monitoring reports ##

The MonitoringFilter documented in the [user guide](UserGuide#2-webxml-file) is enough to display reports for the "/monitoring" url. You can also change that url with the [monitoring-path parameter](UserGuide#6-optional-parameters).

If for some reason, you want to use a servlet to display the reports, then such a servlet already exists and you can use it by adding the following in the WEB-INF/web.xml file of your webapp:

```xml
<servlet>
	<servlet-name>monitoringServlet</servlet-name>
	<servlet-class>net.bull.javamelody.ReportServlet</servlet-class>
</servlet>
<servlet-mapping>
	<servlet-name>monitoringServlet</servlet-name>
	<url-pattern>/admin/monitoring</url-pattern>
</servlet-mapping>
```

You can change the url-pattern above to anything you want, provided that you use the same path in your browser to access the reports.

## Sending metrics to Graphite ##

Metrics are displayed in the charts of the monitoring reports, based on RRD files. As an extra, _since 1.68_, you can also publish the same metrics to [Graphite](https://graphiteapp.org/), if you have a Graphite server installed. Metrics will be sent once per minute (default value of the resolution-seconds parameter) and Graphite will allow custom visualizations in itself or in [Grafana](http://grafana.org/). The names of metrics in Graphite are like `javamelody.appContext.hostName.metricName`, so you will be able to aggregate a metric using wildcards, for example for one application deployed to several hosts: `&target=sum(javamelody.appContext.*.metricName)`.

To enable sending the metrics, add a parameter `graphite-address` with hostname:port of the Graphite server, in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters). For example in system properties: `-Djavamelody.graphite-address=11.22.33.44:2003`.

## Sending metrics to InfluxDB ##

Metrics are displayed in the charts of the monitoring reports, based on RRD files. As an extra like for [Graphite](UserGuideAdvanced#sending-metrics-to-graphite), _since 1.69_, you can also publish the same metrics to [InfluxDB](https://www.influxdata.com/time-series-platform/), if you have an InfluxDB server installed. Metrics will be sent once per minute (default value of the resolution-seconds parameter) and InfluxDB will allow custom visualizations in [Chronograf](https://www.influxdata.com/time-series-platform/chronograf/) or in [Grafana](http://docs.grafana.org/features/datasources/influxdb/). The names of metrics in InfluxDB are like `javamelody.metricName`. Metrics also include `application` and `hostname` as tags, so you will be able to filter metrics based on those tags, for example for one application deployed to several hosts.

To enable sending the metrics, add a parameter `influxdb-url` with the url and `db` parameter of the InfluxDB server and of the target database in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters).

For example in system properties: `-Djavamelody.influxdb-url=http://11.22.33.44:8086/write?db=mydb&rp=myretentionpolicy` (`db` is required and `rp` is optional: it will use the DEFAULT retention policy if not specified).

If the InfluxDB server requires basic authentication, include the username and password in the configured URL. For example: `-Djavamelody.influxdb-url=http://myusername:mypassword@11.22.33.44:8086/write?db=mydb`.

## Sending metrics to AWS CloudWatch ##

Metrics are displayed in the charts of the monitoring reports, based on RRD files. As an extra like for [Graphite](UserGuideAdvanced#sending-metrics-to-graphite), _since 1.68_, you can also publish the same metrics to [AWS CloudWatch](https://aws.amazon.com/cloudwatch/), if you have AWS EC2 server instance(s) with [detailed monitoring](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-cloudwatch-new.html) in AWS CloudWatch. Metrics will be sent once per minute (default value of the resolution-seconds parameter) and CloudWatch will allow [custom visualizations and mail or auto-scaling alarms](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html). The names of metrics in CloudWatch are like `javamelody.metricName`. Metrics also include `application` and `hostname` as dimensions, so you will be able to filter metrics based on those dimensions, for example for one application deployed to several hosts. Note that there is a [pricing](https://aws.amazon.com/cloudwatch/pricing/) for CloudWatch metrics (it is supposed that about 25 custom metrics should mean about $10 per month per EC2 instance).

  * To enable sending the metrics, add a parameter `cloudwatch-namespace` with the CloudWatch namespace, in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters). For example in system properties: `-Djavamelody.cloudwatch-namespace=MyCompany/MyAppDomain` (the namespaces starting with `AWS/` are reserved for AWS products).
  * AWS CloudWatch dependencies should be included in the webapp (already done in the [optional collect server](UserGuideAdvanced#optional-centralization-server-setup). For example with Maven in your pom.xml file:
```xml
	<dependency>
		<groupId>com.amazonaws</groupId>
		<artifactId>aws-java-sdk-cloudwatch</artifactId>
		<version>1.11.136</version>
	</dependency>
```
Or if Jenkins, download this [aws-cloudwatch-library plugin](https://github.com/javamelody/aws-cloudwatch-library/releases/download/1.11.136/aws-cloudwatch-library.hpi) and install it with the Advanced tab of the Plugin manager in Jenkins to add the AWS CloudWatch dependencies.

Or if JIRA/Confluence/Bamboo/Bitbucket/Liferay/Sonar/Alfresco, download this [aws-cloudwatch-library.hpi](https://github.com/javamelody/aws-cloudwatch-library/releases/download/1.11.136/aws-cloudwatch-library.hpi) file then open it using a zip manager and copy the WEB-INF/lib/*.jar files to the webapp's WEB-INF/lib directory, excluding jar files which are already present in the webapp (for example, the atlassian-jira/WEB-INF/lib directory already contains more recent versions of httpcore and of joda-time jar files).

  * AWS credentials must be provided by either:
    * Environment Variables - AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY (RECOMMENDED since they are recognized by all the AWS SDKs and CLI except for .NET), or AWS_ACCESS_KEY and AWS_SECRET_KEY (only recognized by Java SDK) 
    * Java System Properties - aws.accessKeyId and aws.secretKey
    * Credential profiles file at the default location (~/.aws/credentials) shared by all AWS SDKs and the AWS CLI
    * Credentials delivered through the Amazon EC2 container service if AWS_CONTAINER_CREDENTIALS_RELATIVE_URI environment variable is set and security manager has permission to access the variable,
    * Instance profile credentials delivered through the Amazon EC2 metadata service
  * AWS region must be provided by either:
    * Environment Variables - AWS_REGION
    * Java System Properties - aws.region
    * Config file at the default location (~/.aws/config)
    * Region delivered through the Amazon EC2 container service
    * Region delivered through the Amazon EC2 metadata service

## Sending metrics to Datadog ##

Metrics are displayed in the charts of the monitoring reports, based on RRD files. As an extra like for [Graphite](UserGuideAdvanced#sending-metrics-to-graphite), _since 1.71_, you can also publish the same metrics to [Datadog](https://www.datadoghq.com/). Metrics will be sent once per minute (default value of the resolution-seconds parameter) and Datadog dashboards will allow custom visualizations. The names of metrics in Datadog are like `javamelody.metricName`. Metrics also include `host` and `application` as tags.

To enable sending the metrics, add a parameter `datadog-api-key` with your api key in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters). For example in system properties: `-Djavamelody.datadog-api-key=9775a026f1ca7d1c6c5af9d94d9595a4`.

## Sending metrics to StatsD ##

Metrics are displayed in the charts of the monitoring reports, based on RRD files. As an extra like for [Graphite](UserGuideAdvanced#sending-metrics-to-graphite), _since 1.70_, you can also publish the same metrics to [StatsD](https://github.com/etsy/statsd), if you have a StatsD daemon installed. Metrics will be sent once per minute (default value of the resolution-seconds parameter). The names of metrics are like `javamelody.appContext.hostName.metricName`, so you will be able to filter metrics, for example for one application deployed to several hosts.

To enable sending the metrics, add a parameter `statsd-address` with hostname:port of the StatsD daemon, in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters). For example in system properties: `-Djavamelody.statsd-address=11.22.33.44:8125`.

## Exposing metrics to Prometheus ##

As an extra, _since 1.70_, you can export metrics in a format that can be scraped by [Prometheus](https://prometheus.io/). Prometheus differs from the other collector integrations in that Prometheus is designed to scrape an available URL rather than receive metrics. The metrics that are exposed by this report are real-time values of the JavaMelody counters, allowing the metrics resolution to be controlled by the Prometheus `scrape_interval` settings. The metrics then can be visualized via the Prometheus web interface or in [Grafana](http://grafana.org/) dashboards.

To access the Prometheus formatted metrics, simply request `/monitoring?format=prometheus`.

### Example scrape_config ###

Here is an example of Prometheus configuration to scrape metrics.
See https://prometheus.io/docs/operating/configuration/ for more information.

```yml
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'my_app'

    scheme: http
    metrics_path: '/monitoring'

    params:
      format: ['prometheus']

    # basic_auth if the parameter authorized-users is used
    # basic_auth:
    #   username: my_username
    #   password: my_plain_text_password_here

    scrape_interval: 15s

    static_configs:
      - targets: ['myapp:8080']
        labels:
          env: 'unit'
```

Screenshot of Prometheus:
<a href='resources/images/prometheus.png'><img src='resources/images/prometheus.png' alt='Prometheus' width='80%' />
</a>


### "Last Value" metrics ###

The other collector integrations export the "lastValue" (the values that make up the "graphs" in the standard JavaMelody report). These values are aggregated internally on a `resolution-seconds` (default 60) window. Prometheus generally prefers to ingest raw counters and real-time gauges when possible. Because these "lastValue" metrics may be difficult to interpret correctly in Prometheus, and also many are redundant, they are disabled by default. _Since 1.73_, to enable the "Last Value" metrics, request `/monitoring?format=prometheus&includeLastValue=true`. That is, change your scrape_config to:

```yml
    params:
      format: ['prometheus']
      includeLastValue: ['true']
```

~~To enable, set the property `prometheus-include-last-value` to true in web.xml, in context or system properties the like other [parameters](UserGuide#6-optional-parameters). For example, in system properties set `-Djavamelody.prometheus-include-last-value=true`.~~

## JSP tags for Prometheus ##

_Since 1.80_, If you want other metrics for Prometheus than the standard ones as said above, you can write and add a JSP (Java Server Page) in your webapp for that.
And in your JSP, you can use JSP tags provided by JavaMelody to make writing it easier.
The JSP tags provided allow to export metrics from:
* MBeans like in JMX
* Custom java code
* Some HTTP or other request in the statistics (counter metrics of hits count, errors count, durations sum for the specific request)
* Standard JavaMelody metrics

For example, the following JSP exports a counter of the cpu time of the JVM from MBeans, a gauge of the used memory in the JVM from custom java code calling the Runtime class, counter metrics of the statistics for the "/ GET" http request. It also exports the standard JavaMelody metrics, that is the same metrics than from `.../monitoring?format=prometheus`.

```jsp
<%@ taglib uri="javamelody-prometheus" prefix="prometheus" %>
<%@ page contentType="text/plain; version=0.0.4;charset=UTF-8" %>
<%@ page trimDirectiveWhitespaces="true" %>
<prometheus:mbean jmxValue="java.lang:type=OperatingSystem.ProcessCpuTime" 
   metricName="process_cpu_nanos_total" metricType="counter" />
<prometheus:custom metricName="memory_used_bytes" metricType="gauge">
	<%= Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory() %>
</prometheus:custom>
<prometheus:request requestId="http9b051a0212745888c373b46ee5f27d9d6d905d45" />
<prometheus:standard includeLastValue="false"/>
```

The JSP needs to start by the `taglib` line to have tags available and it needs to have the two `page` lines in order to export correct syntax.

The `mbean` tag needs a jmxValue, which is the same than in the '-' link at the left of the attributes in the JavaMelody MBeans page. (The jmxValue is a MBean objectname like `java.lang:type=OperatingSystem` and an attribute name like `ProcessCpuTime`). The `request` tag needs the requestId like `http9b051a0212745888c373b46ee5f27d9d6d905d45` of the http, sql or other request, which can be found in the url of the monitoring detail page of the request. The mbean, custom and request tags also accept an optional `metricHelp` attribute to give a description of the concerned metric to Prometheus.

The above JSP example will return for example:
```
# HELP process_cpu_nanos_total MBean java.lang:type=OperatingSystem.ProcessCpuTime
# TYPE process_cpu_nanos_total counter
process_cpu_nanos_total 39250000000
# TYPE memory_used_bytes gauge
memory_used_bytes 564440856
# TYPE http9b051a0212745888c373b46ee5f27d9d6d905d45_hits_count counter
http9b051a0212745888c373b46ee5f27d9d6d905d45_hits_count 123
# TYPE http9b051a0212745888c373b46ee5f27d9d6d905d45_errors_count counter
http9b051a0212745888c373b46ee5f27d9d6d905d45_errors_count 0
# TYPE http9b051a0212745888c373b46ee5f27d9d6d905d45_duration_millis counter
http9b051a0212745888c373b46ee5f27d9d6d905d45_duration_millis 62160
[javamelody standard metrics removed for brevity]
```

You can add your `prometheus-metrics.jsp` file of the JSP at the root of the war of the webapp (in src/main/webapp/ in Maven) and access the prometheus-metrics.jsp directly in your browser or in Prometheus with a [scrape config](#example-scrape_config) using metrics_path like `/prometheus-metrics.jsp`. Or if you want to have the same authentication for the prometheus-metrics.jsp than for the monitoring url, put the prometheus-metrics.jsp file in the WEB-INF directory of the webapp and declare it as a [custom report](#custom-reports). Then you will be able to access your jsp in your browser or in Prometheus with a metrics_path like `/monitoring?report=Prometheus+metrics`.

## Exposing data as JMX MBeans ##

When the javamelody parameter `jmx-expose-enabled` is set to true, then javamelody mbeans are available with aggregated statistics data about requests. The data given is the statistics since the first start of the server or since the last "Clear" action in the "All" period.

<a href='resources/images/javamelody-mbeans.png'><img src='resources/images/javamelody-mbeans.png' alt='mbeans' width='100%' /></a>

The javamelody mbeans can be read with the [MBeans screen](resources/images/javamelody-mbeans.png) in 'System actions' of the monitoring report (http://localhost:8080/yourwebapp/monitoring?part=mbeans) or using JMX with the JConsole of the JDK. A mbean value can also be read as text using http, for example: 

```
http://localhost:8080/yourwebapp/monitoring?jmxValue=net.bull.javamelody:type=CounterRequest,context=yourwebapp,name=http.CounterRequestAggregation
```

You can also get other data, such as last values in the charts, using the [External API](ExternalAPI). For example: `http://localhost:8080/yourwebapp/monitoring?part=lastValue&graph=usedMemory`

## Upload heap dumps to AWS S3 ##

  * To enable the upload of heap dump files to [AWS S3](https://aws.amazon.com/s3/), add a parameter `heap-dump-s3-bucketname` with the S3 bucket name, in web.xml, in context or in system properties like the other [parameters](UserGuide#6-optional-parameters). For example in system properties: `-Djavamelody.heap-dump-s3-bucketname=mybucket`.
  * AWS S3 dependencies should be included in the webapp (already done in the [optional collect server](UserGuideAdvanced#optional-centralization-server-setup). For example with Maven in your pom.xml file:
```xml
	<dependency>
		<groupId>com.amazonaws</groupId>
		<artifactId>aws-java-sdk-s3</artifactId>
		<version>1.11.136</version>
	</dependency>
```
Or if Jenkins, download this [aws-s3-library plugin](https://github.com/javamelody/aws-s3-library/releases/download/1.11.136/aws-s3-library.hpi) and install it with the Advanced tab of the Plugin manager in Jenkins to add the AWS S3 dependencies.

Or if JIRA/Confluence/Bamboo/Bitbucket/Liferay/Sonar/Alfresco, download this [aws-s3-library.hpi](https://github.com/javamelody/aws-s3-library/releases/download/1.11.136/aws-s3-library.hpi) file then open it using a zip manager and copy the WEB-INF/lib/*.jar files to the webapp's WEB-INF/lib directory, excluding jar files which are already present in the webapp (for example, the atlassian-jira/WEB-INF/lib directory already contains more recent versions of httpcore and of joda-time jar files).

  * AWS credentials must be provided by either:
    * Environment Variables - AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY (RECOMMENDED since they are recognized by all the AWS SDKs and CLI except for .NET), or AWS_ACCESS_KEY and AWS_SECRET_KEY (only recognized by Java SDK) 
    * Java System Properties - aws.accessKeyId and aws.secretKey
    * Credential profiles file at the default location (~/.aws/credentials) shared by all AWS SDKs and the AWS CLI
    * Credentials delivered through the Amazon EC2 container service if AWS_CONTAINER_CREDENTIALS_RELATIVE_URI environment variable is set and security manager has permission to access the variable,
    * Instance profile credentials delivered through the Amazon EC2 metadata service
  * AWS region must be provided by either:
    * Environment Variables - AWS_REGION
    * Java System Properties - aws.region
    * Config file at the default location (~/.aws/config)
    * Region delivered through the Amazon EC2 container service
    * Region delivered through the Amazon EC2 metadata service

## Clearing all statistics and all graphs ##

The storage files of statistics and of graphs are stored in the temporary directory of the server, unless if you have defined the "storage-directory" parameter. And there is a sub directory for each application.

For example, with tomcat it is the directory `<TOMCAT_HOME>/temp/javamelody/`.
With some other servers on linux, it is the directory `/tmp/javamelody/`.
And for the Jenkins plugin, it is the directory `<JENKINS_HOME>/javamelody/`.

To clear all statistics and all graphs:

  * Stop the server
  * Delete the storage directory : javamelody in the temporary directory of the server
  * Restart the server. You can then open the report of the monitoring which is now empty.

But if you want to clear only the statistics, delete the `*.gz` files in the subdirectories of the storage directory.
And if you want to clear only the graphs, delete the `*.rrd` files in the subdirectories of the storage directory.

## Report written before last shutdown ##

Sometimes a server is stopped in emergency or when there is a problem for example with the used memory.
And perhaps, you did not thought of saving the JavaMelody report to have precise figures about the state of the server at this moment.

But don't worry, when the application is undeployed, JavaMelody writes a file called `last_shutdown.html` in the same storage directory as explained in the previous chapter. It is the JavaMelody report in html format, and it contains the statistics for the current day and the system information (such as the used memory) for the current time just before the application is undeployed, but it does not contain charts.

## Format of RRD files ##

Values of charts are stored in RRD (Round Robin Database) format.
Many tools exist for this format like [RRDtool](http://oss.oetiker.ch/rrdtool/),
close relative of [MRTG](http://oss.oetiker.ch/mrtg/), or [JRobin](http://www.jrobin.org/) in Java.

There is a JRobin console, with [RRDTool](https://oss.oetiker.ch/rrdtool/doc/index.en.html) 1.0.x like syntax to view RRD file content. Using the [jrobin-1.5.9.jar](https://repo1.maven.org/maven2/org/jrobin/jrobin/1.5.9/jrobin-1.5.9.jar) file and Java 8 (not Java 9) and the command `java -jar jrobin-1.5.9.jar`, some JRobin console commands are then for example:
```
last usedMemory.rrd
info usedMemory.rrd
fetch usedMemory.rrd AVERAGE
dump usedMemory.rrd
etc
```
or in your own java program:
```java
double lastValue = new org.jrobin.core.RrdDb(new File("usedMemory.rrd")).getLastDatasourceValue("usedMemory");
```

There is also a UI tool to inspect the RRD file content. For example:

`java -cp jrobin-1.5.9.jar org.jrobin.inspector.RrdInspector usedMemory.rrd`

Note that JRobin format is a bit different than RRDtool format and there is a [converter](https://wiki.opennms.org/wiki/Converting_JRobin_to_RRDtool_file_format#Get_the_convert_tool) with [sources](https://github.com/OpenNMS/opennms.git), if you need to use the RRDtool file format.

## Summary of parameters ##

See [Parameters](Parameters).

## Compilation and development ##

See [DevGuide](DevGuide)
