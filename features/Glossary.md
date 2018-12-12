The table below lists the definition of each item used in log reports.

Items | Description
------------ | -------------
__architectureName__ | Name of the VHDL architecture. When no architecture is present in VLSI file, the field is left empty.
__architectureLoc__ | Location (expressed in line number) in the VLSI file of the declaration of the architectureName.
__clockSourceLoc__ | Location (expressed in line number) in the VLSI file of the usage of the clockSourceName.
__clockSourceName__ | Name of clock source represent the origin of the clock signal.
__clockSourceTag__ | Tag of clock source, tag is used to avoid mismatch.
__clockSignalLoc__ | Location (expressed in line number) in the VLSI file of the usage of the clockSignalName.
__clockSignalName__ | Name of clock signal used In synchronous process. When process is not synchronous, the field is left empty.
__clockSignalNameAfter__ | Name of clock signal after changed
__clockSignalNameBefore__ | Name of clock signal before changed
__executionDate__ | Date of report generation.
__entityLoc__ | Location (expressed in line number) in the VLSI file of the declaration of the entityName.
__entityName__ | Name of the VHDL entity. When no entity is present in VLSI file, the field is left empty.
__fileName__ | Name of VLSI file.
__hasAsynchronousReset__ | Tells if the synchronous process uses an asynchronous reset.
__InputLoc__ | Location (expressed in line number) in the VLSI file of the usage of the inputName.
__InputName__ | Name of input of combinational process used In assynchronous process. When process is synchronous, the field is left empty.
__InputRange__ | Range of the signal called inputName (for type discrete, the range is equal to 1)
__InputType__ | Type of the signal called inputName (discrete, vector, …)
__instanceName__ | Name of the component when is instantiate
__IOLoc__ | Location (expressed in line number) in the VLSI file of the usage of the ioName.
__IOName__ | Name of input and output component's in VLSI project.
__IORange__ | Range of the signal called ioName (for type discrete, the range is equal to 1)
__IOTag__ | Tag of input and output component, tag is used to avoid mismatch.
__IOType__ | Type of the signal called ioName (discrete, vector, …)
__isSynchronous__ | Tells if the process is a synchronous process.
__libraryName__ | Name of library declared In VLSI file.
__libraryNameLoc__ | Location (expressed in line number) in the VLSI file of the declaration of the libraryName.
__mapLoc__ | Location (expressed in line number) in the VLSI file of the declaration of the signal mapping.
__nbLine__ | Number of lines of the VLSI file.
__processLoc__ | Location (expressed in line number) in the VLSI file of the declaration of the processName.
__processName__ | Name of the VHDL process. When no process is present in VLSI file, the field is left empty. When the process has no label, then the field returns "unnamed".
__registerLoc__ | Name of register used In synchronous process. When process is not synchronous, the field is left empty.
__registerName__ | Location (expressed in line number) in the VLSI file of the usage of the registerName.
__registerRange__ | Range of the signal called registerName (for type discrete, the range is equal to 1)
__registerType__ | Type of the signal called registerName (discrete, vector, …)
__resetSignalLoc__ | Location (expressed in line number) in the VLSI file of the usage of the resetSignalName.
__resetSignalName__ | Name of asynchronous reset signal used In synchronous process. When process has no asynchronous reset, the field is left empty.
__ruleName__ | Name of the rule
__signalTag__ | SignalTag is used to identify the different signal for launch logicalCone ( register, inputComb, IO).
__sinkLoc__ | Location (expressed in line number) in the VLSI file of the usage of the SinkName.
__sinkName__ | Name of the destinataire when used the logical cone function
__sinkType__ | Type of the signal called SinkName (process, assignment, …)
__sourceLoc__ | Location (expressed in line number) in the VLSI file of the usage of the SourceName.
__sourceName__ | Name of the source when used the logical cone function
__sourceType__ | Type of the signal called SourceName (process, assignment, …)
__violationType__ | Name of violation for rule Algo


