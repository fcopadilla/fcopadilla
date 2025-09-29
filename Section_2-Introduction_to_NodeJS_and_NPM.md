# Table of Contents

1. [Lesson 6: Running Javascript Outside the Browser](#lesson-6-running-javascript-outside-the-browser)
2. [Lesson 7: Using Modules 1: Core Modules](#lesson-7-using-modules-1-core-modules)
3. [Lesson 8: Reading and Writing Files](#lesson-8-reading-and-writing-files)
4. [Lesson 9: Blocking and Non-blocking: Asynchronous nature of Node.js](#lesson-9-blocking-and-non-blocking-asynchronous-nature-of-nodejs)
5. [Lesson 10: Reading and Writing files Asynhronously](#lesson-10-reading-and-writing-files-asynhronously)
6. [Lesson 11: Creating a Simple Web Server](#lesson-11-creating-a-simple-web-server)
7. [Lesson 12: Routing](#lesson-12-routing)
8. [Lesson 13: Building a (Very) Simple API](#lesson-13-building-a-very-simple-api)
9. [Lesson 14: HTML Templating: Building the Templates](#lesson-14-html-templating-building-the-templates)
10. [Lesson 15: HTML Templating: Filling the Templates](#lesson-15-html-templating-filling-the-templates)
11. [Lesson 16: Parsing Variables from URLs](#lesson-16-parsing-variables-from-urls)
12. [Lesson 17: Using Modules 2: Our Own Modules](#lesson-17-using-modules-2-our-own-modules)
13. [Lesson 18: Introduction to NPM and the package.json File](#lesson-18-introduction-to-npm-and-the-packagejson-file)
14. [Lesson 19: Types of Packages and Installs](#lesson-19-types-of-packages-and-installs)
15. [Lesson 20: Using Modules 3: 3rd Party Modules](#lesson-20-using-modules-3-3rd-party-modules)
16. [Lesson 21: Package Versioning and Updating](#lesson-21-package-versioning-and-updating)
17. [Lesson 22: Setting up Prettier in VS Code](#lesson-22-setting-up-prettier-in-vs-code)

# Lesson 6: Running Javascript Outside the Browser

Once we have Node.js installed, we can start using it from our Terminal (for instance, the terminal built-in in VS Code).

We only have to open a Terminal window and type `node`. This will open the Node "REPL" (which stands for "Read", "Eval", "Print" and "Loop"). The REPL allows us to write JS code like in a normal JS terminal. This is because **NodeJS is just a JS runtime**.

There are different ways of exiting the REPL:

- Type `.exit`.
- Press 'ctrl' + 'D'.

**Tips & Tricks**:

- We can clear the console, without exiting the REPL, hitting 'cmd' + 'K' keys.
- Hitting on the 'Tab' key twice will show all the global variables that are available in Node.js both belonging to JS (like the 'Array' constructor, 'Math', ...) or exclusive to Node (modules like 'https', or 'fs').
- We can use the underscore to use the previous result: for instance we can do `3*8` (resulting in 24) and then `_+6` (resulting in 30).
- We can hit the 'Tab' key (twice) after a constructor and this will show all the methods and properties available to it. For instance, typing `String.` and hitting on 'Tab' will display all the methods and properties for the 'String' constructor.

# Lesson 7: Using Modules 1: Core Modules

We are going to start a new JS file in the root folder: "index.js", and start writing our first NodeJS code:

```javascript
const hello = 'Hello world';
console.log(hello);
```

Now it is time to run this code. If we were in normal JS, we should include this JS file into some HTML file and then open up that HTML file in a browser.

In NodeJS we don't have to do anything like that. Instead, we use our `node` command followed by the name of the file and hit 'Enter': `node index.js`

NodeJS allows us to perform some actions in the server that cannot be done in the browser, such as reading files from the file system. In order to do that we need to use a **Node module**.

NodeJS is built around this concept of modules where **all kind of additional functionality are stored in a module**. In the case of reading files, it is inside the "fs" module ("fs" stands for "File System").

By using the "fs" module we will have access to functions for reading or writing data right to the file system.

In order to use these modules we do "require" them into our code and then store the result of the requiring function into a variable:

```javascript
const fs = require('fs');
```

Requiring a module will return an object in which there are a lot of functions we can use. And we store that object in the "fs" variable that we can later use.

> [!NOTE] We can explore the NodeJS documentation for more information about the available built-in modules we can use.

# Lesson 8: Reading and Writing Files

## Read the content of a file

If we want to read the content of a file we can use the 'readFileSync' method from the 'fs' module (where "sync" comes from "synchronous").

The 'readFileSync' function takes 2 arguments:

- The path to the file we are reading.
- The character encoding.

As an example, we will read the content in the 'input.txt' file, which is in the 'txt' folder. After specifying the path, we have to define the character encoding, which is 'utf-8' usually. The 'readFileSync' function will read the content in the file and return it to us. We can store thar into a variable:

```javascript
const fs = require('fs');

const textIn = fs.readFileSync('./txt/input.txt', 'utf-8');
console.log(textIn);
```

## Write to a file

We can create a new variable with some text and then write that into a new file. To write text into a file, we use the 'writeFileSync' method, which takes in 2 arguments:

- The path to the file.
- The text we want to write to the file.

The method does not return somethig meaningful, it just adds the text to the selected file.

```javascript
const textOut = `This is what we know about the avocado: ${textIn}. \nCreated on ${Date.now()}`;

fs.writeFileSync('./text/output.txt', textOut);
console.log('File written!');
```

# Lesson 9: Blocking and Non-blocking: Asynchronous nature of Node.js

The following code, to read a file and store its content into a variable is written in a synchronous way:

```javascript
const fs = require('fs');

const textIn = fs.readFileSync('./txt/input.txt', 'utf-8');
console.log(textIn);
```

This means that each line of code is executed one after another, line by line.

In the example:

- First, the "fs" module is required.
- Then, the file is read.
- After reading the file, we log the results to the console.

Every line of the code waits for the results of the previous one.

This may become a problem specially for flow operations, because each line blocks the execution of the rest of the code.

> [!NOTE] This is why we say that synchronous code is also called "blocking code".

A certain operation can only begin after the previous one has finished. Because the way NodeJS has been designed, that can become in a serious issue.

The solution of this problem is to use asynchronous **non-blocking** code, in which we
offload heavy work to be worked on in the background and then, once the work has been done, a callback function we have registered before is called to handle the result. During that time, the rest of the code can still be executed.

We can rewrite the code in the previous example, to be executed in asynchronous mode:

```javascript
const fs = require('fs');

fs.readFile('input.txt', 'utf-8', (err, data) => console.log(data));

console.log('Reading file...');
```

In NodeJS process, which is where our application is running, there is only one single thread. A thread is where our code is executed in the machine's processor. **NodeJS is single-threaded**: for each application there is only one thread. All the users accessing a NodeJS application use the same thread. This is true no matter if we have 5, 5000 or 5 million users.

When a user blocks the thread with synchronous code (e.g. reading a huge file) then all the rest of the users will have to wait the execution to finish.

For the same situation, we should use the asynchronous way of reading a file, which instead of blocking the single thread does the heavy work in the background, where it stays until it has finished reading the data. Of course, we would have registered a callback function to be called when the data is available. In this scenario, the rest of the users can then execute their actions in the single thread one after another while the file is being read in the background.

The background is where large tasks are executed.

When the file is read, our callback function will be called and executed in the main single thread in order to process the data.

This is what we call the **Non-blocking I/O model**. I/O stands for "Input/Output", which is basically stuff like accessing the file system and handling network requests.

This is the reason why NodeJS has been comletely design around callbacks.

In other programming languages, like PHP, we get a new thread for every new user, which is a completely diferent paradigm. But the creator of NodeJS found this model as the best solution for building highly performant and scalable web applications.

Using callbacks in our code does not make our code automatically asynchronous. We have to use specific functions in the NodeJS API for that.

This callback model we have described before where one function will be called once another has finished can quickly turn into hard to read and unmanageable code, which is what we call the "Callback hell". To avoid this we can use more advanced tools to handle the asynchonous behaviour, like **promises** or **async/await**.

# Lesson 10: Reading and Writing files Asynhronously

In order to read files asynchronously we need to use the `readFile()` function from the `fs` module. This function takes in the following parameters:

- The path to the file.
- The file encoding.
- A callback function.

When executing the function, NodeJS will start reading the file in the background, without blocking the code execution. As soon as it is ready, it will start the specified callback function. It calls the callback function with two arguments:

- The error.
- The actual data.

> [!NOTE] This "error-first" callback style is very common in NodeJS.

Let's try a simple example in which we simply want to log the content of the file to the console:

```javascript
// NON-BLOCKING, ASYNCHRONOUS WAY:
fs.readFile('./txt/start.txt', 'utf-8', (err, data) => {
  console.log(data);
});
```

We can do multiple steps one after the other with callbacks. Each step will depend on the result of the previous one. Let's imagine that the text in the first file contains the name of the second file, which is the one we want to read:

```javascript
// NON-BLOCKING, ASYNCHRONOUS WAY:
fs.readFile('./txt/start.txt', 'utf-8', (err, data1) => {
  fs.readFile(`./txt/${data1}.txt`, 'utf-8', (err, data2) => {
    console.log(data2);
  });
});
```

We can even add a new step, to read the content from a third file after the second one:

```javascript
// NON-BLOCKING, ASYNCHRONOUS WAY:
fs.readFile('./txt/start.txt', 'utf-8', (err, data1) => {
  fs.readFile(`./txt/${data1}.txt`, 'utf-8', (err, data2) => {
    console.log(data2);
    fs.readFile('./txt/append.txt', 'utf-8', (err, data3) => {
      console.log(data3);
    });
  });
});
```

As a final step, we can write these two texts together into a new file. for that, we can use the `readFile()` function from the `fs` module, which takes in the following arguments:

- The path to the file we want to write to.
- What we want to write to the file.
- The text encoding.
- The callback function, which will take only one argument, the "error" (because we do not have any data coming from the function).

```javascript
// NON-BLOCKING, ASYNCHRONOUS WAY:
fs.readFile('./txt/start.txt', 'utf-8', (err, data1) => {
  fs.readFile(`./txt/${data1}.txt`, 'utf-8', (err, data2) => {
    console.log(data2);
    fs.readFile('./txt/append.txt', 'utf-8', (err, data3) => {
      console.log(data3);

      // Write the read data (data2) and (data3) the "final.txt" file:
      fs.writeFile('./txt/final.txt', `${data2}\n${data3}`, 'utf-8', (err) => {
        console.log('Your file has been written 😎');
      });
    });
  });
});
```

This pattern allows us to get the data from multiple files in a asynchronous way. It is easy to fall into the so called "callback hell", and there are many ways to avoid it (to be seen in future lessons).

Something we have not done is handling the errors. For instance:

```javascript
// NON-BLOCKING, ASYNCHRONOUS WAY:
fs.readFile('./txt/start.txt', 'utf-8', (err, data1) => {
  if (err) return console.log('ERROR 💥');

  fs.readFile(`./txt/${data1}.txt`, 'utf-8', (err, data2) => {
    console.log(data2);
    fs.readFile('./txt/append.txt', 'utf-8', (err, data3) => {
      console.log(data3);

      // Write the read data (data2) and (data3) the "final.txt" file:
      fs.writeFile('./txt/final.txt', `${data2}\n${data3}`, 'utf-8', (err) => {
        console.log('Your file has been written 😎');
      });
    });
  });
});
```

# Lesson 11: Creating a Simple Web Server

In order to create a web serve we will need another package: "http":

```javascript
// REQUIRED PACKAGES:
const fs = require('fs');
const http = require('http');
```

The "http" module gives us networking capabilities, such as building a http server.

In order to build our server we need to:

1. Create the server.
2. Start the server, so that we can listen for incoming requests.

To create the server we can use the "createServer" method within the "http" package. This method accepts a callback function which will be triggered each time a request hits our server. This callback function gets access to very important and fundamental variables:

- The "**request**" object: it holds all kind of stuf like the request URL and so on.
- The "**response**" object: it gives us a lot of tools for dealing with the response. The simplest of them is ".end", which allows us to send back a very simple response.

We can set up an example in which we only send a response to the client, whatever the request is:

```javascript
// CREATE THE WEB SERVER:
http.createServer((req, res) => {
  res.end('Hello from the server!');
});
```

After creating the we server, the second part is to effectively listen to incoming requests from the client. In order to do that, we have to store the result of the "createServer" to a new variable:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  res.end('Hello from the server!');
});
```

Then, we can call the "listen" method, which will accept several parameters:

- **Port**: we normally user port 8000 in NodeJS, but it is possible to see other different ones. A port is a sub-address on a certain host.
- **Host**: If we don't specify one, it will automatically default to "localhost". But we can also specify "localhost" explicitly ('127.0.0.1').
- Additionally, we can specify a callback function which will run as soon as the server starts listening. It is pretty common to just log a message to the console that the server has started.

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  res.end('Hello from the server!');
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

After this, the server will start listening for incoming requests. If we now run the "index.js" file (typing `node index.js` in the Terminal), we will see the message 'Listening to requests on port 8000' in the console (we will also see that the app keeps running) and, if we go to "http://127.0.0.1:8000/" in a web browser (on the same machine where the code is running) we will see the message 'Hello from the server'.

For the sake of curiosity, we can take a look on the "request" object (we will get a request every time we go to "http://127.0.0.1:8000/" on our browser):

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  console.log(req);
  res.end('Hello from the server!');
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

# Lesson 12: Routing

Up until this point, the code we have written does not react at all to the URL that has been requested. We will get the same response either we use `http://127.0.0.1:8000/` or `http://127.0.0.1:8000/product`.

Normally, different pages within a website will have different **routes** ("/something"). **Routing means implementing different actions for different URLs**.

We will have to add some logic for implementing "routing" in our application. Routing can become very complicated in a big application, and we can use tools like "Express" to deal with it.

The first step to add routing to our server is being able to analyse the URL. For that, we have to add yet another built-in module called "url":

```javascript
// REQUIRED PACKAGES:
const fs = require('fs');
const http = require('http');
const url = require('url');
```

We can first have a look to the URL:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  console.log(req.url);
  res.end('Hello from the server!');
});
```

If we execute the code and make the request (`http://127.0.0.1:8000/`), we will get two request logged to the console:

```
/
/favicon.ico
```

This is because the browsers always make a second request for the webpage's icon. We can ignore this for now.

If we now navigate to `http://127.0.0.1:8000/overview`, we will see:

```
/overview
/favicon.ico
```

For simple URL like these ones we will not need the "url" module, but we will need it for more complex stuff. for instance, if we need to include variables and parameters. The "url" module will help us parsing the route and building an object with the parameters and their values.

To implement the routing in our server, we just need a big "if/else" statement within the callback function. We can store the URL to a variable and, based on its value we can take decisions like sending back different responses:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

If we specify a route different than the handled ones, the page will keep loading. It will try to send a response, but ir really cannot, because the server does not know what to do in this situation because we did not add any fallback. We can do so simply adding an "else" statement:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else {
    res.end('Page not found!');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

It is pretty common to see the "404" message when trying to display a page that does not exist. This is what we call **"HTTP status"**. since we are sending back a response, we can add the status as well. There are several ways of doing that. One of them is using the "writeHead" method on the response object:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else {
    res.writeHead('404');
    res.end('Page not found!');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

If we now try to call a route different than "root", "/overview" or "/product" (e.g. "/breiko") we will see:

- The message "Page not found!" on the page.
- An error message like "GET http://127.0.0.1:8000/breiko 404 (Not Found)" in the page console.

With the "writeHead" method we can also send **headers**. For that, we pass in an object with the headers we want to send.

An HTTP header is a piece of information about the response we are sending back. There are a lot of standard headers we can specify to inform the browser or whatever client is receiving the response about the response itself. One of these standard headres is to inform the browser about the content type. Forn instance, we can set the content type to "text/html", and then the browser will expect some HTML. We can also specify our own headers, so send some metadata about the response.

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

It is important to notice that **the headers and the status code always need to be set before send out the response**.

> [!NOTE] The routes we define in the code and the routes we put in the URL in the browser have nothing to do with the files and folders in our project file system.

# Lesson 13: Building a (Very) Simple API

An API is a service from where we can request some data. In this example, the data the user is interested in is information about the product we are offering in our "Node Farm".

We already have a JSON file ("data.json") in the "dev-data" folder, with the data about out products. A JSON file is a very simple text file that looks a lot like a JS object. In there, we can have arrays, objects, etc. Everything within a JSON file has to be a string.

This data is what out API will send to the client when requested. For thiat, we will add yet another route ("/api"):

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else if (pathName === '/api') {
    res.end('API');
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

What we want to do here is to read the data from the "data.json" file, parse its content into JS and then send back the result to the client.

The first thing to do is to read the file, using the 'readFile' function. Up until now we would have done something like:

```javascript
fs.readFile('./dev-data/data.json');
```

Here, the "." means the folder where the NodeJS script is being executed. This means that if we execute NodeJS in the same root folder where the "index.js" file is located, everything will work fine. But we can also execute NodeJS from a different folder (the desktop for instance), specifying the complete path to the file in the Terminal.

There is a solution for this: all NodeJS scripts have access to a variable called "dirname". That variable always translates to the directory in which the script we are executing is located. So we can change the "." by the "dirname" variable, and avoid problems when executing the script. The function call will look like:

```javascript
fs.readFile(`${__dirmame}/dev-data/data.json`);
```

There is an exception for this rule, whis is the "require" function. When we require modules, we can also require our own modules, which will have to be included in the project. In there, the "." means the current directory, not the directory where the script is being executed.

In our callback function we will have to parse the JSON file. For that, we can use the JS built-in function called "JSON.parse". It will tsaje the JSON file and turn it into a JS object or array. We can store this into a variable and take alook at it:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else if (pathName === '/api') {
    fs.readFile(`${__dirname}/dev-data/data.json`, 'utf-8', (err, data) => {
      const productData = JSON.parse(data);

      console.log(productData);
    });

    res.end('API');
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

When running this code and writing the route "http://127.0.0.1:8000/api" we will see the response ("API") in the browser screen, and the array of objects with the data in the Terminal.

The next step is to send back this data as the response. The "res.end" method needs to send a string and not an object. So we will want to send the data directly. BEfore doing that, we have to tell the browser we are sending back JSON. So like before, where we set the content type to "text/html", we now have to specify we are sending JSON (we will use "application/JSON" for the header):

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else if (pathName === '/api') {
    fs.readFile(`${__dirname}/dev-data/data.json`, 'utf-8', (err, data) => {
      const productData = JSON.parse(data);
      res.writeHead(200, { 'Content-type': 'application/JSON' });
      res.end(data);
    });
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

When running this code and writing the route "http://127.0.0.1:8000/api" we will now see the JSON as the response in the browser screen.

This solution, although functional, is not efficient because every time a user calls "http://127.0.0.1:8000/api", the file has to be read, parsed and sent back. To avoid that, we can simply read the file once at the beginning and then when someone hits the "/api" route, simply send back the data.

For that, we will move the code block out of the route and use the synchronous version. Although synchronous code blocks the execution, that is not a problem at all for us in this case, because the top level code is only executed once in the beginning. Only the callback functions will get executed each time there is a new request:

```javascript
// READ AND PARSE THE DATA FROM THE JSON FILE:
const data = fs.readFileSync(`${__dirname}/dev-data/data.json`, 'utf-8');
const dataObj = JSON.parse(data);

// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  if (pathName === '/' || pathName === '/overview') {
    res.end('This is the OVERVIEW');
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});

// LISTEN FOR INCOMING REQUESTS:
server.listen(8000, '127.0.0.1', () => {
  console.log('Listening to requests on port 8000');
});
```

We have implemented our first very simple API, which allows our user to request all the data about the application with one single API call.

# Lesson 14: HTML Templating: Building the Templates

The first part of building the dynamic "Node Farm" website, which is building the templates that will hold the actual data.

We will have two templates, one for the "Overview" page and one for the "Product details" page.

We are going to start with the "Product details" page and we are going to build these template based on the static webpages stored in the "Templates" folder. In them, we have all the CSS inline in the HTML pages so we don't have to make multiple requests to get these different data (each file/asset will trigger a different request, which we will have to handle).

What we will don next is to replace all the pieces we want to add dinamically with a placeholder. And later, with our code, replace that placeholder with the real piece of data.

We can do whatever we like to define a placeholder, but a good strategy may be to use something like `{%PRODUCTNAME%}`. It just has to be something that we will not find anywhere else in the page, so we do not replace what we do not want. We need to do this with all the pieces we want to replace with data, for instance:

```html
<body>
  <div class="container">
    <h1>🌽 Node Farm 🥦</h1>

    <figure class="product">
      <div class="product__organic {%NOT_ORGANIC%}"><h5>Organic</h5></div>
      <a href="#" class="product__back">
        <span class="emoji-left">👈</span>Back
      </a>
      <div class="product__hero">
        <span class="product__emoji product__emoji--1">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--2">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--3">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--4">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--5">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--6">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--7">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--8">{%IMAGE%}</span>
        <span class="product__emoji product__emoji--9">{%IMAGE%}</span>
      </div>
      <h2 class="product__name">{%PRODUCTNAME%}</h2>
      <div class="product__details">
        <p><span class="emoji-left">🌍</span> From {%FROM%}</p>
        <p><span class="emoji-left">❤️</span> {%NUTRIENTS%}</p>
        <p><span class="emoji-left">📦</span> {%QUANTITY%}</p>
        <p><span class="emoji-left">🏷</span> {%PRICE%}€</p>
      </div>

      <a href="#" class="product__link">
        <span class="emoji-left">🛒</span>
        <span>Add to shopping card ({%PRICE%}€)</span>
      </a>

      <p class="product__description">{%DESCRIPTION%}</p>
    </figure>
  </div>
</body>
```

For the organic products, there is a class (`product__organic`) that will be added when the product has the "organic" property set to "true". This class allows us to display a special "organic" badge when it is added. For this behaviour, we have added a placeholder in the "class" name of the DIV, called `{%NOT_ORGANIC%}`.

Then, we can start with the "Overview", which will be a little bit different. In it we have a "card" container (with the tag `<figure>`) and we have one card for each "card" container. We actually do not know how many of these cards will be in this overview, because it will depend on the items in the JSON file.

To solve this, we will create yet another template with only one card in it. And then include one of these templates for each of the cards that we need. The template will be called "template-card.html", and will be generated after one of the `figure` blocks in the original template. We can then delete all the cards in the "template-overview.html" file, and create a placeholder in their place.

```html
<body>
  <div class="container">
    <h1>🌽 Node Farm 🥦</h1>

    <div class="cards-container">{%PRODUCT_CARDS%}</div>
  </div>
</body>
```

For the cards, we will then replace the pices with the placeholders:

```html
<figure class="card">
  <div class="card__emoji">{%IMAGE%}{%IMAGE%}</div>

  <div class="card__title-box">
    <h2 class="card__title">{%PRODUCTNAME%}</h2>
  </div>

  <div class="card__details">
    <div class="card__detail-box">
      <h6 class="card__detail card__detail--organic {%NOT_ORGANIC%}">
        Organic!
      </h6>
    </div>

    <div class="card__detail-box">
      <h6 class="card__detail">{%QYUANTITY%} per 📦</h6>
    </div>

    <div class="card__detail-box">
      <h6 class="card__detail card__detail--price">{%PRICE%}€</h6>
    </div>
  </div>

  <a class="card__link" href="/product?id={%ID%}">
    <span>Detail <i class="emoji-right">👉</i></span>
  </a>
</figure>
```

We have also built the link, adding the "id" from the JSON file: `<a class="card__link" href="/product?id={%ID%}">`.

With this, we have the template already built, and we are ready to implement the loginc which will allow us to display the data on the page.

# Lesson 15: HTML Templating: Filling the Templates

We will start with the "Overview". The first thing to do is to load the template: each time there is a new request for this route the first thing we are going to do is to read the "template-overview.html" file. We can also do it outside of this callback, because the content will always be the same.

So, we will read the three templates just after starting the application and store them into variables, as we did with the data.

```javascript
// READ AND PARSE THE DATA FROM THE JSON FILE AND THE TEMPLATES:
const tempOverview = fs.readFileSync(
  `${__dirname}/templates/template-overview.html`,
  'utf-8'
);
const tempProduct = fs.readFileSync(
  `${__dirname}/templates/template-product.html`,
  'utf-8'
);
const tempCard = fs.readFileSync(
  `${__dirname}/templates/template-card.html`,
  'utf-8'
);

const data = fs.readFileSync(`${__dirname}/dev-data/data.json`, 'utf-8');
const dataObj = JSON.parse(data);
```

We can test this out by simply adding the "tempOverview" to the response. But first, we have to set the content to "text/html":

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });
    res.end(tempOverview);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

If we execute the code and write "http://127.0.0.1:8000/overview" on the browser, we will see the content of the "Overview" template (without any cards, just the "{%PRODUCT_CARDS%}" placeholder).

The next task is to replace this placeholder with the actual cards. For that, in the "dataObj" object, we have an array of all the objects that are in "data.json" we can iterate. We can loop over this array and, for every item, replace the placeholder with the actual data from the product.

We will loop over the array with a "map" because we want to return something, which is the HTML code for the cards. The "map" method accepts a callback function, which gets the current element as an argument. Whatever we return in the callback function will be saved into an array.

In each of the iterations we want to replace the placeholders. We will create a function for that, that will be called "replaceTemplate", which will take the card HTML template (stored in the "tempOverview" variable) and the current object (the element). The element holds the data.

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj.map((el) => replaceTemplate(tempCard, el));

    res.end(tempOverview);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

Now we are going to build the "replaceTemplate" function. It takes in the template and a product as arguments. This function makes use of the "replace" method, which will take in the placeholder and the piece of data we want to include as arguments:

```javascript
// FUNCTION TO REPLACE THE PLACEHOLDERS WITH ACTUAL DATA:
const replaceTemplate = (temp, product) => {
  let output = temp.replace('{%PRODUCTNAME%}', product.productName);
};
```

One trick here is not to use the quotes, but a regular expression instead. This is because there may be many instances of the placeholder. We want to wrap the placeholder within "/" and add the "g" flag, which means "global". This will make all the instances of the placeholder to be replaced and not just the first one:

```javascript
// FUNCTION TO REPLACE THE PLACEHOLDERS WITH ACTUAL DATA:
const replaceTemplate = (temp, product) => {
  let output = temp.replace(/{%PRODUCTNAME%}/g, product.productName);
};
```

> [!NOTE]: We have created a new variable to store the changes because it is not a good practice to directly manipulate the argument we receive.

Now, it is the time to replace the rest of the placeholders:

```javascript
// FUNCTION TO REPLACE THE PLACEHOLDERS WITH ACTUAL DATA:
const replaceTemplate = (temp, product) => {
  // Replace the placeholders:
  let output = temp.replace(/{%PRODUCTNAME%}/g, product.productName);
  output = output.replace(/{%IMAGE%}/g, product.image);
  output = output.replace(/{%PRICE%}/g, product.price);
  output = output.replace(/{%FROM%}/g, product.from);
  output = output.replace(/{%NUTRIENTS%}/g, product.nutrients);
  output = output.replace(/{%QUANTITY%}/g, product.quantity);
  output = output.replace(/{%DESCRIPTION%}/g, product.description);
  output = output.replace(/{%ID%}/g, product.id);

  // Organic products:
  if (!product.organic) {
    output = output.replace(/{%NOT_ORGANIC%}/g, 'not-organic');
  }

  // Return the output:
  return output;
};
```

Once we have our "replaceTemplate" function, in each iteration we will replace the placeholders in the card with the data coming from the "dataObj" object. As a result, we will have an array with the % final HTML, once for each card. We can log this to the console:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj.map((el) => replaceTemplate(tempCard, el));
    console.log(cardsHtml);

    res.end(tempOverview);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

We can see the array in the console after running the code. However, we do not want an array but one big string containing all these HTML. For that, we can use the "join" method over the "cardsHtml" array:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj
      .map((el) => replaceTemplate(tempCard, el))
      .join('');
    console.log(cardsHtml);

    res.end(tempOverview);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

Now we have an HTML string and we only have to replace the "{%PRODUCT_CARDS%}" placeholder in the "template-overview.html" file:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj
      .map((el) => replaceTemplate(tempCard, el))
      .join('');

    const output = tempOverview.replace('{%PRODUCT_CARDS%}', cardsHtml);
    res.end(output);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

Now we can see the overview page with the list of products as we load the "/overview" route.

# Lesson 16: Parsing Variables from URLs

We will need to parse variables from the URL in order to build the product pages. For that, we will need the "url" module, we have already imported.

```javascript
// REQUIRED PACKAGES:
const fs = require('fs');
const http = require('http');
const url = require('url');
```

As a first step, let's just log `req.url` to the console, as well as the result of parsing (`req.url`), with the URL `http://127.0.0.1:8000/product?id=0`. This should parse out the variables from the URL, because right now we do not have any route for the complete URL (the URL with the specific product ID on it). We als have to pass in "true" to the "parse" function, in order to parse the query into an object:

> [!NOTE] The query is the part of the URL after the "?", and it is what we want to effectively parse.

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  console.log(req.url);
  console.log(url.parse(req.url), true);
  const pathName = req.url;

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj
      .map((el) => replaceTemplate(tempCard, el))
      .join('');

    const output = tempOverview.replace('{%PRODUCT_CARDS%}', cardsHtml);
    res.end(output);

    // Product page:
  } else if (pathName === '/product') {
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

Executing the code on `http://127.0.0.1:8000/product?id=0` we get:

```
/product?id=0
Url {
  protocol: null,
  slashes: null,
  auth: null,
  host: null,
  port: null,
  hostname: null,
  hash: null,
  search: '?id=0',
  query: [Object: null prototype] { id: '0' },
  pathname: '/product',
  path: '/product?id=0',
  href: '/product?id=0'
}
```

We get a nice object (on the "query property of the "Url" object), telling that "id" equals to 0. We also have the second part we will need, which is the "pathname": the route uses that path name and then the query to respond accordingly to the product id.

Now, we will modify the code in order to create two variables: "query" and "pathname". We can do so by destructuring the "Url" object. We have to replace the former "pathName" by "pathname" so that it has the exact name as the property in the "Url" object. We will also log the query to the console when we are on the "/product" route:

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const { query, pathName } = url.parse(req.url, true);

  // Handle the routes:
  // Overview page:
  if (pathName === '/' || pathName === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj
      .map((el) => replaceTemplate(tempCard, el))
      .join('');

    const output = tempOverview.replace('{%PRODUCT_CARDS%}', cardsHtml);
    res.end(output);

    // Product page:
  } else if (pathName === '/product') {
    console.log(query);
    res.end('This is the PRODUCT');

    // API:
  } else if (pathName === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

Executing the code on `http://127.0.0.1:8000/product?id=0` we now get:

```
[Object: null prototype] { id: '0' }
```

So we are now ready to **build the product page using the template**:

- First we will create a variable called "product", which will be equal to the "dataObj" (which is an array) at the position "query.id".
- We also have to add the "writeHead", specifying "text/html" as the "content-type".
- Then, we can create an output, built using the "replaceTemplate" function, passing in the "tempProduct" template and the product.
- Last, we build a response with the output.

```javascript
// CREATE THE WEB SERVER:
const server = http.createServer((req, res) => {
  // Store the URL to a variable:
  const { query, pathname } = url.parse(req.url, true);

  // Handle the routes:
  // Overview page:
  if (pathname === '/' || pathname === '/overview') {
    res.writeHead(200, { 'Content-type': 'text/html' });

    const cardsHtml = dataObj
      .map((el) => replaceTemplate(tempCard, el))
      .join('');

    const output = tempOverview.replace('{%PRODUCT_CARDS%}', cardsHtml);
    res.end(output);

    // Product page:
  } else if (pathname === '/product') {
    res.writeHead(200, { 'Content-Type': 'text/html' });

    const product = dataObj[query.id];
    const output = replaceTemplate(tempProduct, product);
    res.end(output);

    // API:
  } else if (pathname === '/api') {
    res.writeHead(200, { 'Content-type': 'application/JSON' });
    res.end(data);

    // Not Found:
  } else {
    res.writeHead('404', {
      'Content-type': 'text/html',
      'my-own-header': 'hello-world',
    });
    res.end('<h1>Page not found!</h1>');
  }
});
```

This gaves us a functional "product" page, showing the data from the product passed in as the query in the URL.

> [!NOTE] As the last step, we have to change the HTML template do that the "Back" button allows us to navigate back to the "Overview" page.

# Lesson 17: Using Modules 2: Our Own Modules

We can create our own modules and export something from them, like for example a function. Then, we can import this function in another module and use that function there.

If the "replaceTemplate" function was used in a bunch of different files, we could create a new module, export the function from there and then import it in the modules where it was going to be used.

> [!NOTE] In NodeJS every single file is treated as a module. The "index.js" file itself is also a module which imports other modules.

We can create a new folder, called "modules". In that folder we will create a new file called "replaceTemplate.js". We can then grab the function code from the "index.js" file and put it in the "replaceTemplate.js" one.

In order to export the function, we will use "module.export" which will equal to the anonymous function (we will replace the function definition by "module.export).

```javascript
// =============================================================
// +++ FUNCTION TO REPLACE THE PLACEHOLDERS WITH ACTUAL DATA +++
// =============================================================

module.exports = (temp, product) => {
  // Replace the placeholders:
  let output = temp.replace(/{%PRODUCTNAME%}/g, product.productName);
  output = output.replace(/{%IMAGE%}/g, product.image);
  output = output.replace(/{%PRICE%}/g, product.price);
  output = output.replace(/{%FROM%}/g, product.from);
  output = output.replace(/{%NUTRIENTS%}/g, product.nutrients);
  output = output.replace(/{%QUANTITY%}/g, product.quantity);
  output = output.replace(/{%DESCRIPTION%}/g, product.description);
  output = output.replace(/{%ID%}/g, product.id);

  // Organic products:
  if (!product.organic) {
    output = output.replace(/{%NOT_ORGANIC%}/g, 'not-organic');
  }

  // Return the output:
  return output;
};
```

This exports the function from the module. We can now go to the "index.js" file and import it. Imports usually happen at the top of the file and after the core modules.

In order to import the module, we will use `require('path_of_the_module')`. This is goig to return what we exported from the module. we can then save it to a variable and give it any name that we want.

> [!NOTE] In this case, the "." in the file path really means the folder where the actual file is located.

```javascript
// REQUIRED PACKAGES:
const fs = require('fs');
const http = require('http');
const url = require('url');

// IMPORTED MODULES:
const replaceTemplate = require('./modules/replaceTemplate');
```

Just like this we exported a function from a module and imported it into another one.

# Lesson 18: Introduction to NPM and the package.json File

NPM stands for "Node Package Manager". The "Node Package Manager" is a Command Line Interface (CLI) app which automatically comes included with NodeJS and that we use to install and manage open source packages. These packages usually come from the packages repository which is also NPM.

At https://www.npm.js we can take a look on all the modules or packages which are included in the NPM repository.

> [!NOTE] NPM is both the CLI app that we use to install and manage tha packages and also the repository itself.

The first thing we usually do when starting a new project is to start npm, by entering `npm init` in the terminal. This will basically create a "package.json" file, which is kind of a configuration file of our project where all kind of data about it is stored.

`npm init`will ask us some questions, such as:

- **package name**: we have to use a "url-friendly" name here, for example "node-farm".
- **version**: We can leave it blank and accept the suggested value ("1.0.0").
- **description**
- **entry point**: it is "index.js" by default, but it does not really matter at this point.
- **test command**: we can leave it blank, since we do not have one.
- **git repository**: we will leave it blank for now
- **keywords**: does not really matter for now
- **author**: our name
- **license**: we can skip it and accept the default value ("ISC").

We will have to confirm before the "package.json" file is created. Once create, it should look like:

```json
{
  "name": "node-farm",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Curro Padilla",
  "license": "ISC"
}
```

This shows the basic structure, but there is a lot of stuff we can include. For instance, all the packeges we install in the project will be recorded here, so that we can keep track of them.

# Lesson 19: Types of Packages and Installs

There are two types of packages we can install with NPM and there are also two types of installs.

The two types of packages we can install are:

- Simple dependencies
- Development dependencies

**Simple (or regular) dependencies** are packages that contain some code that we will include in our own code. So code upon which be build our own application. That is why we call them "dependencies": because our code depend on them to work correctly.

We will install our very first dependency, which is called "slugify" and is used to make more readable URLs out of names. In order to install a simple dependency, we just have to type `npm install ` and then the name of the package in the Terminal:

```terminal
npm install slugify
```

After hitting "return" the package will be installed and an entry will be added into our "package.json" file (under the "dependencies" block):

```json
{
  "name": "node-farm",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "slugify": "^1.6.6"
  }
}
```

The module will be included in the "node_modules" folder, which will be created if it did not exist.

** Development dependencies** are just tools for development. For example like a code bundler or a debugger tool or a testing library. They will be used just in development and are not needed in production.

Our first dev dependency will be "nodemon". In order to install a dev dependency we will have to include `--save-dev` after the package name:

```terminal
npm install nodemon --save-dev
```

After hitting "return" the packege will be installed and it will add an entry into the "package.json" file (under the "devDependencies" block) and be included in the "node_modules" folder:

```json
{
  "name": "node-farm",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "slugify": "^1.6.6"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

"nodemon" will help us develop NodeJS applications by automatically restarting the Node application whenever we change some files in our working directory.

Right now we have installed these dependencies **locally**, so they only work in this project. We can see that in our project folder, because NPM automatically created the "node-modules" folder. Those are our **local modules**. These modules will only work in our project, and not anywhere else.

But with NPM we can also have **global installs**. These packages will be available anywhere, not only in our project folder but in any other project folder accross our entire machine.

We normally consider global installs when we want an executable command that we can run in the CLI. "Nodemon" is a tool of that kind. We will want to use it in every project, so we should install it globally. For that, we only have to add "--global" after the "install" command:

```terminal
npm i nodemon --global
```

> [!NOTE] We can use "npm i" instead of "npm install".

On a Mac, we will have to execute this as an admin. For that, we will have to add "sudo" at the beginning of the command, and then fill in your password when prompted:

```terminal
sudo npm i nodemon --global
```

In order to execute "Nodemon" on our project, we just write `nodemon index.js` instead of `node index.js`. Then, whenever we do any change to our code, we will not have to restart the server again manually. Nodemon will take care of that behind the scenes.

If we had not installed "Nodemon" globally (but as a global dependency), we could not use it from the CLI. What we can do for local dependencies is to create an npm script ("start"), in the "scripts" field in the "package.json" file:

```json
{
  "name": "node-farm",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "index.js",
  "scripts": {
    "start": "nodemon index.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "slugify": "^1.6.6"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

Then, we can just write `npm run start` in the Terminal, and the "Nodemon" package from the development dependency will be used.

> [!NOTE] "start" is a standard name for an npm script, so we can just write `npm start` instead of `npm run start` and it will work as well.

> [!NOTE] The global dependencies that we install are almost always development tools because they usually provide un with a handy CLI program.

# Lesson 20: Using Modules 3: 3rd Party Modules

Up until this point we have learnt how to require built-in (core) NodeJS packages as well as our own modules. Now it is the time to start using third-party modules from the NPM registry.

For that we will add another "require" at the top. We will just use the "require" function passing in the name of the module and store that into a variable.

```javascript
// REQUIRED PACKAGES:
const fs = require('fs');
const http = require('http');
const url = require('url');

// THIRD-PARTY MODULES:
const slugify = require('slugify');

// IMPORTED MODULES:
const replaceTemplate = require('./modules/replaceTemplate');
```

> [!NOTE] As a convention, we usually require code modules first, then the third-party modules and then our own, coming from our local file system.

A slug is the last part of an URL that contains a unique string that identifies the resource that the website is displaying. Imagine that in our product page, instead of having "http://127.0.0.1:8000/product?id=0", we had "http://127.0.0.1:8000/product/fresh-avocados". In that case, "fresh-avocados" would be the slug.

A slug replaces the "id" part for something more meaningful to the user.

In order to figure out how "slugify" works we can read the module documentation in the NPM page (https://www.npmjs.com/package/slugify).

We can create slugs for all of our products, which are stored in the "dataObj" object. We will create an array, from using "map" over the object. In every iteration we will take the element and create the slug out of it.

```javascript
// READ AND PARSE THE DATA FROM THE JSON FILE AND THE TEMPLATES:
const tempOverview = fs.readFileSync(
  `${__dirname}/templates/template-overview.html`,
  'utf-8'
);
const tempProduct = fs.readFileSync(
  `${__dirname}/templates/template-product.html`,
  'utf-8'
);
const tempCard = fs.readFileSync(
  `${__dirname}/templates/template-card.html`,
  'utf-8'
);

const data = fs.readFileSync(`${__dirname}/dev-data/data.json`, 'utf-8');
const dataObj = JSON.parse(data);

const slugs = dataObj.map((el) => slugify(el.productName, { lower: true }));
console.log(slugs);
```

This will return a new array with the slugs for all the products, based on their product names. We could go on and include these slugs into the "dataObj" JSON and build the application so that the URLs contails the slugs instead of the id codes.

> [!NOTE] "Slugify" is now a dependency for our code, because without it, the newly added piece of code would no longer work.

# Lesson 21: Package Versioning and Updating

Most of packages in NPM follow the so called "semantic version notation" that means that their version is always represented by 3 numbers:

- **Major version**: intended for big new releases that can have breaking changes.
- **Minor version**: intended for changes that introduce new features to the package, but not breaking changes. All the changes included here should be "backward compatible".
- **Patch version**: it is only intended to fix bugs.

We will have to bear in mind that **new versions can affect our code**. When we specify the versions of our dependencies in the "package.json" file, we can use different symbols to indicate the range of acceptable versions. These symbols are:

- ~ (tilde): This means that we accept any patch updates within the same minor version. For example, ~1.4.0 means that we accept any version from 1.4.0 to 1.4.x, but not 1.5.x or higher.

- ^ (caret): This means that we accept any minor or patch updates within the same major version. For example, ^1.4.0 means that we accept any version from 1.4.0 to 1.x.x, but not 2.x.x or higher.

- \* (asterisk): This means that we accept any version of the dependency. This is not recommended as it can introduce breaking changes or bugs without our control.

- \> (greater than), < (less than), >= (greater than or equal to), <= (less than or equal to): These symbols allow you to specify a range of versions using inequality operators. For example, >=1.4.0 <2.0.0 means that you accept any version from 1.4.0 to 1.x.x, but not 2.x.x or higher.

- \- (hyphen): This allows you to specify a range of versions using a dash. For example, 1.4.0 - 2.0.0 means that you accept any version from 1.4.0 to 2.0.0 inclusive.

- || (double pipe): This allows you to combine multiple ranges using an OR operator. For example, ^1.4.0 || ^2.0.0 means that you accept any version from 1.x.x or 2.x.x.

In order to **update a package**, the first thing we have to do is to check whether ther is a newer version available. For that, we write `npm outdated` in the Terminal and that will return a table with the packages which have a newr version in our project (if any). The table returns the following information:

- Package name
- Current version
- Wanted version: it will change depending on the symbol we used (either we accept only patch versions, minor and patch, etc.)
- Latest version
- Location

We can also see it in VS Code by hovering over the package version in the "package.json" file.

We could update "Slugify" to the latest **accepted** version by executing the following command in the Terminal:

```terminal
npm update slugify
```

> [!NOTE] After updating a package, the symbol will be changed to the caret, meaning that we will accept minor and patch versions (default value).

We can also **install a certain package with a certain version**. For instance, we could install "Slugify" version 1.0.0, by writing the following in the Terminal:

```terminal
npm install slugify@1.0.0
```

We can also **uninstall packages**. For that, we can use the "npm uninstal" command in the Terminal:

```terminal
npm uninstall express
```

This will delete the package from our "node_modules" folder as well as from our dependencies in the "package.json" file.

Regarding the "**node_modules**" folder, it is important to know that we do not need to include it when we are sharing the project with others, or we are starting to work on the project on another computer, or even to a Git repository. That is because its content can be easily built from the "package.json" file. In order to do so, we can execute the `npm install` command in the Terminal. This will create the "node_modules" folder (if it does not exist) and add all the necessary modules based on the data in the "package.json" file.

Another important piece of this puzzle is the "**package-lock.json**" file, which contains a list of all the versions of all the packages that we are already using. And that includes the dependencies of our dependencies. This is tremendously important for compatibility, so we must always make sure that we share both "package.json" and "package-lock.json" files when sharing our project. With these two files, everyone will be able to reconstruct the "node_modules" folder.

# Lesson 22: Setting up Prettier in VS Code

Prettier is a VS Code extension which helps us in formatting our code (no matter the language we use). Prettier is very opinionated so it follows a very strict set of rules with only little configuration possible.

After installing the extension we need to go to Settings and activate the option "Format on save". With thisp option enabled, whenever we save a file, VS Code will use Prettier to format our code.

After that, we can configure Prettier a bit. we can do so in VS Code, but we can also set up a configuration file, which will be called ".prettierrc".

Working with a configuration file allows us to:

- Define different Prettier configurations for different projects.
- Share Prettier configurations between different developers working on the same project.

The configuration is defined like this:

```json
{
  "singleQuote": true
}
```

> [!NOTE] The configuration above means that all double quotes will be transformed into single quotes.

All the options available are defined in the Prettier documentation: https://prettier.io/docs/en/.
