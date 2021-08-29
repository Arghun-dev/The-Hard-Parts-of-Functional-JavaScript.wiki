# Classes, Prototypes - Object Oriented JavaScript

- An enormously popular paradigm for structuring our complex code

- Prototype chain - the feature behind-the-scenes that enables emulation of OOP but is a compelling tool in itself

- Understanding the difference between  __proto__ and prototype

- The new and class keywords as tools to automate our object & method creation

## Creating user2 empty object and add properties with dot notation

```js
const user2 = {}; // create an empty object

// assign properties to that object
user2.name = "Tim";
user2.score = 6;
user2.increment = function() {
  user2.score++;
}
```

## Creating user3 using Object.create

`Object.create` is going to give us fine-grained control over out object later on

```js
const user3 = Object.create(null);

user3.name = "Eva";
user3.score = 9;
user3.increment = function() {
  user3.scroe++;
}
```

**Our code is getting repetitive, we're breaking our `DRY` principle. And suppose we have millions of users! => What could we do?**

## Solution1: Generate objects using a function

```js
function userCreate(name, score) {
  const user = Object.create(null);
  user.name = name;
  user.score = score;
  user.increment = function() {
    user.score++;
  }

  return user;
}

const user1 = userCreate('Arghun', 6); 
const user2 = userCreate('Sahand', 9);

user1.increment();
```

**Problems: ** Each time we create a new user we make space in our compouter's memory for all our data and functions. But our functions are just copies.

is there a better way?

**Benefits: ** It's simple and easy to reason about!

## Solution2: Using the prototype chain

Store the increment function in just one object and have the interpreter, if it doesn't find the function on user1, look up to that object to check if it's there

Link user1 and functionStore so the interpreter, on not finding .increment, makes sure to check up in functionStore where it would find it

Make the link with `Object.create()` technique.

```js
function userCreator(name, score) {
  const newUser = Object.create(userFunctionStore);
  newUser.name = name;
  newUser.score = score;
  return newuser;
}

const userFunctionStore = {
  increment: function(){this.score++;},
  login: function(){console.log("Logged in");}
}

const user1 = userCreator("Will", 3);
const user2 = userCreator("Tim", 5);
user1.increment();
```