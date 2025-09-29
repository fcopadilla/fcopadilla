# Table of Contents

1. [Lesson 110: Section Intro](#lesson-110-section-intro)
2. [Lesson 111: Debugging Node.js with ndb](#lesson-111-debugging-nodejs-with-ndb)
3. [Lesson 112: Handling Unhandled Routes](#lesson-112-handling-unhandled-routes)
4. [Lesson 113: An Overview of Error Handling](#lesson-113-an-overview-of-error-handling)
5. [Lesson 114: Implementing a Global Error Handling Middleware](#lesson-114-implementing-a-global-error-handling-middleware)
6. [Lesson 115: Better Errors and Refactoring](#lesson-115-better-errors-and-refactoring)
7. [Lesson 116: Catching Errors in Async Functions](#lesson-116-catching-errors-in-async-functions)
8. [Lesson 117: Adding "404 Not Found" Errors](#lesson-117-adding-404-not-found-errors)
9. [Lesson 118: Errors During Development vs Production](#lesson-118-errors-during-development-vs-production)
10. [Lesson 119: Handling Invalid Database IDs](#lesson-119-handling-invalid-database-ids)
11. [Lesson 120: Handling Duplicate Database Fields](#lesson-120-handling-duplicate-database-fields)
12. [Lesson 121: Handling Mongoose Validation Errors](#lesson-121-handling-mongoose-validation-errors)
13. [Lesson 122: Errors Outside Express: Unhandled Rejections](#lesson-122-errors-outside-express-unhandled-rejections)
14. [Lesson 123: Catching Uncaught Exceptions](#lesson-123-catching-uncaught-exceptions)

# Lesson 110: Section Intro

Error handling is a very important aspect of every backend application. In this section we are going to learn how to use Express and environment variables to build quite a robust error handling workflow.

# Lesson 111: Debugging Node.js with ndb

There are multiple ways of debugging Node.js code. For example, we could use VS Code for that. But Google released an amazing tool we can use to debug, called **ndb**.

We can stsart by installing ndb from NPM. ndb, which stands for "Node Debugger" is just another NPM package. We should install it as a global package:

```zsh
sudo npm i ndb save --global
```

> [!NOTE] If we are not able to install it globally, we can also install it locally as a dev dependency.

Once we the installation is complete, we can head over to the "package.json" file, where we can add another script, called "debug":

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "slugify": "^1.6.6",
    "validator": "^13.12.0"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "prettier": "^3.3.0"
  }
}
```

> [!NOTE] The newly added script will work no matter if we installed ndb globally or locally.

In order to run the script, we have to finish any running process, because it is going to start the server as well, and it will try to do it in the same port. If we write `npm run debug` in the Terminal and hit "Enter", a new Chrome window should open. this window is called a "headless Chrome". However, it is not a real Chrome, it is just the Node debugger.

In this window we can see the following:

- On the left sidebar we have the complete file system of the project.
- On the left sidebar, at the bottom, we have access to our NPM scripts, which we can actually run.
- We also have a console.
- We have a "Performance" tab.
- We have a "Memory" tab.

One interesting thing to know is that we can actually edit our files in the debuger. All the changes here will be persisted in the file.

The fundamental aspect of debugging is to set **breakpoints**. Breakpoints are points in por code that we can define in the debugger where our code will stop running, so that we can take a look at all our variables. This is extremely useful to find some bugs.

We can add a break point just clicking on the line number where we want the code to "freeze". The application is running at this point, and waiting for requests to come in.

We can right-click and select "Run this script" in the contextual menu in order to execute the script. When we do that, the code will stop at the break point, meaning that all the code that is above the break point has been executed, but not the one below. At this point we can see the values for the variables, just hovering on them. We can also see their values on the right side of the screen (in the "scope" section). Here we can also see the five variables we have access to in our modules: "**dirname", "**filename", the "require" function, "module" and "exports".

We can also take a look at the "app" variable, which is basically the Express application that we exported from "app.js". It contains a lot of stuff, but we can take a look at "\_router". In there we have: "stack", which is basically the middleware stack we have in our application. With this we can take a look at how the Express application works behind the scenes.

We have also access to the global variables. In here we can see the "process" variable. In there, we can see "process.env", which is where all of our environment variables are stored.

Once the code is stopped at one break point, we can continue the execution from there until the next breaking point (or until the end, if there are not any other break points).

If we make a request then (for instance "/tours"), we will have all the exepcted results in the debugger console. We can now add a break point in the function that handles the route "/tours" (`getAllTours()`). We will add it in the line which sends the response, so that we can take a look at how the "tour" variable looks like. In order to see it, we just need to make the request in Postman. Then, the code will stop at the defined break point, and we will have access to the following variables:

- Request ("req"), where we can see properties and methods such as the "baseUrl", "method" or the "query".
- Response ("res"), also with all its properties and methods.
- "tours", where we can see all the enabled 9 tours. Inside each one of the tours, we can see its values.
- "features": they are an instance pof the "APIfeatures" API. In there, we can find the "query" and "queryString".

In order to dive deeper on the debugging process, we can introduce a little bug in our code, and see how the different debugging tools work. We will do that in the "apiFeatures.js" file, removing the space in the `join()` method in the `limitFields()` function:

```javascript
  limitFields() {
    if (this.queryString.fields) {
      const fields = this.queryString.fields.split(',').join('');
      this.query = this.query.select(fields);
    } else {
      this.query = this.query.select('-__v');
    }

    return this;
  }
```

Joining without the space should give us a weird result. In order to test this out, we can make the request `GET http://127.0.0.1:3000/api/v1/tours?fields=name,duration`. Before snding the request, we should remove the break point. As the result, we get a "200 OK" status, but we do not get the name and duration of the tours:

```json
{
  "status": "success",
  "results": 9,
  "data": {
    "tours": [
      {
        "_id": "6689c1852cc16a109ca315af",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315af"
      },
      {
        "_id": "6689c1852cc16a109ca315b0",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b0"
      },
      {
        "_id": "6689c1852cc16a109ca315b1",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b1"
      },
      {
        "_id": "6689c1852cc16a109ca315b2",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b2"
      },
      {
        "_id": "6689c1852cc16a109ca315b3",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b3"
      },
      {
        "_id": "6689c1852cc16a109ca315b4",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b4"
      },
      {
        "_id": "6689c1852cc16a109ca315b5",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b5"
      },
      {
        "_id": "6689c1852cc16a109ca315b6",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b6"
      },
      {
        "_id": "6689c1852cc16a109ca315b7",
        "durationWeeks": null,
        "id": "6689c1852cc16a109ca315b7"
      }
    ]
  }
}
```

Let's pretend this is our bug now, and we need to find out where it comes from. For that, we can go to our debuger, and we can figure out that the error must com from the `limitFields()` method. So we can add a breakpoint at this specific point in the code, in the "tourController.js" file, because this is where the method will be called and from here we can enter that method.

We can make the request again. After doing that, we will be redirected to our debugger automatically. Then, we can use the "step" tool. This will basically run the next line of code. In this case, it will be inside the `.limitFields()` function. It will then move right into the function.

We can then take a look at what we have there: `this.query.fields` is "name,duration". We can then mocve to the next step, and if we see the value of the `fields` variable, we see that it is "nameduration", and that is where our bug is! We can even fix the error in the debugger. If we fix the code and give it a save, it will run it again.

We can then keep on stepping, until we get into the `select()` function. Since we are not interested at all in it, we can use the "step out of the current function" tool, which will move out to the next line.

Another interesting thing is that we can go to the "features" valiable, and in there look at "query", where we can find the "\_fields" property. It will contain "name" and "duration" set to 1. Those are the two values that we defined. We can also check the "options" property, where we can see `sort: {createdAt: -1}. This comes from our `sort()`method. There are also`limit`and`skip`, that comes from the `paginate()` method.

The **ndb** debugger is a very powerful tool, that we will keep using throughout the course. Sometimes we will see that it is quicker to throw a `console.log()`, though.

# Lesson 112: Handling Unhandled Routes

Our first step will be writing a handler for dealing with unhandled routes. Those are routes for which we did not define a handler function yet.

We can start by sending the request `GET http://127.0.0.1:3000/api/tours`. If we do that, we will get a "404 Not Found" status, with the following HTML response:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Error</title>
  </head>
  <body>
    <pre>Cannot GET /api/tours</pre>
  </body>
</html>
```

This is the default Express response for unknown routes.

Ther is another situation, which is if we add something weird after the correct route. For instance, we can make the request `GET http://127.0.0.1:3000/api/v1/tours/qwerty`. In this case, we will get a "404 Not Found" status, with the following JSON response:

```json
{
  "status": "fail",
  "message": {
    "stringValue": "\"qwerty\"",
    "valueType": "string",
    "kind": "ObjectId",
    "value": "qwerty",
    "path": "_id",
    "reason": {},
    "name": "CastError",
    "message": "Cast to ObjectId failed for value \"qwerty\" (type string) at path \"_id\" for model \"Tour\""
  }
}
```

This is because we already have a route which accepts an "id" parameter after "tours/". MongoDB is actually looking for a tour with that id, but cannot convert it to a valid MongoDB object id.

Going back to the first scenario, since we are building an API here, it does not make much sense to return HTML code. We can fix this and build a handler function which takes care of all the routes that are not matched by our handler functions.

For that, we can go back to our application and open the "app.js" file (which is basically the definition of our Express application). We can first get rid of all the middleware we no longer need, such as:

```javascript
app.use((req, res, next) => {
  console.log('Hello from the middleware... 👋!');
  next();
});
```

In order to create a route handler for a route that is not cached by any of the other route handlers, we should remember that any middleware function will be executed in the order they are in the code. If something after the existing route handlers is execute, it is because neither of them were able to cache the given route. So, if we add a middleware function after the current route handlers, it will be reached only if it is not handled by any of them.

In order to specify all the HTTP methods, so that we do not have to write a handler for all the verbs, we can use `app.all()`. then, in there, we would have to specify the URL. Since we want to handle any given URL, we can use the star (\*) for that. And the rest is just a regular handler function:

```javascript
const express = require('express');
const morgan = require('morgan');

const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');

const app = express();

// Middleware:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}
app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});

// Routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);

// Unhandled routes
app.all('*', (req, res, next) => {});

module.exports = app;
```

What we want our handler function to do is just sending back a response in JSON format. We will build a template literal, in which we can use the `originalUrl` property on the request, which is the URL that was requested:

```javascript
// Unhandled routes
app.all('*', (req, res, next) => {
  res.status(404).json({
    status: 'fail',
    message: `Cannot find ${req.originalUrl} on this server!`,
  });
});
```

We can now test this out, sending again the request `GET http://127.0.0.1:3000/api/tours`. If we do that, we now get a "404 Not Found" status, with the expected JSON response:

```json
{
  "status": "fail",
  "message": "Cannot find /api/tours on this server!"
}
```

Why did this work? The idea behind is is that if we reach this piece of code, it means that the request-response cyckle was not yet finished at this point in our code (if our request had matched any of the previous route handlers, it would have entered its handler function, and would have never continued to the next line in "app.js"). If we had added this middleware function before the route handlers, no matter what request we had made, we would get this response.

# Lesson 113: An Overview of Error Handling

Up until this point we have not properly handled errors. We have just sent back error messages in JSON format in every route handler in case something went wrong. Now, we are going to dive deeper in error handling in Express.

We can distinguish between to types of errors that can occur: **operational errors** and **programming errors**.

- **Operational Errors** are errors that we can predict will happen at some point, so we just need to handle them in advance. thsy have nothing to do with bugs in our code. Instead, they depend on the user, or system, or the network. Things like:

  - Invalid path accessed
  - Invalid user input (validator error from Mongoose)
  - Failed to connect to server
  - Failed to connect to database
  - Request timeout
  - Etc.

> [!NOTE] We can often see this kind of errors referred as "exceptions".

- **Programming Errors** are bugs that we programmers introduce in our code. They are inevitablñe, but they are also difficult to find and handle. Examples are:
  - Trying to read properties from `undefined`
  - Passing a number where an object was expected
  - Using `await` without `async`
  - Using `req.query` instead of `req.body`
  - Etc.

When we are talking about error handling with Express we mainly just mean operational errors, because these are the ones which are easy to catch and to handle with our Express application.

Express comes with error handling out of the box. All we have to do is to write a global error handling middleware which will then catch errors coming from all over the application, and then send back a nice response to the client, letting it know what is happening. Handling in this case means just sending back the response, but in some other cases it could mean different operations, such as retrying the operation, crashing the server, or just ignoring the error.

The beauty of having a global error handling middleware is that it allows for a nice separation of concerns so that we do not have to worry about error handling right in our business logic or our controllers. It will simply send the errors down to the error handler which will then decide waht to do with them next.

# Lesson 114: Implementing a Global Error Handling Middleware

The goal is to write a middleware function able to handle operational errors, so we do not have to handle errors in every individual handler function. In Express this is actually very easy to build (Express already comes with error handling features out of the box).

We have to include this error handling middleware in the "app.js" file. As always, we start by using `app.use()`, and in there we can add our middleware function.

In order to define an error handling middleware function we have to give four arguments to it (and Express will automatically recognise it as an error handling middleware, and therefore only call it when there is an error): "error", "request", "response" and "next".

```javascript
// Error handling middleware:
app.use((err, req, res, next) => {});
```

As the first version of this function, we will just give back a response to the client.

Regarding the status, we do not really know which status code and status we need to return. So we will need to read them from the error object. Since there could be errors that do not have a status code themselves, we can define default values for both the status code and the status:

- The default value will be "500", which stands for "Internal Server Error".
- The default value the status will be "error".

Then, we can include the "sttus" and "message" to the JSON response:

```javascript
// Error handling middleware:
app.use((err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
});
```

> [!NOTE] We get an "error" status for 5XX errors, and "fail" for 4XX errors.

The second step is to actually create an error. We can do that in the "Unhandled routes" middleware. For that, we create an "err" variable, which will make use of the built in error constructor. On it, we can pass in a string, which will then be our error "message" property. We can then add the "status" and "statusCode" properties to the error object.

Then, we need to add `next()` so that the code can reach the next step, which will be the error handling middleware. But now we have to pass in the error into it:

> [!NOTE] If the `next()` function receives an argument, no matter what it is, Express will automatically assume there was an error, and the argument is the error. Express will then skip all the other middleware functions in the stack and will go directly to the global error handling middleware.

```javascript
// Unhandled routes
app.all('*', (req, res, next) => {
  // res.status(404).json({
  //   status: 'fail',
  //   message: `Cannot find ${req.originalUrl} on this server!`,
  // });

  const err = new Error(`Cannot find ${req.originalUrl} on this server!`);
  err.status = 'fail';
  err.statusCode = 404;

  next(err);
});
```

We can test this out making an unhandled route request, for instance `GET http://127.0.0.1:3000/api/tours`. After sending the request we will get a "404 Not Found" error, with the following response:

```json
{
  "status": "fail",
  "message": "Cannot find /api/tours on this server!"
}
```

We could now replace all of our error handling code by this kind of logic. But we will instead build our own error handling class, so we do not have to write all that code, and have a more streamlined class of our own.

# Lesson 115: Better Errors and Refactoring

Let's build a better and more useful error class, and also do some refactoring. We will start by creating a new file in the "utils" folder, "appError.js". This file will contain the "AppError" class.

In this class, we will want all of our "AppError" objects to inherit from the built-in error handling, so we will extend from the built-in "Error" class:

```javascript
class AppError extends Error {}
```

Then we have to add the **constructor function**, and what we are going to pass into an object created from this class, which is the "message" and the "statusCode".

When we inherit from a parent class, we call `super` in order to call the parent constructor. And we do that with "message", because "message" is the only parameter that "Error" accepts.

Then, we want to include the "statusCode" and "status", which will be either "fail" or "error", depending on the status code. For this, we can transform the "statusCode" into a string and then use the `startsWith()` method in order to check whether it starts with a "4" (then, the status would be "fail", or "error" otherwise). We can use a ternary operator for that.

Next up, all the errors we will handle using this class will be operational errors. So we can create an "isOperational" property, that we can set to "true". This will allow us to differentiate actual operational errors from programming errors, or bugs coming from the packages we require:

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;
  }
}
```

> [!NOTE] It is important to note why we have not used `this.message = message`. We have instead used `super(message)` to call the parent class which is "Error", and whatever we pass in to it will be the "message". By doing this, we are setting the "message" property to the incoming message.

The last step is to capture the "**stack trace**", which will show us where the error happens. We can see what the stack trace is by adding a `console.log()` in the Error Handling Middleware in the "app.js" file:

```javascript
// Error handling middleware:
app.use((err, req, res, next) => {
  console.log(err.stack);

  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
});
```

If we now force the error in Postman, we get the following error trace in the console:

```zsh
Error: Cannot find /api/tours on this server!
    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/app.js:32:15
    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:145:7)
    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)
    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)
    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15
    at param (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:365:14)
    at param (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:376:14)
    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:421:3)
    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)
```

This is the information we get from the stack trace, and which tells us exactly where the error happened, including the call stack that in the end originated this error.

> [!NOTE] Each and every error gets its stack trace.

So we want to get this stack trace and also at the same time not add our class to that stack trace. For that, we just have to add `Error.captureStackTeace()`. And in there include th current object, which is `this`, and then the upper class itself, which is `this.constructor`:

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

This way, when an object is created and the constructor function is called, that function call is not going tp appear in the stack trace and will not polute it.

So this is our "AppError" class. Now we can export it:

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}

module.exports = AppError;
```

We can now import the "AppError" class into the "app.js" file:

```javascript
const AppError = require('./utils/appError');
```

We can now go ahead and use it, in the unhandled routes middleware. For this, we first remove everything from before and create the error object inside `next()`, including the error message and the status code:

```javascript
// Unhandled routes
app.all('*', (req, res, next) => {
  next(new AppError(`Cannot find ${req.originalUrl} on this server!`, 404));
});
```

> [!NOTE] The "fail" status will be automatically figured out from the constructor function.

We can now test out the wrong route in Postman, and we will get the same "404 Not Found" error with the same response:

```json
{
  "status": "fail",
  "message": "Cannot find /api/tours on this server!"
}
```

And we also get the same stack trace in the console.

Finally, we also want to export the handler function for the error handling middleware, because throughout the project we are going to build a couple of different functions for handling different types of errors, and we want all these functions to be in the same file. Handlers are also called "controllers". So we can now create an error controller file in our "controllers" folder, called "errorController.js".

> [!NOTE] Having an "errorController.js" file may look a little weird, since we do not have an "error" resource. But it kind of makes sense, because at the end of the day these functions will be used to control our errors.

In it, we can just export the handler function in the error handling middleware:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
};
```

Now, we have to plug-in our function in the error handling middleware in the "app.js" file. First, we have to import it:

```javascript
const globalErrorHandler = require('./controllers/errorController');
```

And then, we can include this as the argument for the error handling middleware:

```javascript
// Error handling middleware:
app.use(globalErrorHandler);
```

# Lesson 116: Catching Errors in Async Functions

In this lecture we are going to implement a better way of catching errors in our async functions. Right now we do so by using the "try/catch" blocks. This makes our code messy and unfocused, because we lose the focus of what is really important (whatever is inside the "try" block), by adding the "try" and "catch" blocks, with the extra indentation. We also have a lot of duplicated code, because the code in the "catch" block is quite similar in all the functions: we are just sending the response, which by the way should not even be sent here, but by the global error handling middleware.

The solution is to put the "try/catch" blocks outside of our handler functions, on a higher level function. This function can be called "catchAsync", because its only goal is to catch any error.

So, in our "tourController.js" file we can do this for the "createTour" function. Into this "catchAsync" function we will pass in a function ("fn"), which is where we want to catch the asynchronous error. Then, we are going to call this function, passing in a request and a response, and also "next".

```javascript
const catchAsync = (fn) => {
  fn(req, res, next);
};
```

We will also need to add "next" to all the functions, so we can pass the error to the global error handling middleware.

"fn" will be an asynchronous function (because we will pass in our existing asynchronous functions). And asynchronous functions return promises. When there is an error in an asynchronous function it means that the promise has been rejected. So when we call the function we can then catch the error. We can catch the error, and pass the error using "next":

```javascript
const catchAsync = (fn) => {
  fn(req, res, next).catch((err) => next(err));
};
```

In the `createTour()` function, we have to wrap it into `catchAsync()`, and then remove the "try/catch" blocks (besides adding "next" as an argument):

```javascript
exports.createTour = catchAsync(async (req, res, next) => {
  const newTour = await Tour.create(req.body);

  res.status(201).json({
    status: 'success',
    data: {
      tour: newTour,
    },
  });
});
```

The "catch" block will be transferred to the `catchAsync()` function.

"fn" will then be the content of the `createTour()` function. This will return a promise. There are two big problems why this will not work as it is implemented:

- First, the function call inside `catchAsync()` has no way of knowing "req", "res" and "next", because we did not pass them in to the function.
- Second, when calling `createTour()` we are calling the async function: we are calling the asynchronous function in the parenthesis right away, and that is not how it is supposed to work. `createTour()` shoud be a function, but not the result of calling a function. The function passed in to `catchAsync()` should not be immediately called, but instead we should wait until Express calls it. And Express will call it as soon as someone hits the route that needs the `createTour()` controller function.

The solution to that is to make the `catchAsync()` function return another function which will then be assigned to `createTour()`. That function can then be called when necessary:

```javascript
const catchAsync = (fn) => {
  return (req, res, next) => {
    fn(req, res, next).catch((err) => next(err));
  };
};
```

We can simplify this a bit, because all we need to pass in inside the `catch()` method is the function and it will then be called automatically with the parameter that this callback receives:

```javascript
const catchAsync = (fn) => {
  return (req, res, next) => {
    fn(req, res, next).catch(next);
  };
};
```

Let's recap here:

- In order to get rid of our "try/catch" blocks, we simply wrapped our asynchronous function inside of the `asyncCatch()` function that we created.
- This function will then return a new anonymous function which will then be assigned to `createTour()`. Basically it is this anonymous function that will be called as soon as a nesw tour should be created using the `createTour()` handler. That is why it has the exact same signature as the asynchronous function, with "request", "response" and "next".
- What the anonymous function will do is to call the function that we passed in initially and it will execute all the code that is in there. - Since we are passing in an asyncronous function, it will return a promise, and therefore in case there is an error or in other words, in case the promise gets rejected, we can then catch the error using the `catch()` method that is available on all promises.
- In the end, is that `catch()` method which will pass in the error into the `next()` function, which will then make it so that our error ends up in our global error handling middleware.

So, if we now create a new tour and some error happens such as an invalid input, then that error shoyld be catched in the `catch()` method and will then be propagated to our error handling middleware. That one will send back the error response that we were expected to receive.

We can try this out by using making the request `POST http://127.0.0.1:3000/api/v1/tours` in Postman, with the following payload (missing the required "duration" field):

```json
{
  "name": "TestTourTwo",
  "maxGroupSize": 1,
  "difficulty": "easy",
  "price": 200,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg",
  "ratingsAverage": 4
}
```

We get a "500 Internal server error" error, with the following response:

```json
{
  "status": "error",
  "message": "Tour validation failed: duration: A tour must have a duration"
}
```

Which is exactly the error message we were supposed to receive. The "500" status code we received is simply due to the fact that the error that was propagated to the global error handling middleware did not have any status code specified (and "500" is our default value). We will fix that later in the course.

> [!IMPORTANT] So, our `catchAsync()` function works as intended and the error was correctly propagated so it was catched by the global error handling middleware, which then sent the expected response back to the client.

We can now go ahead and export this `catchAsync()` function into its own file, into the "utils" folder ("catchAsync.js"):

```javascript
module.exports = (fn) => {
  return (req, res, next) => {
    fn(req, res, next).catch(next);
  };
};
```

We can then import it as "catchAsync" in the "tourController.js" file:

```javascript
const catchAsync = require('../utils/catchAsync');
```

Now, all we have to do is to get rid of all the "try/catch" blocks and wrap all the handlers into the `catchAsync()` function, and also add "next" to all the handler functions as well. The "tourController.js" file will end up being like this:

```javascript
const Tour = require('../models/tourModel');
const APIFeatures = require('../utils/apiFeatures');
const catchAsync = require('../utils/catchAsync');

// Middleware functions
exports.aliasTopTours = (req, res, next) => {
  req.query.limit = '5';
  req.query.sort = '-ratingsAverage,price';
  req.query.fields = 'name,price,ratingsAverage,summary,difficulty';
  next();
};

// Handler functions:
exports.getAllTours = catchAsync(async (req, res, next) => {
  // RUN THE API FEATURES
  const features = new APIFeatures(Tour.find(), req.query)
    .filter()
    .sort()
    .limitFields()
    .paginate();

  // EXECUTE THE QUERY
  const tours = await features.query;

  // SEND THE RESPONSE
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

exports.getTour = catchAsync(async (req, res, next) => {
  const tour = await Tour.findById(req.params.id);

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});

exports.createTour = catchAsync(async (req, res, next) => {
  const newTour = await Tour.create(req.body);

  res.status(201).json({
    status: 'success',
    data: {
      tour: newTour,
    },
  });
});

exports.updateTour = catchAsync(async (req, res, next) => {
  const tour = await Tour.findByIdAndUpdate(req.params.id, req.body, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
    data: {
      tour: tour,
    },
  });
});

exports.deleteTour = catchAsync(async (req, res, next) => {
  await Tour.findByIdAndDelete(req.params.id);

  res.status(204).json({
    status: 'success',
    data: null,
  });
});

exports.getTourStats = catchAsync(async (req, res, next) => {
  const stats = await Tour.aggregate([
    {
      $match: { ratingsAverage: { $gte: 4.5 } },
    },
    {
      $group: {
        _id: { $toUpper: '$difficulty' },
        numTours: { $sum: 1 },
        numRatings: { $sum: '$ratingsQuantity' },
        avgRating: { $avg: '$ratingsAverage' },
        avgPrice: { $avg: '$price' },
        minPrice: { $min: '$price' },
        maxPrice: { $max: '$price' },
      },
    },
    {
      $sort: {
        avgPrice: 1,
      },
    },
    // {
    //   $match: { _id: { $ne: 'EASY' } },
    // },
  ]);

  res.status(200).json({
    status: 'success',
    data: {
      stats,
    },
  });
});

exports.getMonthlyPlan = catchAsync(async (req, res, next) => {
  const year = req.params.year * 1;

  const plan = await Tour.aggregate([
    {
      $unwind: '$startDates',
    },
    {
      $match: {
        startDates: {
          $gte: new Date(`${year}-01-01`),
          $lte: new Date(`${year}-12-31`),
        },
      },
    },
    {
      $group: {
        _id: { $month: '$startDates' },
        numTourStarts: { $sum: 1 },
        tours: { $push: '$name' },
      },
    },
    {
      $addFields: { month: '$_id' },
    },
    {
      $project: {
        _id: 0,
      },
    },
    {
      $sort: { numTourStarts: -1 },
    },
    {
      $limit: 12,
    },
  ]);

  res.status(200).json({
    status: 'success',
    data: {
      plan,
    },
  });
});
```

We can test this out, and we will get the expected results. For instance, we can try to get a tour that does not exist, getting again a "500" status code which is not correct, but with the correct error message.

> [!NOTE] These errors come directly from Mongoose, so right now we do not have a way to specify a status code to them.

> [!NOTE] We could have used our `catchAsync()` function in our router, instead of doing it in the "tourController.js" file. That would have had the exact same result. But if we did like that, we would have to remember which of the handler functions is an asynchronous function.

# Lesson 117: Adding "404 Not Found" Errors

We will now make more use of our "AppError" class by adding a couple of "404" errors in some of out tour handler functions. We can follow the last example, where we wanted to get a tour that does not exist: we made the request `GET http://127.0.0.1:3000/api/v1/tours/666f0987d1fa7c0269018fa1mm` (where "666f0987d1fa7c0269018fa1mm" is not a valid id). When we executed the request in Postman, we received a "500 Internal server error" error, with the following response:

```json
{
  "status": "error",
  "message": "Cast to ObjectId failed for value \"666f0987d1fa7c0269018fa1mm\" (type string) at path \"_id\" for model \"Tour\""
}
```

This error that we got is basically that Mongoose could not convert the given string into a valid id for MongoDB. But if we actually use a valid MongoDB id, for instance taking one of our existing ones and changing just one character. The result will still be a valid MongoDB id.

For instance, we can take "6689c1852cc16a109ca315af", change it by "6689c1852cc16a109ca315am", and make the request `GET http://127.0.0.1:3000/api/v1/tours/6689c1852cc16a109ca315am`, getting "200 OK", with the response:

```json
{
  "status": "success",
  "data": {
    "tour": null
  }
}
```

That is not really what we want. What we want here is to get a "404 Not found" status, with a response message saying that the tour could not be found. We can use the "AppError" class in order to do that.

For that, we have to keep in mind that we have received "null" as the tour. So we can go to our `getTour()` handler and, if there is no tour, we can create our error. For that, first we have to import the "appError.js" module:

```javascript
const AppError = require('../utils/appError');
```

And then we can add the logic to the `getTour()` function, using `next()` and creating a new error object, if there is not a valid id. We need to return it, so that it returns immediately, and not move on to the next line, and try to send back two responses:

```javascript
exports.getTour = catchAsync(async (req, res, next) => {
  const tour = await Tour.findById(req.params.id);

  if (!tour) {
    return next(new AppError('No tour found with that ID', 404));
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});
```

If we now make the request `GET http://127.0.0.1:3000/api/v1/tours/6689c1852cc16a109ca315ac`, we will get a "404 Not Found" status, with the response:

```json
{
  "status": "fail",
  "message": "No tour found with that ID"
}
```

> [!NOTE] The "fail" status comes from our class.

So this is how the error handling works: we create an error object and pass it into `next()`. As soon as `next()` receives something it assumes it is an error and it will jump straight into the global error handling middleware, which will then send back the response for us.

We can then add this same logic into all the rest of the handlers that query tours based on the ID:

"updateTour":

```javascript
exports.updateTour = catchAsync(async (req, res, next) => {
  const tour = await Tour.findByIdAndUpdate(req.params.id, req.body, {
    new: true,
    runValidators: true,
  });

  if (!tour) {
    return next(new AppError('No tour found with that ID', 404));
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour: tour,
    },
  });
});
```

"deleteTour":

```javascript
exports.deleteTour = catchAsync(async (req, res, next) => {
  const tour = await Tour.findByIdAndDelete(req.params.id);

  if (!tour) {
    return next(new AppError('No tour found with that ID', 404));
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
});
```

We will not inckude the "404" error into `getAllTours()`. When there are no results, for instance because there are no tours matching the applied filter, or because the page that was requested does not exist, we could consider sending a "404" error and saying that the data was not found. But that is not entirely correct for this request, because there was not really an error: the request was correctly received, the database correctly searched for the tours, and it found exactly 0 records. And those 0 records is what we are going to send back to the client along with the "200" status. If there is an error in the database, Mongoose will automatically throw an error.

# Lesson 118: Errors During Development vs Production

In this lecture we are going to implement some logic in order to send different errors messages for the development and production environments.

Right now we are sending the same error response to everyone, no matter if we are in development or production (as defined in "errorController.js"):

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
};
```

But the idea is that in **production** we want to leak as little information about our errors to the client as possible, like a nice human-friendly message so that the user knows what is wrong.

On the other hand, when we are in **development** we want to get as much information about the error that occurred as possible. And we want that back at the error message that is coming back. We could also log this information to the console, but it is way more useful to have that information right in the response we get in Postman.

We can already distinguish between the production and development environments, using the "NODE_ENV" environment variable. So we can use that to define different types of errors in our "errorController.js" file:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
  } else if (process.env.NODE_ENV) {
  }

  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
};
```

For errors in development, we will want to add the stack trace and the original error. On the other hand, for errors in production, the status and the message will be enough:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    res.status(err.statusCode).json({
      status: err.status,
      error: err,
      message: err.message,
      stack: err.stack,
    });
  } else if (process.env.NODE_ENV === 'production') {
    res.status(err.statusCode).json({
      status: err.status,
      message: err.message,
    });
  }
};
```

This already looks a little bit messy, so we can export them into their own functions (because we will later add a lot more code here). So we can define the `sendErrorDev()` and `sendErrorProd()` functions, which will receive the error ("err") and the response object ("res"), because this is how we can send the response back.

The "errorController.js" file will then look like this:

```javascript
const sendErrorDev = (err, res) => {
  res.status(err.statusCode).json({
    status: err.status,
    error: err,
    message: err.message,
    stack: err.stack,
  });
};

const sendErrorProd = (err, res) => {
  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
  });
};

