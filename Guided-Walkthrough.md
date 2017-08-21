This guide walks you through the Vowels documentation with some examples that you should type in with your own fingers, and run on your own computer.

The Vowels interpreter _**only**_ interprets characters _that are vowels_. Any character that is not a vowel (including whitespace) will not be interpreted in any way. You are free to write Vowels programs as one long, horrific string, or as a file of many, beautifully concise lines.

You may experience some pain upon first viewing a Vowels program, but if you push through, you will soon discover the beauty and simplicity of Vowels' terse syntax.

Remember that most Vowels commands follow the structure `[command][subcommand][destination]`, though some commands have their own different structure (for example, while loops).

## Running your first program

Run these commands in your terminal (assuming you have git installed):
    git clone https://github.com/ethanhowell/vowels.git
    cd vowels
    make

Now save a text file with the name program.vw in that folder with these contents:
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

Now, go back to your terminal, and run `./vowels program.vw`

You should see the text "Hello, world!" printed to the screen.