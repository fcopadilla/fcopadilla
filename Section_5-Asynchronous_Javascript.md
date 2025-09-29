# Table of Contents

1. [Lesson 40: Section Intro](#lesson-40-section-intro)
2. [Lesson 41: The Problem with Callbacks: Callback Hell](#lesson-41-the-problem-with-callbacks-callback-hell)
3. [Lesson 42: From Callback Hell to Promises](#lesson-42-from-callback-hell-to-promises)
4. [Lesson 43: Building Promises](#lesson-43-building-promises)
5. [Lesson 44: Consuming Promises with Async/Await](#lesson-44-consuming-promises-with-asyncawait)
6. [Lesson 45: Returning Values from Async Functions](#lesson-45-returning-values-from-async-functions)
7. [Lesson 46: Waiting for Multiple Promises Simultaneously](#lesson-46-waiting-for-multiple-promises-simultaneously)

# Lesson 40: Section Intro

Node.js is all about asynchronous code, which was traditionally implemented using callback functions. However, in modern JS we now have better tools to deal with asynchronous code, sunch as **promises** and **async/await**.

# Lesson 41: The Problem with Callbacks: Callback Hell

We are going to follow an example to illustrate the problem with using callbacks.

The first thing we are going to do is to create an "index.js" file. In it, we are going to read the dog breed from the "dog.txt" file, and then we are going to make an HTTP request to get a random image of a dog of this breed and save that random image to another file. All of this will involve callback functions.

In order to get the image of the dog we are going to use a well-known API: the Dog CEO API.

## Read the file and get its content

In our "index.js" file we need the `fs` module. Then, we will use the `readFile()` function to get the content of the file. In it, we need to specify the path to the file and a callback function, which will take in the "error" and "data" as arguments. Just to test the callback, we are going to log the data to the console in the first place:

```javascript
const fs = require('fs');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);
});
```

If we run this code, we get the string `Breed: retriever` in the console.

## Get the picture of the dog

Inside this callback function we want to do the HTTP request to get the picture of the dog. There are many ways of doing that using native Node.js modules, but it is easier if we use a NPM package ("superagent" in this case).

In order to download this package, first we have to create our "package.json" file. For that we type `npm init`in the Terminal. this will open the assistant to create the "package.json" file. In this case, we just hit "enter" for every option. Once the "package.json" file is created we can download the package from NPM, typing `npm i superagent` in the Terminal.

Once the package is installed, in roder to use it we create a variable which will contain the `superagent` function that this module exposes to us:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);
});
```

Now we can use the `superagent` function. In order to make a "get" request we simply use the `get()` method on it. Then we will need tue URL. From the API documentation we get `https://dog.ceo/api/breed/hound/images/random`. We will need to replace "hound" by our own breed.

To get the data from the "get" request, we will also have to use the `end()` method on it. And in there, pass in a callaback function. First, we are going to log the result to the console. The result is in the "res" variable and from it we want the body, which is where the actual response is:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .end((err, res) => {
      console.log(res.body);
    });
});
```

If we run this code, we actually get the path to an image of a dog of the given breed:

```Terminal
Breed: retriever
{
  message: 'https://images.dog.ceo/breeds/retriever-chesapeake/n02099849_562.jpg',
  status: 'success'
}
```

So what we want is inside the body, in the "message" prperty. We can include that in the code, so that we get the link directly:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .end((err, res) => {
      console.log(res.body.message);
    });
});
```

So, in order to make the HTTP request we need the data from the file, so we need to make it inside the callback function in the `readFile()` method. So for now, we have a callback function inside another. But now we will add another one, because we want to save the link into a new text file.

## Store the result in a new file

In order to save the result of the HTTP request to a text file, we will use the `writeFile()` function within the `end()` method. For this we will need to specify the name of the new file ("dog-img.txt"), the data we want to add to the file and then the callback function. This function will not have any data (just the "errro" argument), and we will just log some message to the console:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .end((err, res) => {
      console.log(res.body.message);

      fs.writeFile('dog-img.txt', res.body.message, (err) => {
        console.log('Random dog image saved to file!');
      });
    });
});
```

If we run this code, we get the foloowing in the console:

```Terminal
Breed: retriever
https://images.dog.ceo/breeds/retriever-flatcoated/n02099267_3611.jpg
Random dog image saved to file!
```

The file "dog-img.txt" has been created, and it contains the link to the image.

We can add some error handling:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .end((err, res) => {
      if (err) return console.log(err.message);
      console.log(res.body.message);

      fs.writeFile('dog-img.txt', res.body.message, (err) => {
        if (err) return console.log(err.message);
        console.log('Random dog image saved to file!');
      });
    });
});
```

