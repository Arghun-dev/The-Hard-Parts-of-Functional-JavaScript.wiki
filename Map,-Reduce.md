the first thing that `map` does => **It creates a new array** then it takes the first element and manipulates it and push it to the array.

**Reduce function is extremely important. => it is profound what `reduce` let's us work with, and we're gonna use it to achieve the most thing you can do in functional programming.**

**Under the hood, the `compose function`, it all  depends on this.**

actually when we used `map` function before we used `reduce` actually.

let's make an assumption. => `const arr = [1,2,3]` we assumed with `map` that we we're going to take the first element and the second element of that one, and combine it with what? => `a new array` => to get an array with the 1 multiplied by 2 in it. => that's actually what we did. => we assumed here, that we have an array.

**I then took that combination as the input to combining with the next element. and I took that [2, 4] which is a single thing and I combined it with the last element => [2, 4, 6] (Pushing it to my existing array)**

**What I'm really doing in my mapping, taking each element, multiplying by 2, pushing to the array, in a more general sense, is taking the first element and doubling it and then pushing it to the empty array** => `**reducing** it from ywo things, my first element and my array` => `reducing them from two into a one thing` => `and then taking the output of that reduction from two, to one. and ...`

this process of taking the element and something with which you're gonna combine with, => they call it, `accumulator` that you thought of taking each element and reducing it with the `accumulator`

`accumulator` => is the operation we're doing on each element when we're mapping. for example: `multiply by 2` or `divide by 2` or ... 

`reduction` is always from `two` things to `one` thing. repeatedly through each elemenmt of the input array.

**they call this process of reduing from 2 to 1 => `reducer`**

**In fact, the most important tool we use in functional programming, the thing that allows us to recombine functions backup, is gonna use `reduce` under the hood.**

# Reduce Example

This function known as reduce - it can handle a remarkable range of tasks

```js
const reduce = (array, howToCombine, buildingUp) => {
   for (let i = 0; i < array.length; i++) {
     buildingUp = howToCombine(buildingUp, array[i])
   }
   return buildingUp
}

const add = (a, b) => a + b;

const summed = reduce([1,2,3], add, 0)
```