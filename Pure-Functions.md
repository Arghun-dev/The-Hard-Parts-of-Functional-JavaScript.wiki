**It overall meaning is that `pure functions` only changes the input their given and returns a result based on that input, and it doesn't have any side effects, it means that it does not have any impact on the other values in the memory and application.**

Every single line should be entirely self-contained, having no impact outside of it's single line. Even though it's incredibly significant in functional programming, but we're kind of seeing it as we go.


- Functions as tiny units to be combined and run automatically must be completely predictable.

- We rely on using their evaluated result to pass the input to the next unit of code (automatically). Any 'side effects' would destroy this

```js
let num = 10;

const add3 = x => {
  num++;
  return x+3
}

add3(7)
```

When I run this function, it's only consequence is its output in that very line and then automatically rely on the structure of reduce the path that output into the next line. Any other consequnces in global memory, for example, would undo everything. So we have to have functions which are known as pure. Their only consequence is their evaluated result.


Well, let's just make sure we have no side effects, there may be a side effect you've missed.