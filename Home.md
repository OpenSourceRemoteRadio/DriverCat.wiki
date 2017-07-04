# Welcome to the DriverCat wiki!
# Update in progress
# Overview
SoC design has DSP, transceiver blocks and other custom logics in the FPGA. HPS acts as a master and configures FPGA memory on request from MATLAB. Software stack running in Linux based SoC interacts with MATLAB over Ethernet and configures FPGA. Code Automation Tool helps generating a framework for MATLAB communication and APIs for configuring/reading FPGA memory and DSP blocks. This tool also generates the Linux Device Driver for each FPGA block. Tool uses the FID (a Macro enabled Excel Worksheet) document for getting register space information for each memory and Device tree for getting base address of each block. Following sections describes the steps to generate code using the tool.

## Editing FID
FID document contains the register space details as in this sample document.

![FID Structure](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/sample_fid.jpg)

FID should have each Qsys component as a worksheet. Sheet name will be the module name of the block. Matching the module name with Qsys component name will be recommended.

![Sheet name](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/sheet_names.jpg)

Each sheet has one or more tables. Each table denotes one Avalon MM interface in the Qsys component. Tables should be named as <Module_Name>_< Resource Name > as shown below where <Resource_Name> is the Avalon MM interface name. For example, consider msgdma module in sample FID

![module](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/msgdma.jpg)

![Table name](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/table_name.jpg)

## Register bit value
Each register in a module has bit definition for bit 31 to bit 0 next to the table. Similar bits should be merged and each bit should be commented with the values to be configured in that bit. If the register bit is a status bit the comment should specify the value and the corresponding status.
Graphical User Interface has been provided for adding/editing register bit configuration and status value details.
* Right click on the register bit and click Define bit command.

![Bit field](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/bit_field.jpg)
