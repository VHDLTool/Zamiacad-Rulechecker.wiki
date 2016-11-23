The Rulechecker can be executed from a command-line interface. As a pre-requisite the Zamiacad plugin must be installed in eclipse.

An existing VLSI project can be verified with the following command:

>%ECLIPSE_HOME% -nosplash -application org.zamia.plugin.Check %PROJECT%

where ECLIPSE_HOME is the eclipse path and PROJECT is the VLSI project root path.

Reports are generated in the folder specified by rc_config.xml (by default in rule_checker\reporting). 

***
For example: 

   D:/eclipse-neon/eclipsec.exe -nosplash -application org.zamia.plugin.Check D:/VLSI/Sample

   The Sample directory contains the VHDL files and the rulechecker directory.