Now we turn to the classic Hello World program! I am aware that it is our tradition to start with this program first, but I have made an exception here because of how tedious and difficult to understand the program is. Printing strings is not an easy task to understand in the Vowels language.

Here is the program:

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

The concept is relatively simple but hard to execute:

* `ue` is the command "write the following null-terminated character string to the terminal".
   * `ue` prints either a string or a stack. For our purposes, we use a string.
* `y` denotes the beginning of a string (in this context -- vowels are intricately context specific).
* What follows is a null-terminated string of numbers mapping to ASCII values.

How do you represent numbers in Vowels? Encode them in base five, of course! Use the substitutions in this table:

| e | a | o | i | u |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

The string representation of "Hello, World!\n" is shown in this table:

| .vw  |  b5  | dec | asc |
|------|------|-----|-----|
| eouo | 0242 | 72  | H   |
| euea | 0401 | 101 | e   |
| euai | 0413 | 108 | l   |
| euai | 0413 | 108 | l   |
| euoa | 0421 | 111 | o   |
| eaiu | 0134 | 44  | ,   |
| eaao | 0112 | 32  | spc |
| eioo | 0322 | 87  | W   |
| euoa | 0421 | 111 | o   |
| euou | 0424 | 114 | r   |
| euai | 0413 | 108 | l   |
| eeoe | 0020 | 10  | \n  |
| eeee | 0000 | 0   | nul |

Suffice it to say that printing strings is, generally speaking, Not Worth Your Time.