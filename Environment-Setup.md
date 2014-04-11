This page can be referenced for local environment configuration steps that may be needed to get Geodashboard running correctly.
<br><br><br><br>

#### Setting up a local security certificate for running https requests through geoserver-manager/Geoserver REST API from Sandbox.java

This is a step that is needed to make HTTPS requests from a Sandbox to the Geoserver REST API through geoserver-manager.  This is a fix for local systems only.  Server deployment will require further testing.

1. Export an existing certificate from the git project:
`keytool -export -alias tomcat -file GIT_HOME/geodashboard/geodashboard-web/src/test/resources/tomcat.crt -keystore GIT_HOME/geodashboard/geodashboard-web/src/test/resources/keystore.ks -storepass 2v8hVW2rPFncN6m`

2. Copy the exported certificate to your local Java Home:
`keytool -importcert -alias tomcat -file GIT_HOME/geodashboard/geodashboard-web/src/test/resources/tomcat.crt -keystore JAVA_HOME/jre/lib/security/cacerts`

3. Enter the keystore password (default is "changeit").

_**NOTE:** Change GIT_HOME and JAVA_HOME in the terminal commands above to your match your system._