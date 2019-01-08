# # Compiling and Debugging

The project can be compiled as any Java project.

In order to debug the plugin, create the following debug configuration in Eclipse by selecting the project zamia-eclipse-plugin and choosing debug as -> debug configuration.  
Then run it.

[[/development/resources/compilation/RCDebugLaunch.jpg]]

It will launch a new Eclipse instance with the new plugin installed. From there you can test the plugin and debug your code in your previous environment.
Note: you'll need to reconfigure a new VHDL project since workspaces are separated between the 2 instances.

Then you can [implement](Implementing) a new rule.
When the code is successfully tested, it can be [built](Plugin-build) as a deployable plugin.

In case of errors at boot, check in debug configuration view and select Plug-ins tab. Be sure that Launch with **all workspace and enabled target plug-ins** is select in the rolling frame.
[[/development/resources/compilation/plug-in-conf.jpg]]

In eclipse 64bit be careful to use JavaSE-1.8 based on a JDK1.8 for X64 (instead of X86). Otherwise debug won't launch.