Create a new VLSI project:  File -> New -> ZamiaCAD project

Enter a project name (eg: plasma). Go next.

[[/usage/resources/usage/RCCreateProject.png]]

You can choose the top level of your fpga (eg: tbench). You may leave it empty and add it later. Go next.

Please note that "toplevel" is a keyword used by ZamiaCad and so it can't be used as an entity or architecture name:

[[/usage/resources/usage/RCTopLevel.png]]

The next step is to select the set of rules.
1. download the rule set (eg: [handbook_CNE.xml](https://github.com/VHDLTool/VHDL_Handbook_CNE/blob/CNE/Rulesets/handbook_CNE.xml) or [handbook_STD.xml](https://github.com/VHDLTool/VHDL_Handbook_STD/blob/master/Rulesets/handbook_STD.xml))
2. set the handbook(s) paths. If you have more than one handbook ruleset, press "add new handbook" and choose a new handbook ruleset. You may leave it empty and add it later. Handbook rulesets have XML extension. Go next. 

[[/usage/resources/usage/RCChooseHandbook.png]]

A full project build will be requested. You can decline it since we don't have source files in our project. If you build the project, a folder [BP External Sources] is created and BuildPath.txt will report an error:

[[/usage/resources/usage/RCFullProjectRequested.png]]

Next, you can check and adjust the [configuration files](Configuration).





