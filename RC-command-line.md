The Rulechecker can be executed from a command-line interface. As a pre-requisite the Zamiacad plugin must be installed in eclipse.

An existing VLSI project can be verified with the following command on Windows:

>%ECLIPSE_HOME% -nosplash -application org.zamia.plugin.Check %PROJECT%

where ECLIPSE_HOME is the eclipse path and PROJECT is the VLSI project root path.

Reports are generated in the folder specified by rc_config.xml (by default in rule_checker\reporting). 
***
Windows command line example: 

>D:/eclipse-neon/eclipsec.exe -nosplash -application org.zamia.plugin.Check D:/VLSI/Sample

The Sample directory contains the VHDL files and the rulechecker directory.
***
UNIX bash example:

>ECLIPSE_HOME=/opt/eclipse/eclipse

>PROJECT=HOME/CNES/zamia-dev/RULE_CHECKER/trunk/_tests/TestRuleCheck/Sample>

>$ECLIPSE_HOME -nosplash -application org.zamia.plugin.Check $PROJECT