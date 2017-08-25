Earlier, in Level 0, you copy-pasted the immortal Hello World program. In this level, we will explain how string printing works.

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

Explanation:

* `ue` is the command "write the following null-terminated character string to the terminal".
   * `ue` prints either a string or a stack. For our purposes, we use a string.
* `y` denotes the beginning of a string (in this context -- vowels are intricately context specific).
* What follows is a null-terminated string of numbers mapping to ASCII values.

How do you represent numbers in Vowels? Encode them in base five, of course! Use the substitutions in this table:

| e | a | o | i | u |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

Why are they not in alphabetical order, you ask? Excellent question. That is a design decision for which Ethan Howell, and he alone, will one day face the judgment and wrath of Almighty God.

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

To print an arbitrary string, simply:
1. Look up the ASCII codes for each character in the string.
2. Convert the codes to base five.
3. Encode each digit of the base five number into its corresponding letter.

Suffice it to say that printing strings is generally not worth the effort.