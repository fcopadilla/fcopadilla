# Table of Contents

1. [Lesson 30: Node, V8, Libuv and C++](#lesson-30-node-v8-libuv-and-c)
2. [Lesson 31: Processes, Threads and the Thread Pool](#lesson-31-processes-threads-and-the-thread-pool)
3. [Lesson 32: The Node.js Event Loop](#lesson-32-the-nodejs-event-loop)
4. [Lesson 33: The Event Loop in Practice](#lesson-33-the-event-loop-in-practice)
5. [Lesson 34: Events and Event-Driven Architecture](#lesson-34-events-and-event-driven-architecture)
6. [Lesson 35: Events in Practice](#lesson-35-events-in-practice)
7. [Lesson 36: Introduction to Streams](#lesson-36-introduction-to-streams)
8. [Lesson 37: Streams in Practice](#lesson-37-streams-in-practice)
9. [Lesson 38: How Requiring Modules Really Works](#lesson-38-how-requiring-modules-really-works)
10. [Lesson 39: Requiring Modules in Practice](#lesson-39-requiring-modules-in-practice)

# Lesson 30: Node, V8, Libuv and C++

The Node.js runtime has several dependencies to work properly. The most important ones are the **V8 Javascript engine** and **libuv**.

Node.js is a JS runtime based in Google's V8 engine. If it was not for V8, Node.js would have no way of understanding the JS code that we write. The V8 engine transforms JS code into machine code that the computer can actually understand.

But that alone is not enough to create a whole server-side framework like Node. Libuv is an open-source library with a strong focus on asynchronous IO (input-output). This layer gives Node access to the underlying computer operating system, file system, networking and more. Besides that, Libuv implements two extremely important features of Node.js, which are the Event Loop and the Thread Pool.

In simple terms, the **Event Loop** is responsible for handling easy tasks like executing callbacks and networking I/O while the **Thread Pool** is more for the heavy work like file access or compression.

It is important to notice that Libuv is completely written in C++, and V8 also uses C++ code besides JS. Therefore, Node.js is programmed in C++ and JS and not just in JS as we might expect. Node.js binds all these libraries together and gives us access to their functions in pure JS.

Node.js also relies on other libraries such as http-parser (URL parsing), c-ares (DNS), OpenSSL (cryptography) or zlib (compression).

# Lesson 31: Processes, Threads and the Thread Pool

When we use Node.js on a computer it means that ther is a **Node.js process** running in that computer. This is important because in Node.js we have access to a "process" variable, wihch we will use later in the course.

> [!NOTE] A process is just a program in execution. Node.js is just a C++ program.

In that process, Node.js runs in a so called **single thread**. A thread is just a sequence of instructions. As it works on only one thread, it is easy to block applications. It is important to know that any Node.js application will run on a single thread no matter if we have 1, 10 or 10 million users accessing the application at the same time. So we have to be very careful not to block that thread.

Now we will go through what happens in the single thread when we start our Node.js application:

- When the application is initialised, all the "top-level" code is executed. Top-level code is all th acode which is not inside any callback function.
- Also, all the modules we need are required and all the callbacks are registered.
- Then, after all that, the **Event Loop** is started. The evento loop is where most of the work is done in our app (it is like the "heart" of the Node application).

But there are some tasks that are too heavy to be executed in the Event Loop, because they will then block the single thread. And there is where the **Thread Pool** comes in. As the Event Loop, the Thread Pool is provided to node.js by the "libuv" library.

The Thread Pool gives us 4 additional threads that are completely separate from the main single thread. We could configure it to have more than four, but usually these four are enough.

**The Event Loop can automatically offload heavy tasks to the Thread Pool**. It is not the developer who decides what goes to the Thread Pool and what does not, it just happens behind the scenes. These heavy tasks are related to files, cryptography, compression (like hashing passwords), DNS lookups (matching a URL with their corresponding real server address), etc.

# Lesson 32: The Node.js Event Loop

The **Event Loop** is where all the application code that is inside callback functions is executed (all code that is not top-level code will run in the Event Loop). Some parts will be ofloaded to the Thread Pool, but it is the Event Loop which will take care of it.

> [!NOTE] The Event Loop really is the heart of the Node.js architecture.

Node.js is built around callback functions (functions that are called as soon as some process is finished some time in the future). It works this way because Node.js uses an event-driven architecture. Things like our application receiving an HTTP request on our server, timer expiring or a file finishing to read, they all emit events when they are done with their work. The Event Loop will then pick up these events and call the callback function which are associated with each event.

The Event Loop receives events each time something important happens and the call the necessary callbacks such as we defined in our code.
In summary, it is said that the Event Loop does the **orchestration**: it receives events, calls the callback functions and offloads the heaviest tasks to the Thread Pool.

## How the Event Loop works behind the scenes

When we start our application, the Event Loop starts running right away. The Event Loop has multiple phases, and each phase has its own **Callback Queue**, that are the callbacks coming from the events that the Event Loop receives. The four more important phases are:

- **Expired timer callbacks**, for example from the `setTimeout()` function:
  - If there are callback functions from timers that have expired, these are the first ones to be processed by the Event Loop.
  - If the timer expires later, during the time one of the other phases is processed, the callback from that timer will only be called as soon as the Event Loop comes back to this first phase.

> [!NOTE] All the callback queues work this way: all the callbacks in each phase (queue) are processed one by one until the queue is empty, sand only then the Event Loop enters the next phase.

- **I/O polling and execution of I/O callbacks**. "Polling" looking for new I/O events that are ready to be processed and put them into the callback queue. In the context of a Node.js application, I/O basically means things like networking and file access, so it is in this phase where the most part of our code is executed.

- **setImmediate callbacks**. "setImmediate" is a special type of timer we can set when we want the callback to be executed immediately after the I/O polling and execution phase.

- **Close callbacks**. In this phase, all "close" events are processed, for example when a web server or a web socket shuts down.

Besides these four phases, there are 2 additional queues in Node.js:

- **nextTick() queue**. `process.nextTick()` is a function we can use when we really need a certain callback to be executed right after the current phase is finished. It is similar to `setImmediate()`, but with the difference that `setImmediate()` will only be excuted after the I/O polling and execution phase.
- **Other microtasks queue**, which is mainly for resolved promises.

If there are any callbacks in the queue of one of these two queues, that queue will be processed right when the running phase finishes, instead of waiting for the entire loop to finish.

The next step is to **detemine whether the loop should continue or be exited**. For this, Node.js simply checks if there are any timers or I/O tasks that are running in the background. If there are not any, it will exit the application. But it there are, then it will cintinue running the Event Loop and go straight to the next tick.

For example, the Node.js application will continue running when we are listening for new HTTP requests, as they are I/O tasks.

It is very important for developers to understand how the Event Loop works, so they can write performant code and debug it when something goes wroong in an unexpected way.

## Summary

The Event Loop is what makes asynchronous programming possible in Node.js, making it the most important feature in Node design, and making Node.js completely different from other platforms. It takes care of all incoming events and performs orchestration by offloading heavier tasks into the Thread Pool and doing the most simple work itself. We need the Event Loop because in Node.js everything works in one single thread, and we can have thousands or millions of users accessing it at the same time. This makes Node.js very lightweight and scalable, but at the same time it comes with the danger of blocking our single thread.

It is the developer's responsibility not to block the Event Loop. And here there are a couple of guidelines for that:

- Do not use the **sync** functions of `fs`, `crypto` and `zlib` modules in our callback functions. We can do so in the top-level code (outside any callback function), though. this is because the top-level code is executed even before the Event Loop has even started.
- Do not perform complex calculations (e.g. loops inside loops).
- Be careful with JSON in large objects, because at some point it can start to take too much time to parse ot stringify JSON.
- Do not use too long regular expressions (e.g. nested quantifiers or back references), because the can also take longer than expected.

There are solutions to these problems, like manually offloading to the Thread Pool or using child processes.

# Lesson 33: The Event Loop in Practice

It is really difficult to simmulate the Event Loop properly, because we cannot really put too many callbacks in all the callback queues all at the same time. That situation happens for instance when we have many requests coming at the same time to our app. But locally this is very hard to replicate.

## Showcasing the Event Loop

We will create a new file in the project folder, "event-loop.js". In it, we will write a bunch of lines of code, and try to figure out in which order they will be executed in the Event Loop and analyse if the results we get actually make sense. For that, we will:

- Add a timer, with a callback function which will log some text to the console, and a delay of 0.
- Add `setImmediate()`, also with a callback function.
- Read the "test-file.txt", passing a callback function. For that, we will have to require the "fs" module first.
- Add a "console.log" with some message which will be executed from the top-level code.

```javascript
const fs = require('fs');

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
});

console.log('Hello from the top-level code');
```

Now, we want to figure out the order the code will be executed in the Event Loop:

First, the top-level code is executed, so we expect to see the message "Hello from the top-level code" in the first place. Only after it, we should expect to see the rest of the messages coming from the callbacks, because they will be executed in the Event Loop.

After exdecuting the code, we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
```

Indeed, we get the "Hello from the top-level code", but then we get the rest of the messages in no specific order. That is because the code is not running inside any callback function, so it is not run in the Event Loop.

In order to run the code in the Event Loop, we will have to move the functions (or at least the `setTimeout()` and `setImmediate()` inside a callback function). For that, we will use the `fs.readFile()` function, actually. We will copy them inside the callback function, change the message which will be logged to the console, and add another timer (this time with a delay of 3 seconds):

```javascript
const fs = require('fs');

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 3000);
  setImmediate(() => console.log('Immediate 2 finished'));
});

console.log('Hello from the top-level code');
```

If we execute the code now, we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
Immediate 2 finished
Timer 2 finished
Timer 3 finished
```

Now the program does not exit until "Timer 3" finishes (the Event Loop does not exit the program until all the timers and I/O functions are finished).

For the sake of clarity, we can add a separator after the "I/O finished" message:

```javascript
const fs = require('fs');

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 3000);
  setImmediate(() => console.log('Immediate 2 finished'));
});

console.log('Hello from the top-level code');
```

Now we get the following after executing the application:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
Immediate 2 finished
Timer 2 finished
Timer 3 finished
```

Above the separator, we get the four results that were not really executed in the Event Loop whereas below the separator we get the three that were executed in it. we can now analyse these results:

From what we saw in the previous lecture, we could thing that the `setTimeout()` would be executed before the `setImmediate()`. Moreover, a `setTimeout()` with a delay of 0 should be the same as a `setImmediate()`. But we are getting the result of the `setTimeout()` before the 2 `setTimeout()` functions results.

It is that way because the Event Loop actually waits for stuff to happen in the "polling phase" (the phase where the I/O callbacks are handled). When this queue is empty (as it is in the example we are following) then the Event Loop will wait in this phase until there is an expired timer. But if we schedule a callback using a `setImmediate()`, it will actually be executed right away after the "polling phase" and even before the expired timers, if there is one. In the example, the timer expires after 0 seconds (immediately), but the Event Loop again pauses in the "polling phase", and the `setImmediate()`callback is executed first.

We can do it even more confusing, adding a `process.nextTick()`, adding a callback function:

```javascript
const fs = require('fs');

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 3000);
  setImmediate(() => console.log('Immediate 2 finished'));

  process.nextTick(() => console.log('Process.nextTick'));
});

console.log('Hello from the top-level code');
```

When we run this code, we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
Process.nextTick
Immediate 2 finished
Timer 2 finished
Timer 3 finished
```

Now, the first callback that was executed was the one from the `process.nextTick()`. This is because `process.nextTick()` is part of the microtasks queue which is executed after each phase (not just after one entire "tick"). So it was executed before the "Immediate 2" was.

`nextTick()` is an actually misleading name because a "tick" is an entire loop, but `nextTick()` actually happens before the next tick phase, not the entire "tick".

`setImmediate()` is executed only once per "tick", while `nextTIck()` is executed immediately. Maybe these two names should be switched. In order to avoid confusion, developers usually tend to use just one, which uses to be `setImmediate()`.

## Showcasing the Thread Pool

In order to finish with this lecture, we will add a more complex task, which will be offloaded to the Thread Pool, and see how long it takes to execute. For that, we will use some cryptography to encrypt a password.

First, we need to add the "crypto" package. All the functions from this package will be automatically offloaded by the Event Loop to the Thread Pool.

We will use the `pbkdf2` encryption function. It takes in some parameters to define the type and strength of the generated hash, as well as a callback function.

We also want to record the time it takes to execute, so we will create the `start` variable at the beginning, set to `Date.now()` (the current date and time in miliseconds). Then, we can just log `Date.now() - start`, which will show the miliseconds it took the code to execute.

```javascript
const fs = require('fs');
const crypto = require('crypto');

const start = Date.now();

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 3000);
  setImmediate(() => console.log('Immediate 2 finished'));

  process.nextTick(() => console.log('Process.nextTick'));

  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
});

console.log('Hello from the top-level code');
```

If we run the code, we get that it took like half a second to encrypt the password:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
Process.nextTick
Immediate 2 finished
Timer 2 finished
555 Password encrypted
Timer 3 finished
```

If we now repeat the same task 4 times:

```javascript
const fs = require('fs');
const crypto = require('crypto');

const start = Date.now();

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 3000);
  setImmediate(() => console.log('Immediate 2 finished'));

  process.nextTick(() => console.log('Process.nextTick'));

  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
});

console.log('Hello from the top-level code');
```

We can see that it takes almos the same time to execute all 4 of them:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
Process.nextTick
Immediate 2 finished
Timer 2 finished
617 Password encrypted
633 Password encrypted
658 Password encrypted
659 Password encrypted
Timer 3 finished
```

By default, the size of the Thread Pool is 4 (there are 4 threads working at the same time) and that is why these 4 executions take almost the same time and happen basically all at the same time.

But we can change the size of the Thread Pool, by using `process.env.UV_THREADPOOL_SIZE = 1`, which will set the Thread Pool size to 1, meaning that there will be just one thread available:

```javascript
const fs = require('fs');
const crypto = require('crypto');

const start = Date.now();

process.env.UV_THREADPOOL_SIZE = 1;

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 2000);
  setImmediate(() => console.log('Immediate 2 finished'));

  process.nextTick(() => console.log('Process.nextTick'));

  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
  crypto.pbkdf2('password', 'salt', 100000, 1024, 'sha512', () => {
    console.log(Date.now() - start, 'Password encrypted');
  });
});

console.log('Hello from the top-level code');
```

If we run the code now, we get something like:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
Process.nextTick
Immediate 2 finished
Timer 2 finished
555 Password encrypted
1094 Password encrypted
1632 Password encrypted
Timer 3 finished
2170 Password encrypted
```

The encryption tasks now happen one after the other. It could happen than the Time 3 finished before one of the encryption tasks did, in which case we would have got the "Timer 3 finished" message before the result of the encryption task callback (we have reduced the delay to 2 seconds in order to simulate this).

## Synchronous blocking execution

We could have used the synchronous version of the encryption function, which would not run in the Event Loop:

```javascript
const fs = require('fs');
const crypto = require('crypto');

const start = Date.now();

process.env.UV_THREADPOOL_SIZE = 4;

setTimeout(() => console.log('Timer 1 finished'), 0);
setImmediate(() => console.log('Immediate 1 finished'));

fs.readFile('test-file.txt', () => {
  console.log('I/O finished');
  console.log('-----------------');

  setTimeout(() => console.log('Timer 2 finished'), 0);
  setTimeout(() => console.log('Timer 3 finished'), 2000);
  setImmediate(() => console.log('Immediate 2 finished'));

  process.nextTick(() => console.log('Process.nextTick'));

  crypto.pbkdf2Sync('password', 'salt', 100000, 1024, 'sha512');
  console.log(Date.now() - start, 'Password encrypted');

  crypto.pbkdf2Sync('password', 'salt', 100000, 1024, 'sha512');
  console.log(Date.now() - start, 'Password encrypted');

  crypto.pbkdf2Sync('password', 'salt', 100000, 1024, 'sha512');
  console.log(Date.now() - start, 'Password encrypted');

  crypto.pbkdf2Sync('password', 'salt', 100000, 1024, 'sha512');
  console.log(Date.now() - start, 'Password encrypted');
});

console.log('Hello from the top-level code');
```

When we run this code we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node event-loop.js
Hello from the top-level code
Timer 1 finished
Immediate 1 finished
I/O finished
-----------------
562 Password encrypted
1103 Password encrypted
1642 Password encrypted
2182 Password encrypted
Process.nextTick
Immediate 2 finished
Timer 2 finished
Timer 3 finished
```

The encryption tasks are not executed in the Event Loop, but are executed in a synchronous way, one after the other. And what is even worse, all the timers, the "nextTick" and the immediate one, only appeared after the encryptions happen. The synchronous encryption really was blocking the entire execution even if the second timer was finished after 0 seconds and the third one did after 2 seconds. But they all had to wait until the encryptions tasks finished.

# Lesson 34: Events and Event-Driven Architecture

All the modules we have seen so far, such as "http", "fs" and timers are built around an event-driven architecture. We can of course use this event-driven architecture to our advantage in our own code. The concept is as follows:

- In Node.js, there is a certain object called the "Event emitter", that emits named events as soon as something important happens in the app, like a request hitting a server, or a timer expiring, or a file finished to read.
- These events can be picked up by "Event listeners" that developers can set up.
- These "Event listeners" will fire up callback functions that are attached to each listener.

We can understand this better with an example: how Node.js uses event-driven architecture to handle server requests in the "http" module:

When we want to create a server, we use the `http.createServer()` method and save it to a "server" variable:

```javascript
const server = http.createServer();
server.on('request', (req, res) => {
  console.log('Request received');
  res.end('Request received');
});
```

The `server.on()` method is how we create a listener, in this case for the "request" event. Let's say we have our server running and a new request is made. The server acts as an emitter and will automatically create an event called "request" each time a request hits the server. Then, since we already have a listener set up for this type of event, the calback function we attached to this listener will automatically be called (this specific function will just send a message to the client).

It happens this way because, behind the scenes, the server is an instance of the Node.js "EventEmitter" class so it inherits all the event-emiting logic from it.

This event-emitting logic is called the "Observer pattern" in Javascript programming in general and it is a very popular pattern with many use cases. The idea is that there is an "observer", in this case the event listener, which keeps waiting (observing) the subject that will eventually emit the event that the listener is waiting for.

The opposite of this pattern is simply functions calling other functions which is something we are more used to, actually. The "Observer pattern" has been designed to **react** rather than to call. There is a huge benefit of using this architecture, which is the fact that everything is more **decoupled**, together with the fact that it makes easier to react multiple times to the same event (al we hacve to do is to set up multiple listeners).

# Lesson 35: Events in Practice

The first thing we will do is to create a new file, called "events.js".

In order to use the built-in Node.js events, we have to require the "events" module. For tat, we are going to require an "EventEmitter" class. This is an standard for the effect of requiring the "events" module:

```javascript
const EventsEmitter = require('events');
```

In order to create a new event emitter, we just need to create an instance of this class.

```javascript
const EventEmitter = require('events');

const myEmitter = new EventEmitter();
```

Event emitters emit named events and we can then subscribe to these events (basically listen to them) and react accordingly. We have to set up that event, using the `emit()` method on the class instance we have created. This method accepts any event name we want (for instance "newSale", if we want to simmulate an online shop).

```javascript
const EventEmitter = require('events');

const myEmitter = new EventEmitter();

myEmitter.emit('newSale');
```

We also have to set up the event listener. For that, we have to use the `on()` method on the class instance. This method accepts the event name, as well as the callback function which will be executed as soon as the event is emitted (for instance logging some text to the console):

```javascript
const EventEmitter = require('events');

const myEmitter = new EventEmitter();

myEmitter.on('newSale', () => {
  console.log('There was a new sale!');
});

myEmitter.emit('newSale');
```

We can add several listeners for the same event:

```javascript
const EventEmitter = require('events');

const myEmitter = new EventEmitter();

myEmitter.on('newSale', () => {
  console.log('There was a new sale!');
});

myEmitter.on('newSale', () => {
  console.log('Customer name: Jonas');
});

myEmitter.emit('newSale');
```

If we run the code, we can see the result of the two listeners:

```terminal
franciscopadillalillo@Franciscos-Air curro % node events.js
There was a new sale!
Customer name: Jonas
```

This is the **Observer pattern**, where there is an "emitter" object which emits the event, and there are two "observers". The "observers" observ the "emitter" until it emits a "newSale" event. Of course the "emitter" could emit another event, like "newCustomer", or "newOrder" and we could add listeners for those ones as well.

We can also pass arguments to the event listeners by passing them in as additional arguments in the emitter. We can for instance add "9" as an argument in the emitter and then use that value in one of the event listeners:

```javascript
const EventEmitter = require('events');

const myEmitter = new EventEmitter();

myEmitter.on('newSale', () => {
  console.log('There was a new sale!');
});

myEmitter.on('newSale', () => {
  console.log('Customer name: Jonas');
});

myEmitter.on('newSale', (stock) => {
  console.log(`There are now ${stock} items left in the stock`);
});

myEmitter.emit('newSale', 9);
```

If we run the code now, we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node events.js
There was a new sale!
Customer name: Jonas
There are now 9 items left in the stock
```

> [!NOTE] It is important to notice that the logs are displayed in the exact same order they are in the code. The listeners run synchronously in the order they are in the code.

If we want to use the Observer pattern in real life, it a best practice to create a new class ("Sales") that inherits from the Node.js event emitter. In ES6, each class gets a "constructor", which is a function that is run as soon as a new object is created from the class. the first thing to do in the constructor is to call `super()`, which is something that we do when we extend from another class (which is the "super-class"). By running `super()`, the class gets access to all the methods in the super-class. Then, we define "myEmitter" as a new instance of "Sales":

```javascript
const EventEmitter = require('events');

class Sales extends EventEmitter {
  constructor() {
    super();
  }
}

const myEmitter = new Sales();

myEmitter.on('newSale', () => {
  console.log('There was a new sale!');
});

myEmitter.on('newSale', () => {
  console.log('Customer name: Jonas');
});

myEmitter.on('newSale', (stock) => {
  console.log(`There are now ${stock} items left in the stock`);
});

myEmitter.emit('newSale', 9);
```

This code works exactly the same as the previous version.

## Events-based behaviour of other modules

Other modules, like "http" are completely based on events, and follow the same approach of classes inheriting from the "events" super-class.

To demonstrate this, we will create a small web server and then listen to the events it emits.

First, we have to require the "http" module an then we can create the server, using the `createServer()` method. After this, we can start listening to events using the `on()` method.

The first event we will listen to is "request". We can also listen for the "close" event, which is fired when the server is closed down.

We also have to start the server, using the `listen` method, passing in the port, the address and the callback function (optional).

```javascript
const EventEmitter = require('events');
const http = require('http');

class Sales extends EventEmitter {
  constructor() {
    super();
  }
}

const myEmitter = new Sales();

myEmitter.on('newSale', () => {
  console.log('There was a new sale!');
});

myEmitter.on('newSale', () => {
  console.log('Customer name: Jonas');
});

myEmitter.on('newSale', (stock) => {
  console.log(`There are now ${stock} items left in the stock`);
});

myEmitter.emit('newSale', 9);

///////////////////////////

const server = http.createServer();

server.on('request', (req, res) => {
  console.log('Request received!');
  res.end('Request received!');
});

server.on('request', (req, res) => {
  console.log('Another request 😀');
});

server.on('close', (req, res) => {
  console.log('Server closed');
});

server.listen('8000', '127.0.0.1', () => {
  console.log('Waiting for requests...');
});
```

If we now run the code, we get:

```terminal
franciscopadillalillo@Franciscos-Air curro % node events.js
There was a new sale!
Customer name: Jonas
There are now 9 items left in the stock
Waiting for requests...
```

> [!NOTE] The app is not shutting down, because the Event Loop is waiting for I/O events.

If we make a request on the port "8000" on the specified URL, we get the message "Request received!" in the browser, and the following output in the console:

```terminal
franciscopadillalillo@Franciscos-Air curro % node events.js
There was a new sale!
Customer name: Jonas
There are now 9 items left in the stock
Waiting for requests...
Request received!
Another request 😀
Request received!
Another request 😀
```

> [!NOTE] We can see the logs twice, which means the server is emitting the "request" event twice as well (one for the root "/" URL and one for the "/favicon.ico").

# Lesson 36: Introduction to Streams

With **streams** we can process (read and write) data piece by piece (chunks), wothout completing the entire read or write operation, an therefore without keeping all the data in memory.

For example, when reading a file with streams, we can read part of the data, do some operation with it, then free our memory and repeat this until our entire file has been processed. Netflix or Youtube stream video following the same principle.

> [!NOTE] Streaming is a concept not just about Node.js, but universal to computer science in general.

This makes streams the perfect candidate for:

- Handling large amounts of data, such as videos.
- Making data processing more efficient in terms of memory (no need to keep all the data in memory) and time (we do not have to wait until all the data is available).

Streams are instances of the "Event emitter" class, meaning that all streams can emit and listen to named events.

In Node.js there are 4 fundamental types of streams:

- **Readable streams**: streams from which we can read (consume) data. Streams are everywhere in the core Node.js module. Examples of them are the data coming from an http request (the data from every request comes piece by piece, and not as a whole), or that we can read a file piece by piece, by using a read stream from the "fs" module.
  - Readable streams can emit and listen to many events, to which we can react accordingly. The most important ones are
    - The `data` event, which is emitted when there is a new piece of data to consume.
    - The `end` event, which is emitted when there is no more data to consume.
  - Besides events, we also have important functions, such as:
    - `pipe()`: it basically allows us to plug streams together, passing data from one string to another without having to worry about events at all.
    - `read()`
- **Writable streams**: streams to which we can write data. An example are http responses that we can send back to the client. We can also use streams to send data to a client piece by piece using streams from the "fs" module.
  - Regarding events, the ost important ones are:
    - `drain`
    - `finish`
  - The most important functions are:
  - `write()`
  - `end()`
- **Duplex streams**: "duplex" streams are both readable and writable at the same time. A good example would be a web socket from the "net" module. A web socket is a communication channel between a server and a client that works in both directions and stays open once the connection has been stablished.
- **Transform streams**: "transfrom" streams are duplex streams which at the same time can modify or transform the data as it is read or written. A good example is the "zlib" core module to compress data, which actually uses a transform stream.

The events and functions described above are for "Consume Streams", are built in Node.js. They are ready to use in our code. We can create our own streams as well.

# Lesson 37: Streams in Practice

We will start by creating a new file, "streams.js". Let's say that for some reason in our application we need to red a large text file from the file system and send it to the client. There are several ways of doing it.

The first thing is to require the `fs` package and also the `http`module. We can create the server directly after requiring the `http` module (the result of requiring the `http` module is the "http" object, and on there we can call the `createServer()` method, and then just save it into a variable):

```javascript
const fs = require('fs');
const server = require('http').createServer();
```

We can then listen to the "request" event and specify our callback. The **first solution** we are going to use is the most easy and straightforward one: simply read the file into a variable and once that is done send it to the client the way we already know:

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  // Solution 1:
  fs.readFile('test-file.txt', (err, data) => {
    if (err) console.log(err);
    res.end(data);
  });
});

server.listen(8000, '127.0.0.1', () => {
  console.log('Listening...');
});
```

If we run the application, we get the content of the file, which is "Node.js is the best!" repeated like 10.000 times. So it takes a lot of time to load everything.

This works just fine but the problem is that Node.js will have to load the entire file into memory, because only afer that is ready it can send the data to the client. This is a problem when the file is big and also when there are a ton of requests hitting the server simultaneously, because the Node.js process can very quickly run out of resources.

In order to avoid this problem, we can move on to the **second solution**, in which we will actually use streams. the idea is that we do not need to save the data read from the file into a variable that will have to be stored into memory. Instead, we will just create a readable stream. then, aas we receive each chunk of data, we send it to the client as a response, which is a writable stream.

We can use the `createReadStream()` method from the `fs` module. This creates a stream that reads text that is in the text file which we can then consume piece by piece.

Each time there is a piece of data (chunk) we can consume, a readable stream emits a "data" event, which we can listen to, and then execute a callback function on every chunk. This callback function will add this data into a writable stream, which is the response (using the `write()` method on the "response" stream). This will stream the content of the file right to the client, sending every piece of the content as it is read, up until the whole content of the file is read and streamed.

To finish, we also have to handle the event when all the data is read. In that case, the "end" event will be emited. As soon as that happens, we will do `res.end()`. In this case, the `end()` method signals that no more data is being sent to the writable stream.

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  // Solution 2: Streams
  const readable = fs.createReadStream('test-file.txt');
  readable.on('data', (chunk) => {
    res.write(chunk);
  });
  readable.on('end', () => {
    res.end();
  });
});

