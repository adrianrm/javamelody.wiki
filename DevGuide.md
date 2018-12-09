# Nightly build, compilation and development of JavaMelody #

### Download nightly build ###

You can download the [nightly build](https://javamelody.ci.cloudbees.com/job/javamelody/) (snapshot from master), from [CloudBees](http://www.cloudbees.com/) Jenkins CI. <a href='http://www.cloudbees.com/'><img src='resources/images/Button-Built-on-CB-1.png' alt='Built on CloudBees' width='20%' /></a>

[![Build Status](https://javamelody.ci.cloudbees.com/buildStatus/icon?job=javamelody)](https://javamelody.ci.cloudbees.com/job/javamelody/)

### Browsing the sources and javadoc ###

You can [browse](..) the development sources from GitHub or you can [download](../releases) the source code zip file of a release which includes the sources of that release.

You can also browse the latest [javadoc](https://javamelody.ci.cloudbees.com/job/javamelody/site/apidocs/index.html), [sources](https://javamelody.ci.cloudbees.com/job/javamelody/site/xref/index.html) and other [reports](https://javamelody.ci.cloudbees.com/job/javamelody/) from the [CloudBees](http://www.cloudbees.com/) Jenkins CI (snapshot from trunk).

You can also browse the sources at [grepcode](http://grepcode.com/file/repo1.maven.org/maven2/net.bull.javamelody/javamelody-core/1.56.0/net/bull/javamelody/MonitoringFilter.java) with point and click, except that grepcode does not display the latest version in general.

### Building from sources ###

The "Source code" zip file available in "[Releases](../releases)" contains the java sources with an [ant](http://ant.apache.org) script javamelody-core/build.xml and a javamelody-core/pom.xml file for [maven](http://maven.apache.org).
If you want to rebuild the development version and not a particular release, clone from
https://github.com/javamelody/javamelody/

After decompressing the zip file or after the checkout, in the javamelody-core directory, you can use the "all" target of the ant script (without maven) to recompile from sources
and to rebuild the javamelody.jar and javamelody.war files which are those available in "Releases".
You must define the environment variable JAVA\_HOME with the path of a JDK 1.7 to compile the sources.

For example:

```
<path_to_ant>/bin/ant -f <path_to_javamelody>/build.xml all
```

You can also use the maven goals "clean site" to build a maven site with documentations and reports on analysis of sources
or on unit tests (checkstyle, findbugs, pmd, cpd, junit, cobertura). You will need Maven 3.0.4 or later for that.


### Development ###

The development is done with [Eclipse](http://www.eclipse.org) in its latest version and with the jdk 1.7 at least for compilation.

The manager of sources is GitHub at https://github.com/javamelody/javamelody/

The charset of files is UTF-8. The style guide is the [google's style guide](https://google.github.io/styleguide/javaguide.html) except for tab indentation. The Eclipse configuration is supplied in sources with the configuration of code formater, clean-up, warnings and of checkstyle, pmd, findbugs plugins.
The infinitest eclipse plugin is also recommended.

The official languages of the project are french for javadoc but english for technical terms.
(This provides a clean separation between functional and technical vocabulary, given that you speak French obviously).

The diagrams in the OpenOffice [map](resources/Map.odp) or the other [one](resources/MethodCallsMap.odp) may help to understand.

### Tests ###

The JUnit tests can be launched with the "test" target of the ant script, or with maven or in [ContinuousIntegration](ContinuousIntegration).

The manual tests are written in the OpenOffice [Test plan](resources/Test%20plan.ods).

### Plugins ###

* [JIRA/Confluence/Bamboo plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody) : The sources for the JIRA/Confluence/Bamboo plugin are at https://github.com/javamelody/jira-confluence-javamelody.
* [Jenkins plugin](http://wiki.jenkins-ci.org/display/JENKINS/Monitoring) : The manager of sources for the Jenkins Monitoring plugin is git at https://github.com/jenkinsci/monitoring-plugin. Use maven commands "mvn hpi:run" or "mvn package" like for all [Jenkins plugins](http://wiki.jenkins-ci.org/display/JENKINS/Plugin+tutorial).
* [Grails plugin](http://www.grails.org/plugin/grails-melody) : The manager of sources for the JavaMelody Grails plugin is git at https://github.com/javamelody/grails-melody-plugin (previously Subversion at http://svn.codehaus.org/grails-plugins/grails-grails-melody/trunk/)
* [Liferay plugin](UserGuide#liferay-plugin) : The manager of sources for the JavaMelody plugin for Liferay is git at https://github.com/javamelody/liferay-javamelody
* [Alfresco plugin](UserGuide#alfresco-plugin) : The manager of sources for the JavaMelody plugin for Alfresco is git at https://github.com/javamelody/alfresco-javamelody
* [Sonar plugin](UserGuide#sonar-plugin) : The manager of sources for the JavaMelody plugin for Sonar is git at https://github.com/javamelody/sonar-javamelody
* [Grails plugin](http://www.grails.org/plugin/grails-melody) : The manager of sources for the JavaMelody Grails plugin is git at https://github.com/javamelody/grails-melody-plugin

### Other plugins ###
 * [Gerrit server plugin](https://gerrit.googlesource.com/plugins/javamelody/) : There is also a Gerrit server plugin by David Ostrovsky. The manager of sources is Git at https://gerrit.googlesource.com/plugins/javamelody/+/master
 * [Nagios plugin](https://github.com/sbower/nagios_javamelody_plugin) : There is also a Nagios plugin by Shawn Bower based on a command reading the last values in the RRD files (it starts a JVM for each value, which may not scale a lot). The manager of sources is Git at https://github.com/sbower/nagios_javamelody_plugin
 * [Newer Nagios plugin](https://github.com/tetanushamster/check_javamelody_health) : Another newer Nagios plugin by Armon Dressler based on http requests returning monitoring data as JSON.

### Release process ###

This is an internal reminder of the steps of the release process.

  * Edit Maven password
  * **javamelody-core** (https://github.com/javamelody/javamelody/tree/master/javamelody-core)
    * revert files if needed
    * mvn release:prepare release:perform
    * tag is created [here](../releases)
  * ~~call **ant** target "zip" of build.xml to package files~~
  * ~~Edit version in README.md at https://github.com/javamelody/javamelody/blob/master/README.md~~
  * **package collector server**: put release version in javamelody-collector-server/pom.xml and clean install
  * **package spring boot starter**: put release version in javamelody-spring-boot-starter/pom.xml and clean install
  * **package alfresco add-on**: put release version in alfresco-javamelody/pom.xml and clean install
  * **draft a new release** with the [tag](../releases) and **upload** jar, war, ~~zip and jira-javamelody.jar~~ files
  * **update [Release notes](ReleaseNotes)** with version
  * **increment versions in other pom.xml files**: parent, javamelody-collector-server, javamelody-test-webapp, javamelody-swing, javamelody-for-standalone, javamelody-spring-boot-starter, javamelody-for-spring-boot, javamelody-offline-viewer
  * **publish artefacts in Maven central**
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-core-version.pom -Dfile=javamelody-core-version.jar
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-core-version.pom -Dfile=javamelody-core-version-sources.jar -Dclassifier=sources
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-core-version.pom -Dfile=javamelody-core-version-javadoc.jar -Dclassifier=javadoc
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-collector-server-version.pom -Dfile=javamelody-collector-server-version.war
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-spring-boot-starter-version.pom -Dfile=javamelody-spring-boot-starter-version.jar
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-spring-boot-starter-version.pom -Dfile=javamelody-spring-boot-starter-version-sources.jar -Dclassifier=sources
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=javamelody-spring-boot-starter-version.pom -Dfile=javamelody-spring-boot-starter-version-javadoc.jar -Dclassifier=javadoc
    * mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=alfresco-javamelody-addon-version.pom -Dfile=alfresco-javamelody-addon-version.amp
    * https://oss.sonatype.org/ : log in, close and release
  * **jenkins plugin** (https://github.com/jenkinsci/monitoring-plugin)
    * increment javamelody-core version in pom.xml
    * ~~mvn versions:set -DnewVersion=1.xx.0 -DgenerateBackupPoms=false~~
    * ~~mvn clean deploy~~
    * ~~mvn versions:set -DnewVersion=1.xy.0-SNAPSHOT -DgenerateBackupPoms=false~~
    * ~~mvn org.apache.maven.plugins:maven-release-plugin:2.5:prepare~~
    * ~~mvn org.apache.maven.plugins:maven-release-plugin:2.5:perform~~
    * mvn release:prepare release:perform
    * edit release notes for version: https://wiki.jenkins-ci.org/display/JENKINS/Monitoring
  * **jira / confluence / bamboo plugin**
    * increment javamelody-core version and project's version in https://github.com/javamelody/jira-confluence-javamelody/blob/master/pom.xml
    * mvn clean package to package the jar file in the target directory
    * create [release](https://github.com/javamelody/jira-confluence-javamelody/releases) and attach the jar file
    * login https://plugins.atlassian.com/plugins/net.bull.javamelody
    * add version
  * **sonar plugin**
    * increment javamelody-core version and project's version in https://github.com/javamelody/sonar-javamelody/blob/master/pom.xml
    * mvn clean package to package the jar file in the target directory
    * create [release](https://github.com/javamelody/sonar-javamelody/releases) and attach the jar file
  * **liferay plugin**
    * increment javamelody-core version and project's version in https://github.com/javamelody/liferay-javamelody/blob/master/pom.xml
    * mvn clean package to package the jar file in the target directory
    * create [release](https://github.com/javamelody/liferay-javamelody/releases) and attach the jar file
    * Login and [Add new version](https://web.liferay.com/web/evernat/developer-apps) to the [Liferay Marketplace](https://web.liferay.com/marketplace/-/mp/application/86496285)
  * **alfresco plugin**
    * increment javamelody-core version and project's version in https://github.com/javamelody/alfresco-javamelody/blob/master/pom.xml
    * mvn clean package to package the amp file in the target directory
    * create [release](https://github.com/javamelody/alfresco-javamelody/releases) and attach the amp file
  * **wait artefacts** to be available in Maven central http://search.maven.org/#search|ga|1|javamelody
  * increment maven version in [UserGuide#Dependencies](UserGuide#dependencies) and in [SpringBootStarter](SpringBootStarter)
  * **grails plugin** (https://github.com/javamelody/grails-melody-plugin, [grails documentation](http://grails-plugins.github.io/grails-release/docs/manual/guide/plugins.html))
    * increment javamelody-core and plugin versions in build.gradle
    * edit user / password in .grails\settings.groovy
    * grails clean && grails compile && grails publish-plugin
    * (See plugin in http://grails.org/plugin/grails-melody ~~http://www.grails.org/plugins.html#plugin/grails-melody-plugin~~)
  * **publish** [drafted release](../releases)
  * update latest version in [javamelody.org](http://javamelody.org)
  * **twitter announce** https://twitter.com/#!/java_melody
  * **users' group announce** https://groups.google.com/forum/?fromgroups#!forum/javamelody ([example](https://groups.google.com/forum/?fromgroups#!topic/javamelody/w-8Xhi7G5x8))
