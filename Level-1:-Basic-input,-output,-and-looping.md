In this level, we cover:
* Reading from standard input
* Writing to standard output
* Basic while loops

## Single Character Input & Output

    uaa
    uia

This program waits for keyboard input from the user. When <enter> is pressed, the first character inputted is printed back.

1. `ua` -> Read character
2. `a ` -> into stack A
3. `ui` -> Write character
4. `a ` -> from stack A

Now let's wrap it in a while loop!

## Infinite Loop Input & Output

    ieeyyu
      uaa
      uia
    o

This does the some as the above program, but loops until the user inputs `ctrl+D` (EOF).

1. `ie ` -> While
2. `e  ` -> not equal to zero
3. `yyu` -> the status register u
4. `uaa` -> Read character into stack A
5. `uia` -> Write character from stack A
6. `o  ` -> End of while block.

The status register u is one of five status registers named by vowels. See the reference docs for an explanation of each. Status registers are prefixed with `yy`. U holds a 1 if EOF occurs on a read operation, and 0 otherwise.

Notice that this prints out the entire input string, rather than just the first character of each input! Why?

Stack A reads from the standard input buffer (stdin). When the user inputs characters into your program, they are _appended_ to the standard input buffer. The while loop in this program churns through stdin until it hits the EOF character. So, it will print out every value from the buffer until the end.

