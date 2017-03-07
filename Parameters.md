Most features of JavaMelody are enabled based on automatic detection and some features need configurations documented in the [user's guide](UserGuide).

For features needing JavaMelody parameters, here is a summary.

| Parameter | Description | Default value in classic app ||
|:-----------|:----------|:----------|:----------|
| url-exclude-pattern | Regexp to exclude some urls such as /static/.* || [doc](UserGuide#5-supplements-in-webxml) |
| http-transform-pattern | Regexp to transform descriptions of http requests and to delete dynamic parts (identifiers of objects for example), in order to aggregate the statistics || [doc](UserGuide#6-optional-parameters) |
| sql-transform-pattern | Regexp to transform descriptions of sql requests (not binded identifiers for a "in" clause for example) || [doc](UserGuide#6-optional-parameters) |
| log | Log of http requests at the INFO level | false | [doc](UserGuide#6-optional-parameters) |
| storage-directory | Absolute or relative path of the storage directory | javamelody | [doc](UserGuide#6-optional-parameters) |
| resolution-seconds | Resolution of the charts in seconds | 60 | [doc](UserGuide#6-optional-parameters) |
| warning-threshold-millis | Threshold for unusual (orange) times in the statistics | global mean + 1 standard deviation | [doc](UserGuide#6-optional-parameters) |
| severe-threshold-millis  | Threshold for severe (red) times in the statistics | global mean + 2 x standard deviation | [doc](UserGuide#6-optional-parameters) |
| displayed-counters | List of not hidden statistics | http,sql,error,log or dynamic based on detection | [doc](UserGuide#6-optional-parameters) |
| monitoring-path | URL path to open the monitoring report | /monitoring | [doc](UserGuide#6-optional-parameters) |
| system-actions-enabled | Enables or disables the system actions: GC, heap dump, http sessions, database ... | true | [doc](UserGuide#6-optional-parameters) |
| gzip-compression-disabled | Disables the compression of the reports | false | [doc](UserGuide#6-optional-parameters) |
| disabled | Disables the monitoring| false | [doc](UserGuide#6-optional-parameters) |
| datasources | List of jndi names of jdbc datasources | | [doc](UserGuide#7-jdbc) |
| quartz-default-listener-disabled | For Spring scheduling | false | [doc](UserGuide#13-batch-jobs-if-quartz) |
| admin-mails | List of mails to send periodic reports | | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| mail-session | JNDI name of the mail session | | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| mail-periods | List of periods to send periods reports | week | [doc](UserGuide#14-weekly-daily-or-monthly-reports-by-mail) |
| allowed-addr-pattern | Regexp of ip addresses allowed to access the reports | | [doc](UserGuide#16-security) |
| authorized-users | List of username:password allowed to access the reports | | [doc](UserGuide#16-security) |
| -Djava.awt.headless=true | System property needed when having a "window server" error (on Mac OS X) | | [doc](UserGide#3-first-results) |

### Advanced JavaMelody parameters

| Parameter | Description | Default value in classic app ||
|:-----------|:----------|:----------|:----------|
| jsp-transform-pattern | Idem for jsp pages || [doc](UserGuide#6-optional-parameters) |
| ejb-transform-pattern | Idem for ejb3 methods || [doc](UserGuide#6-optional-parameters) |
| spring-transform-pattern | Idem for spring methods || [doc](UserGuide#6-optional-parameters) |
| guice-transform-pattern | Idem for guice methods || [doc](UserGuide#6-optional-parameters) |
| error-transform-pattern | Idem http system error || [doc](UserGuide#6-optional-parameters) |
| log-transform-pattern | Idem for system error logs || [doc](UserGuide#6-optional-parameters) |
| job-transform-pattern | Idem for jobs || [doc](UserGuide#6-optional-parameters) |
| jsf-transform-pattern | Idem for jsf actions || [doc](UserGuide#6-optional-parameters) |
| struts-transform-pattern | Idem for struts actions || [doc](UserGuide#6-optional-parameters) |
| transport-format | In the collect server, `xml` to have xml serialization using xstream instead of java serialization | serialized | [doc](UserGuideAdvanced#2-deployment-of-the-webapp-of-monitoring) |
| plugin-authentication-disabled | In Jenkins, JIRA, Confluence or Bamboo, disables native authentication to allow http access from the collect server | false | [doc](UserGuideAdvanced#5-security-with-a-collect-server) |
| sampling-seconds | Enables the hotspots sampling | | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| sampling-excluded-packages | Packages to exclude from sampling | java,sun,com.sun,javax,org.apache,org.hibernate,oracle,org.postgresql,org.eclipse | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| sampling-included-packages | White list of package to include in sampling | | [doc](UserGuideAdvanced#enable-hotspots-detection) |
| custom-reports | Add links to custom reports in the floating menu | | [doc](UserGuideAdvanced#custom-reports) |
| jmx-expose-enabled | Exposes javamelody mbeans with aggregated data statistics data | false | [doc](UserGuideAdvanced#exposing-data-as-jmx-mbeans) |

### Undocumented JavaMelody parameters

| Parameter | Description | Default value in classic app ||
|:-----------|:----------|:----------|:----------|
| no-database | Disables the jdbc and sql monitoring and the database reports | false | [doc](UserGuide#6-optional-parameters) |
| | | | |
| | | | |
