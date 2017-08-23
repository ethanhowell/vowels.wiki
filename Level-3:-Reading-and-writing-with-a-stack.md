So far, we haven't dealt with common programming concepts such as data structures and variables. Vowels has two data structures -- registers, which hold a single value, and stacks, which hold multiple values.

The only data type that can be stored in registers and stacks is the one true BYTE. A byte can take many forms, but can always be represented by a single number from 0-255. As you saw in the last level, these correspond to letters and symbols using the ASCII format.

One day, Vowels may enjoy full UTF-8 support. But that day is not today. Or any time in the near future.

***

## Working with registers

There are three registers available for your use as a Vowels uber-coder: I, O, and U.

To copy a value into a register, use the `ee[from][to]` command. Remember that numbers are represented with base-5, prefixed by `y`. 

This is how you would copy the number 5 into register I, and print it to the screen:

    ee yeeae i
    uo i

Copying values is the only data operation you can do with a register.

## Working with stacks

There are two stacks in the Vowels runtime: A and E.

In this example, we will copy the numbers 1 through 5 onto stack A.

    ee yeeea a
    ee yeeeo a
    ee yeeei a
    ee yeeeu a
    ee yeeae a

The copy command is used the same way for stacks and registers. When the destination is a stack, it performs a `push`, copying the value onto the top of the stack.

Unfortunately, there is no way to check if a stack is empty. To print these values, do the "Write Number" command (`uo`) five times. Each time, `uo` will automatically pop off the top value for you.

    uoa
    uoa
    uoa
    uoa
    uoa

If you try to pop an element off of an empty stack, a runtime error occurs.

Stacks are much more useful than registers. Here are other operations you can do on a stack:

1. Duplicate the top element and push it onto the stack: `ea[stack]`
2. Swap the top two elements of a stack: `ei[stack]`
3. Pop the top element off of the stack (without reading the value): `eo[stack]`
4. Rotate the top three elements of a stack: `eu[stack]`

***

If you have understood all of the examples so far, you are now roughly half of the way to Vowels mastery!