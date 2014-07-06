####Raghav R V ( rvraghav93 ):

#####To Do List for GSoC 14

| Name | Statistics | ![Done](http://www.bankatunion.com/home/fiFiles/static/images/green_check_mark.png) | Links |
|---|---|---|---|
| [Analog Components](#analog-components) | 3 / 5 | |
| [All Digital ICs](#ics) | | |
| [Algorithms](#algorithms) | 2.5 / 7 | |
| [GUI - Workbench](#workbench) | | |
| [GUI - Oscilloscope](#oscilloscope) | | |
| [8085](#microprocessors) | * | |
| [8086](#microprocessors) | | |
| [8051](#microprocessors) | | |
| [GSM Modem](#gsmmodem) | | |
| [Verilog](#verilog) | | |
| [Example Project](#examples) | | |

######Algorithms
* Expression evaluation using Tree parsing [ WIP ]
* Definitive expression class [ Partially implemented before the start of GSoC, Will need some dusting ]
* Unifying the FSM's currently implemented to provide a reusable custom configurable FPGA-like block to set inputs and  get outputs.
* K-Map
* ~~Tree Structure of Connectors~~
* Espresso algorithm for logic minimization
* ~~Multiplication algos~~ [ Not pushed yet ]
* Division algos
* Caching algos

######Analog Components
* ~~Analog to digital conversion ( 4, 8, 16, IEEE32, IEEE64 )~~
* ~~Digital to analog conversion ( 4, 8, 16, IEEE32, IEEE64 )~~
* ~~Analog Buffer Bank ( With attenuation Support )~~
* Signal Generator - Sine, Square, Ramp, TTL, Triangular
* 555 Timer, Resistor, Capacitor, Diode

######ICs
* 7400 Series Completion
* 4000 Series Completion
* Analog To Digital IC 
* Digital To Analog IC

###### WorkBench
* IC tester bench.
* Include docstring support

###### Oscilloscope
* Simple oscilloscope based on matplotlib
* GUI oscilloscope
* ~~ASCII oscilloscope~~

###### Microprocessors
* Modules [ WIP ]
* 8085 [ WIP ]
* 8086
* 8051

###### GSM
* Gsm module capable of communicating with a real GSM Module. 

###### Verilog
* Verilog import 
* Verilog export

###### examples
* IPy Notebook examples for every module. [ Primary version was made. Need to revise to reflect changes to codebase - at end of timeline]
* Sample Project 1
* Sample Project 2