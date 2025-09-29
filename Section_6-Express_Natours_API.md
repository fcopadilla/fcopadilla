# Table of Contents

1. [Lesson 47: Section Intro](#lesson-47-section-intro)
2. [Lesson 48: What is Express?](#lesson-48-what-is-express)
3. [Lesson 49: Installing Postman](#lesson-49-installing-postman)
4. [Lesson 50: Setting up Express and Basic Routing](#lesson-50-setting-up-express-and-basic-routing)
5. [Lesson 51: APIs and RESTful API design](#lesson-51-apis-and-restful-api-design)
6. [Lesson 52: Starting our API: Handling GET Requests](#lesson-51-starting-our-api-handling-get-requests)
7. [Lesson 53: Handling POST requests](#lesson-53-handling-post-requests)
8. [Lesson 54: Responding to URL Parameters](#lesson-54-responding-to-url-parameters)
9. [Lesson 55: Handling PATCH Requests](#lesson-55-handling-patch-requests)
10. [Lesson 56: Handling DELETE Requests](#lesson-56-handling-delete-requests)
11. [Lesson 57: Refactoring Our Routes](#lesson-57-refactoring-our-routes)
12. [Lesson 58: Middleware and the Request-Response Cycle](#lesson-58-middleware-and-the-request-response-cycle)
13. [Lesson 59: Creating Our Own Middleware](#lesson-59-creating-our-own-middleware)
14. [Lesson 60: Using 3rd-Party Middleware](#lesson-60-using-3rd-party-middleware)
15. [Lesson 61: Implementing the "Users" Routes](#lesson-61-implementing-the-users-routes)
16. [Lesson 62: Creating and Mounting Multiple Routers](#lesson-62-creating-and-mounting-multiple-routers)
17. [Lesson 63: A Better File Structure](#lesson-63-a-better-file-structure)
18. [Lesson 64: Param Middleware](#lesson-64-param-middleware)
19. [Lesson 65: Chaining Multiple Middleware Functions](#lesson-65-chaining-multiple-middleware-functions)
20. [Lesson 66: Serving Static Files](#lesson-66-serving-static-files)
21. [Lesson 67: Environment Variables](#lesson-67-environment-variables)
22. [Lesson 68: Setting up ESLint + Prettier in VS Code](#lesson-68-setting-up-eslint--prettier-in-vs-code)

# Lesson 47: Section Intro

In this section we will start building our big Node.js project. The first step for that is to build our own API using the most popular Node.js framework, which is called **Express**.

In the real world everyone uses something like Express to build their Node.js applications because it makes development a lot easier and also faster. We are still using Node.js of course, and everything that we learnt before still applies. We are simply having an easier way of writing Node.js code.

# Lesson 48: What is Express?

Express is a minimal Node.js framework, which means that it is actually built on top of Node.js, as a higher level of abstraction. But behind the scenes, Express is built 100% using Node.js.

Express is the most popular Node.js nowadays.

Express contains a very robust set of features included out of the box, such as:

- Complex routing
- Easier handling of requests and responses
- Middleware
- Server-side rendering
- ...

All this allows us to write Node.js applications so much faster than before, because we do not have to re-invent the wheel and write again and again the same code when creating some coplex routing, for instance. All this is available in Express, ready for us to use.

Also, Express makes it easier to organise our application into the MVC architecture.

# Lesson 49: Installing Postman

Postman is a tool which allows us to do API testing. It is like a browser, but it does not render any website. Instead, we can do all kind of requests and receive all kind of responses. So, **Postman simplifies API development**.

In Postman, we can make requests using whatever API methods ("GET", "POST", "PUT", "PATCH", etc.). We can save requests, create collections and folders to organise our requests. We can also run automated tests, set up different environments (development, production, etc.). We can also set data in the "body" section, headers, etc.

# Lesson 50: Setting up Express and Basic Routing

In this section we are going to start working on the "Natours" project. We will start with the "starter" files:

- Prettier configuration file (".prettierrc").
- Configuration file for ESLint (".eslintrc.json"): we will use "linting" to fix some errors later in this section.
- We also have some "public" files for later, like "css", "img" and some html code.
- Data that we need to build our application.

As with every new project, the first thing we are going to do is to create the "package.json". For that, we open up the Terminal and execute the command `npm init`. This opens the assistant to fill in the info for the "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Curro Padilla",
  "license": "ISC"
}
```

Now we can install Express (we will use version 4 throughout the course):

```shell
npm i express@4
```

After installing it, Express appears as a dependency in our "package.json" file, and the "node-modules" folder is created in our project's directory.

Now we are ready to start. For that, we will create the file "app.js" (it is a kind of convention to have all the Express configuration in a file named "app.js").

The fisrt thing to do in order to use Express is to require it:

```javascript
const express = require('express');
```

Then, we create a variable called "app", and assign the result of calling `express()`:

```javascript
const express = require('express');

const app = express();
```

`express()` is a function that upon calling, will add a buch of methods to our "app" variable. The first one we are going to use is `listen()`, to startup the server. As with the pure node.js method, we have to pass in a port and a callback function. We can create a variable to store the port (3000 for now). The callback function will just log something to the console:

```javascript
const express = require('express');

const app = express();

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

This is our server actually already listening. Now, we have to define routes. Routing basically means to determine how an application responds to a certain client request (URL). Actually is not just the URL, but the HTTP method used with that request.

In Express, we just use the HTTP method we want to respond to over "app", and then the URL. The behaviour of the APP is then defined in a callback function, which we specify as the second argument. This callback function can accept a couple of arguments. the ones that we use the most are the "request" and the "response":

```javascript
const express = require('express');

const app = express();

// Routes:
app.get('/', (req, res) => {});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Now, what we want to do is to send some data very quickly. For that we can use the response, and the `send()` method over it, specifying the data that we want to send. We can also send the status code, adding the `status()` method before `send()` and specifying the code:

```javascript
const express = require('express');

const app = express();

// Routes:
app.get('/', (req, res) => {
  res.status(200).send('Hello from the server side!');
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

If we now run this code, we get the message "App running on port 3000..." in the console. And we can test the result using Postman, typing "http://127.0.0.1:3000/" in the search bar (using the "GET" method"). We then get the message "Hello from the server side!" as a result. We will get the exact same result in the browser.

We can add some more stuff to this route. Instead of using `send()` we can use the `json()` method to send some JSON data back to the client. We can pass in an object to the `json()` method:

```javascript
const express = require('express');

const app = express();

// Routes:
app.get('/', (req, res) => {
  res
    .status(200)
    .json({ message: 'Hello from the server side!', app: 'Natours' });
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

If we now run the code, and test it in Postman, we get our response JSON:

```json
{
  "message": "Hello from the server side!",
  "app": "Natours"
}
```

> [!NOTE] By using the `json()` method, it will set our content type to `application/json`. So we do not have to do it manually, as we did in the "Node Farm" project.

The app will sonly provide responses for the routes and methods that have been defined. For the rest (for instance if we try with the POST method), we will get something like this in Postman:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Error</title>
  </head>

  <body>
    <pre>Cannot POST /</pre>
  </body>
</html>
```

And the status code `404 Not Found`.

We can add a route for the POST method:

```javascript
const express = require('express');

const app = express();

// Routes:
app.get('/', (req, res) => {
  res
    .status(200)
    .json({ message: 'Hello from the server side!', app: 'Natours' });
});

app.post('/', (req, res) => {
  res.send('You can post to this endpoint...');
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

If we now run the code and try POST http://127.0.0.1:3000/ in Postman, we will get the message `You can post to this endpoint...`, with the status code `200 OK`.

> [!NOTE] `200 OK` is the standard status code when we do not speciify one.

# Lesson 51: APIs and RESTful API design

## What is an API?

API stands for "Application Programming Interface", and it is basically a piece of software that can be used by another piece of software, in order to allow applications to talk to each other.

We have talked about APIs before, more specifically "Web APIs", where we simply build and app that sends data to a client whenever a request comes in. This is the most widespread use of APIs, but it is not the only one. APIs are not only for sending data, and not only used in web development or JS. "Application" in API may mean many other things, as long as the piece of software is relatively standalone (e.g. the `fs` or `http` modules, the browser DOM in JS, or when exposing methods in object-oriented programming).

> [!NOTE] Web APIs are the most important for us in the ontext of Node.js.

## REST architecture for building APIs

REST stands for "Representational State Transfer", and it is a way of building web APIs in a logical way, making them easy to consume. RESTful APIs are APIs build following the REST architecture.

We have to follow a couple of principles in order to build RESTfu APIs:

1. Separate the API into logical **resources**.
2. These resources should then be exposed (made available), using structured **resource-based URLs**.
3. To perform different actions on data, like reading, creating or deleting data, the API should use the right **HTTP methods**, and not the URL.
4. The data we send to the client or that we receive from the client should use the **JSON data format**.
5. APIs must be **stateless**.

### Resources

The key abstraction of information in REST is a resource. And therefore, all the data that we want to share in the API shouold be divided into logical resources.

In the context of REST, a resource is an object of representation of something, which has some data associated to it. **Any information that can be named can be a resource**. It just have to be a name, though, not a verb.

For example, we can have `tours`, `users` or `reviews`.

### Resource-based URLs

We have to expose, which means to make available the data using some structured URLs that the client can make a request to. For example, something like `http://www.natours.com/addNewTour`, where the entire addres is called the "URL" and `/addNewTour` is called the "endpoint".

An API will have many endpoints, each of them will send different data back to the client, or also perform different actions. For instance: `getTour`, `updateTour`, `deleteTour`, `getToursByUser` or `deleteToursByUser`.

### HTTP Methods

The endpoint in the examples above do not follow the third rule, which says that we should only use HTTP methods in order to perform actions on data. So endpoints should only contain our resources and not the actions that can be performed on them, because it can quickly become a nightmare to maintain.

We should instead have something like:

- `getTour` 👉 `GET` `/tours`: **`GET` is used to perform read operations on data**. When calling this endpoint, the app will send back all the tours in the database. If we only wanted one tour, we can add its id (or any other unique identifier) after a second slash: `GET` `/tours/7`, or in a search query.
- `addNewTour` 👉 `POST` `/tours`: **`POST` requests can be used to send data to the server**. In this case, usually no id will be sent because the server should automatically figure out the id for the new resource.
- `updateTour` 👉 `PUT` `/tours/7` or `PATCH` `/tours/7`: the difference with both is that with `PUT` the client is supposed to send the entire updated object, while with `PATCH` it is supposed to send only the part of the object that has been changed. But both of them have the ability to send data to the server.
- `deleteTour` 👉 `DELETE` `/tours/7`: again, the id or other unique identifier should be part of the request.

> [!NOTE] In all the examples above, the verb is on the HTTP method, not in the endpoint itself.
> [!NOTE] It is a common practice to use the resource names in plural.

In order to perform these kind of requests, the client must be authenticated (logged into our app).

These five HTTP methods allow the client to perform the four basic CRUD operations (**C**reate, **R**ead, **U**pdate, **D**elete). There might be actions which are not related to CRUD operations, for example a log in or a search operation. In those cases, we will have to become creative with our endpoints, for example `/login` or `/search`.

In the examples we had some more endpoints, such as `getToursByUser` and `deleteToursByUser`, that involve two resources at the same time. We coud rename them like this:

- `getToursByUser` 👉 `GET` `/users/3/tours`: this endpoint request the data about all the tours from user number 3.
- `deleteToursByUser` 👉 `DELETE` `/users/3/tours/9`: this endpoint requests tour number 9 to be deleted from user number 3.

> [!NOTE] There are endless possibilities of combining enpoints like these.

### Send data as JSON

We usually use the JSON data format for the data we send to the client, or that the server receives from the client. JSON is a very lightweight data interchange format that is heavily used by web APIs coded in every programming language. It is so widely used because it is very used for both humans and computers to understand and write JSON.

JSON look a bit like a regular JS object, with their brackets and key-value pairs. However, there are some differences, the most important one is that keys have to be strings. It is also very typical for the values to be strings, but they can be something else, like numbers, `true`/`false`, other objects, or even arrays of other values.

Here is an example of how a typical JSON could look like:

```json
{
  "id": 5,
  "tourName": "The Park Camper",
  "rating": "4.9",
  "guides": [
    {
      "name": "Steven Miller",
      "role": "Lead Guide"
    },
    {
      "name": "Lisa Brown",
      "role": "Tour Guide"
    }
  ]
}
```

We can say that this is the data we can get from the `GET` request: `https://www.natours.com/tours/5`. we could send the data as it is to the client, but usually we do some **response formatting**. There are a couple of standards for this, one of them called "JSend": we create an object, in which we first include the status, and then another object called "data" in which we add the JSON "object":

```json
{
  "status": "sucess",
  "data": {
    "id": 5,
    "tourName": "The Park Camper",
    "rating": "4.9",
    "guides": [
      {
        "name": "Steven Miller",
        "role": "Lead Guide"
      },
      {
        "name": "Lisa Brown",
        "role": "Tour Guide"
      }
    ]
  }
}
```

Wrapping the data into an object like this is called "**enveloping**", and it is acommon practice to mitigate some security issues and other problems.

### Stateless

A JSON API should always be **stateless**. On a stateless JSON API, all state is handled **on the client**. This means that each request must contain **all** the information necessary to process a certain request on the server. The server should **not** remember previous requests in order to process the current request.

"State" refers to a piece of data in the application that may change overtime. For example whether a certain user has logged in, or what the current page is.

As an example, let's say we are currently on page 5, and want to move on to page 6. We could simply have an endpoint called `tours/nextPage`, but the page then would have to figure out in which page we currently are and add 1:

```javascript
nextPage = previousPage + 1;
send(nextPage);
```

In order to make n stateless API, we should create the endpoint `tours/page/6`. This way we will handle the state on the client, which will know that we are currently in page 5, and on the server we could have something like:

```javascript
send(6);
```

# Lesson 52: Starting our API: Handling GET Requests

We are going to start with the route to get the list of tours. The route will be `/api/v1/tours`.

> [!NOTE] It is a good practice to specify the version of the API (e.g. `/api/v1`). This way, if we have to make changes to the API, we can do that in a subsequent version.

For the callback function (usually named as "route handler"), what we want to do when someone hits this route is to send back all the tours. The tours are in the "tours.json" file, inside the "dev-data" folder.

Before we can send the data, we have to first read it. Again, we do not do it inside the route handler, but before. We do that so that we only read the file once (as part of the "top level code"). For that, we have to require the `fs` module first. Once required, we can use the `readFileSync()` function to read the "tours-simple.json" file. We can use the `JSON.parse()` function on it to transform the data into an array of JS objects:

```javascript
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);
```

Then, we only have to send it back to the client. For that, we can use the `json()` function in the route handler to send an object containing the "JSend" format, containing the "tours" array of objects as the data:

```javascript
// Routes:
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    data: {
      tours: tours,
    },
  });
});
```

Since ES6, for objects, if the key and the value have the same name, we can just specify it once. So we could end up with something like this:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    data: {
      tours,
    },
  });
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

If we now run the code and test the route in Postman, we get the list of tours (in JSend format).

One more cool thing we can do is to add another property to the response, with the number of results we are sending back. This is not part of the JSON specification, but it adds up some relevant information to the user. This only makes sense when we are sending multiple objects, like an array:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 53: Handling POST requests

Let's now handle POST requests so that we can actually add a new tour to our dataset. As with the "GET" method, let's start by adding a new route:

```javascript
app.post('api/v1/tours', (req, res) => {});
```

With a POST request we can send data from the client to the server. This data is normally available in the request. Out of the box, Express does not put all that body data on the request. So in order to get that data from the request we have to use something called **middleware**.

For that, we will add a little middleware on the top of the file. All we have to do is add:

```javascript
app.use(express.json());
```

Here, `express.json()` is middleware. Middleware is a function that can modify the incoming request data. It is called "middleware" because it stands in the middle of the request and the response. It is a step that the request goes through while is being processed. The additional step in this example is adding the data coming from the body to the request object.

First, we can see the data coming from the body in the console. Then, we also need to send a response (this is necessary in order to close the so called "Request-Response cycle"):

```javascript
app.post('api/v1/tours', (req, res) => {
  console.log(req.body);
  res.send('Done');
});
```

> [!NOTE] `body()` is a property that is available in the request object because we used `express.json()` before.

In Postman we can save all the requests we make in a collection. We will create a new collection in Postman, which will be called "Natours". We can save the GET request we made before to this collection.

We can now create a new POST request and add it to the collection as well. In this POST request we have to specify our body. In Postman, the easiest way is to select "raw" and then "application/json" in the "body" tab. Then, all we have to do is to specify some JSON, that will eventually be transmitted to the server:

```json
{
  "name": "Test 1",
  "duration": 10,
  "difficulty": "easy"
}
```

If we now do the request in Postman, we will get an object, which is the JSON we specified in the body, logged to the console. If we comment the middleware part, and do the request again, we would then get "undefined" in the console.

Now that we have our POST route working and we have access to the body, we want to persist that data into the "tours-simple.json" file. For that, the first thing we have to do is to figure out which will be the "id" of the object (since we do not have any database that takes care of it). What we will do is to take the "id" from the last object, and add 1 to that:

```javascript
app.post('/api/v1/tours', (req, res) => {
  // Compute the id of the new object we will add to the "tours" array:
  const newId = tours[tours.length - 1].id + 1;

  res.send('Done');
});
```

Then we will create the object for the new tour, which will be `res.body` plus the new "id". We can use `Object.assign()`, which will allow us to build a new object by merging two existing objects together:

```javascript
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, res.body);

  res.send('Done');
});
```

Now we have the new tour, the next step is to push it into the "tours" array:

```javascript
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  res.send('Done');
});
```

Now we have to persist this into the file. For that, we can use `fs.writeFile()`. We should use the synchronous version here because we are inside a callback function, which will be executed in the Event Loop. We cannot block the Event Loop, ever.

We will overwrite the original file with the current content of the "tours" array, which we will have to stringify in order to transform it into JSON.

The callback function will send back the newly created object as the response to the client. First, we will use `status()` to specify the response, which in this case will be "201" (created). Then we use `json()` to send a JSend formatted object as the respomnse, including "newTour" as the result:

```javascript
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
});
```

We are now ready to give it a try, using the same data as with the previous example. We get the following response in Postman:

```json
{
  "status": "success",
  "data": {
    "tour": {
      "id": 10,
      "name": "Test 1",
      "duration": 10,
      "difficulty": "easy"
    }
  }
}
```

And the object was added to the "tours-simple.json" file. If we restart the server (so we read the "tours-simple.json") file again, we see the new tour added if we use the GET request.

The final code will look like:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 54: Responding to URL Parameters

In this lesson we will learn how to get only one tour. For this, we want to build a route like `GET` `http://127.0.0.1:3000/api/v1/tours/5`, where "5" is the id of the tour we want to get.

The last piece of the URL (`/5`) is a variable. So we have to build a route that can accept a variable (we call them **parameters**). We will start by copying the current route to get all the tours. In order to add the variable, we just have to add `/:id` at the end of the route (where "id" could be whatever variable we need to specify).

For now, we do not want to send anything back to the client. We will just log `req.params` to the console:

```javascript
app.get('/api/v1/tours/:id', (req, res) => {
  res.status(200).json({
    status: 'success',
  });
});
```

If we run the code requesting `http://127.0.0.1:3000/api/v1/tours/5` we will get `{ "status": "success" }` as the response in Postman, and `{ id: '5' }` in the console.

`req.params` is an object in which all the parameters we define in the route are stored. We could have defined multiple parameters in the same URL, for instance `'/api/v1/tours/:id/:x/:y'`.

If we define a parameter like this, we will have to specify it in the URL. Otherwise, we would run into an error or undesired result, because we would be not hitting the exact route.

We could as well define **optional parameters**. For that, we just have to add a question mark after the given parameter: `'/api/v1/tours/:id/:x/:y?'`. We would then get `undefined` as its value in the `req.params` object.

Going back to our original case, in which we only need the id, we just have to get the object with the given id from the "tours" array". For that, we can use the `find()` array method (first we will have to convert `req.params.id` into a number, since it is a string):

```javascript
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);
  const tour = tours.find((el) => el.id === +req.params.id);
  console.log(tour);
  res.status(200).json({
    status: 'success',
  });
});
```

If we run the code, calling `http://127.0.0.1:3000/api/v1/tours/5`, we will get we will get `{ "status": "success" }` as the response in Postman, and `{ id: '5' }` and the tour with id = 5 in the console.

Now we have the data we want ready to send, so we can build the JSend object to sedn back the result to the client:

```javascript
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);
  const tour = tours.find((el) => el.id === +req.params.id);

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});
```

Running the test in Postman (`http://127.0.0.1:3000/api/v1/tours/5`) now will return the tour with id of 5, and only thst single tour.

If we run the test with `http://127.0.0.1:3000/api/v1/tours/23` (or other non-existing id), we would get:

```json
{
  "status": "success",
  "data": {}
}
```

We are still returning the "200 OK" status, which does not make much sense. We have to handle this situation.

As the most simplistic solution, we could just check if the id is larger than the "tours" array length. If it is larger, we could send a "404" error. This is by mo means the solution we would give to a real-world solution, but it is OK at this point:

```javascript
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;

  if (id > tours.length) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  const tour = tours.find((el) => el.id === id);

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});
```

Another solution could have been to first get the tour, and check whether there is in fact a tour (if there is not a tour, its value would ne "undefined"):

```javascript
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});
```

> [!NOTE] This is a more robust solution, because it also protects us from the user entering strings or negative numbers, for instance.

The complete code up to this point is:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
// Get All Tours
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

// Get a Tour
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  // Retrieve a Tour
  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});

// Create New Tour
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 55: Handling PATCH Requests

We can use PATCH request in order to update data. We actually have two methods for updating data:

- **PUT**: with PUT we expect that the application receives the entire updated object.
- **PATCH**: with PATCH we only expect the properties that should change. In this case we will use PATCH, as it is easier to change only the properties that should be updated.

We expect a PATCH request on the route `api/v1/tours/:id`, where "id" is the id of the tour to be updated:

```javascript
app.patch('/api/v1/tours/:id', (req, res) => {});
```

We are not going to implement the actual logic for updating the data, since it is just a matter of writing more JS code, and anyway in real world applications we will not likely work with files like the ones we are using here. Instead, we will just go ahead and send a standard response.

For the status, we will still send "200". After that, we will send an object with the status and the data of the updated tour. We can also add the block to check that the requested tour is valid, using the id from `req.params.id` and converting it to a number:

```javascript
app.patch('/api/v1/tours/:id', (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    tour: '<Updated tour here...>',
  });
});
```

If we now test a PATCH request to the URL "http://127.0.0.1:3000/api/v1/tours/3", we get:

```json
{
  "status": "success",
  "tour": "<Updated tour here...>"
}
```

The complete code up to this point is:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
// Get All Tours
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

// Get a Tour
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});

// Create New Tour
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
});

// Update a Tour
app.patch('/api/v1/tours/:id', (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    tour: '<Updated tour here...>',
  });
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 56: Handling DELETE Requests

As we did in the previous lesson, we will not implement the deletion logic. We can instead just copy the PATCH handler and make some changes to it.

The first change is to change the method to DELETE. We will still need to pass in the id of the tour we want to delete. Then, we will also change the response: we usually use the "204" status code (which means "no content"). In the JSON response, we will not send any data back. Instead, we just send `null`. The status will still be "success":

```javascript
app.delete('/api/v1/tours/:id', (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
});
```

This is how the code looks like so far:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Routes:
// Get All Tours
app.get('/api/v1/tours', (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
});

// Get a Tour
app.get('/api/v1/tours/:id', (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
});

// Create New Tour
app.post('/api/v1/tours', (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
});

// Update a Tour
app.patch('/api/v1/tours/:id', (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour: '<Updated tour here...>',
    },
  });
});

// Delete a Tour
app.delete('/api/v1/tours/:id', (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
});

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 57: Refactoring Our Routes

Let's now refactor our code a little bit. Now we have all the routes and handlers all over the place. That makes difficult to know which routes are really available.

We can improve this if we put all the routes together and all the handlers also together. So, first, we are going to export all the handlers into their own functions (`getAllTours`, `getTour`, `createTour`, `updateTour`, `deleteTour`). Then, we can just call these functions instead of the callbacks in the routes:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Handler functions:
const getAllTours = (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
};

const getTour = (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
};

const createTour = (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
};

const updateTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour: '<Updated tour here...>',
    },
  });
};

const deleteTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
};

// Routes:
app.get('/api/v1/tours', getAllTours);
app.get('/api/v1/tours/:id', getTour);
app.post('/api/v1/tours', createTour);
app.patch('/api/v1/tours/:id', updateTour);
app.delete('/api/v1/tours/:id', deleteTour);

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

This looks good already, but we can still improve it. Imagine we want to change the version or the resource name: we would have to change it in every route. To avoid this, we can change the routes definition by the following (defining each of the routes and then assigning all the method to those routes):

```javascript
// Routes:
app.route('/api/v1/tours').get(getAllTours).post(createTour);

app
  .route('/api/v1/tours/:id')
  .get(getTour)
  .patch(updateTour)
  .delete(deleteTour);
```

The code will end up like this:

```javascript
const fs = require('fs');
const express = require('express');

const app = express();

// Middleware:
app.use(express.json());

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/dev-data/data/tours-simple.json`)
);

// Handler functions:
const getAllTours = (req, res) => {
  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: {
      tours,
    },
  });
};

const getTour = (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
};

const createTour = (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
};

const updateTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour: '<Updated tour here...>',
    },
  });
};

const deleteTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
};

// Routes:
app.route('/api/v1/tours').get(getAllTours).post(createTour);

app
  .route('/api/v1/tours/:id')
  .get(getTour)
  .patch(updateTour)
  .delete(deleteTour);

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

# Lesson 58: Middleware and the Request-Response Cycle

The essence of Express development is to understand and the use the **Request-Response cycle**.

To start the Request-Response cycle, our app receives a request when someone hits the server for which it will create a `request` and a `response` objects. That data will then be used in order to process and send back a meaningful response.

In order to process that data, in Express we use something called **Middleware**, which can manipulate the `request` or `response` objects, or execute any other code that we would like. So Middleware does not always have to be about the `request` or `response` objects, but it is usually about the `request`.

> [!NOTE] We have already used Middleware before: we used `express.json` in order to have access to the request body on the `request` object.

It is called "Middleware" bacuse it is a function which is executed in the middle of receiving the request and sending back the respomse.

> [!NOTE] We can say that in Express everything is Middleware, even the routes definitions (routers). We can think of the handler functions as Middleware functions that are only executed at certain routes.

Some examples of Middleware are:

- `express.json`: also called "body parser".
- Logging functionality.
- Setting some specific HTTP headers.
- Routers

We say that all the Middleware together that we use in our app is called the **Middleware Stack**. It is very important to know that the order in the Middleware Stack is defined by the order they are defined in the code (a Middleware that appears in the code first is executed first).

