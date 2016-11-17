# Help

## Primitive Isolation (SRS_REQ_STD_01800)

__Rationale__: The objective is to help reviewers to identify which VHDL files declare libraries other than IEEE (eg ALTERAMF, AXCELERATOR) and verify if concerned files are correctly isolated from the rest of the project.

__Detailed Description__: The VHDL TOOL shall report the libraries other than IEEE declared in all VHDL files of the VLSI project.

__Limitations__: None.

## Reset assertion and deassertion (SRS_REQ_STD_03700)

__Rationale__: The objective is to return reset sources so that user can check if reset sources are correctly generated.

__Detailed Description__:  with the help of the "SRS_REQ_FEAT_RST_PRJ" function, a report is built containing all reset sources of VLSI project. 3 possible cases may be identified: input port, instance output, assignment.

__Limitations__: At this level, this is a rule help so it is user responsibility to judge according to reset source report and actual design whether the reset are correctly generated.

# Algo

## Identification of Process Label (SRS_REQ_CNES_01200)

__Rationale__: The objective is to check that all processes are correctly labeled.

__Detailed Description__: The requirement SRS_REQ_CNES_01200 is based on a generic requirement (GEN_01200).

This generic requirement is responsible of, with the help of the native AST from ZamiaCad, listing all processes within VLSI project, and identifying the label name if there is any.

The label name is then compared with the generic parameter defined in the rc_handbook_parameters XML file. 

For SRS_REQ_CNES_01200, the generic parameter is a prefix that consists of "P_".

__Limitations__: none at this level.

## Preservation of clock name (SRS_REQ_CNE_02300)
__Rationale__: The objective is to check that clock does not change name when it is connected to components.

__Detailed Description__: Search Clock VHDL elements in VLSI project with "Clock per project" function, and verify that the signal name does not change when entering components at lower level. 

__Limitations__: none at this level.

## Preservation of reset name (SRS_REQ_CNE_02400)

__Rationale__: The objective is to check that reset does not change name when it is connected to components.

__Detailed Description__:  Search Reset VHDL elements in VLSI project with "Reset identification" function, and verify that the signal name does not change when entering components at lower level. 

__Limitations__: none at this level.

## Use of clock signal (SRS_REQ_CNE_04900).

__Rationale__: The objective is to check that clock signals are not used inside combinatory function.

__Detailed Description__: Search Clock Source elements in VLSI project with "SRS_REQ_FEAT_CLK_PRJ" function. Then, launch for each clock source a search to know all uses of each clock source. Check that the search only returns:

* passages to lower levels of components, 
* use in edge detection 
* an output port of the FPGA, 
* input port of black box (PLL for example)

For all the other cases (logical equation, usage in the synchronous part of a process, etc.), a violation report shall be established with following information for all violated paths:

* clock source
* entity name
* architecture name
* filename
* line number

__Limitations__: At this level, the reason of violation is not explained. The user has to jump to the corresponding line number and analyses origin of problem.

## Name of clock signal (SRS_REQ_STD_00200)

__Rationale__: The objective is to check that clock signal name includes "clk" or "clock" (for example).

__Detailed Description__: Search Clock VHDL elements in VLSI project with "Clock identification" function. Verify that the signal name contains string "clk" or "clock". 

__Limitations__: none at this level

## Name of reset signal (SRS_REQ_STD_00300)

__Rationale__: The objective is to check that reset signal name includes "rst", "reset" or "clr" (for example).

__Detailed Description__:  Search Reset VHDL elements in VLSI project with “Reset identification” function. Verify that the signal name contains string "rst", "reset" or "clr".

__Limitations__: none at this level

## Label of process (SRS_REQ_STD_00400)

__Rationale__: The objective is to check that all processes are labeled within the VLSI project.

__Detailed Description__:  Search process VHDL elements in VLSI project. Verify that the process label exists.

__Limitations__: none at this level

## Reset sensitivity level (SRS_REQ_STD_03600)

__Rationale__: The objective is to check that all reset sources uses the same activation level. The detection must be done per entity and per VLSI project.

__Detailed Description__:  Search Reset VHDL elements in VLSI project with “Reset identification” function, and verify that the reset signals are always used with the same activation level in each file. When reset sources are used on 2 different levels, a violation report is built showing the different usage of all reset sources in the file.

The same detection mechanism is done at VLSI project level. When reset sources are used on different levels between entities, then a violation report is done and all files using reset sources are reported with the corresponding level.

__Limitations__: none at this level

