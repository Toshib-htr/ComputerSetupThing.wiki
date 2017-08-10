# "Thing" configuration file  
The configuration file is essential to the operation of this program, seeing as it doesn't have any idea on what to do without it.   
Registry keys aren't useful for this program, seeing how the portable nature of it requires something to move from computer to computer.  
# Syntax
## Table of Contents 
1. [Computer Renaming Options](#computer-renaming-options)
2. [Active Directory Options](#active-directory-options)
3. [Misc. Options](#misc-options)

## Computer Renaming Options  
### Table of Contents  
1. [change\_name](#change_name)
	* [Usage](#usage)
2. [sys\_name](#sys_name)
	* [Usage](#usage-1)
3. [start\_num](#start_num)
	* [Usage](#usage-2)   

### change\_name
Sets wheter or not the computer's name will be changed.  

#### Usage  
Change the computer's name: ``change_name true``  
Don't change the computer's name (default): ``change_name false``  
<hr />

### sys\_name  
Sets the stem of the new system name, the full system name will be the stem with a number after it  

#### Usage 
Set the system name stem to Hello: `sys_name Hello`  
<hr />  

### start\_num  
Sets the starting number for the renaming process (only affects the output to a new CSV file)  

#### Usage  
Set the starting number for a new CSV to X (integer): ``start_num X``
<hr /> 

## Active Directory options  
### Table of Contents  
1. [join\_ADD](#join_add)
	* [Usage](#usage-3)
2. [AD\_name](#ad_name)
	* [Usage](#usage-4)
3. [AD\_uname](#start_num)
	* [Usage](#usage-5)   

### join\_ADD  
Sets wheter or not the computer will join an Active Directory Domain  

#### Usage  
Join an Active Directory: ``join_ADD true``  
Don't Join an Active Directory (default): ``join_ADD false``  
<hr />

### AD\_name  
Sets the name of the Active Directory to connect to  

#### Usage  
Join AD toshib-htr.example: ``AD_name toshib-htr.example``  
<hr />

### AD\_uname  
Sets the username for the connection of the machine to the Active Directory  

#### Usage  
Connect using user toshib-htr on the domain with shortname EX: ``AD_uname EX\toshib-htr``  
<hr />  

## Misc Options

Some to come, ones in place are a bit buggy.