server.listen(8000, '127.0.0.1', () => {
  console.log('Listening...');
});
```

There is another event we can listen to on a writable stream: "error". In the callback function we will have access to the "error" object. We can log the error to the console, and then use `res.end()` to send an error message to the client. We can also set the status code to "500", for example:

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  // Solution 2: Streams
  const readable = fs.createReadStream('test-file.txt');
  readable.on('data', (chunk) => {
    res.write(chunk);
  });
  readable.on('end', () => {
    res.end();
  });
  readable.on('error', (err) => {
    console.log(err);
    res.statusCode(500);
    res.end('File not found!');
  });
});
```

This approach works perfectly, but there is still a problem with it. It is that our readable stream is much faster than sending the result with the response writable stream over the network. This will overwhelm the response stream, which could not handle all this incoming data so fast. This problem is called **backpressure**.

> [!NOTE] In this case the backpressure is provoked by the writable stream not being fast enough to send the response to the client nearly as fast as it is receiving it from the file.

We can avoid this problem by using the **third solution**, which consists in using the `pipe()` operator. The `pipe()` operator is available on every readable stream and it allows us to "pipe" the output of a readable stream right into the input of a writable stream. That will fix the problem of "backpressure", because it will handle the speed of the data coming in and the speed of the data coming out.

