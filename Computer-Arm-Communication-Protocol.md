# Format
The format of a command is such:

**[Control byte][Value(s)]...**

## Control Codes and their values
[//]: # (https://www.tablesgenerator.com/markdown_tables)

| Value | Action            | Argument Count | Argument Values         | Description                                                                                                                                             |
|-------|-------------------|----------------|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0     | (Ignored)         | 0              | None                    | This is to be ignored for the sake of differentiating between receiving data                                                                            |
| 1     | Set Motor Voltage | 2              | byte [Motor], byte [%V] | This is specifically for configuring motors (not servos) via sending a zero indexed motor value and then a byte representing a motor voltage percentage |