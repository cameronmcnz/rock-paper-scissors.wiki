Installing the JDK tutorial
https://www.theserverside.com/tutorial/How-to-install-the-JDK-on-Windows-and-setup-JAVA_HOME

http://www.oracle.com/technetwork/java/javase/downloads/index.html

Download Jenkins
https://jenkins.io/download/

Setup app and files
https://www.dropbox.com/s/ukpncrziwt18dmi/IN1502_Setup.zip?dl=0

Student Guide
https://www.dropbox.com/s/e0pqux5swno12hy/IN1502-SG-02%20Student%20Guide%20NP.pdf?dl=0

Lab Guide
https://www.dropbox.com/s/x4tfb2hy0zs3hiz/IN1502-LG-02%20Lab%20Guide%20NP.pdf?dl=0

Download Tomcat
https://tomcat.apache.org/download-70.cgi

DOWNLOAD GIT
Here's git:

https://git-scm.com/download/win

Install to C:\_git

Then add C:\_git\bin to the path variable

To pull from Git

git clone https://github.com/jheguevara/squarepegs.git

DOWNLOAD MAVEN
Download it from here:

http://ftp.wayne.edu/apache/maven/maven-3/3.5.3/binaries/apache-maven-3.5.3-bin.zip

Extract the zip file and look for the subfolder named apache-maven-3.5.3

Rename that folder _maven

Move the newly rebranded _maven foder to the C:\ drive

Add M2_HOME and MAVEN_HOME as new environment variables pointing to C:\_maven

Add C:\_maven\bin to the path (Note the inclusion of \bin on the path setting)

Open a new command prompt and see if >mvn -version works