module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    sendErrorProd(err, res);
  }
};
```

We can now take it to the next level and talk about operational errors again. For that, let's move to the "appError.js" (class) file. There, we defined all the errors with "isOperational" set to "true" (so all the errors we created ourselves will be operational errors). And it is only for these operational errors for which we want to send a message back to the client, at least in production. So that, on the other hand, when we have a programming error or some other error that comes for example from a third party package, we do not want to send back any message about that to the client in production.

So we can use this "isOperational" property in our error controller in the `sendErrorProd()` function: only if the error is operational, we will want to send the error response. In every other case, we will send back a very generic response message to the client:

```javascript
const sendErrorProd = (err, res) => {
  if (err.isOperational) {
    res.status(err.statusCode).json({
      status: err.status,s
      message: err.message,
    });
  } else {
    res.status(500).json({
      status: 500,
      message: 'Something went very wrong!',
    });
  }
};
```

> [!NOTE] This is a very standard procedure.

For us programmers, it is interesting to know that these errors occurred, so we can also log them to the console:

```javascript
const sendErrorProd = (err, res) => {
  if (err.isOperational) {
    res.status(err.statusCode).json({
      status: err.status,
      message: err.message,
    });
  } else {
    // 1) Log the error to the console:
    console.error('ERROR 💥', err);

    // 2) Send a generic response to the client:
    res.status(500).json({
      status: 500,
      message: 'Something went very wrong!',
    });
  }
};
```

> [!NOTE] There are real logging libraries on NPM that we could use here instead of this simple log, but logging the error to the console will make the error visible on the logs on the hosting platform that we use. That will be enough for a simple application like this.

We can now recap what we have done so far:

- We are distinguishing between errors in development and errors in production:
- When we are in development, we use the `sendErrorDev()` function: We want to send back as many details as possible to the client, in order to get rid of the bug if it is a programming error. If it is an operational error, we also want to see what is going on.
- When we are in production, which is arguably the most important part of our application, then we distinguish between operational errors (errors that we know and trust) and other errors (unexpected):
  - If the error is operational, we can send appropriate error messages for the client to know what went wrong.
  - On the other hand, when we have these unknown errors we want to send a very generic message (like "Something went wrong") and also log the error to the console so that we know that it happened.

In order for this to work, there is something very important we need to do: right now there are errors coming from Mongoose (for example validation errors) that we are not marking as "operational". They will be just handled using this generic error message. Of course, we will need to mark them as "operational" so that we can then send an appropriate message back to the client. We will include that in the "else if" block in the error controller function, and will do that in the next couple of lectures.

There are 3 types of Mongoose errors we need to mark as "operational" so that we can send back meaningful messages to the client:

- Searching for tours with invalid database IDs
- Trying to create a tour with a duplicate name
- Data validation errors

We will only want to do this in **production**.

# Lesson 119: Handling Invalid Database IDs

The first Mongoose error we have to handle as "operational" is when we try an invalid ID in the request, something that Mongoose is not able to convert it into a MongoDB ID.

For instance, we can make the request `GET http://127.0.0.1:3000/api/v1/tours/wwwwwwwwww`, and we will get an error with a status "500 Internal Server Error", and the following response:

