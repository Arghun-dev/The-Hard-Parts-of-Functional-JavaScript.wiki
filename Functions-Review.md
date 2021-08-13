Now we move on to the beauty of `higher order functions`

Now say what we're doing in these code:

```js
const copyArrayAndMultiplyBy2 = (array) => {
  const output = [];
  for (let i = 0; i < array.length; i++) {
    output.push(array[i] * 2);
  }
  return output;
}

const myArray = [1,2,3];
const result = copyArrayAndMultiplyBy2(myArray);
```

1. We're saving in memory `global context`

inside memory we're saving first `copyArrayAndMultiplyBy2` and assing it to a function.

2. the next, it's gonna be create `myArray` variable and assign it to the`[1,2,3]`

3. the next line we create a variable and assign it to the returned value from execution of the function (we return value of executing `copyArrayAndMultiplyBy2`).


**People that level of communication, if you are finding this earlier stuff a little bit too manageable, focus on the quality and precision of your technical communication, that's the ability to communicate what your code is doing with such precision that somebody else could actually implement it, just by hearing you verbalize it, that is a key feature of a `senior developer` => `I take my understanding of the code base and make it meaningful to people who are not even seeing it yet. that's a real skill.`**

4. So result is declared while we head off and we execute `copyArrayAndMultiplyBy2([1,2,3])` => we create a brand new `execution context` a thread of execution goes in, and in our `local memory` 

the first thing inside local memory we have `parameter` => and it's important to note that, the parameter is not coming in, the parameter is in there waiting, the argument is coming in, the parameter is our placeholder, the label array being filled in with [1,2,3] and that is our argument.

`array: [1,2,3]`

array => parameter

[1,2,3] => argument




# The Problem - Repetitive Functions

another functions example like `copyArrayAndDivideBy2`, `copyArrayAndAdd3`, ... 

Every one of these functions is almost exactly the same. what's the only thing that's changing Arghun? each time between these different functions? Every one of them taking an input array, create a new output array. Loop through the input array to each element, do something different.

**First principle of functions, but also functional programming => `DRY` => save it once, do it again and again**

How? 

if I made my multiplyBy2 function general by leaving a placeholder, so when I ran it, it could take it any number to be multiplyBy2 => we can pass in `additional argument which would be some functionality`

**in JavaScript I can't pass `/2` or `*2` as an argument**

**in JavaScript the only way I can bundle up code to be used later on, to be inserted into another function is to store it in a `Function`**

We can generalize our function so that we can paa in our specific instruction only when we run the `copyArrayAndManipulate` function!

```js
const copyArrayAndManipulate = (array, instructions) => {
  const output = [];
  for (let i = 0; i < array.length; i++) {
    output.push(instructions(array[i]));
  }
  return output;
}

const multiplyBy2 = (input) => input * 2;

const result = copyArrayAndManipulate([1,2,3], multiplyBy2);
```

what are we doing here?

1. first we're declaring `copyArrayAndManipulate` => `copyArrayAndManipulate: fn()` => so we save this function in our memory

2. we're gonna create a label `multiplyBy2` and assing it to a function

3. declare a `constant result` => and we then need ti go and do some work, which is go and invoke, and run the function

`result = copyArrayAndManipulate([1,2,3], multiplyBy2)`

And we're gonna create, in order to run the `copyArrayAndManipulate` code => `a brand new local execution context` with it's own little `local memory`.

and inside that `local memory`

1. the `paramater array` will be assigned the value, which is our `argument` => `[1,2,3]` 

2. the `parameter` (`our placeholder`) => `instructions` is gonna filled in with `argument` of the `Function definition` of `nultiplyBy2`, wherever you see instructions inside of here, know that it is neing filled in with the `code` of `multiplyBy2`, meaning you literally going to throw away the word `instructions` and `multiplyBy2` is going to go in there.

`instructions: multiplyBy2()`

3. then we declare the `output` and we assing it to an empty array and inside that we decalre another function called `multiplyBy2` and it's going to go to the top of `call stack` and every time it's calling the function inside body loop, it's going to create a brand new `execution context` and function calls `returns`, it's going to be deleted and so on...  

**It's beneficial for your undestanding to say, return not output, because that gives you the false impression that it's returning. when I hear output, I'm at least thinking it's label plus the value, it might even be in my head the names of the label, and it definitly doesn't return the label, It doesn't even return the label plus the value, it just uses the referenced output here to evaluate that into a value. And that's what gets returned out.**

# Higher-Order Functions Review

How was this possible?

in JavaScript functions are what's called `first-calss` objects.

Functions in JavaScript = first class objects

They can co-exist with and can be treated like any other javascript objects

I know if i create an object like `Obj = {}` I can pass that into my function.

Based on prototypal nature of JavaScript, it's gonna have some great features, functions are just `objects`, that means they can be treated as fully `first-class`, have all the features of objects. including being able to be passed as inputs into other functions. that enables our functions to become reusable with different specifics of what they're gonna do. our `copyAndManipulate` can work on any specific code and what it's gonna do to each element of the array. One is going to manipulate an element of the array to do. **It means functions can be returned out of other functions. that enables us to do some really profound things like function decoration, currying, partial application**

in the previous example: `copyArrayAndManipulate` is out `Higher Order Function` and `multiplyBy2` is out little babe `callback function`.

The outer function that takes in the function is our **higher order function**.

It is a core component of functional programming, and that's what it is. A function that we can leave a little blank on in order that when we run it, we specify exactly what it's gonna do. Any function that also returns out a function that's also a higher order function.

**Higher order functions**

- `Easier to add features`: we don't need to build a brand new `copyArrayAndAdd3` function - just use `copyArrayManipulate` with the input of `add3`. Higher order functions keep our code `DRY`.

- `More readable`: `copyArrayManipulate(multiplyBy2)` - I know what this is doing more readily than the for loop style.

- `Easier to debug`: As long as we understand what's happening under-the-hood.