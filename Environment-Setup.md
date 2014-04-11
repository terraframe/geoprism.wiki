This page can be referenced for local environment configuration steps that may be needed to get Geodashboard running correctly.


##### Setting up a local security certificate for running https requests through geoserver-manager/Geoserver REST API from Sandbox.java

1. `keytool -export -alias tomcat -file GIT_HOME/geodashboard/geodashboard-web/src/test/resources/tomcat.crt -keystore GIT_HOME/geodashboard/geodashboard-web/src/test/resources/keystore.ks -storepass 2v8hVW2rPFncN6m`

2. `keytool -importcert -alias tomcat -file GIT_HOME/geodashboard/geodashboard-web/src/test/resources/tomcat.crt -keystore JAVA_HOME/jre/lib/security/cacerts`

3. Enter the keystore password (default is "changeit").

_**NOTE:** Change GIT_HOME and JAVA_HOME in the terminal commands above to your match your system._