```json
{
  "status": "error",
  "error": {
    "stringValue": "\"wwwwwwwwww\"",
    "valueType": "string",
    "kind": "ObjectId",
    "value": "wwwwwwwwww",
    "path": "_id",
    "reason": {},
    "name": "CastError",
    "message": "Cast to ObjectId failed for value \"wwwwwwwwww\" (type string) at path \"_id\" for model \"Tour\""
  },
  "message": "Cast to ObjectId failed for value \"wwwwwwwwww\" (type string) at path \"_id\" for model \"Tour\"",
  "stack": "CastError: Cast to ObjectId failed for value \"wwwwwwwwww\" (type string) at path \"_id\" for model \"Tour\"\n    at model.Query.exec (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/query.js:4498:21)\n    at Query.then (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/query.js:4592:15)"
}
```

In order to handle this type of error, we will add some logic in the error controller, in the "production" block. In there, we will include an "if" block, to check if the error name is "CastError" and then call a new function we will create, called `handleCastErrorDB()`. We will pass in the error returned by Mongoose, and the function will return a new error object created by the "AppError" class (this error will be marked as "operational" like all the errors created after the class):

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    if (err.name === 'CastError') handleCastErrorDB(err);

    sendErrorProd(err, res);
  }
};
```

We have to save this new error to an "err" variable. Since it is not a good practice to overwrite the arguments of a function, so instead of doing that, we are going to make a hard copy of the error object. For that, we will use destructuring of the original "err" argument to make a copy in to a new variable, "error". After that, we will use "error", instead of "err":

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };

    if (err.name === 'CastError') error = handleCastErrorDB(error);

    sendErrorProd(error, res);
  }
};
```

