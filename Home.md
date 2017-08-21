Vowels is a new, esoteric programming language where the only valid symbols are the English vowels (a, e, i, o, u, y -- case insensitive).

This page contains the reference documentation. For a gentler introduction to the language, read one or more of the walkthroughs in the sidebar.

Table of Contents
=================

      * [Structure](#structure)
      * [Commands](#commands)
         * [Arithmetic](#arithmetic)
            * [Addition](#addition)
            * [Subtraction](#subtraction)
            * [Bitwise AND](#bitwise-and)
            * [Boolean NOT](#boolean-not)
            * [Bitwise OR](#bitwise-or)
            * [Bitwise XOR](#bitwise-xor)
         * [Data Juggling](#data-juggling)
            * [Copy](#copy)
            * [Duplicate](#duplicate)
            * [Swap](#swap)
            * [Pop](#pop)
            * [Rotate](#rotate)
         * [Block](#block)
            * [If](#if)
            * [While](#while)
            * [Not Equal to Zero](#not-equal-to-zero)
            * [Equal to Zero](#equal-to-zero)
            * [Negative](#negative)
            * [Positive](#positive)
            * [Not Positive](#not-positive)
            * [Not Negative](#not-negative)
         * [End Block](#end-block)
         * [Input / Output](#input--output)
            * [Read Character](#read-character)
            * [Write String](#write-string)
            * [Write Character](#write-character)
            * [Write Number](#write-number)
         * [End of Program](#end-of-program)
      * [Destinations](#destinations)
         * [Stacks](#stacks)
         * [Registers](#registers)
         * [Status Registers](#status-registers)
            * [Stack A Size](#stack-a-size)
            * [Stack E Size](#stack-e-size)
            * [Overflow](#overflow)
            * [Underflow](#underflow)
            * [EOF](#eof)
         * [Numbers](#numbers)
      * [Sample Programs:](#sample-programs)
         * [HelloWorld.vw](#helloworldvw)
         * [Cat.vw](#catvw)

## Structure
The basic structure of a Vowels command is `[command][subcommand][destination]`. Most commands adhere very closely to that structure, although some differ slightly. 

## Commands
Vowels contains 5 different command groups: Arithmetic, Data Juggling, Blocks, End Blocks, and Input/Output. _(Note: in all examples, the top of the stack is at the end, e.g., if the stack is `A B C`, then `C` is the top.)_

### Arithmetic
The vowel `a` begins an arithmetic command. There are 6 sub-commands:
#### Addition
_Syntax: `aa[stack]`_

The vowel `a` marks an addition command. This command pops the top 2 elements off the destination stack, adds them, stores any overflow in the Overflow Status Register, and pushes the sum if there was no overflow, or 255 otherwise, back to the stack. The value of the top of the stack plus the value of the Overflow Register is the sum.

Example:  
Stack A: `1 2 3`  
Command: `aaa`  
Stack A: `1 5`  
#### Subtraction
_Syntax: `ae[stack]`_

The vowel `e` marks a subtraction command. This command pops the top 2 elements off the destination stack, subtracts the top elements from the second element, stores any underflow in the Underflow Status Register, and pushes the difference if there was no underflow, or 0 otherwise, back to the stack. The value of the top of the stack minus the value of the Underflow Register is the difference.

Example:  
Stack A: `1 2 3`  
Command: `aea`  
Stack A: `1 0`  
Underflow Register: `1`  
#### Bitwise AND
_Syntax: `ai[stack]`_

The vowel `i` marks a bitwise AND command. This command pops the top 2 elements off the destination stack, bitwise ANDs them together, and pushes the result back to the stack.

Example:  
Stack A: `1 2 3`  
Command: `aia`  
Stack A: `1 2`  
#### Boolean NOT
_Syntax: `ao[stack]`_

The vowel `o` marks a boolean NOT command. This command pops the top element off the destination stack and pushes either 1 if the element was equal to 0, or 0 otherwise.

Example:  
Stack A: `1 2 3`  
Command: `aoa`  
Stack A: `1 2 0`  
#### Bitwise OR
_Syntax: `au[stack]`_

The vowel `u` marks a bitwise OR command. This command pops the top 2 elements off the destination stack, bitwise ORs them together, and pushes the result back to the stack.

Example:  
Stack A: `1 2 3`  
Command: `aua`  
Stack A: `1 3`  
#### Bitwise XOR
_Syntax: `ay[stack]`_

The vowel `y` marks a bitwise XOR command. This command pops the top 2 elements off the destination stack, bitwise XORs them together, and pushes the result back to the stack.

Example:  
Stack A: `1 2 3`  
Command: `aya`  
Stack A: `1 1`  

### Data Juggling
The vowel `e` begins a data juggling command. There are 5 sub-commands:
#### Copy
_Syntax: `ee[stack | register | status register | number][stack | register]`_

The vowel `e` marks a copy command. This command takes the value of the first destination (or the top element of the stack, error if stack is empty) and copies it to the second destination (pushes it to the stack, sets the register's value).

Example:  
Stack A: `1 2 3`  
Command: `eeyeeeua`  
Stack A: `1 2 3 4`  

#### Duplicate
_Syntax: `ea[stack]`_

The vowel `a` marks a duplicate command. This command duplicates the top element of the stack. It is identical to the `[data][copy][stack][stack]` where the stacks are the same. If the stack is empty, a runtime error occurs.

Example:  
Stack A: `1 2 3`  
Command: `eaa`  
Stack A: `1 2 3 3`  

#### Swap
_Syntax: `ei[stack]`_

The vowel `i` marks a swap command. This command swaps the top 2 elements of the stack. If the stack's size is less than 2, a runtime error occurs.

Example:  
Stack A: `1 2 3`  
Command: `eia`  
Stack A: `1 3 2`  

#### Pop
_Syntax: `eo[stack]`_

The vowel `o` marks a pop command. This command pops the top element off the stack. If the stack is empty, a runtime error occurs.

Example:  
Stack A: `1 2 3`  
Command: `eoa`  
Stack A: `1 2`  

#### Rotate
_Syntax: `eu[stack]`_

The vowel `u` marks a rotate command. This command rotates the top 3 elements of the stack. If the stack's size is less than 3, a runtime error occurs.

Example:  
Stack A: `1 2 3`  
Command: `eua`  
Stack A: `2 3 1`  


### Block
_Syntax: `i[block-type][condition][stack | register | status register]`_

The vowel `i` begins a block command. There are 2 types of commands:
#### If
The vowel `a` marks an if command. The following code block executes once, depending on the value of the conditional.
#### While
The vowel `e` marks an while command. The following code block executes as long as the conditional evaluates to true.

***

In addition, each type of command has 6 conditions:
#### Not Equal to Zero
Represented by the vowel `a`. The conditional evaluates to true if the value of the destination is not 0.
#### Equal to Zero
Represented by the vowel `e`. The conditional evaluates to true if the value of the destination is 0.
#### Negative
Represented by the vowel `i`. The conditional evaluates to true if the most significant bit of the destination is set.
#### Positive
Represented by the vowel `o`. The conditional evaluates to true if the most significant bit of the destination is not set and the value of the destination is not 0.
#### Not Positive
Represented by the vowel `o`. The conditional evaluates to true if the most significant bit of the destination is not set or the value of the destination is 0.
#### Not Negative
Represented by the vowel `y`. The conditional evaluates to true if the most significant bit of the destination is not set.

### End Block
The vowel `o` marks the end of a block. Every block needs an end, and there cannot be more ends than blocks (it must be balanced).

### Input / Output
The vowel `u` begins an I/O command. There are 4 sub-commands:
#### Read Character
_Syntax: `ua[stack | register]`_

The vowel `a` marks a read command. This command reads the ASCII value of the next inputted character into the stack or register.

Example:  
Stack A: `1 2 3`  
Command: `uaa`  
Input: `4`  
Stack A: `1 2 3 52`  

#### Write String
_Syntax: `ue[stack | string]`_

The vowel `e` marks a write string command. This command writes either a string (which is a `y` followed by integers, end of string is marked by the number 0) or a stack (finds the number 0 closest to the top of the stack and prints off elements from the bottom up, popping as it goes, or if no 0 is in the stack, writes the entire stack to the screen) The ASCII value of the numbers in the stack or string is printed.

Example:  
Stack A: `49 50 51`  
Command: `uea`  
Output: `123`  
Stack A: _`empty`_  

#### Write Character
_Syntax: `ui[stack | register | number]`_

The vowel `i` marks a write character command. This command writes the character corresponding to the ASCII value of the destination.

Example:  
Stack A: `52 48`  
Command: `uia`  
Output: `0`  
Stack A: `52`  

#### Write Number
_Syntax: `uo[stack | register | status register | number]`_

The vowel `o` marks a write number command. This command writes the value of the destination.

Example:  
Stack A: `1 2 3`  
Command: `uoa`  
Output: `3`  
Stack A: `1 2`  


### End of Program
Anytime the vowel `y` appears as a command (or the End of File) the interpreter stop interpreting. This allows the programmer to insert comments using vowels at the end of the program.

## Destinations
There are 4 categories of destination arguments- Stacks, Registers, Status Registers, and Numbers. Each destination has a storage capacity of 8 bits.
### Stacks
There are two stacks: Stack A and Stack E. Each stack is represented by the vowel it corresponds to (e.g., Stack A is represented by the vowel `a`).
### Registers
There are three registers: Register I, Register O, and Register U. Each register is represented by the vowel it corresponds to (e.g., Register I is represented by the vowel `i`).
### Status Registers
There are five status registers, each prefixed by `yy` to mark it as a status register:
#### Stack A Size
Represented by the vowel `a`. Holds the size of Stack A or 255 if the size is greater than or equal to that amount.
#### Stack E Size
Represented by the vowel `e`. Holds the size of Stack E or 255 if the size is greater than or equal to that amount.
#### Overflow
Represented by the vowel `i`. Holds the amount of overflow from the last addition command, initially at 0 (e.g., if 200 and 75 are added, the Overflow Register holds the value 20 (275 - 255, the max value held in storage)). If no overflow occurs, then register has the value 0.
#### Underflow
Represented by the vowel `o`. Holds the amount of underflow from the last subtraction command, initially at 0 (e.g., if 200 is subtracted from 75, the Underflow Register holds the value 124 (-(75 - 200))). If no underflow occurs, then register has the value 0.
#### EOF
Represented by the vowel `u`. Holds a 1 if an end-of-file occurred on a read operation, 0 otherwise.
### Numbers
Prefixed by the vowel `y` (unless the number is part of a string, in that case only the first number is prefixed by that vowel). The next 4 vowels represent the number in base 5 notation, where `e` corresponds to the digit 0, `a` to the digit 1, `o` to the digit 2, `i` to the digit 3, and `u` to the digit 4. If the number is larger than 255, then only the least-significant 8 bits are used to read the number.

## Sample Programs:
### HelloWorld.vw
	ue
	yeouo
	euea
	euai
	euai
	euoa
	eaiu
	eaao
	eioo
	euoa
	euou
	euai
	euee
	eaai
	eeoe
	eeee
	y
### Cat.vw
	ieeyyu
	   uae
	   iaeyyu
	      uie
	   o
	o
	y