All we have to do is to create our readable stream just like we did before and then pipe it to the writable stream, which is the response:

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  // Solution 3:
  const readable = fs.createReadStream('test-file.txt');
  readable.pipe(res);
});

server.listen(8000, '127.0.0.1', () => {
  console.log('Listening...');
});
```

That is all we have to do in this solution: all we need is a readable source. Then we can use `pipe()` on it, and there we will have to add a writable destination. The destination could be a "duplex" or a "transform" stream as well (what maters is that we can write to the stream).

This approach does not only solve the "backpressure" problem, but it is also a more elegant and straightforward solution. It handles all the stuff we had to take care about behind the scenes.

We can also handle the error, by listening to the "error" event on the readable stream before the `pipe()`:

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  // Solution 3:
  const readable = fs.createReadStream('test-file.txt');
  readable
    .on('error', (err) => {
      console.log(err);
      res.statusCode = 500;
      res.end('File not found!');
    })
    .pipe(res);
});

server.listen(8000, '127.0.0.1', () => {
  console.log('Listening...');
});
```

# Lesson 38: How Requiring Modules Really Works

In the Node.js module system each Javascript file is treated as a separate module. Node.js uses the **CommonJS module system** (`require()`, `exports` or `module.exports`), which works specially well in the server.

There is also the ECMA or **ES module system**, which is used in the browser using the `import`/`export` syntax. Those are different modules systems that we will see in different situations.

