As a pre-requisite the Zamiacad plugin must be installed in eclipse.

The RuleChecker can be executed to verify an existing project with the following command:

/t%ECLIPSE_HOME% -nosplash -application org.zamia.plugin.Check %PROJECT%

   where ECLIPSE_HOME is the eclipse path and PROJECT is the project root path.

For example: 

   D:/eclipse-neon/eclipsec.exe -nosplash -application org.zamia.plugin.Check D:/VLSI/Sample

   The Sample directory contains the VHDL files and the rulechecker directory.