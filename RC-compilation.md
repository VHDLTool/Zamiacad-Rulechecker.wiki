To create a plugin to be added in an existed version of eclipse, we shall proceed as follows:
First, we have to create a new project. This project has to be a “feature project”.
![](./resources/RCPluginCreation.png)

ou

[https://github.com/VHDLTool/Zamiacad-Rulechecker/wiki/resources/RCPluginCreation.png|alt=creation]]
 
On the next window, you must select “Initialize from the plug-ins list”
RCInitializeFromList.png
 
In the tab « Plug-ins » of the file « feature.xml », add the two Zamia plug-ins, as in the following screenshot:
RCAddTwoPlugins.png

Then modify the size « Download Size » and « Installation Size » for the two plug-ins as shown below:
RCDowloadSize.png
 
Save the modifications.
Then, we have to create a new project. This new project has to be « Update Site Project ».
RCUpdateSiteProject.png

In the tab « Site Map » of the folder « site.xml » create a new category « CAD »
RCAddNewCategory.png

In this category, add the feature you have created before. Then save the modifications and launch a build by selected the feature.
RCAddTheFeature.png
 
The new plug-in is available in the project « zamia-plugin-update ». 