There have been attempts to bring the ES native module system to Node.js, using file extensions like ".mjs". But so far they have not become popular.

Every module in Node.js has access to `require()`, although it is not standard Javascript. Behind the scenes, what happens when we import a module when we use `require()` with the module name as an argument is:

- **The path to the requires module is resolved and the file is loaded**: we can load three different types of modules (Node.js core modules, our own modules or 3rd party modules from NPM). This is how Node.js decides which module to load:
  1. It first tries to load a core module with the given name. It a core module exists, it will be automatically loaded.
  2. If the path starts with "./" or "../", it means it is a developer module. Node.js will try to load that file.
  3. If there is not a file with the specified path, Node.js will look for a folder with the given name and load `index.js` it it is on that folder.
  4. If the given module name is neither a core module nor a developer module, it will assume it is a module from NPM. It will go to the "node_modules/" folder and try to find it there and then load it.
  5. If the module cannot be found anywhere, then an error will be thrown and the execution of the application will be stopped.
- **A process called "Wrapping" happens**: after the module is loaded, its code is wrapped into a special function which gives us access to a couple of special objects, like `exports`, `require`, `module`, `__filename` and `__dirname`. These are like global variables, that are injected in every module. By doing this, Node.js achieves two important things: giving the developers access to these variables and keeping the top level variables in the modules private (so every module has its own scope).

  - `require`: function to require modules.
  - `module`: reference to the current module.
  - `exports`: a reference to `module.exports` used to export objects to a module.
  - `__filename`: absolute path of the current module's file.
  - `__dirname`: directory name of the current file.

