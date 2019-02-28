# List of Rules

* [Name of clock signal (STD_00200)](#name-of-clock-signal-std_00200)  
* [Name of reset signal (STD_00300)](#name-of-reset-signal-std_00300)  
* [Label of process (STD_00400)](#label-of-process-std_00400)  
* [Filename of an entity (STD_00900)](#filename-of-an-entity-std_00900)  
* [Number of entities per file (STD_01000)](#number-of-entities-per-file-std_01000)
* [Number of architectures in file (STD_01100)](#number-of-architectures-in-file-std_01100)
* [Number of statements per ligne (STD_01200)](#number-of-statements-per-ligne-std_01200)
* [Number of Ports declarations per line (STD_01300)](#number-of-ports-declarations-per-line-std_01300)
* [Entity special ports (STD_01700)](#entity-special-ports-std_01700)
* [Primitive Isolation (STD_01800)](#primitive-isolation-std_01800) 
* [Reset sensitivity level (STD_03600)](#reset-sensitivity-level-std_03600)  
* [Synchronous elements initialization (STD_03800)](#synchronous-elements-initialization-std_03800) 
* [Reset assertion and deassertion (STD_03700)](#reset-assertion-and-deassertion-std_03700)  
* [Clock reassignment (STD_04500)](#clock-reassignment-std_04500)  
* [Clock domain number in the design (STD_04600)](#clock-domain-number-in-the-design-std_04600) 
* [Number of clock domains per module (STD_04700)](#number-of-clock-domains-per-module-std_04700)  
* [Clock edge sensitivity (STD_04800)](#clock-edge-sensitivity-std_04800)  
* [Sensitivity list for synchronous process (STD_05000)](#sensitivity-list-for-synchronous-process-std_05000)  
* [Sensitivity list for combinational process (STD_05300)](#sensitivity-list-for-combinational-process-std_05300)  
* [Range for integers (STD_05900)](#range-for-integers-std_05900)
* [Unsuitability of variables in RTL design (STD_06300)](#unsuitability-of-variables-in-rtl-design-std_06300)
* [Unsuitability of signal initialization in declaration section  (STD_06800)](#unsuitability-of-signal-initialization-in-declaration-section-std_06800)
* [Identification of variable name (CNE_01000)](#identification-of-variable-name-cne_01000)
* [Identification of Process Label (CNE_01200)](#identification-of-process-label-cne_01200)  
* [Identification of Package element (CNE_01600)](#identification-of-package-element-cne_01600)
* [Name of RTL architectures (CNE_02100)](#name-of-RTL-architectures-cne_02100)
* [Preservation of clock name (CNE_02300)](#preservation-of-clock-name-cne_02300)  
* [Preservation of reset name (CNE_02400)](#preservation-of-reset-name-cne_02400)  
* [Use of clock signal (CNE_04900)](#use-of-clock-signal-cne_04900)  

# Help

## Primitive Isolation (STD_01800)

__Rationale__: The objective is to help reviewers to identify which VHDL files declare libraries other than IEEE (eg ALTERAMF, AXCELERATOR) and verify if concerned files are correctly isolated from the rest of the project.

__Detailed Description__: The VHDL TOOL shall report the libraries other than IEEE declared in all VHDL files of the VLSI project.

__Limitations__: None.

[Top](#list-of-rules)

---

## Reset assertion and deassertion (STD_03700)

__Rationale__: The objective is to return reset sources so that user can check if reset sources are correctly generated.

__Detailed Description__:  with the help of the [FEAT_RST_PRJ](ToolsDescription/#reset-per-project-feat_rst_prj) function, a report is built containing all reset sources of VLSI project. 3 possible cases may be identified: input port, instance output, assignment.

__Limitations__: At this level, this is a rule help so it is user responsibility to judge according to reset source report and actual design whether the reset are correctly generated.

[Top](#list-of-rules)

---
# Algo

## Identification of Variable name (CNE_01000)

__Rationale__: The objective is to verify that all variable names are prefixed by v_.

__Detailed Description__: Prefixing variable names by v_ makes easier variables detection and makes possible fast check to ensure where variables are used. This rules lists and verifies all variables included in `process`, `function` and `procedure` declaration blocs.

Using variables may lead to a latch generation during synthesis and unexpected behavior may occur.

In a "clocked process", each variable which has its value read before it has had an assignment to it will be synthesised as the output of a register. 

In a "combinational process", reading a variable before it has had an assignment may cause a latch to be synthesised.

__Limitations__: None.

[Top](#list-of-rules)

---
## Identification of Process Label (CNE_01200)

__Rationale__: The objective is to check that all processes are correctly labeled.

__Detailed Description__: The requirement CNE_01200 is based on a generic requirement (GEN_01200).

This generic requirement is responsible of, with the help of the native AST from ZamiaCad, listing all processes within VLSI project, and identifying the label name if there is any.

The label name is then compared with the generic parameter defined in the rc_handbook_parameters XML file. 

__Parameters__: This rule accept only parameters of type `StringParam`

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Identification of Package element (CNE_01600)

__Rationale__: A well defined prefix for package name improves identification of the origin of the element.

__Detailed Description__: The package names are listed and compared to the expected prefix 'pkg_'.

__Limitations__: Only package names are verified. The names of elements included in the package (e.g. types, functions,...) are not verified.

[Top](#list-of-rules)

---
## Name of RTL architectures (CNE_02100)

__Rationale__: The objective is to have only three names allowed for architecture names of any instantiated entity.

__Detailed Description__: Only the following three names can be used for naming an entity instantiated : 
* Behavioral
* RTL
* Simulation

This helps managing the type of sources files used for simulation and for implementation.

__Limitations__: none.

[Top](#list-of-rules)

---
## Preservation of clock name (CNE_02300)
__Rationale__: The objective is to check that clock does not change name when it is connected to components.

__Detailed Description__: Search Clock VHDL elements in VLSI project with [Clock per project](ToolsDescription/#clock-per-project-feat_clk_prj) function, and verify that the signal name does not change when named across the design hierarchy. 

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Preservation of reset name (CNE_02400)

__Rationale__: The objective is to check that reset does not change name when it is connected to components.

__Detailed Description__:  Search Reset VHDL elements in VLSI project with [Reset identification](ToolsDescription/#reset-identification-feat_fn18) function, and verify that the signal name does not change when named across the design hierarchy. 

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Use of clock signal (CNE_04900)

__Rationale__: The objective is to check that clock signals are not used inside combinatory function.

__Detailed Description__: Search Clock Source elements in VLSI project with [Clock per project](ToolsDescription/#clock-per-project-feat_clk_prj) function. Then, launch for each clock source a search to know all uses of each clock source. Check that the search only returns:

* crossing the design hierarchy,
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

[Top](#list-of-rules)

---
## Name of clock signal (STD_00200)

__Rationale__: The objective is to check that clock signal name includes "clk" or "clock" (for example).

__Detailed Description__: Search Clock VHDL elements in VLSI project with [Clock identification](ToolsDescription/#clocks-identification-feat_fn15) function. Verify that the signal name contains string "clk" or "clock". 

__Parameters__: This rule accept only parameters of type `StringParam`.

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Name of reset signal (STD_00300)

__Rationale__: The objective is to check that reset signal name includes "rst", "reset" or "clr" (for example).

__Detailed Description__:  Search Reset VHDL elements in VLSI project with [Reset identification](ToolsDescription/#reset-identification-feat_fn18) function. Verify that the signal name contains string "rst", "reset" or "clr".

__Parameters__: This rule accept only parameters of type `StringParam`.

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Label of process (STD_00400)

__Rationale__: The objective is to check that all processes are labeled within the VLSI project.

__Detailed Description__:  Search process VHDL elements in VLSI project. Verify that the process label exists.

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Filename of an entity (STD_00900)

__Rationale__: The objective is to verify that the filename of the VHDL file contains the entity name so it helps understanding the code. Combined with the rule [STD_01000](#number-of-entities-per-file-std_01000), this rules improves readibility of a VLSI project.

__Detailed Description__:  Search in each file, "entity" VHDL objects. 
Then check for each file that the name of the file contains name of the "entity" object found.

| Filename | Entity name | Status |
| ---      | ---         |---     |
| my_entity.vhd | my_entity | PASS |
| top_cpu.vhd | cpu      | PASS |
| alu_tb.vhd | alu       | PASS |
| test.vhd | my_test     | FAIL |
| top_project.vhd | submodule | FAIL |


Note 1: a VHDL file can contain several entities. All entity names will be checked with respect to the file name. In case one entity name is not part of the file name, then an error will be raised.

Note 2: a VHDL does not necessarily includes an entity. In that case, the file will be ignored for the rule parsing.


__Limitations__: there will be no check on case sensitivity between file name and entity name. For example, if file is MyEntity.vhd and entity name is myentity then no error will be raised on this.

[Top](#list-of-rules)

---
## Number of entities per file (STD_01000)

__Rationale__: The objective is to verify that a vhd file includes only 1 entity. A single entity by file avoids compilation or synthesis ordering problems. It improves search for the file including a
specific entity.

__Detailed Description__: For each vhd file, the entities are listed.
* No error is raised if 1 entity is declared in a file, whatever else could be declared in the same file (e.g. package).
* The error is raised when 2 entities are declared in the same file, whatever else could be declared in the same file (e.g. package). 

__Limitations__: None

[Top](#list-of-rules)

---
## Number of architectures in file (STD_01100)

__Rationale__: When the design is synthesized, only one architecture is synthesized for each synthesized entity. Including only one architecture per file reduces a potential architecture selection error at synthesis level.

__Detailed Description__: For each vhd file, the declarations of architectures are listed.
* No error is raised if 1 architecture is declared in a file, whatever else could be declared in the same file (e.g. 1 or 2 entities or a package or ...).
* The error is raised when 2 architectures are declared in the same file, whatever else could be declared in the same file (e.g. package).

__Limitations__: None.

[Top](#list-of-rules)

---
## Number of statements per ligne (STD_01200)

__Rationale__: The objective is to verify that the VHDL code has only one statement per line. 

__Detailed Description__: One statement per line increases source code readability and maintenability.
One statement per line is also very important for simulation and debug.

A statement can be :
* Signal assignment statement
* Variable assignment statement
* Procedure and function call statement
* If statement
* Case statement
* Next statement
* Concurrent signal assignment
* Conditional signal assignment
* Selected signal assignment
* Generate statement

__Limitations__: Any statement in the same line that a VHDL keyword does not raise an error. Any multiple statement in the same line that a VHDL key word is detected.

[Top](#list-of-rules)

---
## Number of Ports declarations per line (STD_01300)

__Rationale__: The objective is to have only one port declaration per VHDL line.

__Detailed Description__: The error is raised even in the case where the ports share the same property.  
For example thse declarations are forbidden: 
* `i_data  : in  std_ulogic_vector(1 downto 0); o_flag  : out std_ulogic_vector(7 downto 0);`
* `i_data1, i_data2 : in  std_ulogic_vector(1 downto 0);`

__Limitations__: No check is done in functions or procedures parameters.

[Top](#list-of-rules)

---
## Entity special ports (STD_01700)

__Rationale__: The objective is to identify special input ports like clock(s), reset(s) and verify that they are written first to any other signals declaration in an entity.

__Detailed Description__: With the help on the clock identification tool (see [Clock identification](ToolsDescription/#clocks-identification-feat_fn15) ) and the reset identification tool (see [Reset identification](ToolsDescription/#reset-identification-feat_fn18)), the declarations of clock and reset ports within entities are listed. Then their order of declaration is compared with the order of other types of ports. 
The order of clock and reset declarations does not matter as long as they are prior to any other declaration.

Below are examples of detected cases:

entity STD_01700 is <br>
port (<br> &nbsp;&nbsp;&nbsp;i_clk   : in std_logic; -- no error<br> &nbsp;&nbsp;&nbsp;i_reset : in std_logic;     -- no error<br> &nbsp;&nbsp;&nbsp;i_data  : in  std_ulogic_vector(1 downto 0);<br> &nbsp;&nbsp;&nbsp;o_flag  : out std_ulogic_vector(7 downto 0)<br>  );<br> end STD_01700;

entity STD_01700 is <br> port (<br> &nbsp;&nbsp;&nbsp;i_reset : in std_logic; -- no error<br> &nbsp;&nbsp;&nbsp;i_clk   : in std_logic; -- no error<br> &nbsp;&nbsp;&nbsp;i_data  : in  std_ulogic_vector(1 downto 0);<br> &nbsp;&nbsp;&nbsp;o_flag  : out std_ulogic_vector(7 downto 0)<br>  );<br> end STD_01700;

entity STD_01700 is <br> port (<br> &nbsp;&nbsp;&nbsp;i_data  : in  std_ulogic_vector(1 downto 0);<br> &nbsp;&nbsp;&nbsp;i_clk   : in std_logic; -- error<br> &nbsp;&nbsp;&nbsp;i_reset : in std_logic; -- error<br> &nbsp;&nbsp;&nbsp;o_flag  : out std_ulogic_vector(7 downto 0)<br>  );<br> end STD_01700;

entity STD_01700 is <br> port (<br> &nbsp;&nbsp;&nbsp;i_reset : in std_logic; -- no error<br> &nbsp;&nbsp;&nbsp;i_data  : in  std_ulogic_vector(1 downto 0);<br>&nbsp;&nbsp;&nbsp;i_clk   : in std_logic; -- error<br>  &nbsp;&nbsp;&nbsp;o_flag  : out std_ulogic_vector(7 downto 0)<br>  );<br> end STD_01700;| FAIL|

__Limitations__: The rule does not support `global enable` signals. Therefore those signals are not considered as special ports and will not be analyzed during the rule execution.

[Top](#list-of-rules)

---
## Reset sensitivity level (STD_03600)

__Rationale__: The objective is to check that all reset sources uses the same activation level. The detection must be done per entity and per VLSI project.

__Detailed Description__:  Search Reset VHDL elements in VLSI project with [Reset identification](ToolsDescription/#reset-identification-feat_fn18) function, and verify that the reset signals are always used with the same activation level in each file. When reset sources are used on 2 different levels, a violation report is built showing the different usage of all reset sources in the file.

The same detection mechanism is done at VLSI project level. When reset sources are used on different levels between entities, then a violation report is done and all files using reset sources are reported with the corresponding level.

__Limitations__: none at this level

[Top](#list-of-rules)

---
## Synchronous elements initialization (STD_03800)

__Rationale__: The objective is to return uninitialized registers so that user can add the initialization for this registers.

__Detailed Description__: with the help of the [Registers identification](ToolsDescription/#registers-identification-feat_reg_prj) function, a report is built containing all registers of VLSI project and with the help of the [Reset identification](ToolsDescription/#reset-identification-feat_fn18) function, a report is built containing all synchronous process of VLSI project. 2 possible cases may be identified: registers are initialized but not used and registers are not initialized but used, these cases are reported for the users.

__Limitations__: none at this level, see parent for any limitation.

[Top](#list-of-rules)

---
## Clock reassignment (STD_04500)

__Rationale__: The objective is to check that clock signal does not reassign to another signal.

__Detailed Description__: Search Clock Source elements in VLSI project with [Clock per project](ToolsDescription/#clock-per-project-feat_clk_prj)  function, and verify that clock sources are not issued of an assignment. This is symbolized with statement "<=". There should only one element on the right of "<=" symbol.

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Clock domain number in the design (STD_04600)

__Rationale__: The objective is to check that the number of clock source in VLSI project corresponds to the expectations of the user.

__Detailed Description__: with the help of the [Clock per project](ToolsDescription/#clock-per-project-feat_clk_prj) function, a report is built containing all clock sources of VLSI project. A violation report is built showing all clock sources when this number is higher than the number of expected clock source.

__Parameters__: This rule accept only 1 parameter of type `IntParam`.

__Limitations__: at this level none, see parent for any limitation.

[Top](#list-of-rules)

---
## Number of clock domains per module (STD_04700)

__Rationale__: The objective is to check that the number of clock sources in each file corresponds to the expectations of the user.

__Detailed Description__: with the help of the [Clock per project](ToolsDescription/#clock-per-project-feat_clk_prj)  function, a report is built containing all clock sources of VLSI project and with the help of the [Clock identification](ToolsDescription/#clocks-identification-feat_fn15) function, a report is built containing all clocks per files with the associated clock source. Rule Checker can build a temporary table with the number of clock source for each file, and a violation report is built showing all clock sources per file when this number is higher than the number of expected clock source.

__Parameters__: This rule accept only 1 parameter of type `IntParam`.

__Limitations__: at this level none, see parent for any limitation.

[Top](#list-of-rules)

---
## Clock edge sensitivity (STD_04800)

__Rationale__: The objective is to check that for each clock source that there is only one edge detection mechanism used. The detection must be done per entity and per VLSI project.

__Detailed Description__:  Search Clock VHDL elements in VLSI project with [Clock identification](ToolsDescription/#clocks-identification-feat_fn15) function, and verify that clock are always used with the same edge (falling edge or rising edge) in each file. When a clock source is used on 2 different edges, a violation report is built showing the different usage of the concerned clock source in the file.

The same detection mechanism is done at VLSI project level. When a clock source is used on different edges between entities, then a violation report is done and all files using the concerned clock source are reported with the corresponding edge.

__Limitations__: none at this level.

[Top](#list-of-rules)

---
## Sensitivity list for synchronous process (STD_05000)
__Rationale__: The objective is to verify that asynchronous resets and clocks are correctly declared in the sensitivity list so there is no misbehavior while simulating the design.

__Detailed Description__: 

* With the help on the clock identification tool (see [Clock identification](ToolsDescription/#clocks-identification-feat_fn15) ) and the reset identification tool (see [Reset identification](ToolsDescription/#reset-identification-feat_fn18)), the clocks and asynchronous resets for each synchronous process are identified.
* With the help of AST from ZamiaCad, all the elements of the sensitivity list of the synchronous processes are identified.
* Then, a comparison is done between clocks/resets list and sensitivity elements list.
* A violation report is automatically generated when there is not a complete match between both lists.
  * When there are fewer elements in sensitivity list, it means that the missing element is used in process but not defined in sensitivity list.
  * When there are more elements in sensitivity list, it means that the defined elements in sensitivity list are not used in process.
  
__Limitations__: at this level none, see parent for any limitation.

[Top](#list-of-rules)

---
## Sensitivity list for combinational process (STD_05300)

__Rationale__: The objective is to verify that all inputs of combinational processes are correctly declared in the sensitivity list so there is no misbehavior while simulating the design.

__Detailed Description__:  

* With the help on tool [Input of combinational process](ToolsDescription/#input-of-combinational-process-feat_comb_input), all the inputs for all the combinational processes are identified.
* With the help of AST from ZamiaCad, all the elements of the sensitivity list of the asynchronous processes are identified.
* Then, a comparison is done between inputs list and sensitivity elements list.
* A violation report is automatically generated when there is not a complete match between both lists.
  * When there are fewer elements in sensitivity list, it means that the missing element is used in process but not defined in sensitivity list.
  * When there are more elements in sensitivity list, it means that the defined elements in sensitivity list are not used in process.

__Limitations__: at this level none, see parent for any limitation.

[Top](#list-of-rules)

---
## Range for integers (STD_05900)

__Rationale__: Integer types are constrained in size. The integer must be delimited by using range keyword.

__Detailed Description__: The `range` VHDL keyword specifies a range of values allowed for an integer. A range is static when its bounds can be calculated during compilation and elaboration phase. Overflow of a range raises an error during simulation.

__Limitations__: Only ports, signals and variables are verified for constrained integer range. Arrays, types and subtypes, record types are not checked.

[Top](#list-of-rules)

---
## Unsuitability of variables in RTL design (STD_06300)

__Rationale__: VHDL signal is the object used to describe an electrical wire connection or a register. VHDL signal is the way to have
a communication between VHDL processes, whereas variable were meant to store a value inside a VHDL process. A variable is assigned without any delay whereas signal assignment lead to an event after a delta delay. This difference can induce design errors or simulation and synthesis mismatch.

__Detailed Description__: All variable decalrations are listed. Only those included in a process declaration bloc raise an error.

__Limitations__: None.

[Top](#list-of-rules)

---
## Unsuitability of signal initialization in declaration section  (STD_06800)

__Rationale__: The objective is to check that no signal is initialized inside the declaration section.

__Detailed Description__:  Search for signals declaration inside every architectures of PLD project. Verify that no signal is initialized. In case of initialization, just after the type declaration, the initialization value is written with following format ":= INIT_VALUE;" where INIT_VALUE depends on the types of the declared signal.  
To search of signals declaration, the native parser from ZamiaCad is used.  
Then it consists in going to declaration line for every signal.
Declaration happens between name of architecture (architecture logic of mult is) and begin.  
For example, errors will be raised for lines 55 and 56 in the following file:

[[/features/resources/STD_06800/example.png]]

__Limitations__: none at this level.

[Top](#list-of-rules)

