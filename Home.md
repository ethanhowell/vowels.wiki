# The Vowels Programming language
Vowels is a new, esoteric programming language where the only valid symbols are the English vowels (a, e, i, o, u, y -- case insensitive).

# Structure
The basic structure of a Vowels command is `[command][subcommand][destination]`. Most commands adhere very closely to that structure, although some differ slightly. 

## Commands
Vowels contains 5 different command groups: Arithmetic, Data Juggling, Blocks, End Blocks, and Input/Output.

### Arithmetic
The vowel `a` begins an arithmetic command. There are 6 sub-commands:
#### Addition
_Syntax: `[arithmetic][addition][stack]`_

The vowel `a` marks an addition command. This command pops the top 2 elements off the destination stack, adds them, stores any overflow in the Overflow Status Register, and pushes the sum back to the stack.
#### Subtraction
_Syntax: `[arithmetic][subtraction][stack]`_

The vowel `e` marks a subtraction command. This command pops the top 2 elements off the destination stack, subtracts the top elements from the second element, stores any underflow in the Underflow Status Register, and pushes the difference back to the stack.
#### Bitwise AND
_Syntax: `[arithmetic][and][stack]`_

The vowel `i` marks a bitwise AND command. This command pops the top 2 elements off the destination stack, bitwise ANDs them together, and pushes the result back to the stack.
#### Boolean NOT
_Syntax: `[arithmetic][not][stack]`_

The vowel `o` marks a boolean NOT command. This command pops the top element off the destination stack and pushes either 1 if the element was equal to 0, or 0 otherwise.
#### Bitwise OR
_Syntax: `[arithmetic][or][stack]`_

The vowel `u` marks a bitwise OR command. This command pops the top 2 elements off the destination stack, bitwise ORs them together, and pushes the result back to the stack.
#### Bitwise XOR
_Syntax: `[arithmetic][xor][stack]`_

The vowel `y` marks a bitwise XOR command. This command pops the top 2 elements off the destination stack, bitwise XORs them together, and pushes the result back to the stack.

### Data Juggling
The vowel `e` begins a data juggling command. There are 5 sub-commands:
#### Duplicate
#### Copy
#### Swap
#### Pop
#### Rotate

### Block
The vowel `i` begins a block command. There are 2 types of commands:
#### If
#### While

***

In addition, each type of command has 6 sub-commands:
#### Not Equal to Zero
#### Equal to Zero
#### Negative
#### Positive
#### Not Positive
#### Not Negative

### End Block
The vowel `o` marks the end of a block.

### Input / Output
The vowel `u` begins an I/O command. There are 4 sub-commands:
#### Read Character
#### Write String
#### Write Character
#### Write Number

### End of Program
Anytime the vowel `y` appears as a command (or the End of File) the interpreter stop interpreting. This allows the programmer to insert comments using vowels at the end of the program.

## Destinations
There are 4 categories of destination arguments- Stacks, Registers, Status Registers, and Numbers:
### Stacks
### Registers
### Status Registers
### Numbers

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
## Cat.vw
	ieeyyu
	uae
	uie
	o
	y
