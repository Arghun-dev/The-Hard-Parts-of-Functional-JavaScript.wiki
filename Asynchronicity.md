EVery single time, which there's a task we have to finish it, before we move on.

## Asynchronicity is the backbone of modern web development in JavaScript yet...

JavaScript is:

- Single threaded (one command runs at a time)
- Synchronously executed (each line is run in order the code appears) => means each line much be finish before you move to the next line => **But that is a problem, what if we have a task that speaking to the server, reaches server to get new tweets, and the data coming back from the server, and then going to show those tweets. `We can sit on that line and wait for those data, then we can display it and so on..., and then move to the next line` => `but that could take half a second, it culd get longer, and in that time, we can't run any further code afterwards => that's a serious problem.`**

So what if we have a task

- Accessing Twitter's server to get new tweets that takes a long time
- Code we want to run using those tweets

**Challenge: ** We want to wait for the tweets to be stored in tweets so that they're there to run displayTweets on - but no code can run in the meantime.


```js
function printHello() {
  console.log("Hello");
}

setTimeout(printHello, 0);

console.log("Me First");
```

answer => Me First then Hello