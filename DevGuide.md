# Compilation and development of JavaMelody #

### Browsing the sources and javadoc ###

You can [browse](..) the development sources from GitHub or you can [download](../releases) the source code zip file of a release which includes the sources of that release.

You can also [browse the javadoc](https://javadoc.io/doc/net.bull.javamelody/javamelody-core/).

### Building from sources ###

The "Source code" zip file available in "[Releases](../releases)" contains the java sources with a javamelody-core/pom.xml file for [maven](http://maven.apache.org).
If you want to rebuild the development version and not a particular release, clone from
https://github.com/javamelody/javamelody/

After decompressing the zip file or after the checkout, in the javamelody-core directory, you can use the "mvn clean install -DskipTests" command using [maven](http://maven.apache.org)
to rebuild the javamelody-core.jar and javamelody-collector-server.war files which are those available in "Releases".
You must define the environment variable JAVA\_HOME with the path of a JDK 1.8 to compile the sources.

### Development ###

The development is done with [Eclipse](http://www.eclipse.org) in its latest version and with the jdk 1.8 for compilation.

The manager of sources is GitHub at https://github.com/javamelody/javamelody/

The charset of files is UTF-8. The style guide is the [google's style guide](https://google.github.io/styleguide/javaguide.html) except for tab indentation. The Eclipse configuration is supplied in sources with the configuration of code formater, clean-up, warnings and of checkstyle, pmd, findbugs plugins.
The infinitest eclipse plugin is also recommended.

The official languages of the project are french for javadoc but english for technical terms.
(This provides a clean separation between functional and technical vocabulary, given that you speak French obviously).

The diagrams in the OpenOffice [map](resources/Map.odp) or the other [one](resources/MethodCallsMap.odp) may help to understand.

### Tests ###

The JUnit tests can be launched with the "test" target of the ant script, or with maven.

The manual tests are written in the OpenOffice [Test plan](resources/Test%20plan.ods).

### Plugins ###

* [JIRA/Confluence/Bamboo/Bitbucket plugin](https://plugins.atlassian.com/plugins/net.bull.javamelody) : The sources for the JIRA/Confluence/Bamboo/Bitbucket plugin are at https://github.com/javamelody/jira-confluence-javamelody.
* [Jenkins plugin](https://plugins.jenkins.io/monitoring) : The manager of sources for the Jenkins Monitoring plugin is git at https://github.com/jenkinsci/monitoring-plugin. Use maven commands "mvn hpi:run" or "mvn package" like for all [Jenkins plugins](http://wiki.jenkins-ci.org/display/JENKINS/Plugin+tutorial).
* [Grails plugin](http://www.grails.org/plugin/grails-melody) : The manager of sources for the JavaMelody Grails plugin is git at https://github.com/javamelody/grails-melody-plugin (previously Subversion at http://svn.codehaus.org/grails-plugins/grails-grails-melody/trunk/)
* [Liferay plugin](UserGuide#liferay-plugin) : The manager of sources for the JavaMelody plugin for Liferay is git at https://github.com/javamelody/liferay-javamelody
* [Alfresco plugin](UserGuide#alfresco-plugin) : The manager of sources for the JavaMelody plugin for Alfresco is git at https://github.com/javamelody/alfresco-javamelody
* [Sonar plugin](UserGuide#sonar-plugin) : The manager of sources for the JavaMelody plugin for Sonar is git at https://github.com/javamelody/sonar-javamelody

### Other plugins ###
 * [Gerrit server plugin](https://gerrit.googlesource.com/plugins/javamelody/) : There is also a Gerrit server plugin by David Ostrovsky. The manager of sources is Git at https://gerrit.googlesource.com/plugins/javamelody/+/master
 * [Nagios plugin](https://github.com/sbower/nagios_javamelody_plugin) : There is also a Nagios plugin by Shawn Bower based on a command reading the last values in the RRD files (it starts a JVM for each value, which may not scale a lot). The manager of sources is Git at https://github.com/sbower/nagios_javamelody_plugin
 * [Newer Nagios plugin](https://github.com/tetanushamster/check_javamelody_health) : Another newer Nagios plugin by Armon Dressler based on http requests returning monitoring data as JSON.

### Release process ###

This is an internal reminder of the steps of the release process.

  * Edit Maven password
  * 
  * run release script: https://github.com/javamelody/javamelody/blob/master/javamelody-release.cmd after `set releaseVersion=x.y.z` and `set developmentVersion=x.y.z-SNAPSHOT`
  * **Maven central**
    * https://oss.sonatype.org/ : log in, close and release to publish artefacts in Maven central
  * **update [Release notes](ReleaseNotes)** with version
  * **jenkins plugin** (https://plugins.jenkins.io/monitoring)
    * edit release notes for version: https://github.com/jenkinsci/monitoring-plugin
  * **jira / confluence / bamboo / bitbucket plugin**
    * login https://plugins.atlassian.com/plugins/net.bull.javamelody
    * add version from [releases](https://github.com/javamelody/jira-confluence-javamelody/releases)
  * **liferay plugin**
    * Login and [Add new version](https://web.liferay.com/web/evernat/developer-apps) from [releases](https://github.com/javamelody/liferay-javamelody/releases) to the [Liferay Marketplace](https://web.liferay.com/marketplace/-/mp/application/86496285)
  * **wait artefacts** to be available in Maven central http://search.maven.org/#search|ga|1|javamelody
  * increment maven version in [UserGuide#Dependencies](UserGuide#dependencies) and in [SpringBootStarter](SpringBootStarter)
  * **grails plugin** (https://github.com/javamelody/grails-melody-plugin, [grails documentation](http://grails-plugins.github.io/grails-release/docs/manual/guide/plugins.html))
    * increment javamelody-core and plugin versions in build.gradle
    * edit user / password in .grails\settings.groovy
    * grails clean && grails compile && grails publish-plugin
    * (See plugin in http://grails.org/plugin/grails-melody ~~http://www.grails.org/plugins.html#plugin/grails-melody-plugin~~)
  * update latest version in [javamelody.org](http://javamelody.org)
  * **twitter announce** https://twitter.com/#!/java_melody
  * **users' group announce** https://groups.google.com/forum/?fromgroups#!forum/javamelody ([example](https://groups.google.com/forum/?fromgroups#!topic/javamelody/w-8Xhi7G5x8))