- **The code in the module is executed**: the code in the module wrapper IIFE gets executed by the Node.js runtime.
- **The module "exports" are returned**:
  - The `require` function returns the exports of the required module.
  - These exports are stored in the `module.exports` object: in each module we can export variables which will in the end be returned by the `require` function. We do that by assigning variables to `module.exports`, or simply to `exports` (which is just a pointer to `module.exports`):
    - We use `module.exports` to export one single variable, e.g. one class or one function: we use `module.exports` and set it equal to the variable we want to export (`module.exports = Calculator`).
    - If we are looking to export multiple named variables, like multiple functions, then we should create these as properties of the `exports` object. For instance, if we wanted to create a "Calculator" module, we could create `exports.add`, `exports.multiply`, etc.
  - This is how we import data from one module into another. And this is why we usually assign the result of a required funcion call to a new variable, so that we can save the returned export.
- **The entire module is cached**: the modules are cached after the first time they are loaded. This means that if you require the same module multiple times you will always get the same result and the code in the module is only executed in the first call. In subsequent calls the code is simply retrieved from cache.

# Lesson 39: Requiring Modules in Practice

## Wrapper function

First, we are going to see how Node.js wraps the code in our modules into a wrapper function. For that, we will create a new file: "modules.js". In it, we will add code to log to the console the "arguments". "arguments" is an array in JS, which contains all the values that we pass into a function. So, if we log this array to the console and it shows some values it means that we are really in a function.

