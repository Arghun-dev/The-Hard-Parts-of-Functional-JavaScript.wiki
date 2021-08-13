What happens  when javascript runs my code ?

```js
const num = 3;
const multiplyBy2 = (inputNumber) => {
  const result = inputNumber * 2;
  return result;
}
const name = "arghun";
```

Code is saved (defined) in functions - to be run later

As soon as we start running our code, we create a global execution context

- Thread of execution (parsing and executing the code line after the line)

- Live memory of variables with data (known as a Global Variable Environment)

**these two things together are all you need really to run JavaScript, a place to store stuff and proccessing power to go through the code line by line, the thread of execution.** => They're known together as an `execution context`.

`context` is a space to do something, well, to space to execute my code. => this known as `global execution context` when we start running all of our code. and by the way, anything in its memory is available for the whole rest of the application. This is in contrast to the `local execution context`, which is the mini version of `global execution context` that we create when we run a **function**, because what a function is a mini program, but a mini program. People actually call it a sub program.

when JavaScript runs our code, two things I said it does, one saving data, saving stuff, Well, JavaScript, therefore, needs a store of data in which we store stuff in memory.


## Running / Calling / invoking a function

this is not the same as defining a function

```js
const num = 3;
const multiplyBy2 = (inputNumber) => {
  const result = inputNumber * 2;
  return result;
}
const output = multiplyBy2(num);
const newOutput = multiplyBy2(10);
```

**Do we know in this point of `output` what to store in output at this point? Does JavaScript know what to store?**

Not Yet. because that right hand side is unfinished business. It's an expression that needs to be sent away to be executed, and we got to get an output from it, a returned value. We're gonna go and run that code of that function, and that mini-program that little mini app, the `multiplyBy2 function`, is gonna give us an output, some data, which will then be stored into the output.

So at the step of `const output = multiplyBy2(num);` the `output` is now `uninitialized`, we don't even give it a value yet. it's `blank`.

Now we're going to run line `const output = nultiplyBy2(num)`

**Q: What symbols tell me that I've gotta go and run `multiplyBy2` here?** => `() : parenthesis` and now JavaScript sees the `()` and is going to execute the function.\

As I already mentioned when we execute a function, we create a little mini-app to execute it, it's got a memory and it's got the thread. **So we only got one thread, we can only do one thing at a time in JavaScript, when we execution function => to do it it's gonna create an `execution context` and inside `local execution context`, a little mini-local memory just for storing stuff**

```js
const num = 3;
const multiplyBy2 = (inputNumber) => {
  const result = inputNumber * 2;
  return result;
}

const output = multiplyBy2(num);
const newOutput = multiplyBy2(10);
```

Now execution of inside body of function: 

1. We create result and we assign to it `inputNumber * 2` which is `6`.

2. And finally, we `return result` => what's actually happens here, is JavaScript holds `return` for now, because it doesn't know what to return. and finally it puts the result to the output in the memory.

Finally, thread of execution comes out of this function, we exit it. => **this whole function is now deleted, it's local memory's deleted.**

Actually the way JavaScript works is, when the functions output comes out, that little bit there running of multiplyBy2 with the input of 3, actually `turns into` before we move on from that line, turns into the output.

next line where we declared `newOutput` is the returned value.

What do we need to execute a function? We need a brand new => `execution context`