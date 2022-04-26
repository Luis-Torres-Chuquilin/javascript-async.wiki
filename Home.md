<!-- @format -->

Welcome to the javascript-async wiki!

# Asynchronous

We start with Asynchronous is the opposite of synchronous

- When things happens one after another that is a synchronous process. Synchronous processes are sometimes describes as blocking because the next step in the process is blocked for happening until the current step is finished.

Synchornous Program Flow
The browser parses and executes only one statement at a time. This result the statements executed in order.

- One statement at a time
- Statements executed in order
- Blocking - meaning that later statements are prevented from executing until earlier statements are finished

- Asynchronous multiple thins can happen at the same time.

Asynchronous Program Flow

The parser can start executing some code and continue that execution while other code is executed as well. So lines go through five of the code start execution.
Thecnically javascript has only one sigle thread, but it does have a mechanism that allows some processes to execute in parallel while other things are going on. So here, the first set of statemetns is moved into that parallel process which continues executing even as the main program flow moves to the next set of statemens.

That main program flow continues syncrhonous execution, it moving through the main coding flow

- Multiple statements at once
- Statements executed simultaneously
- Non-blocking

# Asynchronous JavaScript Features

- XMLHttpRequest methods
- setTimeout()
- requestAnimationFrame()
- ...

# Callback Function

A callback function is a function passed into another function as an argument

Callback Pattern, a function/method that is executed after an asyncgronous function has finished.

For example a setTimeout() takes 2 arguments:

```js
setTimeout(callback, delay);

setTimeout(() => {
  console.log("Hello Wolrd"), 5000;
});
```
