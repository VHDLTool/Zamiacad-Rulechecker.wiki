First, you must install Eclipse Oxygen 32bits (the plugin was successfully tested, for execution only, on latest Eclipse release including 64bits version) :

* A download is available at [https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/1a/eclipse-java-oxygen-1a-win32.zip)

**Note**: if Eclipse Oxygen is used on Ubuntu 16.04, eclipse.ini file have to be modified to force GTK2 usage:
 
[[/resources/RCEclipseConfigUbuntu64.png]]

To simply [install and use](Usage) the plugin, make sure that java1.8 is installed on your computer.

The Deployable Plugin is an archive called zamia-plugin-update_V5.0.zip.
To install this plugin in an existing eclipse, you must follow the procedure shown below: 

[[/usage/resources/installation/RCInstallNewSoftware.png]]


Click on add on the right to the add button 

[[/usage/resources/installation/add.jpg]]

Select local and choose the folder you extracted the zamiacad-Rulechekcer plugin

[[/usage/resources/installation/local.jpg]]

Use the path of the project "zamia-plugin-update" as in the following screenshot:

[[/usage/resources/installation/RCAddRepository.png]] 


Select the plugin and launch the installation.

**Note**: sometimes Eclipse does not update the plugin as expected (the version of the plugin can be verified in Eclipse HMI). 
In this case, it is recommended to:
* desinstall the plugin in Eclipse HMI,
* quit Eclipse,
* launch Eclipse again in a command line such as "eclipse -clean",
* and then install the new version of the plugin.

Next step is to  [create](Create) the VLSI project.