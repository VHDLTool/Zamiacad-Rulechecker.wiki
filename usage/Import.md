# Sources

Now, we will import the VHDL sources into ZamiaCAD:
Select Import... from the plasma project's context menu (right-click on the plasma folder in the ZamiaCAD Navigator view).

[[/usage/resources/usage/RCImportSource.png]]

Select General->Archive File, click Next > and open the downloaded archive file by using the Browse... button and click Finish....

Accept to do the full build.

# Libraries

## How to import library from a file imported in the project?

* Import libraries into project by means of eclipse (through import -> file system, etc.)
* Add in the BuildPath.txt: local  LIB_NAME  'file'

[[/usage/resources/usage/RCAddLibLocal.png]]

## How to import a library from external files to the project?

* Add in the BuildPath.txt: extern readonly LIB_NAME "folder"

[[/usage/resources/usage/RCAddLibExternal.png]]

* where LIB_54SXA is a folder that contains external files. After project build, following view should be observed:

[[/usage/resources/usage/RCLibExternalObserved.png]]

## How to change default library?

* By default, all compiled files are grouped in WORK library. To modify the default library, the following lines should be specified in BuildPath.txt.

[[/usage/resources/usage/RCChangeDefaultLib.png]]

* In that case, all files belonging to the project defined by top DPULOGIC will be compiled within library SOLODPUL.
* Note that brackets are mandatory when defining the default library name.

Then, you can [build](Build) the VLSI project.