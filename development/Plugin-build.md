Please refer to [the environment](https://github.com/VHDLTool/Zamiacad-Rulechecker/wiki/RC-environment) for software prerequites prior to this plugin build.

To create a plugin to be added in an existed version of eclipse, we shall proceed as follows:
First, we have to create a new project. This project has to be a "feature project".
 
[[/development/resources/build/RCPluginCreation.png]]

On the next window, you must select "Initialize from the plug-ins list"
 
[[/development/resources/build/RCInitializeFromList.png]]
 
In the tab "Plug-ins" of the file "feature.xml", add the two Zamia plug-ins, as in the following screenshot:
 
[[/development/resources/build/RCAddTwoPlugins.png]]

Then modify the size "Download Size" and "Installation Size" for the two plug-ins as shown below:
 
[[/development/resources/build/RCDowloadSize.png]]
 
Save the modifications.
Then, we have to create a new project. This new project has to be "Update Site Project".
 
[[/development/resources/build/RCUpdateSiteProject.png]]

In the tab "Site Map" of the folder "site.xml" create a new category "CAD".
 
[[/development/resources/build/RCAddNewCategory.png]]

In this category, add the feature you have created before. Then save the modifications and launch a build by selected the feature.
 
[[/development/resources/build/RCAddTheFeature.png]]
 
The new plug-in is now available in the project "zamia-plugin-update". 


