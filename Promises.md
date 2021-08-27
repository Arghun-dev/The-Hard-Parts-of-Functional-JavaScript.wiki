Using two pronged `facade` functions that both:

- Initiate background web-browser work and
- Return a placeholder object **(promise)** immediately in Javascript.

in `Web Browser` we have our `JavaScript Engine` and in web browser we have a feature called speaking to the internet (network request). And the label to speak to the internet in JavaScript is `fetch`. It does set up a network request in the web browser features and besides doing that. it immediately do in JavaScript as well. in other words, when we use fetch in JavaScript it does two things simoltaneously:

`1.`: `it sets up a network request in the web browser`

`2.`: `And it create a special kind of object called a **Promise** object in JavaScript land, this is going to sit in memory, and when the background woorking down here (web browser speaking to the internet), that's going to fill in that objects with that data, with the data in the background, And now when we finish our background work, we are not surprised that something gonna have result in promise object`