We can think of the whole process as this:

- The `request` and `response` objects that were created at the beginning go though each Middleware, where thay are processed or where just some other code is executed.
- At the end of each Middleware function an `next()` function is called.
- When we call the `next()` function, the next Middleware is executed with the exact same `request` and `response` objects. This happens with all the Middleware until we reach the last one.
- The final Middleware is usually a route handler, in which we do not call `next()`. Instead, we call `res.send()` in order to send the data back to the client. With this, we then finish the so-called Request-Response cycle.

The Request-Response cycle is everything we have described altogether:

- We receive the incoming request.
- We execute all the Middleware in the Middleware stack step by step.
- We finally send the response back to the client.

# Lesson 59: Creating Our Own Middleware

We have already used middleware before: `app.use(express.json())`.

In order to use middleware, we use the `app.use()` method. `app.use(express.json())` returns a function, which is added to the Middleware Stack.

Similar to that, we can create our own middleware function. For that, we still have to use `app.use()`, passing in the function we want to add. In every middleware function we have access to the `request` and the `response` objects, as well as the `next()` function. So we can add it as the third argument to our new middleware function:

```javascript
app.use((req, res, next) => {});
```

> [!NOTE] We could have called whatever name instead of "next". Express knows that the third argument for every middleware function stands for the `next()` function. Anyway, "next" is the convention, so that we avoid any confusion.

