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