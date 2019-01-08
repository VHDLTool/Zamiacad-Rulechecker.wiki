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

First, you must install Eclipse Oxygen 32bits (the plugin was successfully tested, for execution only, on latest Eclipse release including 64bits version) :

* A download is available at [https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip)

**Note**: if Eclipse Oxygen is used on Ubuntu 16.04, eclipse.ini file have to be modified to force GTK2 usage:
 
[[/resources/RCEclipseConfigUbuntu64.png]]

To simply [install and use](Usage) the plugin, make sure that java1.8 is installed on your computer.

To be able to [modify](Development) (improve or enhance) the plugin code, it is necessary to install the following:
 
* A download of __Maven__ is available at [http://download.eclipse.org/technology/m2e/releases](http://download.eclipse.org/technology/m2e/releases)

To install __Plug-in Development Environment (PDE)__ for Eclipse IDE for Java Developers Oxygen SR2:

* go to Help -> Install New Software -> In field "Work with" select "Oxygen - http://download.eclipse.org/releases/oxygen/"
* Then expand General Purpose Tools, then select Eclipse Plug-in Development Environment, then just go to Next, Next, Accept policy, Finish, Restart Eclipse when prompted to do so.

Next, you have to install __JDK 1.8 32 bits__: 

* A download is available at [http://download.oracle.com/otn-pub/java/jdk/8u151-b12/e758a0de34e24606bca991d704f6dcbf/jdk-8u151-windows-i586.exe](http://download.oracle.com/otn-pub/java/jdk/8u151-b12/e758a0de34e24606bca991d704f6dcbf/jdk-8u151-windows-i586.exe)

Finally go to:
* Window -> Preferences -> Java -> Installed JREs -> Add -> Standard VM 
* in field "JRE Home" browse directory where Jre is installed (for example : C:\Program Files (x86)\Java\jre1.8.0_151) 
* Finish -> Select New Jre -> ok
* Project unselect "Build Automatically"