## Synchronous elements initialization (SRS_REQ_STD_03800)

__Rationale__: The objective is to return uninitialized registers so that user can add the initialization for this registers.

__Detailed Description__: with the help of the "SRS_REQ_FEAT_REG_PRJ" function, a report is built containing all registers of VLSI project and with the help of the "SRS_REQ_FEAT_FN18" function, a report is built containing all synchronous process of VLSI project. 2 possible cases may be identified: registers are initialized but not used and registers are not initialized but used, these cases are reported for the users.

__Limitations__: none at this level, see parent for any limitation.

## Clock reassignment (SRS_REQ_STD_04500)

__Rationale__: The objective is to check that clock signal does not reassign to another signal.

__Detailed Description__: Search Clock Source elements in VLSI project with "SRS_REQ_FEAT_CLK_PRJ" function, and verify that clock sources are not issued of an assignment. This is symbolized with statement "<=". There should only one element on the right of "<=" symbol.

__Limitations__: none at this level.

## Clock domain number in the design (SRS_REQ_STD_04600)

__Rationale__: The objective is to check that the number of clock source in VLSI project corresponds to the expectations of the user.

__Detailed Description__: with the help of the "SRS_REQ_FEAT_CLK_PRJ" function, a report is built containing all clock sources of VLSI project. A violation report is built showing all clock sources when this number is higher than the number of expected clock source.

__Limitations__: at this level none, see parent for any limitation.

## Number of clock domains per module (SRS_REQ_STD_04700)

__Rationale__: The objective is to check that the number of clock sources in each file corresponds to the expectations of the user.

__Detailed Description__: with the help of the "SRS_REQ_FEAT_CLK_PRJ" function, a report is built containing all clock sources of VLSI project and with the help of the "SRS_REQ_FEAT_FN15" function, a report is built containing all clocks per files with the associated clock source. Rule Checker can build a temporary table with the number of clock source for each file, and a violation report is built showing all clock sources per file when this number is higher than the number of expected clock source.

__Limitations__: at this level none, see parent for any limitation.

## Clock edge sensitivity (SRS_REQ_STD_04800)

__Rationale__: The objective is to check that for each clock source that there is only one edge detection mechanism used. The detection must be done per entity and per VLSI project.

__Detailed Description__:  Search Clock VHDL elements in VLSI project with "Clock identification" function, and verify that clock are always used with the same edge (falling edge or rising edge) in each file. When a clock source is used on 2 different edges, a violation report is built showing the different usage of the concerned clock source in the file.

The same detection mechanism is done at VLSI project level. When a clock source is used on different edges between entities, then a violation report is done and all files using the concerned clock source are reported with the corresponding edge.

__Limitations__: none at this level.

## Sensitivity list for synchronous process (SRS_REQ_STD_05000)
__Rationale__: The objective is to verify that asynchronous resets and clocks are correctly declared in the sensitivity list so there is no misbehavior while simulating the design.

__Detailed Description__: 

* With the help on the clock identification tool (see SRS_REQ_FEAT_FN15) and the reset identification tool (see SRS_REQ_FEAT_FN18), the clocks and asynchronous resets for each synchronous process are identified.
* With the help of AST from ZamiaCad, all the elements of the sensitivity list of the synchronous processes are identified.
* Then, a comparison is done between clocks/resets list and sensitivity elements list.
* A violation report is automatically generated when there is not a complete match between both lists.
  * When there are fewer elements in sensitivity list, it means that the missing element is used in process but not defined in sensitivity list.
  * When there are more elements in sensitivity list, it means that the defined elements in sensitivity list are not used in process.
  
__Limitations__: at this level none, see parent for any limitation.

## Sensitivity list for combinational process (SRS_REQ_STD_05300)

__Rationale__: The objective is to verify that all inputs of combinational processes are correctly declared in the sensitivity list so there is no misbehavior while simulating the design.

__Detailed Description__:  

* With the help on tool SRS_REQ_FEAT_COMB_INPUT), all the inputs for all the combinational processes are identified.
* With the help of AST from ZamiaCad, all the elements of the sensitivity list of the asynchronous processes are identified.
* Then, a comparison is done between inputs list and sensitivity elements list.
* A violation report is automatically generated when there is not a complete match between both lists.
  * When there are fewer elements in sensitivity list, it means that the missing element is used in process but not defined in sensitivity list.
  * When there are more elements in sensitivity list, it means that the defined elements in sensitivity list are not used in process.

__Limitations__: at this level none, see parent for any limitation.

