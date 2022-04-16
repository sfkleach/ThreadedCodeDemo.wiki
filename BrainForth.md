An unholy cross between Brainf*ck and Forth.

# Overview

The BrainForth demo continues the evolution of the threaded-code toolchain by separating out the tokeniser as a completely separate tool and enriching the abstract machine with a simplified data-stack, call-stack and runtime dictionary.

To experiment with it, you will need to make the tools brainforth_tokeniser, brainforth_compiler and brainforth_runner. The first two are pure filters, so you use them as shown below. Because this is just a demo, the tools are not installed into your local system!

```sh
% cat star3.bfth | ./brainforth_tokeniser | ./brainforth_compiler > star3.bfth.json
% ./brainforth_runner star3.bfth.json
***
%
```

# Details

This adds the following operators to the base Brainf*ck language:

- `?`    push the value at the current location onto the value stack
- `!`     pop the top of the stack into the current location
- `$`    save the value at the current location and the location onto the call stack, zeroing the location
- `#`    restore the saved value off the call stack into the saved location, popping the call stack
- `:foo` introduce a new function called `foo`
- `foo` call the function named `foo`
- `;`    return from the current function

In addition, we add the ability to define, call and return from user-functions.

- `:foo` introduce a new function called `foo`
- `foo` call the function named `foo`
- `;`    return from the current function

# Examples

The familiar stack operators DUP, ROT, OVER of [Forth](https://en.wikipedia.org/wiki/Forth_(programming_language)) can be implemented as follows:

```
:DUP $ ! ? ? # ;
:ROT $ ! > $ ! > $ ! << ? >> ? < ? < ### ;
:OVER $ ! > $ ! < ? > ? < ? ## ;
```

And here's how to add the top two numbers on the stack:

```
:ADD $ ! > $ ! [ -<+> ] < ? ## ; 
```

And we can also define literal constants. This pushes 42 on the stack. Note that sequences such as <> are guaranteed to be eliminated by the compiler.
```
:42 $>$< >+++++++[<++++++>-] <? ## ;
```

And here's another to push 10 onto the stack:
```
:10 $>$< >+++++[<++>-] <? ## ;
(Alternatively ...)
:10 $ ++++++++++ ? # ;
```

So this is a way of printing 3 asterisks followed by a newline:
```
42 ! . . . 10 ! .
```