We can just log something to the consoloe as this middleware function, so that at least there is some code that runs each time we get a request. then, we have to call `next()` because if not, we would break the Request-Response cycle and would never send back a response to the client:

```javascript
app.use((req, res, next) => {
  console.log('Hello from the middleware 👋');
  next();
});
```

In order to test this, we only have to send a simple request to the API. And if we do that, we get our middleware message logged to the console.

This middleware will apply to each and every request, because we did not specify any route. This is true if the middleware is defined before the route handlers. If one of the route handlers is before the middleware, then the middleware function will not be executed when executing that specific request.

This is because the order of the middleware functions (and remember route handlers are middleware functions) matters. The route handlers normally end the Request-Response cycle, so nothing that is after them gets executed.

We can create another middleware function, in order to manipulate the `request` object: we want to add the current time to the request:

```javascript
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});
```

We can now use one of our routes to simply log that new property to the console. We can also include this into the response object:

```javascript
const getAllTours = (req, res) => {
  console.log(req.requestTime);

  res.status(200).json({
    status: 'success',
    requestedAt: req.requestTime,
    results: tours.length,
    data: {
      tours,
    },
  });
};
```

If we make the request to get all tours, the `requestTime` property is now logged to the console, and the `requestedAt` property in the response.

# Lesson 60: Using 3rd-Party Middleware