## Conclusion

This is just a small example of how we can end up with callbacks inside of callbacks that are inside of other callbacks. There will be cases in which we will have to go deeper.

All this callbacks nesting make our code messy and dificult to understand and maintain. This is why this pattern has been called "**Callback Hell**". It is easily recognigzable by its triangular shape (">").

# Lesson 42: From Callback Hell to Promises

We are going to start by using a promise instead of a callback for the HTTP request. This will work because the "superagent" module supports promises out of the box (for functions coming from internal Node.js packages we will have to build the promises ourselves). The `get()` method from the "superagent" module actually returns a promise.

**A promise implements the concept of a future value** (a value we are expecting to receive sometime in the future). For instance, we would ask the server for a random image, and then let us know when it is ready. The `get()` method will immediately return a promise as soon as we start the request. But the promise does not have a value yet, because the server is still getting the data asynchronously in the background. The promise, though, is already available and promising us that we will get some data back in the future. The state of the promise is "pending" until it is finally "resolved".

To consume a promise means to wait for it to come back with the data. In order to do that, we use the `then()` method on it. In there, we then pass in a callback function. This callback function will be called as soon as the promise is done doing its work (it is "resolved"). The data we get from the resolved promise will be returned as an argument to the callback.

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .then((res) => {
      if (err) return console.log(err.message);
      console.log(res.body.message);

      fs.writeFile('dog-img.txt', res.body.message, (err) => {
        if (err) return console.log(err.message);
        console.log('Random dog image saved to file!');
      });
    });
});
```

Although we are still using callbacks, there is a big change in this approach. That is because if we have multiple promises we will be able to chain these callbacks onto one another instead of nesting them.

A resolved promise might not always be successful, because there may be an error. So we can say that a resolved promise could be "fulfilled" or "rejected". A fulfilled promise always has a result we can use, whilst a rejected one is when we get an error.

The `then()` method only handles fulfilled promises, but it does not do anything it there was an error. For that, we have another method, which is `catch()`. We can chain a `catch()`method right after `then()`. `catch()` will be called only in the case there is an error and in there we actually have access to the "error" object:

```javascript
const fs = require('fs');
const superagent = require('superagent');

fs.readFile(`${__dirname}/dog.txt`, (err, data) => {
  console.log(`Breed: ${data}`);

  superagent
    .get(`https://dog.ceo/api/breed/${data}/images/random`)
    .then((res) => {
      console.log(res.body.message);

      fs.writeFile('dog-img.txt', res.body.message, (err) => {
        if (err) return console.log(err.message);
        console.log('Random dog image saved to file!');
      });
    })
    .catch((err) => {
      console.log(err.message);
    });
});
```

By separating the two use cases (success and error), we can focus on writing all the logic for the successful case, which will be the most successfull one, and then write the logic to handle the errors (we keep both nicely separated).

So this is how we work with promises:

1. We get the promise
2. We chain the `then()` method to add the logic for the successful case (fulfilled promise)
3. We chain the `catch()` method to add the logic for the unsuccessful case (rejected promise)

# Lesson 43: Building Promises

In this lesson we will "promisify" the `readFile()` and `writeFile()` functions so that they return promises as well, instead ot passing in callback functions to them.

We want a `readFile()` function which returns a promise and only receives the path to a file, and not a callback. For that, we are going to create a `readFilePro()` function, which will receive the file name and then return a promise, using the `Promise()` constructor.

> [!NOTE] The `Promise()` constructor was introduced to the language in ES6. Before then there was no support for promises in JS.

The `Promise()` constuctor will take in a so called "executor" function, which will be called immediately as the promise is created. This function will take in two arguments, "resolve" and "reject". It is in this executor function where we do all the asynchronous work, which is the `readFile()` work, in this case:

```javascript
const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {});
  });
};
```

We are not changing the `readFile()` function, just creating a new function that still runs it behind the scenes, but then returns a promise we can use instead of the callback function.

Now it is when the "resolve" and "reject" arguments come into play. Both "resolve" and "reject" are in fact functions:

- The `resolve()` function will mark the promise as successful and return the successful value from the promise. Whatever value returned by `resolve()` (the value of the promise) will be the argument for the next `then()` method block.
- The `reject()` function will be called in case of an error. Whatever we pass in to this function will be the argument for the `catch()` method.

```javascript
const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};
```

We can now use this in practice, calling the `readFilePro()` function and then chaining the `then()` method with all the logic inside its callback function:

```javascript
const fs = require('fs');
const superagent = require('superagent');