We can now go ahead and create the `handleCastErrorDB()` function. It will receive an error ("err"). Then, if we take a look at the curren error response in Postman, we have the "path" and the "value":

- The "path" is basically the name of the field for which the input data is in the wrong format.
- The "value" is the incorrect value that we passed in.

We can have this type of error not only for the id, but for any other field that we query for with the value in the wrong format. We will create a string saying that we have an invalid value for the given field, and then return our own app error (first we will have to import the "appError.js" module), with the newly created message and status code "400", standing for "Bad Request":

```javascript
const AppError = require('../utils/appError');

const handleCastErrorDB = (err) => {
  const message = `Invalid ${err.path}: ${err.value}.`;
  return new AppError(message, 400);
};
```

With this, we have transformed our weird error coming from Mongoose into an operational error with a nice error message that an actual human can read.

We can test this out changing the environment to "production" (we can use the "start:prod" script in our "package.json" file for that). If we now make the same request `GET http://127.0.0.1:3000/api/v1/tours/wwwwwwwwww` in Postman, we get an error with the "400 Bad Request" status and the expected response:

```json
{
  "status": "fail",
  "message": "Invalid _id: wwwwwwwwww."
}
```

# Lesson 120: Handling Duplicate Database Fields

Let's now handle the error that occurs when we try to create duplicate values for fields that are supposed to be unique.

