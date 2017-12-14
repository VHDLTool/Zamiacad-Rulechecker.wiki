# Reference documents

The Rulechecker V5.0 relies on the following applicable documents:

Title | Reference | Date/Version
------------ | ------------- | -------------
DESIGN AND VHDL HANDBOOK FOR VLSI DEVELOPMENT Standard Edition | handbook_STD.xml | V5.0
DESIGN AND VHDL HANDBOOK FOR VLSI DEVELOPMENT CNES Edition | handbook_CNE.xml | V5.0
Handbook UserGuide | CNES_TOOL_VHDL_UserGuide.pptx | V5.0

# Technical environment

The present documentation guide relies on following software versions:

* Windows 7 32bits & 64bits / Linux Ubuntu 32bits & 64bits
* Java 1.8
* Eclipse Oxygen
* ZamiaCad 0.12.0
* Rule Checker 5.0

First, you must install Eclipse Oxygen 32bits :

* A download is available at [https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip)

**Note**: if Eclipse Oxygen is used on Ubuntu 16.04, eclipse.ini file have to be modified to force GTK2 usage:
 
![](./resources/installation/RCEclipseConfigUbuntu64.png)

Next, you must install maven:

* A download is available at [http://download.eclipse.org/technology/m2e/releases](http://download.eclipse.org/technology/m2e/releases)

To install Plug-in Development Environment (PDE) for Eclipse IDE for Java Developers Oxygen SR2, go to:

* Help -> Install New Software -> In field "Work with" select "Oxygen - http://download.eclipse.org/releases/oxygen/"
* Then Expand General Purpose Tools, then select Eclipse Plug-in Development Environment, then just go to Next, Next, Accept policy, Finish, Restart Eclipse when prompted to do so.

Next, you have to install JDK 1.8 32 bits: 

* A download is available at [http://download.oracle.com/otn-pub/java/jdk/8u151-b12/e758a0de34e24606bca991d704f6dcbf/jdk-8u151-windows-i586.exe](http://download.oracle.com/otn-pub/java/jdk/8u151-b12/e758a0de34e24606bca991d704f6dcbf/jdk-8u151-windows-i586.exe)

Finally go to:
* Window -> Preferences -> Java -> Installed JREs -> Add -> Standard VM 
* in field “JRE Home” browse directory where Jre is installed (for example : C:\Program Files (x86)\Java\jre1.8.0_151) 
* Finish -> Select New Jre -> ok
* Project unselect "Build Automatically"

You are now ready to either [install](RC-installation) the Rulechecker plugin and use it or [modify](RC-development) (improve or enhance) the Rulechecker plugin. 

_Note_ If you encounter an error like this one
`CoreException: Could not calculate build plan: Plugin org.apache.maven.plugins:maven-compiler-plugin:2.0.2 or one of its dependencies could not be resolved: Failed to read artifact descriptor for org.apache.maven.plugins:maven-compiler-plugin:jar:2.0.2: ArtifactResolutionException: Failure to transfer org.apache.maven.plugins:maven-compiler-plugin:pom:2.0.2 from https://repo.maven.apache.org/maven2 was cached in the local repository, resolution will not be reattempted until the update interval of central has elapsed or updates are forced. Original error: Could not transfer artifact org.apache.maven.plugins:maven-compiler-plugin:pom:2.0.2 from/to central (https://repo.maven.apache.org/maven2): repo.maven.apache.org`

delete the folder C:\Users\you\.m2\ and clean the project