const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};

readFilePro(`${__dirname}/dog.txt`)
  .then((data) => {
    console.log(`Breed: ${data}`);

    superagent
      .get(`https://dog.ceo/api/breed/${data}/images/random`)
      .then((res) => {
        console.log(res.body.message);

        fs.writeFile('dog-img.txt', res.body.message, (err) => {
          if (err) return console.log(err.message);
          console.log('Random dog image saved to file!');
        });
      })
      .catch((err) => {
        console.log(err.message);
      });
  })
  .catch((err) => {
    console.log(err);
  });
```

We can now also promisify the `writeFile()` function, which will receive the file name and the data to be written to that file. For that, we will also return a new promise which will have its executor function. This executor function will take in "resolve" and "reject" as its arguments. Inside the executor function we will then add the `writeFile()` function which will take in the file, the data and the callback function. We can follow the same logic as before to handle the rejection and resolution of the promise. In this case, as we do not have any data to return, we can just add something like "success":

> [!NOTE] A promise does not always have to return a meaningful value.

```javascript
const writeFilePro = (file, data) => {
  return new Promise((resolve, reject) => {
    fs.writeFile(file, data, (err) => {
      if (err) reject('Could not write file 😢');
      resolve('success');
    });
  });
};
```

We can now use this "promisified" function. But first, we can implement the "chaining" that was mentioned before, as we still have callbacks nested inside of callbacks. The secret to doing that is to make each `then()` handler to return a new promise.

In order to do this, the `superagent.get()` method returns a promise. So we can return that promise from the first `then()` handler. We can close the callback function there, and chain the second `then()` to it:

```javascript
readFilePro(`${__dirname}/dog.txt`)
  .then((data) => {
    console.log(`Breed: ${data}`);
    return superagent.get(`https://dog.ceo/api/breed/${data}/images/random`);
  })
  .then((res) => {
    console.log(res.body.message);

    fs.writeFile('dog-img.txt', res.body.message, (err) => {
      if (err) return console.log(err.message);
      console.log('Random dog image saved to file!');
    });
  })
  .catch((err) => {
    console.log(err.message);
  });
```

The `readFilePro()` function returns a promise. On that, we can use the `then()` method. We then make the callback function which again returns another promise. We can then chain the next `then()` handler on it. We can now add our new `writeFilePro()` function in order to return a new promise to the chain. On it, we can chain another `then()`, which will not have any meaningful value, so we can just log a message to the console:

```javascript
const fs = require('fs');
const superagent = require('superagent');

const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};

const writeFilePro = (file, data) => {
  return new Promise((resolve, reject) => {
    fs.writeFile(file, data, (err) => {
      if (err) reject('Could not write file 😢');
      resolve('success');
    });
  });
};

readFilePro(`${__dirname}/dog.txt`)
  .then((data) => {
    console.log(`Breed: ${data}`);
    return superagent.get(`https://dog.ceo/api/breed/${data}/images/random`);
  })
  .then((res) => {
    console.log(res.body.message);
    return writeFilePro('dog-img.txt', res.body.message);
  })
  .then(() => {
    console.log('Random dog image saved to file!');
  })
  .catch((err) => {
    console.log(err.message);
  });