```javascript
console.log(arguments);
```

If we run "modules.js" we get the code in our arguments:

- The first one (`0`) is `exports`: it is empty (`{}`) because we are not exporting anything in this module.
- The second one (`1`) is the `require` function.
- The third one (`2`) is called `Module`.
- The fourth (`3`) and fifth (`4`) ones are the `__filename` and `__dirname`.

> [!NOTE] This proves that all the code in a module is wrapped and that we have access to its arguments.

We can also require the module "module" (which is internally used by Node.js), inside which we have the `wraper` property:

```javascript
console.log(require('module').wrapper);
```

This should log the wrapper function to the console:

```terminal
[
  '(function (exports, require, module, __filename, __dirname) { ',
  '\n});'
]
```

This is what Node.js internally uses, filling the body of the template with our module's code.

## Exporting and importing data between modules

For this, we will create a calculator. We will create a the first test module ("test-module-1.js"), in which we will create the class `Calculator`. In it, we will add a couple of methods (`add()`, multiply(), divide()).

Then, we can use `module.exports()` in order to export out `Calculator`:

```javascript
class Calculator {
  add(a, b) {
    return a + b;
  }

  multiply(a, b) {
    return a * b;
  }

  divide(a, b) {
    return a / b;
  }
}

module.exports = Calculator;
```

