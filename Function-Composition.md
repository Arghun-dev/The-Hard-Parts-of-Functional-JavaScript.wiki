Imagine we want to run several functions on a number and get the result. (function compositioin)

```js
const multiplyBy2 = x => x * 2;
const add3 = x => x + 3;
const dividedBy5 = x => x / 5;

const reduce = (array, howToCombine, initialValue) => {
  for(var i = 0; i < array.length; i++) {
    initialValue = howToCombine(initialValue + array[i])
  }

  return initialValue;
}

const runFunctionOnInput = (input, fn) => fn(input);

const output = reduce([multiplyBy2, add3, divideBy5], runFunctionOnInput, 11);
```