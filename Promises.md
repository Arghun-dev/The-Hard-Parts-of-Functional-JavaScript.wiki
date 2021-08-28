Using two pronged `facade` functions that both:

- Initiate background web-browser work and
- Return a placeholder object **(promise)** immediately in Javascript.

in `Web Browser` we have our `JavaScript Engine` and in web browser we have a feature called speaking to the internet (network request). And the label to speak to the internet in JavaScript is `fetch`. It does set up a network request in the web browser features and besides doing that. it immediately do in JavaScript as well. in other words, when we use fetch in JavaScript it does two things simoltaneously:

`1.`: `it sets up a network request in the web browser`

`2.`: `And it create a special kind of object called a **Promise** object in JavaScript land, this is going to sit in memory, and when the background woorking down here (web browser speaking to the internet), that's going to fill in that objects with that data, with the data in the background, And now when we finish our background work, we are not surprised that something gonna have result in promise object`

promise object has two properties:

```js
promise: {
  value: ... // the data comes back from api call
  onfullfilled: [] 
}
```

## But here's a question

I didn't just get that data from twitter to use it => display it, or whatever it might be => **but I don't know when the data is going to come back** => it can come back any time => `so I'm gonna need JavaScript to some how when the data comes back and gets stored to the value property of promise object automatically run some code on it to use it` => But how I'm gonna do that.

this is where `onfullfilled` property of promise object come out. we can put inside that empty array (onfullfilled) any functions, any code, that we want to have automatically with the help of JavaScript, trigger the function inside empty array of `onfullfilled` at that moment the data comes back, in JavaScript you can store any functions in a list, so any function stored in this `onfullfilled` empty array is gonna automatically trigger to run, when the `value` property gets updated, that `value` property would be auto inserted as the argument, to fill in the parameter of any function that stored inside `onfullfilled` array. Soooooooooooooooo =>

```js
function display(data) {
  console.log(data);
}

const futureData = fetch(apiUrl);
futureData.then(display);

console.log("Me First!")
```

Noticeeeeeee
```js
futureData: {
  value: ... // the data comes back from api call
  onfullfilled: [] // the value will be inserted as an argument to any function we push in this empty array
}
```

so, take a look at that display function above, there is `data` parameter there, If we could just get `display` to be stored in that array `(onfullfilled)`, it would be automatically run, and that data that came back from api call would fill the data parameter when `display` => `auto run`.

## But How we could get display into onfullfilled array

typically we could fo this

```js
futureData.onfullfilled.push(display)
```

BUTTTTTTTTTTTTT

we can't do this, in this case, because `onfullfilled` is a hidden property.

But don't panic :))) => JavaScript gives us a built in method that allows us, any functions we pass to it as an input would be grabbed and push it to that `onfullfilled` array.

So what is that method: `.then` => method.


**Amazingggg!!!**