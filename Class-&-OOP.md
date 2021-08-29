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