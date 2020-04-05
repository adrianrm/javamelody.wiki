Most features of JavaMelody are enabled based on automatic detection and some features need configurations documented in the [user's guide](UserGuide).

For features needing JavaMelody parameters, here is a summary.

| Parameter | Description | Default value in classic app | |
|:-----------|:----------|:----------|:----------|
| url-exclude-pattern | Regexp to exclude some urls such as /static/.* | | [doc](UserGuide#5-supplements-in-webxml) |
| http-transform-pattern | Regexp to transform descriptions of http requests and to delete dynamic parts (identifiers of objects for example), in order to aggregate the statistics | | [doc](UserGuide#6-optional-parameters) |
| sql-transform-pattern | Regexp to transform descriptions of sql requests (not binded identifiers for a "in" clause for example) | | [doc](UserGuide#6-optional-parameters) |
| log | Enables log of http requests at the INFO level | false | [doc](UserGuide#6-optional-parameters) |
| storage-directory | Absolute or relative path of the storage directory | javamelody | [doc](UserGuide#6-optional-parameters) |
| resolution-seconds | Resolution of the charts in seconds | 60 | [doc](UserGuide#6-optional-parameters) |
| warning-threshold-millis | Threshold in ms for unusual (orange) times in the statistics | global mean + 1 x standard deviation | [doc](UserGuide#6-optional-parameters) |
| severe-threshold-millis  | Threshold in ms for severe (red) times in the statistics | global mean + 2 x standard deviation | [doc](UserGuide#6-optional-parameters) |
| displayed-counters | List of not hidden statistics | http,sql,error,log or dynamic based on detection | [doc](UserGuide#6-optional-parameters) |
| monitoring-path | URL path to open the monitoring report | /monitoring | [doc](UserGuide#6-optional-parameters) |
| maven-repositories | List of Maven repositories to search java sources, for example https://user:pwd@repo.com,... | ~/.m2/repository, https://repo1.maven.org/maven2/ | [doc](UserGuide#6-optional-parameters) |
| system-actions-enabled | Enables or disables the system actions: GC, heap dump, http sessions, database ... | true | [doc](UserGuide#6-optional-parameters) |
| gzip-compression-disabled | Disables the compression of the reports | false | [doc](UserGuide#6-optional-parameters) |
| disabled | Disables the monitoring| false | [doc](UserGuide#6-optional-parameters) |
| datasources | List of JNDI names of jdbc datasources | automatic for JNDI names starting with `jdbc/` | [doc](UserGuide#7-jdbc) |
| quartz-default-listener-disabled | For Spring scheduling | false | [doc](UserGuide#13-batch-jobs-if-quartz) |
| admin-mails | List of mails to send periodic reports | | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| mail-session | JNDI name of the mail session | | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| mail-periods | List of periods to send periods reports | week | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| allowed-addr-pattern | Regexp of ip addresses allowed to access the reports | | [doc](UserGuide#16-security) |
| authorized-users | List of username:password allowed to access the reports | | [doc](UserGuide#16-security) |
| rum-enabled | Enables [Real User Monitoring](https://en.wikipedia.org/wiki/Real_user_monitoring) to monitor times from the end user perspective in the browser. | false | [doc](UserGuide#18-real-user-monitoring) |
| -Djava.awt.headless=true | System property needed when having a "window server" error (on Mac OS X) | | [doc](UserGide#3-first-results) |

### Advanced JavaMelody parameters

| Parameter | Description | Default value | |
|:-----------|:----------|:----------|:----------|
| jsp-transform-pattern | Regexp to transform descriptions of jsp pages | | [doc](UserGuide#6-optional-parameters) |
| ejb-transform-pattern | Idem for ejb3 methods | | [doc](UserGuide#6-optional-parameters) |
| spring-transform-pattern | Idem for spring methods | | [doc](UserGuide#6-optional-parameters) |
| guice-transform-pattern | Idem for guice methods | | [doc](UserGuide#6-optional-parameters) |
| services-transform-pattern | Idem for java services methods | | [doc](UserGuide#6-optional-parameters) |
| error-transform-pattern | Idem http system error | | [doc](UserGuide#6-optional-parameters) |
| log-transform-pattern | Idem for system error logs | | [doc](UserGuide#6-optional-parameters) |
| job-transform-pattern | Idem for jobs | | [doc](UserGuide#6-optional-parameters) |
| jsf-transform-pattern | Idem for jsf actions | | [doc](UserGuide#6-optional-parameters) |
| struts-transform-pattern | Idem for struts actions | | [doc](UserGuide#6-optional-parameters) |
| sampling-seconds | Enables the hotspots sampling | | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| sampling-excluded-packages | Packages to exclude from sampling | see doc | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| sampling-included-packages | White list of package to include in sampling | | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| update-check-disabled | Disables the updated javamelody version check | false | [doc](UserGuideAdvanced#update-check) |
| custom-reports | Add links to custom reports in the floating menu | | [doc](UserGuideAdvanced#custom-reports) |
| graphite-address | _Since 1.68_, publish metrics to [Graphite](https://graphiteapp.org/) | | [doc](UserGuideAdvanced#sending-metrics-to-graphite) |
| cloudwatch-namespace | _Since 1.68_, publish metrics to [AWS CloudWatch](https://aws.amazon.com/cloudwatch/) | | [doc](UserGuideAdvanced#sending-metrics-to-aws-cloudwatch) |
| influxdb-url | _Since 1.69_, publish metrics to [InfluxDB](https://www.influxdata.com/time-series-platform/) | | [doc](UserGuideAdvanced#sending-metrics-to-influxdb) |
| datadog-api-key | _Since 1.69_, publish metrics to [Datadog](https://www.datadoghq.com/) | | [doc](UserGuideAdvanced#sending-metrics-to-datadog) |
| statsd-address | _Since 1.70_, publish metrics to [StatsD](https://github.com/etsy/statsd) | | [doc](UserGuideAdvanced#sending-metrics-to-statsd) |
| jmx-expose-enabled | Exposes javamelody mbeans with aggregated data statistics data | false | [doc](UserGuideAdvanced#exposing-data-as-jmx-mbeans) |
| heap-dump-s3-bucketname | _Since 1.77_, send heap dumps to [AWS S3](https://aws.amazon.com/s3/) | | [doc](UserGuideAdvanced#upload-heap-dumps-to-aws-s3) |
| plugin-authentication-disabled | In Jenkins, Liferay, JIRA, Confluence or Bamboo plugins, disables native authentication to allow http access from the collect server | false | [doc](UserGuideAdvanced#5-security-with-a-collect-server) |
| transport-format | In the collect server, `xml` value to have xml transport between app and collect server using xstream instead of java serialization | serialized | [doc](UserGuideAdvanced#2-deployment-of-the-webapp-of-monitoring) |

### Undocumented JavaMelody parameters

| Parameter | Description | Default value |
|:-----------|:----------|:----------|
| no-database | Disables the jdbc and sql monitoring and the database reports | false  |
| obsolete-graphs-days | Retention of obsolete graph files (rrd) in days | 90 | 
| obsolete-stats-days | Retention of stats files (ser.gz) in days | 365 |
| max-rrd-disk-usage-mb | Max disk space used by RRD files for graphs, at midnight, in MegaBytes | 20 |
| csrf-protection-enabled | Enables protection against [CSRF](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)) on actions such as run GC, invalidate sessions, kill thread by id ... <font size=-5>(Not enabled by default since an attacker would need to know about javamelody in an application and about its URLs and would need to force an administrator to access the monitoring and even in this case, the attacker certainly can't make the application unvailable and can't steal data or anything.)</font> | false |
| rewrap-datasources | In Tomcat or Jetty, use rewrap strategy instead of rebind of datasources in JNDI for jdbc monitoring | false |
| locale | Fix the locale of the reports for example to `en_US`, whatever the language in the browser | browser's language |
| dns-lookups-disabled | Disables dns lookups using InetAddress.getLocalHost() to prevent long hangs on startup/shutdown in some particular environments | false |
| connections-stack-traces-disabled | Disables collecting the stack-traces of jdbc connections openings, when having very high sql hits frequency | false |
| javamelody-swing-url | url of the javamelody desktop jar file | [this url](https://github.com/javamelody/javamelody/releases/download/javamelody-core-1.49.0/javamelody-swing-1.78.0.jar) |
| logger-class | Full name of a class implementing net.bull.javamelody.JavaMelodyLogger and to be used by javamelody logs | automatic based on loggers available |
| application-name | Explicit name of the application | automatic based on context path and hostname |
| application-version | Explicit version of the application | automatic based on Maven pom if exists |
| mail-subject-prefix | Subject prefix of [reports by mail](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) | Monitoring JavaMelody on {0} in English |
| x-frame-options | Value of the http header X-Frame-Options (DENY, SAMEORIGIN, ALLOW-FROM https://example.com/, ALLOWALL) | SAMEORIGIN |