We are going to use a middleware function from NPM, called "Mrgan", in order to make our development life easier. Morgan is a very popular logging middleware, which will allow us to see request data right in the console.

In order to install Morgan, we type the npm command in the Terminal:

```zsh
npm i morgan
```

> [!NOTE] It is a regular dependency, because there is some code that has to be included in our codebase.

Now we can see that Morgan is included in our "package.json" file

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "express": "^4.19.2",
    "morgan": "^1.10.0"
  }
}
```

Se we can now go ahead and require it in our code:

```javascript
const fs = require('fs');
const express = require('express');
const morgan = require('morgan');
```

We can then add it as our first one middleware. Into the function we can pass in an argument which will specify how we want the logging to look like. We can use some pre-defined strings for that, like `combined`, `common`, `dev`, `short` or `tiny`. We will choose `dev` for now:

```javascript
// Middleware:
app.use(morgan('dev'));
app.use(express.json());
```

Calling the `morgan()` function will return a function similar to the middleware function we created before:

```javascript
app.use((req, res, next) => {
  console.log('Hello from the middleware... 👋!');
  next();
});
```

> [!NOTE] We can look at Morgan's source code in GitHub. All we have to do is find it in GitHub and open the "index.js" file. In it we can see that Morgan returns another function called "logger", which has the typical signature of "(req, res, next)", so it works as it was one of our own middleware functions.

If we now make any request from Postman, for instance `GET` `http://127.0.0.1:3000/api/v1/tours`, we will see the following in the Terminal:

```zsh
Hello from the middleware... 👋!
2024-05-30T16:25:14.927Z
GET /api/v1/tours 200 6.647 ms - 8625
```

The last line contains the details of the request provided by Morgan:

- Method
- URL
- Status code (highlighted with colour)
- The time it took to send back the response (in ms)
- The size of the response in bytes

> [!NOTE] The result will look different depending on the value we specified for the parameter when calling the `morgan()` function.

We could also save this log in a file, if necessary.

There is a lot of middleware on NPM. We can get more information on them in the [Express webpage](https://expressjs.com/en/resources/middleware.html). Express recommends using some of them, because they were even included in version 3 but were taken out in version 4.

# Lesson 61: Implementing the "Users" Routes

In this lesson we will start implementing some routes for the "Users" resource. Our API will have a couple of different resources:

- **tours**, which is the one we have been working on up until now.
- **users**, which will allow us for example to create user accounts and have different user roles and all the stuff that comes with users.

For this "users" routes we will do something very similar to what we have already done for the "tours" ones:

```javascript
app.route('/api/v1/users').get(getAllUsers).post(createUser);

app
  .route('/api/v1/users/:id')
  .get(getUser)
  .patch(updateUser)
  .delete(deleteUser);
```

Now we can go ahead and create those five functions. For now, we will just send back a message that the routes are not yet implemented. We will include the status code "500", which means "Internal Server Error":

```javascript
const getAllUsers = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

const getUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

const createUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

const updateUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

const deleteUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};
```

# Lesson 62: Creating and Mounting Multiple Routers

We are now going to create multiple routers and use a process called **mounting**.

Our ultimate goal is to separate our existing code into multiple files:

- One file containing the routes for the tours
- One file containing the routes for the users
- One file containing the handlers for the tours
- One file containing the handlers for the users

We will do this in the next lecture. But in order to do that, first we need to create one separate router for each of our resources.

Right now all our four routes are on the same route, which is `app.route()`. Since we want to separate both resources into different files, the best thing to do is to create one router for each of the resources. We can start by adding:

```javascript
const toursRouter = express.Router();
```

What we have done here is to create a new router and save it to the "toursRouter" variable. Now we can replace `app` by `toursRouter` in the routes definition:

```javascript
// Routes:
const toursRouter = express.Router();

toursRouter.route('/api/v1/tours').get(getAllTours).post(createTour);

toursRouter
  .route('/api/v1/tours/:id')
  .get(getTour)
  .patch(updateTour)
  .delete(deleteTour);
```

And how do we connect this router with our application? For that we will use it as middleware:

```javascript
app.use('/api/v1/tours', toursRouter);
```

This proces is called "mounting the router". By doing this we have basically created a sub-application.

In order to make this work, we have to change the URL in the routes definition:

```javascript
toursRouter.route('/').get(getAllTours).post(createTour);

toursRouter.route('/:id').get(getTour).patch(updateTour).delete(deleteTour);
```

This is because when we use the router we are already at the specified URL.

> [!NOTE] When we create a router system like this we say we are building a small sub-app for each of the resources.

What happens when a request hits our route?

1. First, the request goes into the middleware stack.
2. When it hits the line of code `app.use('/api/v1/tours', toursRouter);` it will match the URL in it and therefore our `toursRouter` middleware function will run.
3. Finally, it will run one of the defined handlers.

> [!NOTE] `toursRouter` is a sub-application which in turn has its own routes.

We can do the same for the "users" resource. The "Routes" code block will finally look like:

```javascript
// Routes:

const tourRouter = express.Router();
const userRouter = express.Router();

tourRouter.route('/').get(getAllTours).post(createTour);
tourRouter.route('/:id').get(getTour).patch(updateTour).delete(deleteTour);
userRouter.route('/').get(getAllUsers).post(createUser);
userRouter.route('/:id').get(getUser).patch(updateUser).delete(deleteUser);

app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);
```

With this, we are now able to separate all our routers into different files.

# Lesson 63: A Better File Structure

In order to separate the routers into separate files, we will start creating a new folder called "routes". In it, we will create the files "tourRoutes.js" and "userRoutes.js".

We will then move the "tours" routes to the "tourRoutes.js" file and the "users" ones to "userRoutes.js". We will first have to add "Express" to those modules.

It is a convention to name the routers just "router" in these files (instead of "tourRouter" and "userRouter"). We can do that ahd then export the routers (using `module.exports`) and import them in "app.js":

"tourRouter.js":

```javascript
const express = require('express');

const router = express.Router();

router.route('/').get(getAllTours).post(createTour);
router.route('/:id').get(getTour).patch(updateTour).delete(deleteTour);

module.exports = router;
```

"userRouter.js":

```javascript
const express = require('express');

const router = express.Router();

router.route('/').get(getAllUsers).post(createUser);
router.route('/:id').get(getUser).patch(updateUser).delete(deleteUser);

module.exports = router;
```

At least for now, we will have to include the handler functions in the route files. We will later create a file for them as well.

We will also have to move the function which reads the content from the JSON file to the "tourRoutes.js" file. We will have to change the path to the JSON file, since we are executing the code from another directory.

```javascript
// Read the data from the files:
// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/../dev-data/data/tours-simple.json`)
);
```

In order to make everything work, we will have to import the `fs` package into the "tourRoutes.js" file as well.

Then, we can import the "userRouter" and the "tourRouter" so that we can use them in "app.js":

"app.js":

```javascript
const express = require('express');
const morgan = require('morgan');

