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
  onfullfillment: [] 
}
```

## But here's a question

I didn't just get that data from twitter to use it => display it, or whatever it might be => **but I don't know when the data is going to come back** => it can come back any time => `so I'm gonna need JavaScript to some how when the data comes back and gets stored to the value property of promise object automatically run some code on it to use it` => But how I'm gonna do that.

this is where `onfullfillment` property of promise object come out. we can put inside that empty array (onfullfillment) any functions, any code, that we want to have automatically with the help of JavaScript, trigger the function inside empty array of `onfullfillment` at that moment the data comes back, in JavaScript you can store any functions in a list, so any function stored in this `onfullfillment` empty array is gonna automatically trigger to run, when the `value` property gets updated, that `value` property would be auto inserted as the argument, to fill in the parameter of any function that stored inside `onfullfillment` array. Soooooooooooooooo =>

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
  onfullfillment: [] // the value will be inserted as an argument to any function we push in this empty array
}
```

so, take a look at that display function above, there is `data` parameter there, If we could just get `display` to be stored in that array `(onfullfillment)`, it would be automatically run, and that data that came back from api call would fill the data parameter when `display` => `auto run`.

## But How we could get display into onfullfillment array

typically we could fo this

```js
futureData.onfullfillment.push(display)
```

BUTTTTTTTTTTTTT

we can't do this, in this case, because `onfullfilled` is a hidden property.

But don't panic :))) => JavaScript gives us a built in method that allows us, any functions we pass to it as an input would be grabbed and push it to that `onfullfilled` array.

So what is that method: `.then` => method.


**Amazingggg!!!**


## But we need to know how our promise-deferred functionality gets back into JavaScript to be run. (gets back into to the call stack in order to be executed)

**then method and functionality to call on completion**

Any code we want to run on the returned data must also be saved on the promise object

Added using `.then` method to the hidden property `onFullfilment`

Promise objects will automatically trigger the attached function to run (with its input being the returned data)

And let's examine the code below, and at the end we will understand what `asynchronous` means.

```js
function display(data) {
  console.log(data)
}

function printHello() {
  console.log('hello')
}

function blockFor300ms() {
 // blocks js thread for 300ms
}

setTimeout(printHello, 0);

const futureData = fetch(apiUrl);
futureData.then(display);

blockFor300ms();
console.log('Me first');
```

`asynchronous`: `it means doing code out of order that we saw it.`

when we see normal JavaScript code, if the line says do the code, I do it right then.

But Asynchronous say, oh no no no no. JavaScript is gonna handle when that functionality comes back in, and it's gonna be out of order, when you trigger => the browser feature starts to work and when that background work is done, the functionality inside of .then is going to work.


## But if our network request fails

`Promise` object has another property called `onrejection` empty array which will be automatically run any function we pass to it if our network request fails. => it has a javascript built in method called **.catch**


## We have rules for the execution of our asynchronously delayed code

Hold promise-deferred functions in a microtask queue and callback function in a task queue (Callback queue) when the Web Browser Feature (API) finishes

Add the function to the Call stack (i.e. run the function) when:

- Call stack is empty & all global code run (Have the event Loop check this condition)

Prioritize functions in the microtask queue over the Callback queue.

## Promises, Web APIs, the Callback & Microtask Queues and Event loop enable:

**Non-blocking applications:** This means we don't have to wait in the single thread and don't block further code from running

**However long it takes:** We cannot predict when our Browser feature's work will finish so we let JS handle automatically running the function on its completion

**Web applications:** Asynchronous JavaScript is the backbone of the modern web letting us build fast `non-blocking` applications. 