In order to build a project, you need to know the top entity of your fpga (here: tbench). If you haven�t filled the toplevel entity while creating the project, open **BuildPath.txt** file that is placed at the following location:

![](./resources/usage/RCBuildPathLocation.png)

Then, write at the end of the file: toplevel **TBENCH**. Even if **tbench** is declared in lower case in tbench.vhd, it is mandatory to write **TBENCH in uppercase** in BuildPath.txt otherwise the top entity can�t be found.

![](./resources/usage/RCTouchToBuild.png)

If you are not asked to build your project or have declined it, you can build it later. Right-click on the plasma folder in the ZamiaCAD Navigator view and Touch to build on **BuildPath.txt**.

![](./resources/usage/RCTwoNodes.png) 

We are now ready to start using the Rulechecker by [configuring] (Configuration.md) the rule checker.



