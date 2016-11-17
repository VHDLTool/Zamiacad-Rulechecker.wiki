The Rule Checker uses several configuration files: 

* ZamiaCAD’s BuildPath.txt,
* rc_config.txt, 
* rc_config.xml, 
* rc_handbook_parameters.xml. 

Each rc_* file must be located in rule_checker folder, BuildPath.txt must be at the root of the project.

## rc_config.txt

While using tools of the software (eg: Line counter REQ_FEAT_FN20), you can choose the files that are parsed by editing the file **rc_config.txt**. This file is auto-generated with \ as default. This way, every file from the top of the project will be parsed.

The file rc_config.txt can be edited as below for example:

* Select a specific folder with his name: \folder_name\
* Select a specific file with his name: \file_name.vhd or \folder_name\file_name.vhd

![](./resources/usage/RCConfigTxt.png)

* Save rc_config.txt and only selected folders and files will be included during next rules checking

**Be careful:** on Linux this file must be edited and the file paths must contain **/** as separators.

## rc_config.xml

The **rc_config.xml** file allows at configuring the paths where handbook rulesets are located, where log reports will be stored.

Default rc_config.xml should look like this:

![](./resources/usage/RCConfigXML.png)

The user can modify location and rebuild the project to apply changes.

### Root directory

### Logs reports

### Import Rules / Handbook files

## rc_handbook_parameters.xml


