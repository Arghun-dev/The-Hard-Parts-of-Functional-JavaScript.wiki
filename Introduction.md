Let's suppose we have a quiz game we're building!

**Every line of code either saves data to memory (e.g. a user's score) or uses that data (e.g. increases that user's score)**

**But with 1000s of line of code - every line of code can potentially use (and depend) on that data**

**High risk - every time I want to change any line, I have to consider whether it could affect other lines (and when I miss something, I get bugs)**

What is the answer?

The answer has been `functions`

. Reduce the potential impact of any given line to maybe 10 other lines (inside the function)

. But even within a 10 line function, `reasoning` through what each line does is hard - & the code may still have affects outside the function (via global variables)


**Imagine if we could structure our code into individual pieces where almost every single line is self-contained**

- The only thing any given line depends on are inputs (explixitly stated in that very line)

- The only consequences of the line would be its output (explicitly stated in that ver line)

- And each line could get a nice human-readable label for when we use it!

This could transform how we write code, debug it and read about others code.

**But how we could do it?**

It's `Functional Programming`

## Functional programming

**Tiny Functions:** Save every single line (or few lines) as its own function. => We're gonna build up our application from little tiny functions. that only do one or two small tasks, and give those tiny functions nice names, that declare to the reader what those functions do, ensure this little tiny functions have no consequences except on that line. They have no dependency on other lines. And no other lines depend on them besides the very next line to which the output is passed. 

**No consequences except on that line:** Each function's only `consequence` is to have its result given to specifically the next line of code (`function call`) and not to any other lines.