```

> [!NOTE] The trick for being able to chain all of those `then()` methods is to return a promise before calling each of them.

In the end, we have added the `catch()` method to handle the errors. This single `catch()` handler is enough for all the three `then()` handlers, since it will catch the error from the promise that is rejected (and the program will not continue running after the rejection).

After these changes we get a so called **flat structure of chained promises**, instead of the "triangle" code we had before. This is easier to manage and maintain.

# Lesson 44: Consuming Promises with Async/Await

Promises made our code a lot better already, but we can still do better: we can use `async/await` (introduced in ES8) instead of the `then()` method, which still makes us use all these callback functions.

> [!NOTE] Normally, when we code we will be constantly consuming promises, but not producing them that much.

In order to use `async/await` we have to produce a so called "async function"

```javascript
const fs = require('fs');
const superagent = require('superagent');

const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};

const writeFilePro = (file, data) => {
  return new Promise((resolve, reject) => {
    fs.writeFile(file, data, (err) => {
      if (err) reject('Could not write file 😢');
      resolve('success');
    });
  });
};

const getDogPic = async () => {};
```

This `async` keyword simply means that we are creating a special function that is asynchronous. Basically, one that keeps running in the backgroud while performing the code that is in it, while the rest of the code keeps running in the Event Loop. Asynchronous functions also return promises.

Inside an asynchronous function we can use one or more `await` expressions. This is how we use them: we use `await` and then the promise. We can save the result of that in a variable:

```javascript
const getDogPic = async () => {
  const data = await readFilePro(`${__dirname}/dog.txt`);
};
```

`await` will stop the code from running at this point, until the promise is resolved. If the promise is fulfilled, then the value of the `await` expression is the resolved value of the promise, which is then finally assigned to the "data" variable.

With this, the code is even easier to understand and maintain: the point is to make it look like synchronous code, even though it is in fact running behind the scenes asynchronously.

We can keep going, adding the pieces of the former code into the new function:

```javascript
const getDogPic = async () => {
  const data = await readFilePro(`${__dirname}/dog.txt`);
  console.log(`Breed: ${data}`);
};
```

We can now get the dog image from the API:

```javascript
const getDogPic = async () => {
  // Get the dog breed:
  const data = await readFilePro(`${__dirname}/dog.txt`);
  console.log(`Breed: ${data}`);

  // Get the picture from the API:
  const res = await superagent.get(
    `https://dog.ceo/api/breed/${data}/images/random`
  );
  console.log(res.body.message);
};
```

And finally, we use our last promise to write that string to a file. As it does not resolve any meanningful value, we do not need to store its result into any variable:

```javascript
const getDogPic = async () => {
  // Get the dog breed:
  const data = await readFilePro(`${__dirname}/dog.txt`);
  console.log(`Breed: ${data}`);

  // Get the picture from the API:
  const res = await superagent.get(
    `https://dog.ceo/api/breed/${data}/images/random`
  );
  console.log(res.body.message);

  // Write the image link to the file:
  await writeFilePro('dog-img.txt', res.body.message);
  console.log('Random dog image saved to file!');
};
```

This code looks a lot cleaner and easier to understand that the previous version. In order to make it work, all we have to do is to call the `getDogPic()` function:

```javascript
const fs = require('fs');
const superagent = require('superagent');

const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};

const writeFilePro = (file, data) => {
  return new Promise((resolve, reject) => {
    fs.writeFile(file, data, (err) => {
      if (err) reject('Could not write file 😢');
      resolve('success');
    });
  });
};

const getDogPic = async () => {
  // Get the dog breed:
  const data = await readFilePro(`${__dirname}/dog.txt`);
  console.log(`Breed: ${data}`);

  // Get the picture from the API:
  const res = await superagent.get(
    `https://dog.ceo/api/breed/${data}/images/random`
  );
  console.log(res.body.message);

  // Write the image link to the file:
  await writeFilePro('dog-img.txt', res.body.message);
  console.log('Random dog image saved to file!');
};

getDogPic();
```

One last thing we have to do is to add some error handling. For that, we can use something called "try/catch" ("try/catch" has nothing to do with `async/await`, but it is a standard JS feature): we wrap our code into a `try` block (the code will "try" to execute whatever is in there) and after it we add a `catch` block, which will have access to an error, if there is one. Whenever there is an error on any block, the code will immediately exit the `try` block and will immediately go into the `catch` block and will give us access to the error that happened:

```javascript
const fs = require('fs');
const superagent = require('superagent');

