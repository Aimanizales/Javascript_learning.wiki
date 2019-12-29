## What is a function?
- It's the fundamental modular unit of JS.
- It's a set of **[statements](https://en.wikipedia.org/wiki/Statement_(computer_science))**.

### Function Objects:
- **Functions are objects that can be invoked**.
- They are also **passed around by reference**.
- Created with two additional hidden properties:
  - The function's context.
  - The code (implements the function's behavior).
- They can be used like any other values
  - **can be stored in variables, objects and arrays**.
  - can be passed as arguments to functions.
  - can be returned from functions.
- They are linked to `Function.prototype` (which is itself linked to `Object.prototype`).
- Every one is created with a `prototype` property with a `constructor` property in it. e.g:
```js
var myF = function (a, b) { return a + b;}
myF.prototype.constructor // the function itself
```

### Function literal
Has four parts:
```js
// function + name [optional] + (zero or more params)
// If no name is given, function is anonymous
function anyName (param_1, param_2, ... param_n) {
  // Each param will be defined as a variable function:
} // 
```
> No initialized with undefined (no hoisted ?)
> Specify ES6 arrow function
- Can appear anywhere.
- Can be defined inside other functions.
- Function object created as a function literal contains a link to that outer context or closure.
```js
var obj = {
  method1: function () {
    console.log(this); // this = method1
    
    var that = this;  // workaround needed
    var functionInMethod = function () {
      console.log(this); // this = Window (here goes the JS error)
      console.log(that); // that = method1
    }
    functionInMethod();
  }
}
```

## Invocation
- The **invocation operator is a parenthesis `()` that follow any expression that produces a function value**.
- When a function is invoked...:
1. ...JS suspends the execution of the current function.
2. ...JS passes control and parameters to the invoked one.
3. ...the current function receives two additional parameters:
   - `arguments` (it's not an array really; It has length property but it lacks all of the Array methods).
   - `this` (determined by the invocation pattern).

### Invocations patterns
There are four and differ how `this` is initialized: 
- method
- function
- constructor
- apply

Here's a simple footnote,[^1] and here's a longer one.[^bignote]

[^1]: This is the first footnote.

[^bignote]: Here's one with multiple paragraphs and code.

    Indent paragraphs to include them in the footnote.

    `{ my code }`

    Add as many paragraphs as you like.