If we try to force this type of error, for example creating a new tour with an already existing name, we get the following error response:

```json
{
  "status": "error",
  "error": {
    "driver": true,
    "name": "MongoError",
    "index": 0,
    "code": 11000,
    "keyPattern": {
      "name": 1
    },
    "keyValue": {
      "name": "The Forest Hiker"
    },
    "statusCode": 500,
    "status": "error"
  },
  "message": "E11000 duplicate key error collection: natours.tours index: name_1 dup key: { name: \"The Forest Hiker\" }",
  "stack": "MongoError: E11000 duplicate key error collection: natours.tours index: name_1 dup key: { name: \"The Forest Hiker\" }\n    at MongoError.create (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/core/error.js:59:12)\n    at toError (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/utils.js:130:22)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/operations/common_functions.js:258:39\n    at handler (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/core/sdam/topology.js:961:24)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/cmap/connection_pool.js:352:13\n    at handleOperationResult (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/core/sdam/server.js:567:5)\n    at MessageStream.messageHandler (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/cmap/connection.js:308:5)\n    at MessageStream.emit (node:events:518:28)\n    at processIncomingData (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/cmap/message_stream.js:144:12)\n    at MessageStream._write (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongodb/lib/cmap/message_stream.js:42:5)\n    at writeOrBuffer (node:internal/streams/writable:564:12)\n    at _write (node:internal/streams/writable:493:10)\n    at Writable.write (node:internal/streams/writable:502:10)\n    at TLSSocket.ondata (node:internal/streams/readable:1007:22)\n    at TLSSocket.emit (node:events:518:28)\n    at addChunk (node:internal/streams/readable:559:12)"
}
```

