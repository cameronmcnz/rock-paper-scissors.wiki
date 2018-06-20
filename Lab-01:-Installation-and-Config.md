## A few suggestions?

- Put the Jenkins war file into C:\_jenkins, not under 'program files'
- Set JENKINS_HOME to C:\jenkins_home Open a command prompt in the 'Run as Administrator' mode and run the following command to make that happen:

> setx JENKINS_HOME C:\jenkins_home

-Do the part about installing to Tomcat, but forget about it afterwards. For the rest of the course, run Jenkins from the JAR file.

> java -jar jenkins.war