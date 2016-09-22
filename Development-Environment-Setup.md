### Git and GitHub
1. Follow the instructions for setting up Git and Github [on this wiki page](https://github.com/FraunhoferCESE/madcap/wiki/Developer-environment-setup#git-and-github).


### Java
1. Install the latest [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)

### Eclipse
1. install [Eclipse IDE for Java EE](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neonr) on your computer
1. Open Eclipse
1. Install [Google Plugin for Eclipse 4.6 (Neon)](https://developers.google.com/eclipse/docs/install-eclipse-4.6). Check the checkboxes and install the following:
   * Google Plugin for Eclipse 4.4/4.5/4.6
   * Google App Engine Maven Integration
1. Install [m2e-wtp](https://www.eclipse.org/m2e-wtp/download/). Copy the download site link for Eclipse Neon.
   1. Go to Help>Install New Software 
   1. Paste the m2e-wtp download site URL into the field right of the label "Work with:"
   1. Check all boxes except for the SDK ones.
1. Go to Window -> Preferences -> Java -> Installed JREs. Insure that a 1.7 JDK is installed. If not, add one and point it to the location where you installed Java 7.
1. Go to Window -> Preferences -> Java -> Installed JREs -> Execution Environment. Select JavaSE-1.7. Ensure that there is a checkmark next to the jdk1.7.0_xx from the previous step.
1. Click Okay to close Preferences and apply changes.
1. Go to Window -> Preferences -> Google -> App Engine. If there are multiple SDKs, remove all except for App Engine 1.9.42.

### Maven
1. [Download Maven](http://maven.apache.org/download.cgi)
1. [Install Maven](http://maven.apache.org/install.html)
   * Be sure to add Maven to your PATH as the installation instructions suggest.
1. Once installed, open a Command Prompt and verify it runs: `mvn -v`.

### Checking out, building, and running the project for the first time
1. Open Git Bash and 'cd git'
1. git clone git@github.com:FraunhoferCESE/madcap-analysis.git
1. From a Command Prompt, browse to the new madcap-analysis directory and run `mvn clean install'. This will perform and initial build of the project and download all necessary dependencies. The first run may take some time.
1. You can test the project by running the command `mvn appengine:devserver' from the Command Prompt. It may take more time to compile, but eventually should produce output similar to the following to indicate the devserver is running:
```
[INFO] INFO: Module instance analysis is running at http://localhost:8080/
[INFO] Sep 21, 2016 9:03:10 PM com.google.appengine.tools.development.AbstractModule startup
[INFO] INFO: The admin console is running at http://localhost:8080/_ah/admin
[INFO] Sep 21, 2016 5:03:10 PM com.google.appengine.tools.development.DevAppServerImpl doStart
[INFO] INFO: Dev App Server is now running
```

### Configuring Eclipse to work with the project
1. Open Eclipse.
1. Select File -> Import -> Maven -> Existing Maven Projects. Click Next. For the Root Directory, browse to the local copy of madcap-analysis you checked out from git. Click Finish.
1. If you encounter Build Errors, try selecting the project -> Right Click -> Maven -> Update Project
1. Ensure that Project -> Build Automatically is checked.
1. To start the devserver from within Eclipse, select Run -> Debug Configurations. Select Maven Build and create a New configuration with the options below:
   [[https://github.com/FraunhoferCESE/madcap-analysis/wiki/images/debug_Con.PNG]]
1. Run the new Debug Configuration. The devserver should start in the Eclipse Console. 
1. You may wish to attach a debugger to your code while running the devserver. To do this, first create a new Debug Configuration. Select Remote Java Application and create a New configuration with the options below:
   [[https://github.com/FraunhoferCESE/madcap-analysis/wiki/images/remote_debugging.PNG]]
1. Assuming the devserver is running, executing the new Debug Configuration should attach the debugger to the app.
   * Note that you will not see any messages if the debugger is successfully attached. But you will see error messages if the process fails. 
   * You can only have one debugger process attached to the devserver at a time.
   * If you restart the devserver, you will have to restart the debugger process.

### Running the devserver and deploying to the appengine
1. To start the devserver, either run the `mvn appengine:devserver` from the command prompt, or run the Maven Build run configuration you created about.
   * The devserver should automatically detect any changes you make to Java code, HTML, CSS, etc. files in the project. Simply refresh your web browser to see the changes.
1. To deploy your project to the app engine, run `mvn appengine:update` from the command prompt.

### Important notes
* *Never use the any of menu commands for the Google plugin for Eclipse*. These commands can change your project structure or alter the pom.xml, which will prevent successfully building and deploying the project.
* If you make changes to pom.xml, always do Maven -> Update (or Alt-F5) on your project.
* A running devserver will not detect changes to the pom.xml. If you do not see changes, restart the devserver.
* Do not deploy your app to the appengine without first testing it on the local devserver!


# Additional tools, configuration, and settings
* [FindBugs Eclipse plugin](http://findbugs.sourceforge.net/manual/eclipse.html). To install: Help -> Eclipse Marketplace -> search for FindBugs.
* Import Eclipse Preferences (including FindBugs configuration): File -> Import -> General -> Preferences -> select `eclipse_preferences.epf` in the project

# Definition of "done" 
An issue can be moved to "done" status when:
* For Java code:
   * The code compiles with no errors or warnings
   * All unit tests pass
   * Unit test coverage for new and changed classes is 100%
   * All FindBugs warnings are addressed (i.e., fixed or ignored with approval)   
   * All changed code has complete Javadoc
* For web code (HTML, CSS, JavaScript):
   * All JavaScript functions have a comment that describes their purpose and what the method parameters are (if any)
   * Formatted so that line wraps occur at 120 characters. If using Eclipse WTP, this is set using:
      - Window -> Preferences
      - Web -> HTML Files -> Editor -> Change Line Width to 120
      - JavaScript -> Code Style -> Formatter -> New... (Give the profile a name) -> Edit -> Line Wrapping -> Change Maximum Line Width to 120
* Relevant documentation has been updated (e.g., Wiki documentation)
* Relevant issue numbers are referenced in the Git commit message
* The code has been merged into 'master' and pushed