This error does not have a "name" property, because it was not created by Mongoose, but instead by the underlying MongoDB driver. So what we will use to identify it is the `"code": 11000` value.

So we can add another "if" block, based on the `err.code` property, which then assigns the error returned by a new controller `handleDuplicateFieldsDB()` to the "error" variable, to the error controller (in production):

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);

    sendErrorProd(error, res);
  }
};
```

We can then create the `handleDuplicateFieldsDB()` function:

```javascript
const handleDuplicateFieldsDB = (err) => {
  const message = `Duplicate value: x. Please use a different value!`;
  return new AppError(message, 400);
};
```

We now have to give a value for "x". In the example above, this should be "The Forest Hiker". For MongoDB errors, there is a description of the error, we can see at the first line of the error stack:

```javascript
"MongoError: E11000 duplicate key error collection: natours.tours index: name_1 dup key: { name: \"The Forest Hiker\" }\n
```

This contains the string we are looking for, and it is stored in the "errmsg" error property. This property is not added to "error" when we build it from using the spread operator on "err" in the error controller, so we have to add it manually:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);

    sendErrorProd(error, res);
  }
};
```

Now, this property will be passed into the `andleDuplicateFieldsDB()` function, and we can use it in order to get the string. For that, we can use a regular expression, to extract the text that is between quotes from "err.errmsg":

