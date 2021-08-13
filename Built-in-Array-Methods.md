arrays , objects and functions have access to `methods` => `methods` are functions that they can use on themselves.

`const array = [1,2,3]`

you write `array.push(10)`

JavaScript goes and look this. Why am I trying to treat it like an object? what a dot?

**It turns out as soon as you save any `array` and by the way any `function` behind the scenes you're also saving `an object`** which can be accessed using `dot` notation. so when it gets here, it looks for the object, and it looks for `push` on that `object`. For reasons that we're not gonna go to today, well besides that you don't wanna have a copy of the same push function on every single array saved. There's no push method saved on here.

Instead, We have a `store` of `functions` that all arrays as soon as they're saved have access to, and it's an object full of beautiful useful functions. `Push` is one of them. `reduce`, `map`, `forEach` and so on... these all stored on this shared object, and JavaScript gives all arrays access to them.

when we use .push or any other on arrays. JavaScript looks at the object bit, there ain't no push methods stored on it, => JavaScript doesn't give up => it looks at a `hidden property` called `_proto_` which is a `link` to this `shared object` that all `arrays` have access to. known as `array.prototype` which is just the label for this object in JavaScript. we could go console.log(array.prototype) and see this all methods we have access to.

And that means that when we run `push`, JavaScript is gonna have to use it's amazing, I think it's probably most well, top three best feratures. It's prototypal nature,

# Chaining Array methods

And we can `chain` these higher order functions (HOF) - pass the output of one as the input of the next.

```js
const array = [1,2,3,4,5,6];
const greaterThan2 = num => num > 2;
const add = (a, b) => a + b;

const sumOfGreaterThan2 = array.filter(greaterThan2).reduce(add, 0);
```

**The output of each higher order functions (HOF), where it's an array, has access to all the HOFs (map, filter, reducer) through the prototype chain**