We can then save the exported value when importing. For instance, in the "modules.js" file:

```javascript
const C = require('./test-module-1');
```

> [!NOTE] We can use any name for the variable in the import.

We can now create a new instance of the `Calculator` class in our "modules.js" module:

```javascript
const C = require('./test-module-1');
const calc1 = new C();
console.log(calc1.add(2, 5)); // 7
```

We can do it in a more elegant way in the "test-module-1.js" module, assigning the class directly to the export:

```javascript
module.exports = class {
  add(a, b) {
    return a + b;
  }

  multiply(a, b) {
    return a * b;
  }

  divide(a, b) {
    return a / b;
  }
};
```

Now we are going to use `exports`. For this, we will create a "test-module-2.js" module. The alternative of using `module.exports` is to add propeerties to the `exports` itself.

Using again the calculator example from before, we could do it like this:

```javascript
exports.add = (a, b) => a + b;
exports.multiply = (a, b) => a * b;
exports.divide = (a, b) => a / b;
```

So we have created three anonymous functions and assigned them to three prpoerties of the `exports` object. When we import this module in the "modules.js" module we will have access to this `exports` object:

```javascript
const calc2 = require('./test-module-2');
console.log(calc2.add(2, 5)); // 7
console.log(calc2.multiply(2, 5)); // 10
```

