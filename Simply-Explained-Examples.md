This page contains simple examples of valid Vowels programs, with an explanation of how they work.

Remember that most Vowels commands follow the structure `[command][subcommand][destination]`, though some commands have their own different structure (for example, while loops).

## Single Character Input & Output

    uaa
    uia

Waits for keyboard input from the user. When <enter> is pressed, the first character inputted is printed back.

1. ua -> Read character
2. a  -> into stack A
3. ui -> Write character
4. a  -> from stack A

Now let's wrap it in a while loop!

## Infinite Loop Input & Output

    ieeyyu
      uaa
      uia
    o

Does the some as above, but loops until the user inputs `ctrl+D` (EOF).

1. ie -> While
2. e -> not equal to zero
3. yyu -> the status register u
4. uaa -> Read character into stack A
5. uia -> Write character from stack A
6. o -> End of while block.

This prints out the entire input string, rather than just the first character! Why?

Stack A reads from the standard input buffer (stdin). When the user inputs characters into your program, they are _appended_ to the standard input buffer. The while loop in this program churns through stdin until it hits the EOF character. So, it will print out every value from the buffer until the end.

