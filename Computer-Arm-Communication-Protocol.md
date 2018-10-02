# Format
The format of a command is such:

**[Control byte][Value(s)]...**

Given the nature of serial communication in general we are limited by several things:
* We can only send bytes (although there are workarounds for higher width values) which means that our communication codes are limited to a maximum value of 255 
* With the "fire hose of data" that is serial communication we cannot use value 0 for a control code as there isn't any way of discerning between sending no data and a command 
    * Not to mention gaps between commands may send too many null chars and in turn "unalign" commands 


## Current Control Codes and their values
[//]: # (https://www.tablesgenerator.com/markdown_tables)

| Value | Action            | Argument Count | Argument Values         | Description                                                                                                                                             |
|-------|-------------------|----------------|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0     | (Ignored)         | 0              | None                    | This is to be ignored for the sake of differentiating between receiving data and no data being sent                                                     |
| 1     | Set Motor Voltage | 2              | byte [Motor], byte [%V] | This is specifically for configuring motors (not servos) via sending a zero indexed motor value and then a byte representing a motor voltage percentage |