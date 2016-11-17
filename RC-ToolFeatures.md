# Clocks Identification (SRS_REQ_FEAT_FN15)

__Rationale__: The objective is to identify all clock signals in a VLSI project.

__Detailed Description__: Clocks are detected according to the definition given by the IEEE standard. This covers the following use cases:

The criteria for detecting clock are:

* Clock signal detection is done inside “process”
* The following expressions shall represent a rising edge clock
  * `RISING_EDGE(clk_signal_name)`
  * `clk_signal_name = '1' and clk_signal_name'EVENT`
  * `clk_signal_name'EVENT and clk_signal_name = '1'`
  * `clk_signal_name = '1' and not clk_signal_name'STABLE`
  * `not clk_signal_name'STABLE and clk_signal_name = '1'`
* The following expressions shall represent a falling edge clock
  * `FALLING_EDGE(clk_signal_name)`
  * `clk_signal_name = '0' and clk_signal_name’EVENT`
  * `clk_signal_name’EVENT and clk_signal_name = '0'`
  * `clk_signal_name = '0' and not clk_signal_name'STABLE`
  * `not clk_signal_name’STABLE and clk_signal_name = '0'`

The VHDL TOOL shall be able to detect different clocks per process.

__Limitations__: The VHDL TOOL is only capable to detect clocks inside process. At this stage of progress, it is not possible to detect sources (eg PLL) and sinks (eg gated clock) of those clocks.

Furthermore, the VHDL TOOL does not detect clocks when they are combined with additional combinatory.

In this example the clock signal clk_A isn’t detected:

```python
P_TEST2 : process(clk_A, A_reset, B_reset)
begin
   	if A_reset='0' then 
         clk_selA_int <= '0';

	elsif falling_edge(clk_A) and B_reset='0' then
        clk_selA_int <= '0';
	end if;
end process;	
```

The clocks are attached to process not registers at this stage of progress.

# Reset Identification (SRS_REQ_FEAT_FN18)

__Rationale__: The objective is to identify all asynchronous reset signals in a VLSI project.

__Detailed Description__:  Asynchronous reset detection is done according to the following sequence:

* Detect process of type synchronous. Such a process involves a clock signal.
* Identify asynchronous reset by searching any signal declared in condition statement out of the “if…end if” statement involving the clock signal.

__Limitations__: The resets are attached to process not registers at this stage of progress.

# Package/Library Identification (SRS_REQ_FEAT_FN19)

__Rationale__: The objective is to make an exhaustive list of declared libraries so that to identify which libraries are standard ones (IEEE) and which are custom ones developed especially for the project.

__Detailed Description__:  The VHDL TOOL shall report the libraries declared in all VHDL files of the VLSI project.

__Limitations__: None.