const readFilePro = (file) => {
  return new Promise((resolve, reject) => {
    fs.readFile(file, (err, data) => {
      if (err) reject('I could not find that file 😢');
      resolve(data);
    });
  });
};

const writeFilePro = (file, data) => {
  return new Promise((resolve, reject) => {
    fs.writeFile(file, data, (err) => {
      if (err) reject('Could not write file 😢');
      resolve('success');
    });
  });
};

const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the picture from the API:
    const res = await superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    console.log(res.body.message);

    // Write the image link to the file:
    await writeFilePro('dog-img.txt', res.body.message);
    console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
  }
};

getDogPic();
```

> [!NOTE] We can only use `await` inside an asynchronous function.

# Lesson 45: Returning Values from Async Functions

In this lesson we will learn a little bit more on about how async functions work. For that, we will add some `console.log()` before and after calling the asyncfunctions:

```javascript
console.log('1: Will get dog pics!');
getDogPic();
console.log('2: Done getting dog pics!');
```

If we run the code now, we get:

```terminal
1: Will get dog pics!
2: Done getting dog pics!
Breed: retriever
https://images.dog.ceo/breeds/retriever-chesapeake/n02099849_3911.jpg
Random dog image saved to file!
```

We get the `console.log()` we have added before the results from the async function.

The async function runs in the background, without stopping the execution of our main thread, since we do not want to block the Event Loop. When the JS engine sees the `getDogPic()` call, it automatically offloads the function to the background and goes stright to the next line.

So it makes sense that we get the two `console.log()` that are run synchronously before the function has finished running in the background.

We can take this a step further, and return something from the async function:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the picture from the API:
    const res = await superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    console.log(res.body.message);

    // Write the image link to the file:
    await writeFilePro('dog-img.txt', res.body.message);
    console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
  }

  return '2: READY 🐶';
};

console.log('1: Will get dog pics!');
const x = getDogPic();
console.log(x);
console.log('3: Done getting dog pics!');
```

If we now run this code we get:

```terminal
1: Will get dog pics!
Promise { <pending> }
3: Done getting dog pics!
Breed: retriever
https://images.dog.ceo/breeds/retriever-chesapeake/n02099849_4677.jpg
Random dog image saved to file!
```

We get `Promise { pending }` instead of the string we expected. This is because **async functions always return a promise automatically**. So instead of returning `2: READY 🐶` to the console at this point, it just tells us that "x" is a promise which is still running (so it is pending). So JS cannot know that "x" will be the string at some point. So it simply moves on to the next line. At the time JS actually knows that "x" should be returned, the code has already finished executing.

But what should we do if we actually wanted the "x" value returned here? We should treat the async function as a promise, and use the `then()` method on it, or use another `async/await`:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the picture from the API:
    const res = await superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    console.log(res.body.message);

    // Write the image link to the file:
    await writeFilePro('dog-img.txt', res.body.message);
    console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
  }

  return '2: READY 🐶';
};

console.log('1: Will get dog pics!');
getDogPic().then((x) => {
  console.log(x);
  console.log('3: Done getting dog pics!');
});
```

If we now run the code, we get por first log, then the logs coming from the async function, then the second log and the third one:

```terminal
1: Will get dog pics!
Breed: retriever
https://images.dog.ceo/breeds/retriever-golden/n02099601_5132.jpg
Random dog image saved to file!
2: READY 🐶
3: Done getting dog pics!
```

If there actually was an error we would get:

```terminal
1: Will get dog pics!
I could not find that file 😢
2: READY 🐶
3: Done getting dog pics!
```

Even if thre is an error in the promise, it still is resolved. Even if we added a `catch()` handler after the `then()`, that will not change that fact.

If we really wanted to mark the async function as unsuccessful, we should do something called "throwing" an error. We have to do that in the `catch` block in the async function, so we not only log the error to the console, but also throw it:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the picture from the API:
    const res = await superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    console.log(res.body.message);

    // Write the image link to the file:
    await writeFilePro('dog-img.txt', res.body.message);
    console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
    throw err;
  }

  return '2: READY 🐶';
};

console.log('1: Will get dog pics!');
getDogPic()
  .then((x) => {
    console.log(x);
    console.log('3: Done getting dog pics!');
  })
  .catch((err) => {
    console.log('ERROR 💥');
  });
```

