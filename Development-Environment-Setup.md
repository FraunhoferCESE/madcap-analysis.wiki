### Git and GitHub
1. Follow the instructions for setting up Git and Github [on this wiki page](https://github.com/FraunhoferCESE/madcap/wiki/Developer-environment-setup#git-and-github).


### Java and Eclipse 
1. Install [Java JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) (Google App Engine does not currently support 1.8)


### Configuring Eclipse
1. install [Eclipse IDE for Java EE](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neonr) on your computer
1. Open Eclipse
1. Install [Google Plugin for Eclipse 4.6 (Neon)](https://developers.google.com/eclipse/docs/install-eclipse-4.6)
   1. Check the checkboxes besides of "Google App Engine Tools for Android", "Google Plugin for Eclipse 4.4/4.5/4.6", "Google App Engine Java SDK" and "Google Web Toolkit SDK". Click next, accept the terms of usage and continue to install the plugins.
1. Install [m2e-wtp](https://www.eclipse.org/m2e-wtp/download/). Copy the download site link for Eclipse Neon.
   1. Go to Help>Install New Software 
   1. Paste the m2e-wtp download site URL into the field right of the label "Work with:"
   1. Check all boxes except for the SDK ones.
1. Go to Window -> Preferences -> Java -> Installed JREs. Insure that a 1.7 JDK is installed. If not, add one and point it to the location where you installed Java 7.
1. Go to Window -> Preferences -> Java -> Installed JREs -> Execution Environment. Select JavaSE-1.7. Ensure that there is a checkmark next to the jdk1.7.0_xx from the previous step.
1. Click Okay to close Preferences and apply changes.
1. Go to Window -> Preferences -> Google -> App Engine. If there are multiple SDKs, remove all except for App Engine 1.9.42.

### Checking out and importing the madcap-analysis project
1. Open Git Bash and 'cd git'
1. git clone git@github.com:FraunhoferCESE/madcap-analysis.git
1. Open Eclipse.
1. Select File -> Import -> Maven -> Existing Maven Projects. Click Next. For the Root Directory, browse to the local copy of madcap-analysis you just checked out from git. Click Finish.
1. The project will import and build.

### Building for the first time
1. Select the madcap-analysis -> Right Click -> Run As -> Run on Server.
1. In the popup, ensure that Google App Engine server type is selected and that the server runtime environment is Google App Engine (1.9.42). These should be populated for you.
1. Click Finish. Your app should no be running locally.