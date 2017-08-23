In this level, we cover basic arithmetic and if blocks.

Suppose you want to compare two numbers together, and do something if one number is smaller than the other. In a lesser language, like C or Java, you would write:

    if (a < b) {
        // do something
    }

In the Vowels programming language, such a complex task is not made readily available for the casual user.

Because there is no built in boolean comparison construct (less than, greater than, equal to), we use arithmetic to subtract the two values, and branch if there is underflow -- in other words, evaluate the block when the second-to-top value on the stack minus the top value on the stack is less than zero.

Let's write a program that accepts a single character as input, prints the string "UPPER" if the character is an upper case letter, or prints the string "lower" if the character is a lower case letter.

Consider the following code example:

    ee yeoou a
    ua a
    ae a
    ia a yyo
      ue y eioe eiae eiae eoiu eiao eeee
    o

* `ee` Copy
* `yeoou` the number 64 (one less than ASCII 'A')
* `a` onto stack A.

* `ae` Do [subtraction](/ethanhowell/vowels/wiki#subtraction) on the top two elements
* `a` of stack A.

* `ia` Execute this block if
* `a` not equal to zero
* `yyo` the underflow status register (status register O).

* `ue` Print to screen
* `y` the string
* `eioe eiae eiae eoiu eiao eeee` "UPPER".

* `o` End the block.

Wow, that was exhausting! But our program barely does what we want it to do yet. Currently, it prints the string "UPPER" if the ASCII code for the character is 65 or greater. But we should also add a check to see if the character is ASCII 90 or lower ('Z').

So we need to re-use our input character. Where is it? _It was consumed in the subtraction operation._ We need to store the input character into a register, so we can use it later in the program.

Here is an incrementally improved version of the program:

    ee yeoou a
    ua i
    ee i a
    ae a
    ia a yyo
      ee i a
      ee yeiia a
      ae a
      ia a yyo
        ue y eioe eiae eiae eoiu eiao eeoe eeee
      o
    o

This uses very similar logic to check if the inputted value is less than 91 (ASCII 'Z').

Vowels unfortunately does not have a boolean AND operator, so we have to use nested "if" blocks for our complex conditions.

Now, add a similar block to check if the input character is a lower case letter. Altogether, your program looks like this:

    ee yeoou a
    ua i
    ee i a
    ae a
    ia a yyo
      ee i a
      ee yeiia a
      ae a
      ia a yyo
        ue y eioe eiae eiae eoiu eiao eeoe eeee
      o
    o
    
    ee yeiua a
    ee i a
    ae a
    ia a yyo
      ee i a
      ee yeuui a
      ae a
      ia a yyo
        ue y euai euoa euiu euea euou eeoe eeee
      o
    o

Great! If you don't currently wear glasses, you should consider getting your eyes checked from all the squinting you just did. Vowels is a demanding language.