const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');

const app = express();

// Middleware:
app.use(morgan('dev'));
app.use(express.json());

app.use((req, res, next) => {
  console.log('Hello from the middleware... 👋!');
  next();
});

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});

// Routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

After all these changes, everything went back to working. We have our routers each in a different file and we can say that each of them is one small sub-application. We now then put everything together in our global "app.js" file by importing the routers and then mounting the routers on the two different routes that we have already implemented.

This "app.js" file is mainly for middleware declarations, so we have the middleware that we want to apply to all the routes, and then we have the routes that we want to apply to specific routes.

We can go one step further and remove the route handlers from the routes files. For that, we need to create a new folder, called "controllers". Inside it, we can create the files "tourController.js" and "userController.js".

Now, we can take the code from the routes files and put it into the controllers ones. In the "tourController.js" file we will also have to import the "fs" module.

Once we have done this, we have to export the handler functions. Since we have more than one export, we have to include all the functions into the `exports` object. The controllers will look like:

"tourController.js":

```javascript
const fs = require('fs');

// Read the data from the files:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/../dev-data/data/tours-simple.json`)
);

// Handler functions:
exports.getAllTours = (req, res) => {
  console.log(req.requestTime);

  res.status(200).json({
    status: 'success',
    requestedAt: req.requestTime,
    results: tours.length,
    data: {
      tours,
    },
  });
};

exports.getTour = (req, res) => {
  console.log(req.params);

  const id = req.params.id * 1;
  const tour = tours.find((el) => el.id === id);

  if (!tour) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour,
    },
  });
};

exports.createTour = (req, res) => {
  const newId = tours[tours.length - 1].id + 1;
  const newTour = Object.assign({ id: newId }, req.body);

  tours.push(newTour);

  fs.writeFile(
    `${__dirname}/dev-data/data/tours-simple.json`,
    JSON.stringify(tours),
    (err) => {
      res.status(201).json({
        status: 'success',
        data: {
          tour: newTour,
        },
      });
    }
  );
};

exports.updateTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(200).json({
    status: 'success',
    data: {
      tour: '<Updated tour here...>',
    },
  });
};

exports.deleteTour = (req, res) => {
  if (req.params.id * 1 > tours.lenth) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }

  res.status(204).json({
    status: 'success',
    data: null,
  });
};
```

"userController.js":

```javascript
// Handler functions:
exports.getAllUsers = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

exports.getUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

exports.createUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

exports.updateUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};

exports.deleteUser = (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'This route is not yet defined!',
  });
};
```

Then, we have to import the functions into the routes files, using:

```javascript
const userController = require('./../controllers/userController');
```

and

```javascript
const tourController = require('./../controllers/tourController');
```

`userController` and `tourController` will have the same content as their subsequent `exports` objects. So we will have to change how we call their handler functions. This is how the routes files will look after the changes:

"tourRoutes.js":

```javascript
const express = require('express');
const tourController = require('./../controllers/tourController');

// Routes:
const router = express.Router();

router
  .route('/')
  .get(tourController.getAllTours)
  .post(tourController.createTour);

router
  .route('/:id')
  .get(tourController.getTour)
  .patch(tourController.updateTour)
  .delete(tourController.deleteTour);

module.exports = router;
```

"userRoutes.js":

```javascript
const express = require('express');
const userController = require('./../controllers/userController');

// Routes:
const router = express.Router();

router
  .route('/')
  .get(userController.getAllUsers)
  .post(userController.createUser);

router
  .route('/:id')
  .get(userController.getUser)
  .patch(userController.updateUser)
  .delete(userController.deleteUser);

module.exports = router;
```

> [!NOTE] We could have also use "destructuring" when importing the handler functions.

It is important to recap how the flow goes:

1. We start receiving the request in the "app.js" file.
2. It will then, depending on the route, enter one of the two routers.
3. Again, depending on the route and the request method, it will execute one of the controllers.
4. Then, the response gets sent, finishing the request-response cycle.

We can go even further, creating a "server.js" file. It is a good practice to keep everything related to Express in aone file and everything related to the server in another main file.

So, starting now, "server.js" will be our starting file where everything starts and is there where we listen to our server.

So we will cut the part where we startup the server in "app.js", and copy it into "server.js":

```javascript
// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Of course, this module does not know anything about `app`, so we will have to import it. And for importing it, we will first have to export it from "app.js":

```javascript
const express = require('express');
const morgan = require('morgan');

const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');

const app = express();

// Middleware:
app.use(morgan('dev'));
app.use(express.json());

app.use((req, res, next) => {
  console.log('Hello from the middleware... 👋!');
  next();
});

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});

// Routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);

module.exports = app;
```

This way we have everything that is the application configuration in one standalone file. Now we can import the app into "server.js":