> [NOTE] Regular expressions are usually tricky to use, so it is always a good idea to Google for the right one.

```javascript
const handleDuplicateFieldsDB = (err) => {
  const value = err.errmsg.match(/(["'])(\\?.)*?\1/);
  console.log(value);
  const message = `Duplicate value: ${value}. Please use a different value!`;
  return new AppError(message, 400);
};
```

If we make the request in Postman and review the console, we will see the array returned by the `match()` method with the regular expression:

```zsh
[
  '"The Forest Hiker"',
  '"',
  'r',
  index: 84,
  input: 'E11000 duplicate key error collection: natours.tours index: name_1 dup key: { name: "The Forest Hiker" }',
  groups: undefined
]
```

So we can keep with the first element in the array, in order to get the quoted text:

```javascript
const handleDuplicateFieldsDB = (err) => {
  const value = err.errmsg.match(/(["'])(\\?.)*?\1/)[0];
  const message = `Duplicate value: ${value}. Please use a different value!`;
  return new AppError(message, 400);
};
```

If we make the request again in Postman, we will get a "400 Bad Request" error, with the following response:

```json
{
  "status": "fail",
  "message": "Duplicate value: \"The Forest Hiker\". Please use a different value!"
}
```

# Lesson 121: Handling Mongoose Validation Errors

If we try, for instance, to update a tour with some invalid data, we will get a validation error coming from Mongoose. To illustrate this, we can make the request `PATCH http://127.0.0.1:3000/api/v1/tours/6689c1852cc16a109ca315af` with the following payload:

```json
{
  "ratingsAverage": 6,
  "difficulty": "whatever"
}
```

We will get a "500 Internal Server Error" with the following response:

```json
{
  "status": "error",
  "error": {
    "errors": {
      "name": {
        "name": "ValidatorError",
        "message": "A tour name must have more or equal than 10 characters",
        "properties": {
          "message": "A tour name must have more or equal than 10 characters",
          "type": "minlength",
          "minlength": 10,
          "path": "name",
          "value": "Short"
        },
        "kind": "minlength",
        "path": "name",
        "value": "Short"
      },
      "difficulty": {
        "name": "ValidatorError",
        "message": "Difficulty is either easy, medium or difficult",
        "properties": {
          "message": "Difficulty is either easy, medium or difficult",
          "type": "enum",
          "enumValues": ["easy", "medium", "difficult"],
          "path": "difficulty",
          "value": "whatever"
        },
        "kind": "enum",
        "path": "difficulty",
        "value": "whatever"
      },
      "ratingsAverage": {
        "name": "ValidatorError",
        "message": "A rating must be below 5.0",
        "properties": {
          "message": "A rating must be below 5.0",
          "type": "max",
          "max": 5,
          "path": "ratingsAverage",
          "value": 6
        },
        "kind": "max",
        "path": "ratingsAverage",
        "value": 6
      }
    },
    "_message": "Validation failed",
    "statusCode": 500,
    "status": "error",
    "name": "ValidationError",
    "message": "Validation failed: name: A tour name must have more or equal than 10 characters, difficulty: Difficulty is either easy, medium or difficult, ratingsAverage: A rating must be below 5.0"
  }
}
```

Inside the "error" property we get an object with an error object ("errors") for every validation which failed. Each of them has a nice error message, which is the one we defined in our schema.

Now, we have to use this in order to build a meaningful error message to the client. For that, we will want to extract these messages and put them in a unique string.

First, we will start by creating the condition in the error controller function. For that, we can use the "name" property, which in this case should be equal to "ValidationError". In that case, "error" should be equal to the result of the `handleValidationErrorDB()` function:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);
    if (err.name === 'ValidationError') error = handleValidationErrorDB(error);

    sendErrorProd(error, res);
  }
};
```

Now, we can create a first version of the `handleValidationErrorDB()` function:

```javascript
const handleValidationErrorDB = (err) => {
  const message = `Invalid input data.`;
  return new AppError(message, 400);
};
```

If we now make the same request as before (`PATCH http://127.0.0.1:3000/api/v1/tours/6689c1852cc16a109ca315af`) in production, we will get a "400 Bad Request" error, with the following error message:

```json
{
  "status": "fail",
  "message": "Invalid input data."
}
```

We can improve this if we can specify the validation errors that occurred. For that, we will have to create a big string with the message in each of the validation errors. In order to do that, we have to loop over the "errors" object and then extract all the error messages to a new array.

In JS, we use `Object.values()` to loop over an object (the elements of an object). So we will create a variable called "errors" which will be an array containing all the error messages, wihich will be the result of applying `Object.values()` on `err.errors`. We will loop over it using the `map()` method, and in each iteration we will simply return the error message.

We can add a `console.log()` to see the value of "errors":

```javascript
const handleValidationErrorDB = (err) => {
  const errors = Object.values(err.errors).map((el) => el.message);
  console.log(errors);

  const message = `Invalid input data.`;
  return new AppError(message, 400);
};
```

If we make the request again, we will get the same error as before, and the following in the console:

```zsh
[
  'A tour name must have more or equal than 10 characters',
  'Difficulty is either easy, medium or difficult',
  'A rating must be below 5.0'
]
```

In order to plug this into the message, we just have to use the `join()` method:

```javascript
const handleValidationErrorDB = (err) => {
  const errors = Object.values(err.errors).map((el) => el.message);

  const message = `Invalid input data. ${errors.join('. ')}`;
  return new AppError(message, 400);
};
```

If we make the request again in production, we will get the "400 Bad Request" error, now with the following response:

```json
{
  "status": "fail",
  "message": "Invalid input data. A tour name must have more or equal than 10 characters. Difficulty is either easy, medium or difficult. A rating must be below 5.0"
}
```

So we are done with the three Mongoose errors handling. We could have made it more complete, though. For instance, we could have added severity levels, added email sending to some administrators, etc. But for a small application like the one we are implementing, this is quite a robust strategy.

# Lesson 122: Errors Outside Express: Unhandled Rejections

At this point we have successfully handled errors in our Express application by passing operational, asynchronous errors down into a global error handling middleware. This then sends relevant error messages back to the client, depending on the type of error that occurred.

However, they may also occur errors outside of Express. A good example in our application is the MongoDB database connection: if the database is down for some reason, or we cannot log in, we would get an error that we will have to handle as well. But these kind of errors do not occurred inside of our Express application, so the error handler we have already implemented will not catch
them.

Just to test the type of error we would get, we can go ahead and change our MongoDB password in the "config.env" file, for instance adding an extra "J" at the end. This way we should not be able to conenct to the database:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJJ
```

If we now try to reload our application we will get an "Unhandled promise rejection" error in the console. An "unhandled promise rejection" means that somewhere in our code there is a promise that got rejected, and that rejection has not been handled anywhere.

In this specific case, we could handle the error by simply adding a `catch()` method in the "Mongoose" block inside the "server.js" file:

```javascript
// Connect to the database:
mongoose
  .connect(DB, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false,
    useUnifiedTopology: true,
  })
  .then(() => {
    console.log('DB connection successful!');
  })
  .catch((err) => console.log('ERROR'));
