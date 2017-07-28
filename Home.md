# The Vowels Programming language
Vowels is a new, esoteric programming language where the only valid symbols are the English vowels (a, e, i, o, u, y -- case insensitive).

# Structure
The basic structure of a Vowels command is `[command][subcommand][destination]`. Most commands adhere very closely to that structure, although some differ slightly. 

## Commands
Vowels contains 5 different command groups: Arithmetic, Data Juggling, Blocks, End Blocks, and Input/Output.

## Arithmetic
The vowel `a` begins an arithmetic command. There are 6 sub-commands:
### Addition
### Subtraction
### Bitwise And
### Bitwise NOT
### Bitwise OR
### Bitwise XOR

## Data Juggling
The vowel `e` begins a data juggling command. There are 5 sub-commands:
### Duplicate
### Copy
### Swap
### Pop
### Rotate

## Block
The vowel `i` begins a block command. There are 2 types of commands:
### If
### While

***

In addition, each type of command has 6 sub-commands:
### Not Equal to Zero
### Equal to Zero
### Negative
### Positive
### Not Positive
### Not Negative

## End Block
The vowel `o` marks the end of a block.

## Input / Output
The vowel `u` begins an I/O command. There are 4 sub-commands:
### Read Character
### Write String
### Write Character
### Write Number

## End of Program
Anytime the vowel `y` appears as a command (or the End of File) the interpreter stop interpreting. This allows the programmer to insert comments using vowels at the end of the program.