```javascript
const app = require('./app');

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Later on we will add more stuff to "server.js", which is not related to Express but to our application such as database configuration, some error handling stuff, environment variables, etc. "server.js" will become the application entry point.

In order to run the application we no longer execute `nodemon app.js`, but `nodemon `server.js`. We can even create an NPM script for that:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start": "nodemon server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "express": "^4.19.2",
    "morgan": "^1.10.0"
  }
}
```

This way we do not have to remember which file we have to run. We just execute the `npm start` command in the Terminal and the application will run.

> [!NOTE] We can install "nodemon" globally, or as a dev dependency in every project.

# Lesson 64: Param Middleware

In this lecture we will build a special type of middleware, called **param middleware**. Param middleware is middleware which only runs for certain parameters (when we have a certain parameter in our URL).

Right now, the only parameter we have in our routes is the id. So we can build middleware which only respond when this parameter is present. In order to user it, we have to use the `router.param()` method. On it, we have to specify the parameter for which the middleware is going to run, and our actual middleware function.

In the callback function, we will of course have access to the `request`. `response` objects and the `next` function. But we will also have access to a fourth parameter, which is the value of the parameter in question.

We can do that in the "tourRoutes.js" file, simply logging to the console the parameter value, to see how it goes:

```javascript
router.param('id', (req, res, next, val) => {
  console.log(`Tour id is: ${val}`);
  next();
});
```

As we have defined the function:

- It will log the message to the console when we use one of the "tours" routes including the id.
- It will not log the message to the console when we use on of the "tours" routes which does not include the id.
- It will not log the mossage to the console when we use any of the "users" routes.

Recapping, imagine we have an incoming request on "tours/id":

1. The request will go through all the middewares defined in the "app.js" file, which are part of the Middleware Stack.
2. Then, it will hit the middleware corresponding to the "tours" router `app.use('/api/v1/tours', tourRouter)`.
3. Once in the "tourRouter" middleware, it first go through the "param" middleware we have already defined.
4. Finally, it will hit the next (and last) middleware in the stack, related to the method and URL from the request.

We can use param middleware in order to check whether an id is valid. This way we can avoid reusing code (we had included the same checking code for all the handlers). For that, we can create a new middleware function in the "tourController.js" file, called `checkID()`:

```javascript
// Check whether an id is valid:
exports.checkID = (req, res, next, val) => {
  console.log(`Tour id is: ${val}`);
  if (val * 1 > tours.length) {
    return res.status(404).json({
      status: 'fail',
      message: 'Invalid ID',
    });
  }
  next();
};
```

Then, we will have to call this function in "tourRoutes.js":

```javascript
router.param('id', tourController.checkID);
```

> [!NOTE] When using Express, we should try to use the Middleware Stack as much as we can, where all the middleware functions have only one purpose. So we can build kind of a pipeline the request goes through in every execution.

# Lesson 65: Chaining Multiple Middleware Functions

Up until this point, whenever we wante to define a middleware, we only passed one middleware function. However, we might want to execute multiple middleware functions, for instance if we wanted to check the data coming in the body before creating a tour.

For instance, let's imagine we want to check if the body contains the "name" and "price" properties in order to allow the tour creation. If not, we want to return a "400" status ("Bad request").

For that, we can create a new handler function in the "tourController.js" file, called `checkBody()`:

```javascript
// Check the body of a POST request:
exports.checkBody = (req, res, next) => {
  if (!req.body.name || !req.body.price) {
    return res.status(400).json({
      status: 'fail',
      message: 'Missing name or price',
    });
  }
  next();
};
```

Then, we will have to include this middleware function in the "tourRouter.js" file, adding it before the current function inside the "post" route (separated by commas):

```javascript
const express = require('express');
const tourController = require('./../controllers/tourController');

// Routes:
router
  .route('/')
  .get(tourController.getAllTours)
  .post(tourController.checkBody, tourController.createTour);
```

> [!NOTE] We will use this kind of logic all the time, for instance to check whether an user is already logged in or if the user has enough privileges to perform a certain action. Or any other stuff we want to happen before a tpur is created. We do that because we want to take all the loginc which is not directly related to the creation outside of the handler.

# Lesson 66: Serving Static Files

**Static files** are files that are sitting in our file system that we currently cannot access using our routes. For instance, we have our "overview.html" file in our "public" folder, but there is no way we can access it using our browser.

To illustrate that, if we wrote "http://127.0.0.1:3000/public/overview.html" in the browser we would get the response "Cannot GET /public/overview.html". This is because we did not define any route for this URL, so we do not any handler to perform any action on it.

If we want to use anything from the file system we will have to use some Express built-in middleware: `express.static()`. Then we will have to pass in the directory from which we want to serve static files to it (in the "app.js" file):

```javascript
app.use(express.static(`${__dirname}/public`));
```

In order to test this out, we will have to use the URL: "http://127.0.0.1:3000/overview.html". Now we can see the content of the HTML static file.

We do not need to specify "public" in the URL because each time we open up a URL that we cannot find in any o our routes, it will the look in that "public" folder that we defined and it kind of sets that folder to the route.

If we specify more than one directory, the directories will be looked up in the same order that they were defined in the code.

We can try the same for any other resource within the "public" folder, for instance: "http://127.0.0.1:3000/img/pin.png". What we cannot do is "http://127.0.0.1:3000/img/", because that is not a file.

It is interesting to see what we get in the console when we try "http://127.0.0.1:3000/overview.html":

```zsh
GET /overview.html 304 1.140 ms - -
Hello from the middleware... 👋!
GET /img/user.jpg 404 2.185 ms - 151
GET /css/style.css 304 4.509 ms - -
GET /img/logo-white.png 304 2.236 ms - -
Hello from the middleware... 👋!
GET /img/tour-3-cover.jpg 404 2.446 ms - 159
Hello from the middleware... 👋!
GET /img/tour-4-cover.jpg 404 2.442 ms - 159
Hello from the middleware... 👋!
GET /img/tour-1-cover.jpg 404 2.831 ms - 159
GET /img/logo-green.png 304 2.310 ms - -
GET /img/icons.svg 304 2.193 ms - -
Hello from the middleware... 👋!
GET /img/tour-6-cover.jpg 404 0.983 ms - 159
Hello from the middleware... 👋!
GET /img/tour-2-cover.jpg 404 1.938 ms - 159
Hello from the middleware... 👋!
GET /img/tour-5-cover.jpg 404 1.822 ms - 159
```

We get requests for all of the assets incuded in the HTML file.

# Lesson 67: Environment Variables

Node.js and Express applications can run in different environments. The most important ones are the **development environment** and the **production environment**. This is because, depending on the environment we might use different databases, for example. Or we might turn logging and debugging on or off. But there are other environments that bigger teams might use.

This type of settings like different databases or logging turned on or off are normally based on environment variables. By default Express sets the environment to "development", which makes a lot of sense because that is what we are doing when we start a new project.

We can take a look at it using the "server.js" file (everything that is not directly related to Express should go there). For that, we can add a log to the console of `app.get('env)`:

```javascript
const app = require('./app');

console.log(app.get('env'));

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Now, when we start the application we get:

```zsh
development
App running on port 3000...
```

So app.get('env)` will give us the "env" environment variable.

In summary, **environment variables are global variables that are used to define the environment in which a Node.js app is running**.

This variable was set by Express, but Node.js itself also sets a lot of environment variables. We can take a look at those as well. They are located at `process.env`:

```javascript
const app = require('./app');

console.log(process.env);

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

When we start the application now we get a bunch of different variables, which are used by Node.js internally. These variables come from the "process" core module, and were set at the moment that the process started.

> [!NOTE] We do not have to require the "process" module, it is simply available automatically.

In Express, many packages depend on a special variable called `NODE_ENV`. It is kind of a convention which should define whether we are on development or in production mode. However, Express do not define this variable, so we have to do that manually. There are multiple ways in which we can do it, but let's start by the easiest one, which is to use the Terminal.

In order to start the app, we use `nodemon server.js`. But if we wanted to set an environment variable for this process, we would have to prepend that variable to this commnad:

```zsh
NODE_ENV=development nodemon server.js
```

If we run this command, the app will run and we will see the environment variable "NODE_ENV" in the results logged by `proces.env`.

We could define even more environment variables:

```zsh
NODE_ENV=development X=23 nodemon server.js
```

Many packages on NPM that we use for Express development depend on this environment variable. And when our project is ready and we are going to deploy it, we could change the "NODE_ENV" variable to "production".

We can do a lot more with environment variables. This is because we usually use environment variables like configuration settings for our application. **Whenever our app need some configuration, for stuff that might change based on the environment that the app is running in, we use environment variables**.

For example, we may use different databases for development and for testing and so we can define one variable for each and then activate the right database accoding to the environment. Also we can store sensitive data like passwords and usernames in environment variables.

It is not practical to define all of these variables in the command where we start the application. Instead, what we do is to create a **configuration file**. We can go ahead and create a file named "config.env" in the project folder. We can then add all the environment variables to it:

```env
NODE_ENV=development
PORT=8000
USERNAME=jonas
PASSWORD=123456
```

> [!NOTE] It is a convention to define the environment variables always in uppercase.

We can use the "DOTenv" extension in VS Code to get syntax highlighting for ".env" files.

The next step is to connect this ".env" file to our Node.js application: we need some way of reading these variables from the file and save them as environment variables. For that the standard is to use an NPM package called "dotenv":

```zsh
npm i dotenv
```

After installing it, it will be available in the "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start": "nodemon server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "morgan": "^1.10.0"
  }
}
```

Then we can require that module in the "server.js" file. Then, we can use `dotenv.config()`, specifying an object containing the path to where the "config.env" file is located:

```javascript
const dotenv = require('dotenv');
dotenv.config({ path: './config.env' });

const app = require('./app');

console.log(process.env);

// Startup the server:
const port = 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

> [!NOTE] It is important to require the "app" after getting the environment variables, so that they are accessible from it.

What this command will do is to read the variables from the file and save them into Node.js environment variables. We can now run `npm start` and the environment variables will be logged to the console, because of the `console.log(process.env)` line.

Now we can use these variables, for instance the "NODE_ENV" and "PORT" variables. To do that, we go to "app.js" and set the logger so that we only activate it when we are in development:

```javascript
const express = require('express');
const morgan = require('morgan');

const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');

const app = express();

// Middleware:
console.log(process.env.NODE_ENV);
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}
app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  console.log('Hello from the middleware... 👋!');
  next();
});

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  next();
});

// Routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);

module.exports = app;
```

> [!NOTE] It is important to notice that we have access to the envirenment variable from the "app.js" file, even without having defined in this file, but in "server.js". This is because the reading of the variables from the file to the Node process, which happens in "server.js", only needs to happen once. It is then in the process, and the process is the same no matter the file we are.

In order to set the port, we can go to "server.js" and specify that the port should be the one coming from the environment variables:

```javascript
const dotenv = require('dotenv');
dotenv.config({ path: './config.env' });

const app = require('./app');

// console.log(process.env);

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Just to finish, we can add another script to our "package.json" file, so that we can stsart the application in the development or production environment:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "morgan": "^1.10.0"
  }
}
```

We can run the application in either environment by executing the commands:

- Development: `npm run start:dev`.
- Production: `npm run start:prod`.

# Lesson 68: Setting up ESLint + Prettier in VS Code

ESLint is a program that constantly scans our code and finds potential coding errors or bad coding practices. It is very configurable, so that we can really fine-tune it to our needs and cofing habits. We can also use ESLint for code formatting, but we will continue using Prettier for that.

So we will configure everything so that Prettier is still the main formatter, but based on some ESLint rules that we will define. And all that ESLint will do for us is to highlight the errors.

The first thing to do is to install the ESLint extension for VS Code. Next up, we need to install a bunch of dev dependencies:

- First, we have to install ESLint and Pretier as NPM packages ("eslint" and "prettier").
- "eslint-config-prettier", which will disable formating from ESLint.
- "eslint-plugin-prettier", in order to allow ESLint to show formatting errors as we type, sing Pretier.
- "eslint-config-airbnb", in order to use the AirBnB style guide for JS.
- "eslint-plugin-node", which will include a couple of ESLint rules, only for Node.js.
- "eslint-plugin-import", which is a required dependency for "eslint-config-airbnb".
- "eslint-plugin-jsx-a11y", which is a required dependency for "eslint-config-airbnb".
- "eslint-plugin-react", which is a required dependency for "eslint-config-airbnb".

```zsh
npm i eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-airbnb eslint-plugin-node eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react --save-dev
```

Once installed, we can see those dev-dependencies in our "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "morgan": "^1.10.0"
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

Next, we need config files for both Prettier and ESLint. We already created the one for Prettier, ".prettierrc":

```json
{
  "singleQuote": true
}
```

For ESLint, we already have the file ".eslint.json", so that we do not have to waste any time writing it:

```json
{
  "extends": ["airbnb", "prettier", "plugin:node/recommended"],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error",
    "spaced-comment": "off",
    "no-console": "warn",
    "consistent-return": "off",
    "func-names": "off",
    "object-shorthand": "off",
    "no-process-exit": "off",
    "no-param-reassign": "off",
    "no-return-await": "off",
    "no-underscore-dangle": "off",
    "class-methods-use-this": "off",
    "prefer-destructuring": ["error", { "object": true, "array": false }],
    "no-unused-vars": ["error", { "argsIgnorePattern": "req|res|next|val" }]
  }
}
```

In the first line we are specifying that we want to use the "airbnb" style guide, and also Prettier and the node.js plugin. ESLint is all about coding rules and there are many rules that ESLint tries to enforce on us. But can change the ones we want to use one by one, so we can disable them completely, or show a warning instead an error. For instance, the rule `"no-console"` means that ESLint does not want us to use `console.log()` in our code. So each time we use `console.log()` it will show us an error. we can change that error by a warning. We can also set exceptions, like with `"no-unused-vars": ["error", { "argsIgnorePattern": "req|res|next|val" }]`.

The errors and warnings will be shown in the "Problems" tab in VS Code. Besides, the files will be highlighted in red or orange, to show that there are errors or warnings on them.