```

Then, we would get "ERROR" logged to the console, instead of the "unhandled promise rejection" (because it was handled by adding the `catch()` method). Although this would work, we will instead implement a way of globally handle "unhandled promise rejection" errors.

In order to do that, we will have to go back to the "events" and "event listeners" concepts. Each time there is an "unhandled promise rejection" son¡mewhere in our application, the "process" object will emit an object called "Unhandled rejection". So, we can subscribe to that event just like this (code added to the end of the "server.js" file):

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', () => {});
```

The callback function will receive an error, that we can log to the console in order to take a look at it:

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.log(err.name, err.message);
});
```

If we restart the application now, we will get the error name ("MongoError") and error message ("bad auth : authentication failed") logged to the console:

```zsh
MongoError bad auth : authentication failed
```

This way we have handled not only the initial error due to the wrong password, but any other unhandled promise rejection error we could get. This is like our last "safety net" for any error we may find.

If we find an error related to the database connection, like this, then our application will not work at all. All that we can do here is to shut it down. For that, we can use `process.exit()`. In there, we can pass in a code, where "0" stands for "Success" and "1" stands for "Uncaught exception". We can also include an info message to let the user now we are shutting down the application due to an unhandled promise rejection error:

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.error(err.name, err.message);
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  process.exit(1);
});
```

Then, we will see the following in the console:

```zsh
MongoError bad auth : authentication failed
UNHANDLED REJECTION! 💥. Shutting down...
[nodemon] app crashed - waiting for file changes before starting...
```

There is still a problem with the way we implemented this: `process.exit()` is a very "abrupt" way of ending a program, because it will immediately abort all the requests that are running or pending. Normally, we would instead shut down the application "gracefully", where we first close the server, and only then we shut down the application.

In order to do that, we have to first save the server into a variable ("server"). Then, on that "server" we can use `server.close()`, which will, as its name says, close the server and, when that is done, it will run a callback function which wil include `process.exit(1)`:

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.error(err.name, err.message);
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  server.close(() => {
    process.exit(1);
  });
});
```

By closing the server first (using `server.close()`) we are giving the server time to finish all the requests that are still pending or being handled at the time, and only then the server is "killed".

However, it is not ideal that the application crashes in this situation, because it will then not work at all, and will be hanging like that forever. Usually, in a production app in a web server, we will usually have some tool in place that tries to restart the application right after it crashes.

In summary, when we want to handle "unhandled promise rejection" errors, we will listen to this "unhandledRejection" event which then allows us to handle all the errors that occur in asynchronous code that were not previously handled.

# Lesson 123: Catching Uncaught Exceptions

Uncaught exceptions are all bugs that occur in our synchronous code, but are not handled enaywhere. Like with the unhandled rejections, we need a way to handle them.

We can reproduce an uncaught exception simpley trying to log to the console something that does not exist:

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.error(err.name, err.message);
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  server.close(() => {
    process.exit(1);
  });
});

console.log(x);
```

If we try to rn the application, we will get a "ReferenceError: x is not defined" error (along with its stack trace):

```zsh
ReferenceError: x is not defined
    at Object.<anonymous> (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/server.js:41:13)
    at Module._compile (node:internal/modules/cjs/loader:1376:14)
    at Module._extensions..js (node:internal/modules/cjs/loader:1435:10)
    at Module.load (node:internal/modules/cjs/loader:1207:32)
    at Module._load (node:internal/modules/cjs/loader:1023:12)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:135:12)
    at node:internal/main/run_main_module:28:49

Node.js v20.11.0
[nodemon] app crashed - waiting for file changes before starting...
```

We can fix this in a very similar way to the unhandled rejections: again, we will listen to an event, this time called "uncaughtException":

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.error(err.name, err.message);
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  server.close(() => {
    process.exit(1);
  });
});

// Handle uncaught exceptions:
process.on('uncaughtException', (err) => {});
```

Now, we can define our callback function, which will be very similar than the one to handle unhandled rejections: we want to log te error to te console, so that it then shows up in the logs in our server, and then we want to "gracefully" shut down the server:

```javascript
// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  console.error(err.name, err.message);
  server.close(() => {
    process.exit(1);
  });
});

// Handle uncaught exceptions:
process.on('uncaughtException', (err) => {
  console.log('UNCAUGHT EXCEPTION! 💥. Shutting down...');
  console.error(err.name, err.message);
  server.close(() => {
    process.exit(1);
  });
});
```

If we try to run the application now, we will see the following logged to the console:

```zsh
[nodemon] starting `node server.js`
UNCAUGHT EXCEPTION! 💥. Shutting down...
ReferenceError x is not defined
[nodemon] app crashed - waiting for file changes before starting...
```

While for the unhandled rejections shutting down the application is optional, **when there is an uncaught exception we really need to crash our application**, because after there is an uncaught exception the entire Node.js process is in a so called "unclean" state. To fix that, the process needs to be terminated and restarted.

In Node.js is not a good practice to blindly rely in those two error handlers that we just implemented. Ideally, errors should be handled where they occur. For instance, for solving the problem with the database connection, we should add a `catch` handler there and not just simply rely on the unhandled rejection handler. But these two can serve as a good "safety net" anyway.

Actually, the "uncaught exceptions" handler should be at the very top of the code (or at least before any other code is executed). This is because if the `console.log(x)` line which caused the error was placed before the handler, it would not have catched the exception. It is importatn to place it before requiting the main application ("app.js").

The problem then is that the "server" would not be defined at that point. But this is not a problem, because actually we do not need the server at all, because these errors do not happen asynchonously, so they will not have anything to do with the server:

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

// Handle uncaught exceptions:
process.on('uncaughtException', (err) => {
  console.log('UNCAUGHT EXCEPTION! 💥. Shutting down...');
  console.error(err.name, err.message);
  process.exit(1);
});

dotenv.config({ path: './config.env' });
const app = require('./app');

// Build the connection string to the database:
const DB = process.env.DATABASE.replace(
  '<PASSWORD>',
  process.env.DATABASE_PASSWORD
);

// Connect to the database:
mongoose
  .connect(DB, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false,
    useUnifiedTopology: true,
  })
  .then(() => {
    console.log('DB connection successful!');
  });

// Startup the server:
const port = process.env.PORT;
const server = app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});

// Handle unhandled promise rejection errors:
process.on('unhandledRejection', (err) => {
  console.log('UNHANDLED REJECTION! 💥. Shutting down...');
  console.error(err.name, err.message);
  server.close(() => {
    process.exit(1);
  });
});
```

If we now have an error inside the "app.js" file, it will also be catched by the handler. But if we add the `console.log(x)` inside a middleware function, we will not catch the error and we will see no error at all. This is due to the fact that the middleware function is called just as soon as there is a request. If we make a request then, we will see a generic handled error in Postman, because we have a non-operational error. This is normal situation, since the error was originated inside Express.
