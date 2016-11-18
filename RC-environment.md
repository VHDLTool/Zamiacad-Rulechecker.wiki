# Reference documents

The Rulechecker V4.0 relies on the following applicable documents:

Title | Reference | Date/Version
------------ | ------------- | -------------
DESIGN AND VHDL HANDBOOK FOR VLSI DEVELOPMENT Standard Edition | handbook_STD.xml | V4.0
DESIGN AND VHDL HANDBOOK FOR VLSI DEVELOPMENT CNES Edition | handbook_CNE.xml | V4.0
Handbook UserGuide | CNES_TOOL_VHDL_UserGuide.pptx | V4.0

# Technical environment

The present documentation guide relies on following software versions:

* Windows 7 64bits / Linux Ubuntu
* Java 1.8.0_45
* Eclipse Neon
* ZamiaCad 0.11.4
* Rule Checker 4.0

First, you must install Eclipse Neon 64bits :

* A download is available at [http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/1a/eclipse-java-neon-1a-win32-x86_64.zip](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/1a/eclipse-java-neon-1a-win32-x86_64.zip)

Next, you must install maven:

* A download is available at [http://download.eclipse.org/technology/m2e/releases](http://download.eclipse.org/technology/m2e/releases)

To install Plug-in Development Environment (PDE) for Eclipse IDE for Java Developers Neon SR2, go to:

* Help -> Install New Software -> In field "Work with" select "Neon - http://download.eclipse.org/releases/neon/"
* Then Expand General Purpose Tools, then select Eclipse Plug-in Development Environment, then just go to Next, Next, Accept policy, Finish, Restart Eclipse when prompted to do so.

Next, you have to install JDK 1.8 32 bits: 

* A download is available at [http://download.oracle.com/otn-pub/java/jdk/8u45-b15/jdk-8u45-windows-i586.exe](http://download.oracle.com/otn-pub/java/jdk/8u45-b15/jdk-8u45-windows-i586.exe)

Finally go to:
* Window -> Preferences -> Java -> Installed JREs -> Add -> Standard VM 
* in field “JRE Home” browse directory where Jre is installed (for example : C:\Program Files (x86)\Java\jre1.8.0_45) 
* Finish -> Select New Jre -> ok

You are now ready to either import the Rulechecker development project then [compile](RC-compilation) it, or [install](RC-installation) the Rulechecker plugin and use it.