When we require the module (using `exports`) we get access to the `exports` object. Getting an object allows us to use the power of **ES6 destructuring**, to do some cool tricks:

```javascript
const { add, multiply, divide } = require('./test-module-2');
console.log(add(2, 5)); // 7
console.log(multiply(2, 5)); // 10
```

> [!NOTE] We can get only the imports that we want using destructuring, for instance just `add` and `multiply`, instead of importing everything from the module.

> [!NOTE] This is a very common pattern used in Node.js.

## Caching

We will create another module ("test-module-3.js"), in which we will add a `console.log()` (some top-level code), and we will also export a function:

```javascript
console.log('Hello from the module');

module.exports = () => console.log('Log this beautiful text 🤩');
```

We can now require this module in "modules.js", without saving it to any variable. Instead, we are going to call the function right away. We will do it three times:

```javascript
require('./test-module-3')();
require('./test-module-3')();
require('./test-module-3')();
```

If we run "modules.js" we get:

```terminal
Hello from the module
Log this beautiful text 🤩
Log this beautiful text 🤩
Log this beautiful text 🤩
```

We have `Log this beautiful text 🤩` three times because we called the function 3 times, and `Hello from the module` once because of caching: technically, the module was only loaded once and so, the code inside of it was only executed once.

The first `Log this beautiful text 🤩` log comes from the first execution, but the other two come from cache. They were stored somewhere in the Node process' cache and when we called the function for the second and third time it was simply retrieved from there instead of loading the module again.
