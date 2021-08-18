this was my dream to be able to list off my lines of code, by name and say, you go now run them one by one and take the input 11 for the first one, and have it's output of that first line, only be affecting `only` locked into only be affecting b the very nature of reduce. I'm gonna auto run that function under the hood through the help of reduce. The problem is, I'm therefore gonna have no cntrol over the inputs I pass the function. For example, that add three function I've got a problem if that add three function expects two inputs. Suppose I hadn't added two number to the function is going to be a big problem.

So, what if we could make our application super powerful. And `Closure` is gonna do that for us.

For example one of my functions expects two inputs and I've got only one input, the output of the previous line, how can I adjust that function? when it's gonna turn out, I'm gonna prefill that function, I'm gonna need that function, to have some sort of little persistent memory , data store attached to it, into which I can store the other input of that function, so that it only actually needs one to run. But it's gonna rely on all `Closure`.

**Closure**

- Most esoteric concept in JavaScript

- Functions are our units to build with but they're limited - they forget everything each time they finish running - with no global state

- Imagine if we could give our functions memories

```js
const multiplyBy2 = inputNumber => inputNumber * 2;

const output = multiplyBy2(7);
const newOutput = nultiplyBy2(3);
```

As you can see from this code, does it (multiplyBy2) have memory that it was previously run with `7`. => Absolutely not. => No memory, the previous execution.

No memory of the previous execution - imagine if we could give our functions permanent memories

It begins with returning a function from a function.

**Let's call (run) our generated function with the input 3**

```js
const functionCreator = () => {
  let counter = 0;
  const add3 = (num) => {
    const result = num + 3;
    return result;
  }
  return add3
}

const generatedFunc = functionCreator();

const result = generatedFunc(2) // 5
```