Throwing the error will mark the promise as "rejected", and then the `catch()` handler comes into play:

```terminal
1: Will get dog pics!
I could not find that file 😢
ERROR 💥
```

This code mixes `async/await` with `then()`, which can be somehow difficult to follow. There is yet another pattern for doing this, using `async/await` for the last part as well.

We do not want to use a full named function for this, so we will use a well-known pattern for this, which is an IIFE ("Immediately Invoked Function Expression"): we define our function in parenthesis, and then we call it right away: `(() => {})();`. In this case, aas we want to use `async/await`, we have to specify that it is an "async" function:

```javascript
(async () => {
  try {
    console.log('1: Will get dog pics!');
    const x = await getDogPic();
    console.log(x);
    console.log('3: Done getting dog pics!');
  } catch (err) {
    console.log('ERROR 💥');
  }
})();
```

> [!NOTE] We have this kind of stuff all the time in real life: async functions called from another async functions.

> [!NOTE] The most important thing to get rom this lesson is that an async function automatically returns a promise and the value we return from an async function will be the resolved value of that promise. From there, we can just handle it just like any other promise.

# Lesson 46: Waiting for Multiple Promises Simultaneously

There is a trick which allows us to run many promises all at the same time. Let's imagine we want to get three random dog images instead of just one. For that, we could simply await one after the other calls to the `superagent.get()` function. But, why making the second API call wait for the first one, and the third one for the second one? That would just add unnecessary waiting time, when we can just wait for the three of them at the same time.

What we can do for that is not await the promise at this point, but save it to a variable instead: we want to save the promise itself, and not its resolved value. We can then do this three times (one for each random image that we want).

Then, in order to actually get the resolved values of the promises (the three images), we can create a new variable ("all") and await `Promise.all()`. Into `Promise.all()` we pass an array of promises. We can then take a look at the "all" variable:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the pictures from the API:
    const res1Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res2Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res3Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const all = await Promise.all([res1Pro, res2Pro, res3Pro]);
    console.log(all);

    // Write the image link to the file:
    // await writeFilePro('dog-img.txt', res.body.message);
    // console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
    throw err;
  }

  return '2: READY 🐶';
};
```

If we run this code, we will get an array containing the three responses. For each of the responses we are interested in `body.message`, which we used before to read the image URL.

For this, we have to create a new array which only contains this `body.message` we are intersted in. We can use `map()` for that:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the pictures from the API:
    const res1Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res2Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res3Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const all = await Promise.all([res1Pro, res2Pro, res3Pro]);
    const imgs = all.map((res) => res.body.message);
    console.log(imgs);

    // Write the image link to the file:
    //   await writeFilePro('dog-img.txt', res.body.message);
    //   console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
    throw err;
  }

  return '2: READY 🐶';
};
```

If we now run the code we indeed get our array of images:

```terminal
1: Will get dog pics!
Breed: retriever
[
  'https://images.dog.ceo/breeds/retriever-chesapeake/n02099849_4348.jpg',
  'https://images.dog.ceo/breeds/retriever-chesapeake/n02099849_4767.jpg',
  'https://images.dog.ceo/breeds/retriever-golden/n02099601_3262.jpg'
]
2: READY 🐶
3: Done getting dog pics!
```

The only thing that is left is to write those images to the text file. For that we will have to create a string containing the three strings. We can use the `join()` method over the "imgs" array for that, using the "new line" character ("\n") to join them:

```javascript
const getDogPic = async () => {
  try {
    // Get the dog breed:
    const data = await readFilePro(`${__dirname}/dog.txt`);
    console.log(`Breed: ${data}`);

    // Get the pictures from the API:
    const res1Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res2Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const res3Pro = superagent.get(
      `https://dog.ceo/api/breed/${data}/images/random`
    );
    const all = await Promise.all([res1Pro, res2Pro, res3Pro]);
    const imgs = all.map((res) => res.body.message);
    console.log(imgs);

    // Write the image link to the file:
    await writeFilePro('dog-img.txt', imgs.join('\n'));
    console.log('Random dog image saved to file!');
  } catch (err) {
    console.log(err);
    throw err;
  }

  return '2: READY 🐶';
};
```
