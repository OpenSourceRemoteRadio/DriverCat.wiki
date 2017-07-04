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

* If the register bit already has a comment that will be loaded as shown below

![Field Description](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/field_description.jpg)

* To add a bit value, enter bit value in binary and corresponding description and click Add. Added value and description pair is shown in the list box below.
* To edit a value pair, double click on the item in the list box. Value and description will be loaded in the text boxes. Edit the value and click Add.
* To remove a value pair, double click on the item and Click Ok button.
* Bit description field describes about the register bit and role. This will be used for code commenting.
* Save the FID workbook.

## Generating Application code
Register details in the FID will be used by the Code Automation Tool for generating application code. Following are the steps:
* Open Code Automation Tool.exe

![GUI](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/cat_gui.jpg)

* Main window has File, Tools and Help menus. Tools -> Options opens the preferences settings. **Project name** should be entered in the text box. This will be used for API prefixing.

![Settings](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/cat_settings.jpg)

Editor options has settings related to code generation. Enable or disable Doxygen comments and configure the tab size.
Click Apply after changing the settings.
* In FID tab, browse and select the FID workbook. Click Parse button to list the modules/sheets in Modules List list box. Observe the Status bar for the status of the current running process in GUI.
* In Modules List box you can select the valid modules/sheets in the selected FID document.

![Fid Parsing](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/fid_parse.jpg)

Click 'Add' to parse each module details.

## View Register and Code
* Once all modules are parsed, switch to **Register **tab to view the parsed information in each module and each register in it.

![Register Tab](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/register_tab.jpg)

* Select the module in Module combo box. All register in selected module will be listed in the Registers list box.
* Double click any register to view the bit details in the selected register. Register Name, address, bit details and structure code for the selected register is shown in the right side of the window.
* You can jump to any register by entering its address in Address text box.
* Double clicking on register bit in the table shows the bit position and code corresponding to the selected bit.

![Module List](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/module_list.jpg)

Hovering on the register bit will show the configuration value and its description.

## View Functions and Code
* Switch to Function tab to view the APIs generated. You can filter the API by register and register bit.

![Functions Tab](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/functions_tab.jpg)

* Double click the function name in List box to view the function code in Text box. NOTE: Adding custom function feature is not implemented and don’t click Add button.

## Command Mapper
Software configures FPGA on request from MATLAB over Ethernet commands. Ether commands from MATLAB will specify to read/write the register address of specified offset in the specified module. Command Mapper tab will let user to view the response function called for each command from MATLAB and lets user to add custom commands and corresponding callback.
* Switch to Command Mapper tab.

![command Mapper](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/command_mapper.jpg)

By default the framework supports set and get command for all modules. Set command writes a register in the module and get command reads the register in the module.
* Cell corresponding to set command and dfd module tells the function needs to be called on receiving this command. Function can be changed using the combo box.

![Command List](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/cm_dropdown.jpg)

To ignore any command select **Select Function** in the combo box.
* Click Update button to save the changes.
* Load Functions button is used to load any custom function that is created. Functions with prototype void <Function_name>(phepta_cmd_pck_header,unsigned short) will be loaded in the combo box.
* Click Add Command button to add custom command. Map the response function for each module.
* Click Clear to clear all entries if needed. Click **File-->Generate** or **Function tab-->Generate** button to create Application code. Browse the directory to save the application code. Output directory will have inc folder that has header files for all modules and src folder that has source files with APIs.< Projefct_name >_Commands.xml file has the list of commands that are added in Command Mapper tab.< Projefct_name >_Definition.xml file has the register details in all modules in xml format. This file will be used in MATLAB for getting address information for each register.

![Generated App files](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/code_gen.jpg)

## Generating Driver code
To generate device driver CAT tool needs Device tree as input. Following are the steps to generate device driver:
* Switch to Drivers tab.
* Click … button next to text box to select the device tree and click Parse.

![DTS Parse](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/drvr_gen.jpg)

* Nodes in the device tree are listed in the tree view box.
* Select the node for which device driver code has to generated.
* To remove selected node, click the node head and click X button.
* Click Generate button in this tab to browse directory for generating driver code.
Output folder has drv folder that has driver and makefile for each module and inc folder that has header files.

![Driver Code](https://github.com/OpenSourceRemoteRadio/DriverCat/blob/master/doc/images/drvr_code.jpg)


