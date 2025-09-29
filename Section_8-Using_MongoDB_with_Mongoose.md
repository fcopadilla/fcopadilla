# Table of Contents

1. [Lesson 82: Section Intro](#lesson-82-section-intro)
2. [Lesson 83: Connecting Our Database with the Express App](#lesson-83-connecting-our-database-with-the-express-app)
3. [Lesson 84: What is Mongoose?](#lesson-84-what-is-mongoose)
4. [Lesson 85: Creating a Simple Tour Model](#lesson-85-creating-a-simple-tour-model)
5. [Lesson 86: Creating Documents and Testing the Model](#lesson-86-creating-documents-and-testing-the-model)
6. [Lesson 87: Intro to Back-End Architecture: MVC, Types of Logic and More](#lesson-87-intro-to-back-end-architecture-mvc-types-of-logic-and-more)
7. [Lesson 88: Refactoring for MVC](#lesson-88-refactoring-for-mvc)
8. [Lesson 89: Another Way of Creating Documents](#lesson-89-another-way-of-creating-documents)
9. [Lesson 90: Reading Documents](#lesson-90-reading-documents)
10. [Lesson 91: Updating Documents](#lesson-91-updating-documents)
11. [Lesson 92: Deleting Documents](#lesson-92-deleting-documents)
12. [Lesson 93: Modelling the Tours](#lesson-93-modelling-the-tours)
13. [Lesson 94: Importing Development Data](#lesson-94-importing-development-data)
14. [Lesson 95: Making the API better: Filtering](#lesson-95-making-the-api-better-filtering)
15. [Lesson 96: Making the API Better: Advanced Filtering](#lesson-96-making-the-api-better-advanced-filtering)
16. [Lesson 97: Making the API Better: Sorting](#lesson-97-making-the-api-better-sorting)
17. [Lesson 98: Making the API Better: Limitting Fields](#lesson-98-making-the-api-better-limitting-fields)
18. [Lesson 99: Making the API Better: Pagination](#lesson-99-making-the-api-better-pagination)
19. [Lesson 100: Making the API Better: Aliasing](#lesson-100-making-the-api-better-aliasing)
20. [Lesson 101: Refactoring API Features](#lesson-101-refactoring-api-features)
21. [Lesson 102: Aggregation Pipeline: Matching and Grouping](#lesson-102-aggregation-pipeline-matching-and-grouping)
22. [Lesson 103: Aggregation Pipeline: Unwinding and Projecting](#lesson-103-aggregation-pipeline-unwinding-and-projecting)
23. [Lesson 104: Virtual Properties](#lesson-104-virtual-properties)
24. [Lesson 105: Document Middleware](#lesson-105-document-middleware)
25. [Lesson 106: Query Middleware](#lesson-106-query-middleware)
26. [Lesson 107: Aggregation Middleware](#lesson-107-aggregation-middleware)
27. [Lesson 108: Data Validation: Built-In Validators](#lesson-108-data-validation-built-in-validators)
28. [Lesson 109: Data Validation: Custom Validators](#lesson-109-data-validation-custom-validators)

# Lesson 82: Section Intro

In this section we are going to connect our MongoDB database to our application. And to do so we will use the "Mongoose" library, which makes working with MongoDB really easy.

We are going to make our application and API come to life with real data coming from a real database. We are going to talk about data models, implement important API features, add some data validation and also use the advanced MongoDB Aggregation pipeline.

# Lesson 83: Connecting Our Database with the Express App

The first step for connecting our database with the Express app is to **get the connection string** from Atlas. For that, we will have to select the option "Driver", and then "NodeJS" (the string may change based on the selected programming language). Then, we can create an environment variable in our "config.env" file:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<password>@cluster0.y46cjve.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ
```

Now, two things about this connection string: first, we have to replace "<password>" by the actual password. We could just copy the password and paste it there, but it is better to do it in the code. For that, we replace "password" by "PASSWORD" in the connection string:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/test?retryWrites=true&w=majority&appName=Cluster0
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ
```

And second, the "test" part which may appear refers to the database we want to connect to, which in our case is the "natours" database. We should replace it (or add it if it is not present) by "natours":

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ
```

In case we are using a local database, the connection string would be a lot easier (note that the environment variable "DATABASE_LOCAL" would replace "DATABASE"):

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ
```

> [!NOTE]  
> In order for this to work, we need to keep our `mongodb` process running.

The next step is to **install the MongoDB driver** (a piece of software which will allow NodeJS to interact with our MongoDB database). There are a couple of MongoDB drivers, but we are going to use the most popular one, called "Mongoose", which adds a couple of features to the native MongoDB driver. We can now go ahead and install Mongoose from NPM:

```zsh
npm i mongoose@5
```

> [!NOTE] Througout the course we will use version 5 of Mongoose, even though it is on a newer version now.

After the installation, we will be able to see Mongoose in the "package.json" file:

```json;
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
    "mongoose": "^5.13.22",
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

Now we can go to our "server.js" file, which is the file where we do all the setup of the application, and configure MongoDB there.

We start by requiring our "Mongoose" package. Then we will have access to the "mongoose" object and on there we simply call the "connect()" method:

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config({ path: './config.env' });

const app = require('./app');

mongoose.connect();

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Into it, we have to pass in our database connection string. But first, we have to build it adding the actual password to the stored "DATABASE" environment variable. We will do so replacing the "<PASSWORD>" keyword by the value stored in the "DATABASE_PASSWORD" environment variable.

Now we can use this "DB" variable in `mongoose.connect()`. The first argument is the connection string ("DB"), and the second is an object with some options. These are options we need in order to deal with some deprecation warnings:

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config({ path: './config.env' });

const app = require('./app');

const DB = process.env.DATABASE.replace(
  '<PASSWORD>',
  process.env.DATABASE_PASSWORD
);
mongoose.connect(DB, {
  useNewUrlParser: true,
  useCreateIndex: true,
  useFindAndModify: false,
});

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

The `connect()` method is going to return a promise. So we should handle it by using `then()`. This promise gets access to the `connection` object, which is its resolved value. In order to know that we are already connected, we are going to log this object to the console (specifically the "connections" property):

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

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
  })
  .then((con) => {
    console.log(con.connections);
    console.log('DB connection successful!');
  });

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

If we run the application now, we will see "sucess" the message logged to the coonsole, as well as the "connections" object, with our url, username, password, database, and so on.

> [!NOTE] We can now remove the `console.log(con.connections)` line, as it was intended only for showing the `connections` object.

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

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
  })
  .then(() => {
    console.log('DB connection successful!');
  });

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

In case we are connecting to a local database, we would do something like:

```javascript
// Connect to the database:
mongoose
  .connect(process.env.DATABASE_LOCAL, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false,
  })
  .then(() => {
    console.log('DB connection successful!');
  });
```

Of course, there might be problems connecting to the database: the host might be down, there might be some error in our connection string, etc. In that case, we should catch that error. We will have a dedicated "error" handling session later in the course, so that is why we will not include any `catch()` method for now.

As a final step, we will have to delete the collection we already created in our database, so the Mongoose driver does not interfere with it in any way. We can do that directly in the Atlas console.

Now we have an empty database connected to our application, ready to accept new data from it.

# Lesson 84: What is Mongoose?

We have already connected out database to our application using Mongoose. But, what actually is Mongoose?

**Mongoose is an Object Data Modelling (ODM) library for MongoDB and Node.js, providing a higher level of abstraction**. It is a bit like the relationship between Express and Node.

An ODM is just a way of writing JS code that will then interact with a database.

Mongoose is a layer of abstraction over the regular MongoDB driver. Mongoose provides a lot more functionality out of the box, allowing for faster and simpler development of our applications. Some of the features that Mongoose gives us are:

- Schemas to model data and relationships.
- Easy data validation.
- Simple query API,
- Middleware.
- ...

In Mongoose, a **schema** is where we model our data. It when we the describe the structure of our data, default values, and validation. we then take that schema and create a **model** out of it. A model is basically a wrapper around the schema, which allow us to interface with the databae in order to create, read, update and delete documents.

# Lesson 85: Creating a Simple Tour Model

Let's create a very simple schema and model for our application. For now, we will do that in our "server.js" file. Of course, later we are going to move that into a different file.

Mongoose is all about model. And **a model is like a blueprint we use to crete documents**. It is a bit like classes in JS, which are a kind of blueprints in order to create objects out of them.

So we create models in Mongoose in order to create, query, update and delete documents in our database. And in order to create a model, we need a schema. We use the schema to describe our data, to set default values, to validate the data, and all kind of stuff like that.

Now, we are going to create a very simple schema for our tours. for that, we define a variable named "tourSchema", which we define as a new `mongoose.Schema()` where we pass in our schema as an object. In that object, We can define the data we will need, and the type of data it will be:

```javascript
// Define the tour schema:
const tourSchema = new mongoose.Schema({
  name: String,
  rating: Number,
  price: Number,
});
```

> [!NOTE] We can also pass in some options to the schema, as we will see later on in the course.

This is the most simple way of defining a schema. And we can take it one step further by defining something called "schema type options" for each field, or only for some specific fields. For instance, we can replace the type for an object, in which we can specify the type and also a couple more options, such as "required". These options may vary from one data type to another:

```javascript
// Define the tour schema:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },
  rating: Number,
  price: {
    type: Number,
    required: true,
  },
});
```

For the "required" property we can also specify the error message, by defining an array, in which the first element will be true/false, and the second one will be the error message we want to be displayed in case the validation rule is not fulfilled:

```javascript
// Define the tour schema:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
  },
  rating: Number,
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
```

We can also set default values. For instance, for the rating, we can set a default value of 4.5:

```javascript
// Define the tour schema:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
```

If we now create a document using this schema, and we do not specify a rating, it would then be automatically set to 4.5.

We can add yet another validation rule for the name, which is that the name should be unique:

```javascript
// Define the tour schema:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
```

Now that we have this simple schema, we can go ahead and create the model out of it. For that we create a variabe named "Tour", which will be aqual to `mongoose.model()`. Into it, we pass in the model name ("Tour") and the schema ("tourSchema"):

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);
```

> [!NOTE] It is a convention in JS to use capital letters for model names.

# Lesson 86: Creating Documents and Testing the Model

Let's now start creating documents, testing the model and really start using Mongoose. We are going to create a new variable (still in the "server.js" file), called "testTour", and this will be a new document created out of the "Tour" model. For that we use `new Tour()` and in there we pass in an object with the data:

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Create a tour document:
const testTour = new Tour({
  name: 'The Forest Hiker',
  rating: 4.7,
  price: 497,
});
```

With this, we will have created a new document out of the "Tour" model. This is kind like using function constructors or ES6 classes, to create new objects out of a class. We use the same syntax: we use the "new" keyword and the the model name.

So, the "testTour" document we have just created is an instance of the "Tour" model. And so now, it has a couple of methods on it we can use in order to interact with the database:

We can use the `testTour.save()` method, and this will save the document to the "tours" collection in the database. The `save()` method will then return a promise that we can consume. For instance, we can use `then()`, which will have access to the document that was saved to the database (the resolved value of the promise is the document as it is in the database). We can go ahead and log this document to the console:

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Create a tour document:
const testTour = new Tour({
  name: 'The Forest Hiker',
  rating: 4.7,
  price: 497,
});

testTour.save().then((doc) => {
  console.log(doc);
});
```

On the other hand, saving this document to the database might go wrong. We can catch that error:

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Create a tour document:
const testTour = new Tour({
  name: 'The Forest Hiker',
  rating: 4.7,
  price: 497,
});

testTour
  .save()
  .then((doc) => {
    console.log(doc);
  })
  .catch((err) => {
    console.log('ERROR 💥:', err);
  });
```

If we now run the code for the first time, we get the document we created in the database:

```zsh
DB connection successful!
{
  rating: 4.7,
  _id: 666f04daaaa04b01460d60b1,
  name: 'The Forest Hiker',
  price: 497,
  __v: 0
}
```

We will also be able to see this document in Compass. It is important to note that we had deleted the "tours" collection before, but Mongoose autimatically created it as soon as we created the first document into it. So "tours" is really coming from the "Tour" model. Mongoose just adds the plural to it.

> [!NOTE] Mongoose automatically adds the `__v: 0`, but that is not important at this point.

If we run the code for a second time, it will try to save the document to the database again. This should not be possible, since we defined the "name" as unique in our "tourSchema" schema. In fact, we get an error:

```zsh
DB connection successful!
ERROR 💥: MongoError: E11000 duplicate key error collection: natours.tours index: name_1 dup key: { name: "The Forest Hiker" }
...
```

We can now replace the code in order to create a new tour with a different name, but also removing the "rating" and the "price":

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Create a tour document:
const testTour = new Tour({
  name: 'The Park Camper',
});

testTour
  .save()
  .then((doc) => {
    console.log(doc);
  })
  .catch((err) => {
    console.log('ERROR 💥:', err);
  });
```

If we run the code now, we get the following:

```zsh
App running on port 3000...
ERROR 💥: Error: Tour validation failed: price: A tour must have a price
...
```

This is exactly the messag that we specified in our "tourSchema" schema, as the "require" validation rule for the "price" field.

If we now add a price, it should work, because the rating is not required:

```javascript
// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Create a tour document:
const testTour = new Tour({
  name: 'The Park Camper',
  price: 999,
});

testTour
  .save()
  .then((doc) => {
    console.log(doc);
  })
  .catch((err) => {
    console.log('ERROR 💥: ', err);
  });
```

And indeed, when we run this code, we get the document that has actually been created:

```zsh
DB connection successful!
{
  rating: 4.5,
  _id: 666f0987d1fa7c0269018fa1,
  name: 'The Park Camper',
  price: 999,
  __v: 0
}
```

We can also see that Mongoose added the default value for the "rating", as defined in "tourSchema".

# Lesson 87: Intro to Back-End Architecture: MVC, Types of Logic and More

Now that our application is starting to grow, we have to start worrying about our code architecture. We will start to do so with the **MVP Architecture**.

MVC is a well known and widely used architecture pattern. MVC stands for "Model", "View", "Controller". There are many ways of implementing MVC, but we are going to do it in a very straightforward way here.

- The **model** layer is concerned with everything about application's data and the "business logic".

- The **controller** contains all the controllers, which function is to handle the application requests, interact with models and send back responses to the client. All that is called "application logic".

- The **view** logic is necessary if we have a graphical interface in oour app. Or, in other words, if we are building a server-side rendered website. In this case, the view layer mainly consists of the templates used to generate the website that we are going to send back to the client. That is the "presentation logic". For now, we are just filling and API, though. So we are not really concerned about views yet.

Using a pattern or architecture like this allows us to write a more "modular" application, which will be easier to maintain and scale as necessary.

All this may sound a little bit abstract, so let's look at the MVC model in our application and the request-response cycle:

- As always, it all starts with a request.
- That request will hit one of our routers (we have one router for each resource: "tourRoutes.js", "userRoutes.js", ...).
- The goal of the router is to delegate the request to the correct handler function, which will be in one of the controllers. Again, there will be one controller for each of our resources ("tourController.js", "userController.js", ...), to keep all these parts of the app nicely separated.
- Then, depending on the incoming request, the controller might need to interact with one of the models, for example to retrieve a certain document from the database, or to create a new one. Once more, there will be a model file for each resource ("tourModel.js", "userMode.js", ...).
- After getting the data from the model, the controller might then be ready to send back a response to the client, for example containing that data.
- In case we would want to render a website, there is one more step involved: in this case, after getting the data from the model, the controller will then select one of the view templates and inject the data into it. That rendered website will then be sent back as the response. In the view layer in an Express app there is usually one view template for each page ("overview.pug", tour.pur", "login.pug", ...).

One of the main goals of MVC is to separate business logic from application logic:

- The **application logic** is all the code that is only concerned about the application's implementations, and not about the underlying business problem we are trying to solve (e.g. showing and selling tours). It is the logic that makes the app actually work. for instance, a big part of the application logic in Express is managing requests and responses. If there is a GUI, the application layer will serve as the bridge between the model and view layers, so that we never mix business logic with presentation logic.

- The **business logic** is the code that actually solves the business problem we set out to solve. It is the code directly related to the business rules, how the business works, and the business needs. Some examples in our Natours application are:
  - Creating new tours in the database.
  - Checking if a user's password is correct.
  - Validating user input data.
  - Ensuring only users who bought a tour can review it.

We need to bear in mind that business logic and application logic are almost impossible to separate completely, though. So sometimes they will overlap. But we have to make our best effort to keep our application logic in the controllers and the business logic in our models.

There is a philosophy of **fat models/thin controllers** that says that we should offload as much logic as possible into the models, and keep the controllers as thin and lean as possible.

We want the controllers mostly for managing the application requests and responses.

# Lesson 88: Refactoring for MVC

Now we need to refactor our code in order to fit the MVC architecture a bit better.

We actually have our "controllers" folder, including the "tourController.js" and "userController.js" files in it, and also the "routes" folder, containing the tour and user routes files. What is left is to create a "models" folder, in which we can include a "tourModel.js" file.

Once created, we can go ahead and cut the schema and model declaration from the "server.js" file, and copy them into "tourModel.js". We should also import the "Mongoose" module.

We also need to export the model from this file, so we have to add the `module.exports` instruction at the end of the file.

The "tourModel.js" file will look like this, after the changes:

```javascript
const mongoose = require('mongoose');

// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
  },
  rating: {
    type: Number,
    default: 4.5,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
});
const Tour = mongoose.model('Tour', tourSchema);

// Export the "Tour" model:
module.exports = Tour;
```

We should also get rid of all the code related to creating new tours, from the "server.js" file. All that we want to do in this file is connecting to the database, but everything that has to do with the model itself will live in a file inside the "models" folder.

After the changes, the "server.js" file will look like:

```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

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
  })
  .then(() => {
    console.log('DB connection successful!');
  });

// Startup the server:
const port = process.env.PORT;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

Once we have exported the "Tour" model, we will have to import it where we are really going to create, read and update tours, which is the "tourController.js" file.

Next, we have to get rid of the part in which we read the data from the JSON file, since now we are going to get it from the database. After doing that, we will have to fix all the errors due to using the variable "tours". We can just comment the code so that we do not get any errors.

In the `createTour()` function, we will not really want anything, but maybe the "response" part.

After doing that, the only errors left are on the `checkID()` function, which we no longer need because from now on we are going to start working with the IDs coming from MongoDB, and Mongo itself will give us an error if we use an invalid ID. This function was useful for displaying how middleware actually works, but this particluar function can be deleted.

We can also delete the `checkBody()` function, because we no longer need to validate that it contains a "name" and "price", because our Mongoose model is going to take care of that.

We can also get rid of the "fs" import, because we are no longer using the JSON file here.

After all these changes, the "tourController.js" file will look like:

```javascript
const Tour = require('../models/tourModel');

// Handler functions:
exports.getAllTours = (req, res) => {
  console.log(req.requestTime);

  res.status(200).json({
    status: 'success',
    requestedAt: req.requestTime,
    // results: tours.length,
    // data: {
    //   tours,
    // },
  });
};

exports.getTour = (req, res) => {
  const id = req.params.id * 1;
  // const tour = tours.find((el) => el.id === id);

  // res.status(200).json({
  //   status: 'success',
  //   data: {
  //     tour,
  //   },
  // });
};

exports.createTour = (req, res) => {
  res.status(201).json({
    status: 'success',
    // data: {
    //   tour: newTour,
    // },
  });
};

exports.updateTour = (req, res) => {
  res.status(200).json({
    status: 'success',
    data: {
      tour: '<Updated tour here...>',
    },
  });
};

exports.deleteTour = (req, res) => {
  res.status(204).json({
    status: 'success',
    data: null,
  });
};
```

After that, we have to change the "tourRoutes.js" file, where we also get some errors. In it, we have to delete the part where we call the `tourController.checkID()` function, as well as the reference to the `tourController.checkBody()` function. This is how the file will look like after this change:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');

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

If we now run the application, it will start without errors (there are some alerts in ESLint, though). So now everything is back to working and our code is sufficiently well refactored so that we can start implementing the CRUD functions in our API.

# Lesson 89: Another Way of Creating Documents

At this point, after the last changes, our API does not do anything at all, because we deleted all the functionality we had. Now, we are going to re-build it using a real database. First, we will implement the `createTour()` function, which is the handler function that is called as soon as there is a POST request to the "tours" route.

We will create the new tour based on the data that comes in the body. Up until now, if we wanted to create a new tour, we would have added something like:

```javascript
const newTour = new Tour({ ... });
newTour.save();
```

This works fine, but we can do it in an easier way. We can use `Tour.create()` and pass in the data in there, and that will do the exact same thing. The main difference is that in the second version we are calling the method directly on the "Tour", while in the first version we call the method in the new document we have created.

So we had the tour we had created from the model, and on that tour we used the `save()` method, because the document have access to this method (as well as other methods). But in the second version we call the `create()` method right in the model itself. This `create()` method returns a promise, like the `save()` method does. In order to get access to the document, we will use "async/await". So the `createTour()` function should be an asynchronous function, and then we can await the result of the promise:

```javascript
exports.createTour = async (req, res) => {
  const newTour = await Tour.create({});

  res.status(201).json({
    status: 'success',
    // data: {
    //   tour: newTour,
    // },
  });
};
```

The final part of the puzzle here is to pass in some real data into this `create()` method, so instead of the empty object we are going to pass in the request body, which is the data that comes with the POST request. We can uncomment part of the data in the response:

```javascript
exports.createTour = async (req, res) => {
  const newTour = await Tour.create(req.body);

  res.status(201).json({
    status: 'success',
    data: {
      tour: newTour,
    },
  });
};
```

So after the promise is resolved, `newTour` will be the newly created document, with its id provided by MongoDB.

There is one more step before we can test this out in the Postman app: we need to handle errors. For that, we have to use "try/catch". First, we add the current code to a "try" block and then add a "catch" block, which will have access to the error object.

In order to decide what to include in the "catch" block, we need to think when exactly an error can happen. One of the errors that will get caught here is if we try to create a document without at least one of the required fields defined in the schema. In that case, the promise will get rejected.

In this case, the status code for the error will be "400", which stands for "bad request". For now, we can just set a message with the error object:

```javascript
exports.createTour = async (req, res) => {
  try {
    const newTour = await Tour.create(req.body);

    res.status(201).json({
      status: 'success',
      data: {
        tour: newTour,
      },
    });
  } catch (err) {
    res.status(400).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can finally get back to the Postman app, and give this a try. If we try with a tour which meets all the vaidation rules, for instance:

```json
{
  "name": "Test Tour 1",
  "duration": 5,
  "difficulty": "easy",
  "price": 100,
  "rating": 4.7
}
```

The tour will be created in the database, and we will get back a "200 success" status and the following response:

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.7,
      "_id": "66770e89598b682c5158f881",
      "name": "Test Tour 1",
      "price": 100,
      "__v": 0
    }
  }
}
```

We can notice that we did not get a "difficulty" or "duration" in the response, and that is because we did not define them in our schema. therefore, they are not put in the database.

> [!NOTE] Everything else that is not in our schema gets ignored.

If we try to send this request again, we should receive an error (because of the unique name validation rule). Indeed, we get a "400 bad request" status and the following response:

```json
{
  "status": "fail",
  "message": {
    "driver": true,
    "name": "MongoError",
    "index": 0,
    "code": 11000,
    "keyPattern": {
      "name": 1
    },
    "keyValue": {
      "name": "Test Tour 1"
    }
  }
}
```

If we try to create another tour, with just the name, we should get a different type of error:

```json
{
  "name": "Jonas Tour"
}
```

Indeed, we get the following error message:

```json
{
  "status": "fail",
  "message": {
    "errors": {
      "price": {
        "name": "ValidatorError",
        "message": "A tour must have a price",
        "properties": {
          "message": "A tour must have a price",
          "type": "required",
          "path": "price"
        },
        "kind": "required",
        "path": "price"
      }
    },
    "_message": "Tour validation failed",
    "name": "ValidationError",
    "message": "Tour validation failed: price: A tour must have a price"
  }
}
```

MongoDB gives back this huge error object, which we will have to take care of. For the moment, we will just replace the complete error for the string "Invalid data sent!" for the message:

```javascript
exports.createTour = async (req, res) => {
  try {
    const newTour = await Tour.create(req.body);

    res.status(201).json({
      status: 'success',
      data: {
        tour: newTour,
      },
    });
  } catch (err) {
    res.status(400).json({
      status: 'fail',
      message: 'Invalid data sent!',
    });
  }
};
```

> [!NOTE] We will take care of the error messages later on. We should always display meaningful error messages to the client, and not generic ones like this.

If we now try to request the same again, we will get the following response ("400 bad request"):

```json
{
  "status": "fail",
  "message": "Invalid data sent!"
}
```

If we now add a proce, for instance 567, a new document is created in the database:

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.5,
      "_id": "6677e1f339a3222e49e4251e",
      "name": "Jonas Tour",
      "price": 567,
      "__v": 0
    }
  }
}
```

We can see that the default rating has been applied.

If we now go to Compass, we will be able to see all the documents that were created during the tests.

Just to **recap our `createTour()` function**: we have a "try/catch" because we are using an async function. And we do that because the `Tour.create()` method returns a promise we have to await and store its value into the "newTour" variable, which will be sent along with the response. But in case there is an error (like a validation error for instance), then the error will be caught and something else will be sent back to the client.

# Lesson 90: Reading Documents

Now we will use Mongoose in order to implment the `gerTour()` and `getAllTours()` route handlers.

## getAllTours Handler

We will start with the `getAllTours()` handler. First, we will delete the `console.log()` in the first line. In order to get all the tours from the database we will use the `Tours.find()` method.

> [!NOTE] In MongoDB we use the `find()` method in order to query the documents in a given collection. When we do not specify anything, it will return all the documents in the collection.

`Tours.find()` will return a promise that we will have to await. So we will have to make `getAllTours()` an async function. Then, we can await the resolved promise, and save it to the "tours" variable. The "tours" variable will then be an array with all the documents, which were also converted into JS objects by the `find()` method.

Before trying this out, we have to wrap all this into the "try" block, and add the "catch" block to handle any potential errors. In this case there will not be any validation errors like before, but let's still return an error, this time a 404. The message will be whatever error we get (until we implement a better error handling in the future).

After all the changes, the `getAllTours()` function will look like this:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    const tours = await Tour.find();

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we make the request in Postman, we get the following response (status "200 success"):

```json
{
  "status": "success",
  "results": 3,
  "data": {
    "tours": [
      {
        "rating": 4.7,
        "_id": "666f04daaaa04b01460d60b1",
        "name": "The Forest Hiker",
        "price": 497,
        "__v": 0
      },
      {
        "rating": 4.5,
        "_id": "666f0987d1fa7c0269018fa1",
        "name": "The Park Camper",
        "price": 999,
        "__v": 0
      },
      {
        "rating": 4.8,
        "_id": "6677e30439a3222e49e42520",
        "name": "The Snow Adventurer",
        "price": 697,
        "__v": 0
      }
    ]
  }
}
```

## getTour Handler

Next up we will implement the `getTour()` handler. This one will work in a very similar way: we will use async/await, and we will await for the resolved value of the `Tour.findById()` method (which will again return a promise), and store it in the "tour" variable.

We have to pass in the id to the `findById()` method. The id comes from the parameter we specify in the route. We have access to this id using `req.params.id` (we use "id" becasue that is how we called the parameter in the route).

This is how the `getTour()` function will look like:

```javascript
exports.getTour = async (req, res) => {
  try {
    const tour = await Tour.findById(req.params.id);

    res.status(200).json({
      status: 'success',
      data: {
        tour,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Now we have three different methods to find documents from a collection:

- `find()`: will return all the documents in the collection.
- `findOne()`: will return only one document.
- `findById()`: it is really a shorthand (a helper function) for writing `findOne({ _id: req.params.id })`.

If we make the request in Postman `GET: http://127.0.0.1:3000/api/v1/tours/666f0987d1fa7c0269018fa1`, we get the following response (status "200 OK"):

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.5,
      "_id": "666f0987d1fa7c0269018fa1",
      "name": "The Park Camper",
      "price": 999,
      "__v": 0
    }
  }
}
```

> [!NOTE] Later on we will do more stuff related to querying documents, when we start to add filtering, sorting or pagination features to the application.

# Lesson 91: Updating Documents

Now we will implement the `updateTour()` handler function. For that, first we have to make it an async function and add the "try/catch" blocks.

In the "try" block, the first thing we have to do is to query for the document we want to update and then update it. We can do it all in one command with Mongoose: we are going to update a tour based on its id, using the `findByIdAndUpdate()` method. On it, we will have to pass in the id (in order to find the document we want to update), and the data we want to change, which will be in the body of the request. As the third argument, we can pass in some options in an options object. We will pass in the following options:

- "new: true": the updated document is the one which is returned.
- "runValidators: true": when set to "true", the update validators validate the the update operation against the defined model schema.

We can await for the promise and store it to the "tour" variable. Once we get the tour and update it, we can send it back to the client.

```javascript
exports.updateTour = async (req, res) => {
  try {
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
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can now test this out in Postman, making the request `PATCH: http://127.0.0.1:3000/api/v1/tours/666f0987d1fa7c0269018fa1` and changing the price. For this, we have to specify te following body:

```json
{
  "price": 500
}
```

If we finally send this request, we get the following response (status "200 OK"), which is the newly updated document, with its price set to 500:

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.5,
      "_id": "666f0987d1fa7c0269018fa1",
      "name": "The Park Camper",
      "price": 500,
      "__v": 0
    }
  }
}
```

But now let's say that we try set the price to a string:

```json
{
  "price": "some price"
}
```

If we send the request again, we will get the following response (status "404 not found"):

```json
{
  "status": "fail",
  "message": {
    "stringValue": "\"some price\"",
    "valueType": "string",
    "kind": "Number",
    "value": "some price",
    "path": "price",
    "reason": {
      "generatedMessage": true,
      "code": "ERR_ASSERTION",
      "actual": false,
      "expected": true,
      "operator": "=="
    },
    "name": "CastError",
    "message": "Cast to Number failed for value \"some price\" (type string) at path \"price\""
  }
}
```

This is because we have set "runValidators" to "true" in the options object and so the validators in the schema were ran again (and we specified that the price should be a number in there).

It is important to have in mind that we are doing a PATCH request here. If we were doing a PUT request, then it will be expected that the original object would be completely repaced with the new one that is sent in. In that case it will not work with the `findByIdAndReplace()` method, because it simply replaces the fields that are different in the request body.

If we specify a property that is not in the original documnt, for instance the duration:

```json
{
  "price": 500,
  "duration": 5
}
```

The duration filed will not be updated nor included, as it was not in the original document. We would get the following response (status "200 OK"):

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.5,
      "_id": "666f0987d1fa7c0269018fa1",
      "name": "The Park Camper",
      "price": 500,
      "__v": 0
    }
  }
}
```

# Lesson 92: Deleting Documents

As the final one of the four CRUD operations, we have deleting documents. For that we will also make the `deleteTour()` function asyncronous, add a "try/catch" block.

For the error handling, we will just copy the same error handling as for the previous functions for now. In the "try" block, we will await for the resolved promise from the `Tour.findByIdAndDelete()` method. All we have to pass in to this method is the tour id (`req.params.id`). We do not need to save the resolved promise to any variable, because we are not sending anything back to the client.

```javascript
exports.deleteTour = async (req, res) => {
  try {
    await Tour.findByIdAndDelete(req.params.id);

    res.status(204).json({
      status: 'success',
      data: null,
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can now try this out in Postman. For that, we can create a new tour and the try to delete it. In order to create the new tour document, we make the request: `POST: http://127.0.0.1:3000/api/v1/tours`, with for instance the following body:

```json
{
  "name": "Breiko Tour",
  "price": 697,
  "rating": 4.8
}
```

Then, we get the following response (status "201 Created"):

```json
{
  "status": "success",
  "data": {
    "tour": {
      "rating": 4.8,
      "_id": "6678322b7fb04c39c74f1977",
      "name": "Breiko Tour",
      "price": 697,
      "__v": 0
    }
  }
}
```

Now, we can use the id from this new document to make the "delete" request: `DELETE: http://127.0.0.1:3000/api/v1/tours/6678322b7fb04c39c74f1977`. This time without any body.

If we send the request, we get the following response: status "204 No Content", with an empty body.

With this, we completed the four basic CRUD operations.

# Lesson 93: Modelling the Tours

Now we are going to extend our model, in order to make our tours more complete. Right now our tour documents can only have a "name", a "rating" and a "price". But of course we need more data here, because we want to have a "data rich" API. In order to do that, we can start adding new data to our `tourSchema` schema in the "tourModel.js" file:

- **duration**: the duration of the tour must be a number, and it is required.
- **maxGroupSize**: this is the maximum group size. It is again a number, and should also be required.
- **difficulty**: the difficulty should be a string (later on we will define that it should be either "easy", "medium" or "difficult"). It should also be required.
- Regarding the **ratings**, right now we have a field with the numeric rating average, but we want to have a field for the average rating, and another field for the number of ratings:
  - **ratingsAverage**: it will keep the same properties as the former "rating" field.
  - **ratingsQuantity**: it should of course be a number, and its default value will be zero. Both "ratingsAverage" and "ratingsQuantity" do not have the "required" property, because it is not the user creating the tour who will give these values.
- **priceDiscount**: the discount price should be a number. It is not mandatory, neither has a default value, so we do not need any schema type options here.
- **description**: the tour summary will be a string, and we will not define it as "required", because the summary is not on the frontpage of our website (it is not on the overview). We will add a new schema option which is "trim", and we will set it to "true". "trim" only works for strings, and it will remove all the whitespace in the beginning and in the end of the string. We can ad the same to the "name", for example.
- **summary**: it will be a string, will have the "trim" property set to "true" as well. It is shown in the overview page, so it should be required.
- **imageCover**: it will store the name of the image, which we later should be able to read from the file system, so it should be a String. It should also be required. We could also store the image itself in the database, but that is usually not a good idea.
- **images**: here we have somethig new, because we will have several images, and we will want to save them as an array (an array of strings). the way to do it is to simply specify an array of strings as the type(`[String]`).
- **createdAt**: it will basically be a timestamp which is automatically set at the time when the user adds a new tour. In order to add it automatically, we will set the "type" to "Date", and the "default" value to the JS function `Date.now()`, which will return the timestamp in miliseconds. In MongoDB, this will be automatically converted to today's date to make more sense, in order to make more sense of this data.
- **startDates**: finally, we want to add an array of start dates, which will be different dates at which each tour starts. For this, we simply define an array and in there we define the type "Date". These dates will not be automatically created by MongoDB, but MongoDB will automatically try to parse the string that we pass in as the date into a real JS date. Only if it cannot, it will throw an error.

The "tourModel.js" file has now the following content:

```javascript
const mongoose = require('mongoose');

// Define the tour schema and model:
const tourSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'A tour must have a name'],
    unique: true,
    trim: true,
  },
  duration: {
    type: Number,
    required: [true, ' tour must have a duration'],
  },
  maxGroupSize: {
    type: Number,
    required: [true, ' tour must have a group size'],
  },
  difficulty: {
    type: String,
    required: [true, ' tour must have a difficulty'],
  },
  ratingsAverage: {
    type: Number,
    default: 4.5,
  },
  ratingsQuantity: {
    type: Number,
    default: 0,
  },
  price: {
    type: Number,
    required: [true, 'A tour must have a price'],
  },
  priceDiscount: Number,
  summary: {
    type: String,
    trim: true,
    required: [true, 'A tour should have a summary'],
  },
  description: {
    type: String,
    trim: true,
  },
  imageCover: {
    type: String,
    required: [true, 'A tour must have a cover image'],
  },
  images: [String],
  createdAt: {
    type: Date,
    default: Date.now(),
  },
  startDates: [Date],
});
const Tour = mongoose.model('Tour', tourSchema);

// Export the "Tour" model:
module.exports = Tour;
```

The way we can try this out is to go to our "dev-data" folder, where we have the "tours-simple.json" file. We can then grab the data for a specific record, and try to create it into the database. For this, we can make the POST request in Postman, adding the data to its body:

```json
{
  "name": "The Snow Adventurer",
  "duration": 4,
  "maxGroupSize": 10,
  "difficulty": "difficult",
  "ratingsAverage": 4.5,
  "ratingsQuantity": 13,
  "price": 997,
  "summary": "Exciting adventure in the snow with snowboarding and skiing",
  "description": "Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua, ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!\nDolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, exercitation ullamco laboris nisi ut aliquip. Lorem ipsum dolor sit amet, consectetur adipisicing elit!",
  "imageCover": "tour-3-cover.jpg",
  "images": ["tour-3-1.jpg", "tour-3-2.jpg", "tour-3-3.jpg"],
  "startDates": ["2022-01-05,10:00", "2022-02-12,10:00", "2023-01-06,10:00"]
}
```

If we complete the request we get an error (Status "400 Bad Request"):

```json
{
  "status": "fail",
  "message": "Invalid data sent!"
}
```

The error is due to the uniqueness validation rule for the "name" field. In order to proceed, we can delete the existing record and send the request again. Now, the record was successfully created and we get the following response (Status "201 Created"):

```json
{
  "status": "success",
  "data": {
    "tour": {
      "ratingsAverage": 4.5,
      "ratingsQuantity": 13,
      "images": ["tour-3-1.jpg", "tour-3-2.jpg", "tour-3-3.jpg"],
      "createdAt": "2024-06-25T12:41:42.569Z",
      "startDates": [
        "2022-01-05T09:00:00.000Z",
        "2022-02-12T09:00:00.000Z",
        "2023-01-06T09:00:00.000Z"
      ],
      "_id": "667abbc69322ec4883bb4dba",
      "name": "The Snow Adventurer",
      "duration": 4,
      "maxGroupSize": 10,
      "difficulty": "difficult",
      "price": 997,
      "summary": "Exciting adventure in the snow with snowboarding and skiing",
      "description": "Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua, ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!\nDolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, exercitation ullamco laboris nisi ut aliquip. Lorem ipsum dolor sit amet, consectetur adipisicing elit!",
      "imageCover": "tour-3-cover.jpg",
      "__v": 0
    }
  }
}
```

We can now notice the "createdAt" value, which is the exact date and time we sent the request at: `"2024-06-25T12:41:42.569Z"`, coming from the `Date.now()` JS function we used.

If we now query the existing documents in the database (`GET: http://127.0.0.1:3000/api/v1/tours`), we would notice that MongoDB has modified them, adding the required fields defined by the schema, and its default values where specified:

```json
{
  "status": "success",
  "results": 3,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 0,
        "images": [],
        "createdAt": "2024-06-25T12:41:42.569Z",
        "startDates": [],
        "_id": "666f04daaaa04b01460d60b1",
        "rating": 4.7,
        "name": "The Forest Hiker",
        "price": 497,
        "__v": 0
      },
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 0,
        "images": [],
        "createdAt": "2024-06-25T12:41:42.569Z",
        "startDates": [],
        "_id": "666f0987d1fa7c0269018fa1",
        "rating": 4.5,
        "name": "The Park Camper",
        "price": 500,
        "__v": 0
      },
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 13,
        "images": ["tour-3-1.jpg", "tour-3-2.jpg", "tour-3-3.jpg"],
        "createdAt": "2024-06-25T12:41:42.569Z",
        "startDates": [
          "2022-01-05T09:00:00.000Z",
          "2022-02-12T09:00:00.000Z",
          "2023-01-06T09:00:00.000Z"
        ],
        "_id": "667abbc69322ec4883bb4dba",
        "name": "The Snow Adventurer",
        "duration": 4,
        "maxGroupSize": 10,
        "difficulty": "difficult",
        "price": 997,
        "summary": "Exciting adventure in the snow with snowboarding and skiing",
        "description": "Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua, ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!\nDolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, exercitation ullamco laboris nisi ut aliquip. Lorem ipsum dolor sit amet, consectetur adipisicing elit!",
        "imageCover": "tour-3-cover.jpg",
        "__v": 0
      }
    ]
  }
}
```

# Lesson 94: Importing Development Data

We will now build a little script that will import the tours data from the JSON file into the MongoDB database. This script will be completely independent from our Express application, and we will run it independently in the Command Line just to import the data once.

We will create the script in the "data" folder, and it will be called "import-dev-data.js". Once it is created, we can start with the setup:

- The first thing to do will be to copy everything related to the connection to the database from the "server.js" file. We need to connect to the database in this script because it will be independent from the application.
- We also need access to the "File System" module, because we want to read the JSON file.
- Finally, we need access to the "tourModel.js" file, because the "Tour" model is where we want write the tours to.

With all this, we will end up with the following code:

```javascript
const fs = require('fs');
const mongoose = require('mongoose');
const dotenv = require('dotenv');
const Tour = require('../../models/tourModel');

dotenv.config({ path: './config.env' });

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
  })
  .then(() => {
    console.log('DB connection successful!');
  });
```

Once we are done with the setup, we can start by reading the JSON file. For that, we can use the `readFileSync()` method on `fs`. In order to later use the data, we should convert the JSON we get to a JS object (an array of objects in this case). We will store the result in the "tours" model:

```javascript
// Read the JSON file:
const tours = JSON.parse(
  fs.readFileSync(`${__dirname}/tours-simple.json`, 'utf-8')
);
```

Then, we can start witing the function which will import the data from the file into the database. It is goint to be an async function, which does not need any arguments.

In the "catch" block, we will simply log the error to the console, if there is any.

In the "try" block, we will await `Tour.create()`. The `create()` method can also accept an array of objects, and in that case it will create a document for each element in the array. After that, we can log a message to the console.

```javascript
// Import data into the database
const importData = async () => {
  try {
    await Tour.create(tours);
    console.log('Data successfully loaded!');
  } catch (err) {
    console.log(err);
  }
};
```

We also need to take care of the data that is already in the database. We need to delete that data before importing the new one.

In order to do that, we will create an asyncronous function, wich will not take any arguments.

Again, in the "catch" block we will simply log the error to the console.

In the "try" block, we will use the `deleteMany()` method. When we use this method without specifying any argument, it will delete all the documents in the collection (just as the homonymous function in MongoDB works).

```javascript
// Delete all existing data
const deleteData = async () => {
  try {
    await Tour.deleteMany();
    console.log('Data successfully deleted!');
  } catch (err) {
    console.log(err);
  }
};
```

Now, we need to call these two functions somewhere. For that, we could simply call the functions after defining them, like:

```javascript
// Call the functions:
deleteData();
importData();
```

But we can also use the Command Line for this. So we can run this file without calling any of these functions, but instead we are going to log to the console `process.argv`, so we can see what it is and then use it.

If we run the code now (`node dev-data/data/import-dev-data.js`), we get:

```zsh
[
  '/usr/local/bin/node',
  '/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/dev-data/data/import-dev-data.js'
]
DB connection successful!
```

From it, we can see that `process.argv` is an array of the two arguments of running the node process:

- `/usr/local/bin/node` is where the "node" command is located.
- `/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/dev-data/data/import-dev-data.js` is the complete route to the "import-dev-data.js" file.

We can now quit the Node process and run the process adding an option: `node dev-data/data/import-dev-data.js --import`, getting:

```zsh
[
  '/usr/local/bin/node',
  '/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/dev-data/data/import-dev-data.js',
  '--import'
]
DB connection successful!
```

We can now see that there is a third argument, which is `--import`. This means that we could use this data in order to create a very simple "Command Line Application", which will import tha data when we specify this option and will delete the data when we specify the `--delete` option:

```javascript
// Call the functions from the CLI
if (process.argv[2] === '--import') {
  importData();
} else if (process.argv[2] === '--delete') {
  deleteData();
}
```

If we now run `node dev-data/data/import-dev-data.js --import`, we get:

```zsh
DB connection successful!
Data successfully deleted!
```

We can check that the data is effectively deleted in the "tours" collection in the database.

We can also notice that the process is still running after finishing the deletion. We can fix it adding `process.exit()` to both the `importData()` and `deleteData()` functions (we can add it outside of the "try/catch" block, so that no matter if the execution is successful or not, it will exit the process):

```javascript
// Import data into the database
const importData = async () => {
  try {
    await Tour.create(tours);
    console.log('Data successfully loaded!');
  } catch (err) {
    console.log(err);
  }
  process.exit();
};

// Delete all existing data
const deleteData = async () => {
  try {
    await Tour.deleteMany();
    console.log('Data successfully deleted!');
  } catch (err) {
    console.log(err);
  }
  process.exit();
};

// Call the functions from the CLI
if (process.argv[2] === '--import') {
  importData();
} else if (process.argv[2] === '--delete') {
  deleteData();
}
```

> [!NOTE] `process.exit()` is kind of an aggressive way of stopping an application, but in this case it is not a problem, because it is a very small script, not a real application.

We can now run `node dev-data/data/import-dev-data.js --import`, and we get:

```zsh
DB connection successful!
Data successfully loaded!
```

And we can check that all 9 documents were successfully added to the "tours" collection in the database.

# Lesson 95: Making the API better: Filtering

This feature will allow the user filter data using a query string. It makes sense in the `GET:http://127.0.0.1:3000/api/v1/tours` route ("getAllTours"). Instead of getting all the data, we want to get only the data that match the given filter.

In order to create a query string, we add a question mark after the URL, and then some key-value pairs. If we want to specify more than one pair, they will be separated by and ampersand. For instance: `GET:http://127.0.0.1:3000/api/v1/tours?duration=5&difficulty=easy`.

> [!NOTE] If we use Postman, it will automatically detect these query strings, and add them as parameters in the "Params" tab. This is very handy for testing purposes.

Now, we need a way of accessing this data that comes with the query string in our Express application. Luckily, Express does it for us. For that, we just need to use `req.query`. `req.query` gives us an object, nicely formatted, with the data from the query string.

We can see that in the console, adding a `console.log` statement to the "getAllTours" function in the "tourController.js" file:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    const tours = await Tour.find();

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now run `GET:http://127.0.0.1:3000/api/v1/tours?duration=5&difficulty=easy` in Postman, we will get the following in the console:

```zsh
DB connection successful!
Hello from the middleware... 👋!
{ duration: '5', difficulty: 'easy' }
GET /api/v1/tours?duration=5&difficulty=easy 200 143.472 ms - 9387
```

We can see how Express parsed the query string into an easy to use object. So now we can use it in order to filter the results. In Mongoose there are two ways of writing database queries:

- Using a filter object just as we did previously in the MongoDB section.
- Using some special Mongoose methods.

With the **filter object** it would work like this (please note that the filter object is harcoded, so that we can see how it works):

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    const tours = await Tour.find({
      duration: 5,
      difficulty: 'easy',
    });

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we test this out, now we only get 2 out of the 9 documents, both of them with a duration of 5 and a difficulty equal to "easy":

```json
{
  "status": "success",
  "results": 2,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.7,
        "ratingsQuantity": 37,
        "images": ["tour-1-1.jpg", "tour-1-2.jpg", "tour-1-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-04-25T08:00:00.000Z",
          "2021-07-20T08:00:00.000Z",
          "2021-10-05T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "duration": 5,
        "maxGroupSize": 25,
        "difficulty": "easy",
        "price": 397,
        "summary": "Breathtaking hike through the Canadian Banff National Park",
        "description": "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.\nLorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
        "imageCover": "tour-1-cover.jpg",
        "__v": 0
      },
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 35,
        "images": ["tour-7-1.jpg", "tour-7-2.jpg", "tour-7-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-02-12T09:00:00.000Z",
          "2021-04-14T08:00:00.000Z",
          "2021-09-01T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b5",
        "name": "The Wine Taster",
        "duration": 5,
        "maxGroupSize": 8,
        "difficulty": "easy",
        "price": 1997,
        "summary": "Exquisite wines, scenic views, exclusive barrel tastings,  and much more",
        "description": "Consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.\nIrure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.",
        "imageCover": "tour-7-cover.jpg",
        "__v": 0
      }
    ]
  }
}
```

If we decide to use the **Mongoose methods**, we will then chain some specific methods to the `Tours.find()` method:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    // const tours = await Tour.find({
    //   duration: 5,
    //   difficulty: 'easy',
    // });

    const tours = await Tour.find()
      .where('duration')
      .equals(5)
      .where('difficulty')
      .equals('easy');

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

This is equivalent to the previous methods. There are tons of other methods we can chain. For example, instead of `equoals()` we can use `lte()`, `lt()`. We could also sort results, or limit the number of results.

If we try this out, we get the exact same result as with the query object.

For now, we are going to use the first method, because we already have an object which looks very much the same as the query objet we need, which is `req.query`.

So, in order to implement a very simple filer, we could simply use:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    const tours = await Tour.find(req.query);

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can try this out, and we will get the same results. So, our very simple filter is already working. The problem with this implementation is that is just too simple. This is because later on we will have other query parameters, like for example "sort" for the sorting functionality, or "page" for pagination. and we need to make sure that we are not querying for these in our database.

For instance, if we make the request `GET: http://127.0.0.1:3000/api/v1/tours?difficulty=easy&page=2`, we will not get any result.

In order to avoid problems, we will need to exclude these keywords from our query object. For that, we can do the following:

- First, we will create a copy of the `req.query` object. The best way of doing this is to first use destructuring (using `...`), and then create a new object out of that.
- Then, we can create an array with all the fields we want to exclude ("page", "sort", "limit", "fields").
- Then we have to remove all of these fields from our query object. In order to do that we will loop over these fields (using `forEach`, because we do not want to create a new array), and delete the element with the corresponding name.

We can log "queryObj" to the console, to check if this works:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    console.log(req.query, queryObj);

    const tours = await Tour.find(req.query);

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now make the request `GET: http://127.0.0.1:3000/api/v1/tours?duration=5&difficulty=easy&page=2`, we will get the following logged to the console:

```zsh
Hello from the middleware... 👋!
{ duration: '5', difficulty: 'easy', page: '2' } { duration: '5', difficulty: 'easy' }
GET /api/v1/tours?duration=5&difficulty=easy&page=2 200 54.870 ms - 52
```

We can check that "page" was successfully removed from "queryObj". So we can now use `queryObj` instead of `req.query` as our filter object:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    const tours = await Tour.find(queryObj);

    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now make the same request, we will get the two results we were expecting, ignoring the excluded fields.

But there is something more we need to do in order to be able to use the "sort", "limit", "page" or "fields" features in the future. The `find()` method in Mongoose will return an object which is a query, and this is why we can chain other methods to it, such as `where()`, `sort()`, `lt()`, `lte()`, ... As soon as we await the result of the query, the query will execute and come back with the documents that match it. So if we do it like we have done, there is no way we can later chain other methods for sorting, pagination or all the other features. Instead, what we will have to do is to save `Tours.find(queryObj)` into a query and in the end, as soon as we have chained all the necessary methods (and only then), we can await that query:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    // Build the query
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    const query = Tour.find(queryObj);

    // Execute the query
    const tours = await query;

    // Send the response
    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

# Lesson 96: Making the API Better: Advanced Filtering

In this lesson we will improve the filtering feature, allowing some more complex filter queries. By now a user can only filter by setting one key equal to a value. But now we also want to implement the "greater than", "greater than or equal to", "less than" and "less than or equal to" operators.

Before starting to code, we can start by writing how the filter object would look like in MongoDB, if we wanted to filter for the tours which a re "easy" and have a duration greater than or equal to 5:

```mongodb
{ difficulty: 'easy', duration: { $gte: 5 } }
```

Now, we can move to Postman, to see a standard way of writing a query string including these operators: before the "equal" sign we open brackets, and in there we write the operator. For instance: `GET http://127.0.0.1:3000/api/v1/tours?duration[gte]=5&difficulty=easy`. Basically like this we have added a third part to the key-value pair, so we have the key, the value, and now also the operator.

In order to see the query that Experess gives us, we can log `req.query` to the console. If we do that, and make the request in Postman, we will geet the following in the console:

```zsh
Hello from the middleware... 👋!
{ duration: { gte: '5' }, difficulty: 'easy' }
GET /api/v1/tours?duration[gte]=5&difficulty=easy 404 16.894 ms - 376
```

The query objet looks almost identical to the filter object that we wrote manually:

```javascript
// { difficulty: 'easy', duration: { $gte: 5 } }
// { difficulty: 'easy', duration: { gte: '5' } }
```

The only difference is that in the filter object we have the operator sign (`$`). So the solution is to replace all the operators in the query object for their corresponding MongoDB operators, by adding the dollar sign. In order to do that, we can do the following:

1. Convert the "queryObj" object into a string, using `JSON.stringify(queryObj)`, and saving it to the "queryStr" variable.
2. Use the `replace()` method on the string in order to replace the `gte`, `gt`, `lte` and `lt` operators. For that, we will use a regular expression: `/\b(gte|gt|lte|lt)\b/g`. the `replace()` method accepts a callback, which has as its first argument the matched string, and what we return is the new string which will replace the matched one (`` (match) => `$${match}` ``). We will store this replaced value in the former "queryStr" variable.

> [!NOTE] In the regular expression, we use `\b \b` to specify that we are looking for the exact match, and `g` to specify that the action could be repeated many times (one for each occurrence).

We can log the new "queryStr" to the console, to see the result.

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    // BUILD THE QUERY
    // 1. Filtering
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 2. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);
    console.log(JSON.parse(queryStr));

    const query = Tour.find(queryObj);

    // EXECUTE THE QUERY
    const tours = await query;

    // SEND THE RESPONSE
    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now make the request (`GET http://127.0.0.1:3000/api/v1/tours?duration[gte]=5&difficulty=easy`), we get the following in the console:

```zsh
Hello from the middleware... 👋!
{ duration: { gte: '5' }, difficulty: 'easy' }
{ duration: { '$gte': '5' }, difficulty: 'easy' }
GET /api/v1/tours?duration[gte]=5&difficulty=easy 404 17.777 ms - 376
```

So finaly, what is left to do is to use "queryStr" instead of "queryObj" as the query object in the `find()` method. Not really `queryObj, but `JSON.stringify(queryObj)`:

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    // BUILD THE QUERY
    // 1. Filtering
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 2. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);
    console.log(JSON.parse(queryStr));

    const query = Tour.find(JSON.parse(queryStr));

    // const query = Tour.find()
    //   .where('duration')
    //   .equals(5)
    //   .where('difficulty')
    //   .equals('easy');

    // EXECUTE THE QUERY
    const tours = await query;

    // SEND THE RESPONSE
    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now make the request (`GET http://127.0.0.1:3000/api/v1/tours?duration[gte]=5&difficulty=easy`) in Postman, we will get 3 tours that match the search criteria:

```json
{
  "status": "success",
  "results": 3,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.7,
        "ratingsQuantity": 37,
        "images": ["tour-1-1.jpg", "tour-1-2.jpg", "tour-1-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-04-25T08:00:00.000Z",
          "2021-07-20T08:00:00.000Z",
          "2021-10-05T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "duration": 5,
        "maxGroupSize": 25,
        "difficulty": "easy",
        "price": 397,
        "summary": "Breathtaking hike through the Canadian Banff National Park",
        "description": "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.\nLorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
        "imageCover": "tour-1-cover.jpg",
        "__v": 0
      },
      {
        "ratingsAverage": 4.6,
        "ratingsQuantity": 54,
        "images": ["tour-4-1.jpg", "tour-4-2.jpg", "tour-4-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-03-11T09:00:00.000Z",
          "2021-05-02T08:00:00.000Z",
          "2021-06-09T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b2",
        "name": "The City Wanderer",
        "duration": 9,
        "maxGroupSize": 20,
        "difficulty": "easy",
        "price": 1197,
        "summary": "Living the life of Wanderlust in the US' most beatiful cities",
        "description": "Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat lorem ipsum dolor sit amet.\nConsectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat!",
        "imageCover": "tour-4-cover.jpg",
        "__v": 0
      },
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 35,
        "images": ["tour-7-1.jpg", "tour-7-2.jpg", "tour-7-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-02-12T09:00:00.000Z",
          "2021-04-14T08:00:00.000Z",
          "2021-09-01T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b5",
        "name": "The Wine Taster",
        "duration": 5,
        "maxGroupSize": 8,
        "difficulty": "easy",
        "price": 1997,
        "summary": "Exquisite wines, scenic views, exclusive barrel tastings,  and much more",
        "description": "Consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.\nIrure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.",
        "imageCover": "tour-7-cover.jpg",
        "__v": 0
      }
    ]
  }
}
```

> [!NOTE] Of course, if there is not any operators in the query, everything will work fine. It will simply not find any of the operators in the `replace()` method, and `JSON.parse(queryStr)` will be exactly equal to `queryObj`.

We can finally add another search criterion, for instance that the price is less than 1500. The request would be: `GET http://127.0.0.1:3000/api/v1/tours?duration[gte]=5&difficulty=easy&price[lt]=1500`, and the result of makin it is:

```json
{
  "status": "success",
  "results": 2,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.7,
        "ratingsQuantity": 37,
        "images": ["tour-1-1.jpg", "tour-1-2.jpg", "tour-1-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-04-25T08:00:00.000Z",
          "2021-07-20T08:00:00.000Z",
          "2021-10-05T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "duration": 5,
        "maxGroupSize": 25,
        "difficulty": "easy",
        "price": 397,
        "summary": "Breathtaking hike through the Canadian Banff National Park",
        "description": "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.\nLorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
        "imageCover": "tour-1-cover.jpg",
        "__v": 0
      },
      {
        "ratingsAverage": 4.6,
        "ratingsQuantity": 54,
        "images": ["tour-4-1.jpg", "tour-4-2.jpg", "tour-4-3.jpg"],
        "createdAt": "2024-07-06T22:13:25.720Z",
        "startDates": [
          "2021-03-11T09:00:00.000Z",
          "2021-05-02T08:00:00.000Z",
          "2021-06-09T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b2",
        "name": "The City Wanderer",
        "duration": 9,
        "maxGroupSize": 20,
        "difficulty": "easy",
        "price": 1197,
        "summary": "Living the life of Wanderlust in the US' most beatiful cities",
        "description": "Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat lorem ipsum dolor sit amet.\nConsectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat!",
        "imageCover": "tour-4-cover.jpg",
        "__v": 0
      }
    ]
  }
}
```

> [!NOTE] In the real world we would have to write dome documentation, in order to allow the user to know what kind of operation they can do on our API.

# Lesson 97: Making the API Better: Sorting

Results sorting will enable our users to sort the results based on a certain field, for example the "price", starting from the lowest one and moving up to the highest.

For that, we should use the following query string in the request: `GET http://127.0.0.1:3000/api/v1/tours?sort=price`. Of course, if we make this request now, nothing will happen, because we explicitly excluded the keyword "sort" in our code.

In order to use it, we can start adding an `if` statement, so that if `req.query` includes "sort", then we will want to sort the results based on its value.

One quick thing we need to do as well is to change "query" from a constant to a normal variable, because now we want to chain soemthing to it inside the "if" block. We want the new "query" to be `query.sort()`, and we want to sort it by `req.query.sort`.

```javascript
exports.getAllTours = async (req, res) => {
  try {
    console.log(req.query);

    // BUILD THE QUERY
    // 1A. Filtering
    const queryObj = { ...req.query };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 2A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);
    console.log(JSON.parse(queryStr));

    let query = Tour.find(JSON.parse(queryStr));

    // 3. Sorting
    if (req.query.sort) {
      query = query.sort(req.query.sort);
    }

    // EXECUTE THE QUERY
    const tours = await query;

    // SEND THE RESPONSE
    res.status(200).json({
      status: 'success',
      results: tours.length,
      data: {
        tours,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can test this out, making the request `GET http://127.0.0.1:3000/api/v1/tours?sort=price` in Postman. We get the 9 tours, sorted from the lowest price and continuing up to the one with the highest ("ascending" order). But we can also sort them in "descending" order. For that, we just need to change the request query to `GET http://127.0.0.1:3000/api/v1/tours?sort=-price`, and Mongoose will automatically sort the results in the other order.

We can take this to the next level, because there are several cases with the same price. We want to rank them based on a second criterion. In Mongoose, that would be very easy, we will just need to add a second field to the string in the `sort()` method:

```javascript
query = query.sort('price ratingsAverage');
```

In the request query we cannot use a blank space, but we can use a comma instead: `GET http://127.0.0.1:3000/api/v1/tours?sort=-price,ratingsAverage`. Ths way, we could even add more fields to sort by.

Now, all we have to do is replacing the comma by a blank space in our code. For that, we can create a new variable ("sortBy"), which will be `req.query.sort`, splitted by the comma. This will return an array of all the strings which we can then join using the blank space to get the final string.

Then, we can use "sortBy" as the argument for the `sort()` method:

```javascript
// 3. Sorting
if (req.query.sort) {
  const sortBy = req.query.sort.split(',').join(' ');
  console.log(sortBy);
  query = query.sort(sortBy);
}
```

Of course, we can also use the "-" in the subsequent sorting criteria, in order to change the sorting.

To finish, we can add a **default sorting criterion**. We can do that by simply adding an `else` block, so that in case the user does not specify any sort field in the URL query string, we are still going to add a sort to the query, which will be the 'createdAt' field, in a descending order, so that the newest ones appear first:

```javascript
// 3. Sorting
if (req.query.sort) {
  const sortBy = req.query.sort.split(',').join(' ');
  query = query.sort(sortBy);
} else {
  query = query.sort('-createdAt');
}
```

# Lesson 98: Making the API Better: Limitting Fields

Fields limitting will allor clients to chos which fields they want to get back in the response. This is important since for clients is ideal to always receive as little data as possible in order to reduce the bandwith that is consumed in each request. That is specially true when we have really data-heavy datasets.

First, let's see how the request URL query should be in Postman. We will add a field called "fields" after the question mark, then an "equal" sign, followed by the fields we want to receive. For instance: `GET http://127.0.0.1:3000/api/v1/tours?fields=name,duration,difficulty,price`.

The implementation will be very similar to what we did with sorting: if `req.query` contains the field "fields", we will create a new variable named "fields", which will be the result of splitting the value of `req.query.fields` by the commas, and then joining the resulting array by a space, because the Mongoose `select()` will need a string with the fields separated by blank spaces. Then, we can apply the `select()` method to the former "query" value:

```javascript
// 3. Field limitting
if (req.query.fields) {
  const fields = req.query.fields.split(',').join(' ');
  query = query.select(fields);
}
```

If we make the request in Postman (`GET http://127.0.0.1:3000/api/v1/tours?fields=name,duration,difficulty,price`) we will get the following results:

```json
{
  "status": "success",
  "results": 9,
  "data": {
    "tours": [
      {
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "duration": 5,
        "difficulty": "easy",
        "price": 397
      },
      {
        "_id": "6689c1852cc16a109ca315b0",
        "name": "The Sea Explorer",
        "duration": 7,
        "difficulty": "medium",
        "price": 497
      },
      {
        "_id": "6689c1852cc16a109ca315b1",
        "name": "The Snow Adventurer",
        "duration": 4,
        "difficulty": "difficult",
        "price": 997
      },
      {
        "_id": "6689c1852cc16a109ca315b2",
        "name": "The City Wanderer",
        "duration": 9,
        "difficulty": "easy",
        "price": 1197
      },
      {
        "_id": "6689c1852cc16a109ca315b3",
        "name": "The Park Camper",
        "duration": 10,
        "difficulty": "medium",
        "price": 1497
      },
      {
        "_id": "6689c1852cc16a109ca315b4",
        "name": "The Sports Lover",
        "duration": 14,
        "difficulty": "difficult",
        "price": 2997
      },
      {
        "_id": "6689c1852cc16a109ca315b5",
        "name": "The Wine Taster",
        "duration": 5,
        "difficulty": "easy",
        "price": 1997
      },
      {
        "_id": "6689c1852cc16a109ca315b6",
        "name": "The Star Gazer",
        "duration": 9,
        "difficulty": "medium",
        "price": 2997
      },
      {
        "_id": "6689c1852cc16a109ca315b7",
        "name": "The Northern Lights",
        "duration": 3,
        "difficulty": "easy",
        "price": 1497
      }
    ]
  }
}
```

> [!NOTE] The "\_id" is always included by default, even if is not included in the fields set specified in the URL query string.

> [!NOTE] This operation of selecting certain fields is called "**projecting**".

Just like before, we can also add a default set of fields, in case the user does not specify any. In particular, we want to remove the field "\_\_v" which is set to "0". This field was created by Mongoose because it uses it internally. In order to remove it from the data we send to the client, we can prefix it with a "minus":

```javascript
// 3. Field limitting
if (req.query.fields) {
  const fields = req.query.fields.split(',').join(' ');
  query = query.select(fields);
} else {
  query = query.select('-__v');
}
```

Of course we can use the "minus" prefix in the URL query string, to specify that we want all the fields except some of them: `GET http://127.0.0.1:3000/api/v1/tours?fields=-name,-duration,-difficulty,-price` will return all the fields excopt "name", "duration", "difficulty" and "price".

We can also exclude fields **right from the schema**. This is useful for instance when we have sensitive data that shouls only be used internally (such as passwords). For example, we may not want the user to see when the tour was created. For that, we can go to our schema, in the "tourModel.js" file, and add the "select" property to "false" for the "createdAt" field:

```javascript
  createdAt: {
    type: Date,
    default: Date.now(),
    select: false,
  }
```

Now, if we make the request again, we will see that the "createdAt" field is no longer there.

# Lesson 99: Making the API Better: Pagination

Another extremely important feature of a good API is to provide **pagination**. That is to allow the user to only select a certain page of results in case we have a lot.

Let's imagine we have 1000 documents on a certain collection, and we say that on each page we hace 100 documents. This means that we will have 10 pages. Based on that, we can implement pagination using our query string like this: we will use the "page" and "limit" fields, where "page" will mean the number of the page we are requesting, and "limit" will mean the number of records we want per page. The query string will look like: `GET http://127.0.0.1:3000/api/v1/tours?page=2&limit=10`.

Now, we need a way of implementing this using Mongoose. For that we have to use the `skip()` and `limit()` methods on "query":

- `limit()` does the exact same thing as the "limit" that we defined in the URL query string (the amount of results that we want in the query).
- `skip()` defines the amount of results that should be skipped before actually querying data.

Let's say that the user wants page 2 with 10 results per page. That means that results 1 to 10 will be on page 1, and results 11 to 20 will be on page 2. We would model this as:

```javascript
// 4. Pagination

// page=2&limit=10:
query = query.skip(10).limit(10);
```

We will need some way of calculating this "skip" value. The first thing to do is to define the "page" and "limit" values from the query, and also define some default values for them (we still will want pagination even if the user do not specify any page or limit). For instance, we can set 1 as the default value for the page, and 100 for the limit.

In order to do this, we could use if/else blocks, ternary operators, or this other way (which is more elegant):

```javascript
// 4. Pagination
const page = req.query.page * 1 || 1;
const limit = req.query.limit * 1 || 100;
```

> [!NOTE] Multiplying by 1 is an easy way of converting strings into numbers.

Now, we have to calculate the "skip" value out of these two values:

```javascript
// 4. Pagination
const page = req.query.page * 1 || 1;
const limit = req.query.limit * 1 || 100;
const skip = (page - 1) * limit;
```

And now we can use "skip" and "limit" values into our "query" formula:

```javascript
// 4. Pagination
const page = req.query.page * 1 || 1;
const limit = req.query.limit * 1 || 100;
const skip = (page - 1) * limit;

query = query.skip(skip).limit(limit);
```

> [!NOTE] We do not ask directly for the "skip" value in the query string because it is kind of abstract for the user. Page numbers are easier to understand deal with.

In order to test this, we can make the request: `GET http://127.0.0.1:3000/api/v1/tours?page=1&limit=3`, and we get the following results:

```json
{
  "status": "success",
  "results": 3,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.7,
        "ratingsQuantity": 37,
        "images": ["tour-1-1.jpg", "tour-1-2.jpg", "tour-1-3.jpg"],
        "startDates": [
          "2021-04-25T08:00:00.000Z",
          "2021-07-20T08:00:00.000Z",
          "2021-10-05T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "duration": 5,
        "maxGroupSize": 25,
        "difficulty": "easy",
        "price": 397,
        "summary": "Breathtaking hike through the Canadian Banff National Park",
        "description": "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.\nLorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
        "imageCover": "tour-1-cover.jpg"
      },
      {
        "ratingsAverage": 4.8,
        "ratingsQuantity": 23,
        "images": ["tour-2-1.jpg", "tour-2-2.jpg", "tour-2-3.jpg"],
        "startDates": [
          "2021-06-19T08:00:00.000Z",
          "2021-07-20T08:00:00.000Z",
          "2021-08-18T08:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b0",
        "name": "The Sea Explorer",
        "duration": 7,
        "maxGroupSize": 15,
        "difficulty": "medium",
        "price": 497,
        "summary": "Exploring the jaw-dropping US east coast by foot and by boat",
        "description": "Consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.\nIrure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.",
        "imageCover": "tour-2-cover.jpg"
      },
      {
        "ratingsAverage": 4.5,
        "ratingsQuantity": 13,
        "images": ["tour-3-1.jpg", "tour-3-2.jpg", "tour-3-3.jpg"],
        "startDates": [
          "2022-01-05T09:00:00.000Z",
          "2022-02-12T09:00:00.000Z",
          "2023-01-06T09:00:00.000Z"
        ],
        "_id": "6689c1852cc16a109ca315b1",
        "name": "The Snow Adventurer",
        "duration": 4,
        "maxGroupSize": 10,
        "difficulty": "difficult",
        "price": 997,
        "summary": "Exciting adventure in the snow with snowboarding and skiing",
        "description": "Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua, ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!\nDolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur, exercitation ullamco laboris nisi ut aliquip. Lorem ipsum dolor sit amet, consectetur adipisicing elit!",
        "imageCover": "tour-3-cover.jpg"
      }
    ]
  }
}
```

We can try with different pages, getting different tours each time. And if we tried to go to a page that does not exist, for instance page 4: `GET http://127.0.0.1:3000/api/v1/tours?page=4&limit=3`, we will get no results:

```json
{
  "status": "success",
  "results": 0,
  "data": {
    "tours": []
  }
}
```

But this is not ideal. We should get a meaningful exception message from the application. For this, we can add a new condition on the `getAllTours()` function in "tourController.js". We only have to check this when we have "page" in the request. If we have "page", then we need to get the number of tours. For that, we use a new method on "Tour": `countDocuments()`. this method returns a promise we can await, and its resolved value will be the number of documents in the collection. Once we have the number of documents, we can compute if the requested page exists or not: for that, we can compare the number of tours with "skip": if "skip" is greater or equal than the number of tours, it means that we are requesting a page that does not exist. then, we will throw a new error, containing the exception message we want to be displayed to the user.

We are throwing an error because whenever we throw an error in the "try" block of the async function (where we are), the funcion will automatically move to the "catch" block, and will send back the "404" fail message.

```javascript
// 4. Pagination
const page = req.query.page * 1 || 1;
const limit = req.query.limit * 1 || 100;
const skip = (page - 1) * limit;

query = query.skip(skip).limit(limit);

if (req.query.page) {
  const numTours = await Tour.countDocuments();
  if (skip >= numTours) throw new Error('This page does not exist!');
}
```

If we now make again the request `GET http://127.0.0.1:3000/api/v1/tours?page=4&limit=3`, we will get status "404 Not found", with the following body:

```json
{
  "status": "fail",
  "message": {}
}
```

After all these methods we have added, our query could look something like: `query.sort().select().skip().limit()`. What allow us to do that is that each of these methods will always return a new query that can then chain on the next method, and so on until we finally await the query so it can finally give us the documents.

# Lesson 100: Making the API Better: Aliasing

Another interesting feature we can add to our API is to provide an alias route to a request that might be very popular and may be requested all the time.

Specifically, we might want to provide a route for the five best cheap tours. If we used the "standard" routes with all the features we have seen so far, the URL query string would look like: `GET http://127.0.0.1:3000/api/v1/tours?limit=5&sort=-ratingsAverage,price`.

For this, we are going to start at the "tourRoutes.js" file, where we will create the new "top-5-cheap" route. for this route we will only want the "GET" request.

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');

// Routes:
const router = express.Router();

router.route('/top-5-cheap').get();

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

For the callback function, essentially we want to get all the tours, like in `tourController.getAllTours`. But before we can call this route handler, we want to pre-fill some of the fields in the query string. For this, the solution is to create a middleware which will run before the callback function does. This middleware function is going to manipulate the query object that is coming in.

> [!NOTE] It is common to use middleware functions to strategically change the string object as we need.

We will create the middleware function `aliasTopTours()` in the "tourController.js" file, and we want it to be executed before the `getAllTours()` handler function:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');

// Routes:
const router = express.Router();

router.route('/top-5-cheap').get(tourController.aliasTopTours tourController.getAllTours);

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

We can now go to the "tourControlle.js" file and start working on our middleware function:

```javascript
const Tour = require('../models/tourModel');

// Middleware functions
exports.aliasTopTours = (req, res, next) => {};

// Handler functions:
...
```

The idea is to manipulate the query object so that when it reaches the `getAllTours()` handler function it is completely different:

- First, we will set "5" as the "limit".
- Then, we have to define the "sort", by "ratingsAverage" (desc) and "price.
- Last, we can also specify some fields, so that the user does not get the entire document.
- After all this, we should add the `next()` statement, so that the code jumps to the next function.

> [!NOTE] All the values sould be strings.

```javascript
// Middleware functions
exports.aliasTopTours = (req, res, next) => {
  req.query.limit = '5';
  req.query.sort = '-ratingsAverage,price';
  req.query.fields = 'name,price,ratingsAverage,summary,difficulty';
  next();
};
```

So, as we make the request `GET http://127.0.0.1:3000/api/v1/tours/top-5-cheap`, the first middleware which will be run is `aliasTopTours()`, which will set these properties to the query object with the specified values, before we reach the `getAllTours()` handler. Then, the query object will be pre-filled, even if the user did not enter any of the values in the query string.

In order to test this, we have to make the request `GET http://127.0.0.1:3000/api/v1/tours/top-5-cheap` in Postman, getting a "200 OK" response, with the following in the body:

```json

    "status": "success",
    "results": 5,
    "data": {
        "tours": [
            {
                "ratingsAverage": 4.9,
                "_id": "6689c1852cc16a109ca315b7",
                "name": "The Northern Lights",
                "difficulty": "easy",
                "price": 1497,
                "summary": "Enjoy the Northern Lights in one of the best places in the world"
            },
            {
                "ratingsAverage": 4.9,
                "_id": "6689c1852cc16a109ca315b3",
                "name": "The Park Camper",
                "difficulty": "medium",
                "price": 1497,
                "summary": "Breathing in Nature in America's most spectacular National Parks"
            },
            {
                "ratingsAverage": 4.8,
                "_id": "6689c1852cc16a109ca315b0",
                "name": "The Sea Explorer",
                "difficulty": "medium",
                "price": 497,
                "summary": "Exploring the jaw-dropping US east coast by foot and by boat"
            },
            {
                "ratingsAverage": 4.7,
                "_id": "6689c1852cc16a109ca315af",
                "name": "The Forest Hiker",
                "difficulty": "easy",
                "price": 397,
                "summary": "Breathtaking hike through the Canadian Banff National Park"
            },
            {
                "ratingsAverage": 4.7,
                "_id": "6689c1852cc16a109ca315b6",
                "name": "The Star Gazer",
                "difficulty": "medium",
                "price": 2997,
                "summary": "The most remote and stunningly beautiful places for seeing the night sky"
            }
        ]
    }
}
```

# Lesson 101: Refactoring API Features

Now we can refactor the code in order to make the code more clean, modular and re-usable in the future.

Right now, we have all the code for the API features inside the `getAllTours()` handler function. This looks a little bit messy and hard to understand. Besides, we might want to use these same features for other resources, such as the users or the reviews.

What we are going to do is to create a class ("APIFeatures") in which we will add one method for each of these API features. First, we will implement this in the "tourController.js" file, although we will later move it to its own file in order to create a re-usable module we can then export and import it in another controllers.

The first thing to do is to create the constructor function, which is a function that gets automatically called as soon as we create a new object out of this class. We are going to pass in only two variables to the class: the Mongoose query and the query we get from Express (the one coming from the route). We are passing in the query because we do not want to query inside the class, because that would then bound the class to the "Tour" resource.

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }
}
```

Now, we are going to create a method with each of the functionalities, starting with filtering. For that, we can cut the code from the `getAllTours()` function, paste into the method, and adapt it to being inside a class:

- First, we want to use the spread operator on `this.queryString`, instead of `query
- Second, we do not want to query the "Tour" directly inside this method, but simply add the `find()` method to the query we already have:

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {
    // 1A. Filtering
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 1A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));
  }
}
```

In order to use this, we can create a new variable called "features", in which we create a new "APIFeatires" object. "features" will have access to all the methods in the class definition. We have to pass in the "query" and "queryString":

- "query": in order to get a query, we just do `Tour.find()`.
- "queryString": the query string is `req.query`.

We can do this just before executing the query. In this query, we have access to `filter()`, so we can just add it after the new object creation. Next up, we have to execute `features.query` instead of just `query`. `features.query` will be the result of all the processing in the "features" object.

```javascript
// EXECUTE THE QUERY
const features = new APIFeatures(Tour.find(), req.query).filter();
const tours = await features.query;
```

Now we can implement the rest of the methods: sorting, limitting and pagination. We will start by "sorting", again copying the code from the `getAllTours()` function and adapting it:

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {
    // 1A. Filtering
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 1A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));
  }

  sort() {
    if (this.queryString.sort) {
      const sortBy = this.queryString.sort.split(',').join(' ');
      this.query = this.query.sort(sortBy);
    } else {
      this.query = this.query.sort('-createdAt');
    }
  }
}
```

The goal here is to chain all these methods one after another, in the "features" variable:

```javascript
// EXECUTE THE QUERY
const features = new APIFeatures(Tour.find(), req.query).filter().sort();
const tours = await features.query;
```

But this is not going to work as it is, because `new APIFeatures(Tour.find(), req.query)` returns the object, so we can chain `find()` to it. But the `filter()` method itself does not return anything, so we cannot chain `sort()` to it. The simplest solution to that is to return `this` at the end of each method:

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {
    // 1A. Filtering
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 1A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));

    return this;
  }

  sort() {
    if (this.queryString.sort) {
      const sortBy = this.queryString.sort.split(',').join(' ');
      this.query = this.query.sort(sortBy);
    } else {
      this.query = this.query.sort('-createdAt');
    }

    return this;
  }
}
```

> [!NOTE] `this` is simply the entire object, which will have access to all the methods, so we can then call them.

Next up we can add the limitting and pagination. At this point, we should reflect on the part of the pagination code in charge of throwing an error when we request a page that does not exist. In fact, that should not even be an error: the fact that there are zero results should be enough for the user to realise that the requested page does not exist. So we can just eliminate that part of the code.

The class and its methods will keep:

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {
    // 1A. Filtering
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 1A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));

    return this;
  }

  sort() {
    if (this.queryString.sort) {
      const sortBy = this.queryString.sort.split(',').join(' ');
      this.query = this.query.sort(sortBy);
    } else {
      this.query = this.query.sort('-createdAt');
    }

    return this;
  }

  limitFields() {
    if (this.queryString.fields) {
      const fields = this.queryString.fields.split(',').join(' ');
      this.query = this.query.select(fields);
    } else {
      this.query = this.query.select('-__v');
    }

    return this;
  }

  paginate() {
    const page = this.queryString.page * 1 || 1;
    const limit = this.queryString.limit * 1 || 100;
    const skip = (page - 1) * limit;

    this.query = this.query.skip(skip).limit(limit);

    return this;
  }
}
```

And the `getAllTours()` handler funcion will be like:

```javascript
exports.getAllTours = async (req, res) => {
  try {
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
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Recapping, we are creating a new object of the "APIFeatures" class, in there we are passing a query object and the query string that is comming from Express. Then, in each of the four methods that we call one after another we basically manipulate the query until the end when we then await the reult of the final query so that it can come back with all the documents that were selected. That query now lives at `features.query`.

We can now go to Postman and try this out. We can try with the `/top-5-cheap` route, because it runs all of this behind the scenes, and we see that it still works, getting the same 5 tours as before:

```json
{
  "status": "success",
  "results": 5,
  "data": {
    "tours": [
      {
        "ratingsAverage": 4.9,
        "_id": "6689c1852cc16a109ca315b7",
        "name": "The Northern Lights",
        "difficulty": "easy",
        "price": 1497,
        "summary": "Enjoy the Northern Lights in one of the best places in the world"
      },
      {
        "ratingsAverage": 4.9,
        "_id": "6689c1852cc16a109ca315b3",
        "name": "The Park Camper",
        "difficulty": "medium",
        "price": 1497,
        "summary": "Breathing in Nature in America's most spectacular National Parks"
      },
      {
        "ratingsAverage": 4.8,
        "_id": "6689c1852cc16a109ca315b0",
        "name": "The Sea Explorer",
        "difficulty": "medium",
        "price": 497,
        "summary": "Exploring the jaw-dropping US east coast by foot and by boat"
      },
      {
        "ratingsAverage": 4.7,
        "_id": "6689c1852cc16a109ca315af",
        "name": "The Forest Hiker",
        "difficulty": "easy",
        "price": 397,
        "summary": "Breathtaking hike through the Canadian Banff National Park"
      },
      {
        "ratingsAverage": 4.7,
        "_id": "6689c1852cc16a109ca315b6",
        "name": "The Star Gazer",
        "difficulty": "medium",
        "price": 2997,
        "summary": "The most remote and stunningly beautiful places for seeing the night sky"
      }
    ]
  }
}
```

The next step is to put the "APIFeatures" class into a new file (module). For that, we will create a folder called "utils" in the project folder. In there, we can then create the "apiFeatures.js" file.

We can cut and copy out class to this file and add a `module.exports` at the end:

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {
    // 1A. Filtering
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    // 1A. Advanced filtering
    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));

    return this;
  }

  sort() {
    if (this.queryString.sort) {
      const sortBy = this.queryString.sort.split(',').join(' ');
      this.query = this.query.sort(sortBy);
    } else {
      this.query = this.query.sort('-createdAt');
    }

    return this;
  }

  limitFields() {
    if (this.queryString.fields) {
      const fields = this.queryString.fields.split(',').join(' ');
      this.query = this.query.select(fields);
    } else {
      this.query = this.query.select('-__v');
    }

    return this;
  }

  paginate() {
    const page = this.queryString.page * 1 || 1;
    const limit = this.queryString.limit * 1 || 100;
    const skip = (page - 1) * limit;

    this.query = this.query.skip(skip).limit(limit);

    return this;
  }
}

module.exports = APIFeatures;
```

Now, we can require "APIFeatures" in the "tourController.js" file:

```javascript
const Tour = require('../models/tourModel');
const APIFeatures = require('../utils/apiFeatures');

...
```

If we create another resource, for example for the users, now it will be quite easy to add the API features to it: we will just need to require the "apiFeatures.js" file, create a new object out of the class and chain all the required methods (maybe we will want only a couple of them).

# Lesson 102: Aggregation Pipeline: Matching and Grouping

The **aggregation pipeline** is an extremely powerful and useful MongoDB framework for **data aggregation**. The idea is that we define a pipeline that all the documents from a certain collection go through, where they are processed step by step in order to transform them into aggregated results. For example, we can use the aggregation pipeline in order to calculate averages, minimum or maximum values, distances, etc.

In order to start using the aggregation pipeline, we are going to create a new handler function in the "tourController.js" file. Later on, we will create a new route and use this handler function for that.

The new handler function will calculate a couple of statistics about the tours, and will be called `getTourStats()`. It will be an async function.

For the "catch" block, we will simply copy the same as in the rest of the handler functions.

In the "try" block, first we will create a variable called "stats".

The aggregation pipeline is a MongoDB feature, but Mongoose gives acccess to it so that we can use it in the Mongoose driver. So we first have to use our "Tour" model in order to use the "tours" collection and on it, we use the `aggregate()` method. Then, the agregation pipleine is a bit like a regular query. The difference is that in aggregations we can manipulate data in a couple of different steps. In order to define these steps, we have to pass in an array of "stages". Each of the stages is an object (so we have an array of objects).

The documents will pass through these stages, one by one, step by step, in the sequence we define here. There are a ton of stages we can choose from, like "match", "group", "lookup", ... We can see all of them in the MongoDB documentation.

In order to learn how to define these stages, we will start using "match": "match" is basically to select or to filter certain documents. It is like the `filter()` object in MongoDB. We can define the first object object with `$match`, to which we can add a query. For example, we can say that for starters, we only want to select tours that have a ratings average greater or equal than 4.5:

```javascript
exports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
    ]);
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Usually, this "match" stage is a preliminary stage to prepare for the next ones which come ahead. Next, we can add a "group" stage, to which we have to attach another object. `$group` allows us to group documents together using accumulators. An accumulator could be for instance to calculate an average.

We can use `$group` in order to calculate the average rating of all the tours. For that, the first thing we have to always specify is the `_id`, where we can define what we want to group by. For now, we can set this to "null", because we want to have everything in one group, so we can calculate the statistics for all the tours together, not separated by group. Now we can calculate the average rating. In order to do that we have to define a new field ("avgRating"), and define the formula, in this case using `$avg`, which is yet another MongoDB operator, and then the name of the field (prefixed by the "$" sign and in quotes):

```javascript
exports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
      {
        $group: {
          _id: null,
          avgRating: { $avg: '$ratingsAverage' },
        },
      },
    ]);
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

We can also add the average price, and also the minimum and maximum prices (using the `$min` and `$max` MongoDB operators):

```javascript
exports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
      {
        $group: {
          _id: null,
          avgRating: { $avg: '$ratingsAverage' },
          avgPrice: { $avg: '$price' },
          minPrice: { $min: '$price' },
          maxPrice: { $max: '$price' },
        },
      },
    ]);
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Now we have to send back the response:

```javascript
eexports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
      {
        $group: {
          _id: null,
          avgRating: { $avg: '$ratingsAverage' },
          avgPrice: { $avg: '$price' },
          minPrice: { $min: '$price' },
          maxPrice: { $max: '$price' },
        },
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

The last thing to do is to create a new route in the "tourRoutes.js" file:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');

// Routes:
const router = express.Router();

router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);

router.route('/tour-stats').get(tourController.getTourStats);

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

If we now make the request `GET http://127.0.0.1:3000/api/v1/tours/tour-stats`, we get "200 OK", with the following data:

```json
{
  "status": "success",
  "data": {
    "stats": [
      {
        "_id": null,
        "avgRating": 4.699999999999999,
        "avgPrice": 1563.6666666666667,
        "minPrice": 397,
        "maxPrice": 2997
      }
    ]
  }
}
```

Now, we can add extra stuff to the statistics, such as the total number of ratings ("numRatings") and the total number of tours ("numTours"). For the number of ratings, we can use the `$sum` operator on "ratings". The number of tours is a little bit trickier: we will still use the `$sum` operator, but what do we sum together? One strategy is to just add 1 for each tour. That way, for each of the documents that go through this pipeline, 1 will be added to the "numTours" counter:

```javascript
exports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
      {
        $group: {
          _id: null,
          numTours: { $sum: 1 },
          numRatings: { $sum: '$ratingsQuantity' },
          avgRating: { $avg: '$ratingsAverage' },
          avgPrice: { $avg: '$price' },
          minPrice: { $min: '$price' },
          maxPrice: { $max: '$price' },
        },
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we make the request `GET http://127.0.0.1:3000/api/v1/tours/tour-stats` again, we get the following data:

```json
{
  "status": "success",
  "data": {
    "stats": [
      {
        "_id": null,
        "numTours": 9,
        "numRatings": 270,
        "avgRating": 4.699999999999999,
        "avgPrice": 1563.6666666666667,
        "minPrice": 397,
        "maxPrice": 2997
      }
    ]
  }
}
```

Now we can go even further, grouping the results for different fields. We can start by the "difficulty". To do that, we simply specify the name of the field in the `_id` property, also prefixed with a "$" and in quotes:

```javascript
exports.getTourStats = async (req, res) => {
  try {
    const stats = await Tour.aggregate([
      {
        $match: { ratingsAverage: { $gte: 4.5 } },
      },
      {
        $group: {
          _id: '$difficulty',
          numTours: { $sum: 1 },
          numRatings: { $sum: '$ratingsQuantity' },
          avgRating: { $avg: '$ratingsAverage' },
          avgPrice: { $avg: '$price' },
          minPrice: { $min: '$price' },
          maxPrice: { $max: '$price' },
        },
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we make the request `GET http://127.0.0.1:3000/api/v1/tours/tour-stats` again, we get the following results:

```json
{
  "status": "success",
  "data": {
    "stats": [
      {
        "_id": "easy",
        "numTours": 4,
        "numRatings": 159,
        "avgRating": 4.675,
        "avgPrice": 1272,
        "minPrice": 397,
        "maxPrice": 1997
      },
      {
        "_id": "medium",
        "numTours": 3,
        "numRatings": 70,
        "avgRating": 4.8,
        "avgPrice": 1663.6666666666667,
        "minPrice": 497,
        "maxPrice": 2997
      },
      {
        "_id": "difficult",
        "numTours": 2,
        "numRatings": 41,
        "avgRating": 4.6,
        "avgPrice": 1997,
        "minPrice": 997,
        "maxPrice": 2997
      }
    ]
  }
}
```

We have got the statistics grouped by each one of the values for the difficulty ("easy", "medium", "difficult").

We can even do some calculations with the grouping field, like for instance transform it to uppercase, using the `$toUpper` MongoDB operator:

```javascript
exports.getTourStats = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Now, we have the "group" stage complete, and we can add yet another one, for example the "sort" one. for that, we will add another object to the array, which will contain `$sort` and then yet another object for the configuration, to specify which field we want to sort the results by. We can use the "avgPrice", for instance. It is importatn to use the exact same field names we specified in the "group" stage. then, we can specify a 1 for sending:

```javascript
exports.getTourStats = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now make the request `GET http://127.0.0.1:3000/api/v1/tours/tour-stats` again, we get the data sorted by "avgPrice" in ascending order:

```json
{
  "status": "success",
  "data": {
    "stats": [
      {
        "_id": "EASY",
        "numTours": 4,
        "numRatings": 159,
        "avgRating": 4.675,
        "avgPrice": 1272,
        "minPrice": 397,
        "maxPrice": 1997
      },
      {
        "_id": "MEDIUM",
        "numTours": 3,
        "numRatings": 70,
        "avgRating": 4.8,
        "avgPrice": 1663.6666666666667,
        "minPrice": 497,
        "maxPrice": 2997
      },
      {
        "_id": "DIFFICULT",
        "numTours": 2,
        "numRatings": 41,
        "avgRating": 4.6,
        "avgPrice": 1997,
        "minPrice": 997,
        "maxPrice": 2997
      }
    ]
  }
}
```

We can repeat stages. For instance, we could add a "match" stage, so that the "id" (which is now the "difficulty") is not equal to "EASY":

```javascript
exports.getTourStats = async (req, res) => {
  try {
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
      {
        $match: { _id: { $ne: 'EASY' } },
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        stats,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Making the request `GET http://127.0.0.1:3000/api/v1/tours/tour-stats` again, will return only the results for tours with difficulty equal to "MEDIUM" or "DIFFICULT":

```json
{
  "status": "success",
  "data": {
    "stats": [
      {
        "_id": "MEDIUM",
        "numTours": 3,
        "numRatings": 70,
        "avgRating": 4.8,
        "avgPrice": 1663.6666666666667,
        "minPrice": 497,
        "maxPrice": 2997
      },
      {
        "_id": "DIFFICULT",
        "numTours": 2,
        "numRatings": 41,
        "avgRating": 4.6,
        "avgPrice": 1997,
        "minPrice": 997,
        "maxPrice": 2997
      }
    ]
  }
}
```

# Lesson 103: Aggregation Pipeline: Unwinding and Projecting

Let's imagine that we are requested to calculate the busiest month of given year, calculating how many tours start in each of the months in the given year. We can solve this problem using an **aggregation pipeline**.

In order to solve this, we are going to create a new handler function in the "tourController.js" file, called "getMonthlyPlan". Again, it will be an async function.

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Before start working on the functionality in the "try" block, we can create the new route in the "tourRoutes.js" file. We should be able to query for a specific year, so we have to add a URL parameter for it:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');

// Routes:
const router = express.Router();

router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);

router.route('/tour-stats').get(tourController.getTourStats);

router.route('/monthly-plan/:year').get(tourController.getMonthlyPlan);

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

Now, we can start working on the functionaliity, in the "tourController.js" file.

The first thing to do is to define the "year", getting it from the URL query string and multiplying it by 1, in order to transform it into a number:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
    const year = req.params.year * 1;
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Then, we will create the "plan" variable, which will await `Tour.aggregate()`. Then we can also include the piece of code to send the response:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
    const year = req.params.year * 1;

    const plan = await Tour.aggregate([]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Now, each of the tours has an array with the starting dates, whis is what we need as the starting point to create this aggregation pipeline.

Given that one tour will likely have more than starting date, the easiest way of getting the number of tours for each month is to get the list of starting dates, with the tour they belong to. There is a stage for doing exactly that: "**unwind**". What `$unwind` does is to deconstruct an array field from the input document and then output one document for each element of the array.

In order to use it, we define an object and the the name of the stage (`$unwind`). Then, we specify the field (array) we want to unwind, again prefixed with a "$" and in quotes:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
    const year = req.params.year * 1;

    const plan = await Tour.aggregate([
      {
        $unwind: '$startDates',
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we request `GET http://127.0.0.1:3000/api/v1/tours/monthly-plan/2021` in Postman, we get a document for each of the dates (the dates are not in the array any more), with the information of the tour it belongs to (the tour info will be repeated for every date which belog to the same tour). We have 27 documents in total no (we had 9 before unwinding).

Now, in the second stage, we want to select the documents for the year we have selected. For that, we use a "match" stage, in which we select the dates which are greater or equal that the first of January and less than the thirty-first of December of the selected year:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

Next up, we can add a "group" stage, so that we can sum the number of tours and group by month. Right now we do not have the month, but the entire date. We can use the `$month` MongoDB operator, which returns the month from a date as a number.

In order to get the number of tours that start in that month, we do as before, adding 1 for each of the documents.

We can add even more information, as it is which tours start in each of the months. This should be an array. For that, we use the `$push` operator, specifying the "name":

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we request `GET http://127.0.0.1:3000/api/v1/tours/monthly-plan/2021` in Postman, we get "200 OK", with the following results:

```json
{
  "status": "success",
  "data": {
    "plan": [
      {
        "_id": 6,
        "numTourStarts": 2,
        "tours": ["The Sea Explorer", "The City Wanderer"]
      },
      {
        "_id": 7,
        "numTourStarts": 3,
        "tours": ["The Forest Hiker", "The Sea Explorer", "The Sports Lover"]
      },
      {
        "_id": 3,
        "numTourStarts": 2,
        "tours": ["The City Wanderer", "The Star Gazer"]
      },
      {
        "_id": 8,
        "numTourStarts": 2,
        "tours": ["The Sea Explorer", "The Park Camper"]
      },
      {
        "_id": 10,
        "numTourStarts": 2,
        "tours": ["The Forest Hiker", "The Star Gazer"]
      },
      {
        "_id": 5,
        "numTourStarts": 1,
        "tours": ["The City Wanderer"]
      },
      {
        "_id": 4,
        "numTourStarts": 2,
        "tours": ["The Forest Hiker", "The Wine Taster"]
      },
      {
        "_id": 2,
        "numTourStarts": 1,
        "tours": ["The Wine Taster"]
      },
      {
        "_id": 9,
        "numTourStarts": 2,
        "tours": ["The Sports Lover", "The Wine Taster"]
      },
      {
        "_id": 12,
        "numTourStarts": 1,
        "tours": ["The Northern Lights"]
      }
    ]
  }
}
```

Next up, we are going to change the name of the "\_id" field. What we will actusally do is to add another field with the same value, so that later on we can delete the "\_id" from the results.

For that, we can add the next stage, which is called "**addFields**". For that, we create a new object then add `$addFields` and an object with the name of the field we want to add and its value, which in the case will be the same as "\_id":

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we now test this again, we get the new field added to every document, with the same value as in the "\_id" field.

Now, we want to get rid of the "\_id", and for that we use the "**project**" stage. In this stage, we simply give each one of the fields a 0 or a 1. Only fields with a 1 will be shown in the results.

In order to use the "project" stage, we create a new object in the array, then add `$project`, and then an object with the field names and their projected values (0, 1). By default, the value will be 1, so we only have to specify the ones we do not want to be shown ("\_id") in our case:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

The last stage will be "sort", which we will use to sort the results by the number of tour starts. In this case, we use "-1", because we want to sort the results in descending order:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

If we make the request `GET http://127.0.0.1:3000/api/v1/tours/monthly-plan/2021` in Postman, we get "200 OK", with the following results:

```json
{
  "status": "success",
  "data": {
    "plan": [
      {
        "numTourStarts": 3,
        "tours": ["The Forest Hiker", "The Sea Explorer", "The Sports Lover"],
        "month": 7
      },
      {
        "numTourStarts": 2,
        "tours": ["The Sea Explorer", "The City Wanderer"],
        "month": 6
      },
      {
        "numTourStarts": 2,
        "tours": ["The Sports Lover", "The Wine Taster"],
        "month": 9
      },
      {
        "numTourStarts": 2,
        "tours": ["The Sea Explorer", "The Park Camper"],
        "month": 8
      },
      {
        "numTourStarts": 2,
        "tours": ["The City Wanderer", "The Star Gazer"],
        "month": 3
      },
      {
        "numTourStarts": 2,
        "tours": ["The Forest Hiker", "The Wine Taster"],
        "month": 4
      },
      {
        "numTourStarts": 2,
        "tours": ["The Forest Hiker", "The Star Gazer"],
        "month": 10
      },
      {
        "numTourStarts": 1,
        "tours": ["The Wine Taster"],
        "month": 2
      },
      {
        "numTourStarts": 1,
        "tours": ["The Northern Lights"],
        "month": 12
      },
      {
        "numTourStarts": 1,
        "tours": ["The City Wanderer"],
        "month": 5
      }
    ]
  }
}
```

We can add yet another stage, which is "**limit**". This one works in a very similar way as the `limit()` method, defining the maximum number of documents we want to show. In order to use it, we add another object, then add `$limit`, and then the maximum number of documents:

```javascript
exports.getMonthlyPlan = async (req, res) => {
  try {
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
        $limit: 6,
      },
    ]);

    res.status(200).json({
      status: 'success',
      data: {
        plan,
      },
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err,
    });
  }
};
```

This will show a maximum of 6 documents, no matter how many documents there are as a result of the aggregation pipeline.

# Lesson 104: Virtual Properties

So far into this section we have learned about Mongoose models, CRUD operations in Mongoose, querying and learnt about the aggregation pipeline. Now we are going to go back to our data model, to learn about some useful features that Mongoose offers us in order to model our data. The first feature will be the **virtual properties**.

Virtual properties are basically fields that we can define in our schema, but will not be persisted. They will not be saved in our database, in order to save us some space.

Virtual properties make sense for fields that can be derived from one another, for example a conversion from miles to kilometers. It makes no sense to store both fields in the database if we can conver one into the other.

Let's now define a virtual property that contains the tour duration in weeks. This is a value that we can get very easily from the duration we already have in days.

In order to define the virtual property on "tour" schema, we can go to the "tourModel.js" file, and use the `virtual()` method on "tourSchema". Then, we have to pass in the name of the virtual propoerty we want to create. Then, on there, we have to define the `get()` method. This is because this virtual property will be be created each time we get some data out of the database. This `get()` function is called a **getter**. In there, we pass in a regular function (not an arrow function), which will return `this.duration / 7`:

```javascript
tourSchema.virtual('durationWeeks').get(function () {
  return this.duration / 7;
});
```

> [!NOTE] We have used a regular function instead an arrow function for the callback because arrow functions do not get their own "this" keyword. But in this case we need the "this" keyword, because it will be pointing to the current document.

In order to include "durationWeeks" in the results, we need to explicitly define in our schema that we want the virtual properties in our output. For that, we can pass in an object with the schema options to the mongoose.Schema(), along with the object with the schema definition itself. In it, we have to specify the "toJSON" and "toObjsect" properties, and in there, an object with the "virtuals" property set to "true".

The "tourModel.js" file will end up being like:

```javascript
const mongoose = require('mongoose');

// Define the tour schema and model:
const tourSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true,
    },
    duration: {
      type: Number,
      required: [true, 'A tour must have a duration'],
    },
    maxGroupSize: {
      type: Number,
      required: [true, 'A tour must have a group size'],
    },
    difficulty: {
      type: String,
      required: [true, 'A tour must have a difficulty'],
    },
    ratingsAverage: {
      type: Number,
      default: 4.5,
    },
    ratingsQuantity: {
      type: Number,
      default: 0,
    },
    price: {
      type: Number,
      required: [true, 'A tour must have a price'],
    },
    priceDiscount: Number,
    summary: {
      type: String,
      trim: true,
      required: [true, 'A tour should have a summary'],
    },
    description: {
      type: String,
      trim: true,
    },
    imageCover: {
      type: String,
      required: [true, 'A tour must have a cover image'],
    },
    images: [String],
    createdAt: {
      type: Date,
      default: Date.now(),
      select: false,
    },
    startDates: [Date],
  },
  {
    toJSON: { virtuals: true },
    toObject: { virtuals: true },
  }
);

tourSchema.virtual('durationWeeks').get(function () {
  return this.duration / 7;
});

const Tour = mongoose.model('Tour', tourSchema);

// Export the "Tour" model:
module.exports = Tour;
```

If we request `GET http://127.0.0.1:3000/api/v1/tours` in Postman, we will now see "durationWeeks" as part of the output.

One thing to keep in mind is that the virtual properties cannot be used in queries because they are not technically part of the database.

# Lesson 105: Document Middleware

Just as Express, Mongoose also has the concept of **middleware**. we can use Mongoose middleware to make things happen between two events. For example, each time a new document is saved to the database, we can run a function between the "save" command is issued and the actual saving of the document, or also after the actual saving (this is why Mongoose middleware is also called pre and post-hooks).

Middleware is a fundamental concept in MongoDB, as it is in Express. There are tons of posibilities and use cases for middleware.

There are four types of middleware in Mongoose: "document", "query", "aggregate" and "model" middleware. In this lecture we are going to talk about **document middleware**, which is middleware that can act on the currently processed document.

Like with the virtual properties, we define a middleware on the schema, using `tourSchema.pre()` (this is for "pre" middleware, which is going to run before an actual event). In there, we have to specify the event, which can be "save" for instance. Then, we also have to pass in a callback function, which will be called before we save any document:

```javascript
// Document middleware
tourSchema.pre('save', function () {});
```

The callback function on "save" will run before the `save()` and `create()` commands, but not before `insertMany()`.

We can start just adding a `console.log()` which will log "this" to the console. In the "save" middleware, the "this" keyword will point to the currently processed document:

```javascript
// Document middleware
tourSchema.pre('save', function () {
  console.log(this);
});
```

In order to test this function, we need to execute a `save()` command or a `create()` command. The easiest way is to create a new tour with the API. So we can request `POST http://127.0.0.1:3000/api/v1/tours` with the following data in the request body:

```json
{
  "name": "Test tour",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 1,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg"
}
```

And we will get the following in the console:

```zsh
{
  ratingsAverage: 4.5,
  ratingsQuantity: 0,
  images: [],
  createdAt: 2024-07-15T21:16:05.277Z,
  startDates: [],
  _id: 6695926d0be993828249069b,
  name: 'Test tour',
  duration: 1,
  maxGroupSize: 1,
  difficulty: 'difficult',
  price: 1,
  summary: 'Test tour',
  imageCover: 'tour-3-cover.jpg',
  durationWeeks: 0.14285714285714285,
  id: '6695926d0be993828249069b'
}
```

That is exactly the document that has been created. In fact, this is how our document looked like just before it was saved to the database, including the values that are set by default, the "createdAt" timestamp, and even the virtual property we defined before. At that point in time, we can still act on the data before it is then saved to the database.

One thing we can do as an example is to create a "**slug**" for each of these documents. A slug is basically a string we can put in the URL usually based on some string, like the name.

For that, we can use the "Slugify" package. We can install it ising NPM: `npm i slugify`. Once it is installed, we will be able to see it in the "packege.json" file:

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
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "slugify": "^1.6.6"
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

We can then require it in the "tourModel.js" file:

```javascript
const mongoose = require('mongoose');
const slugify = require('slugify');
```

Then, we can use in our "pre" middleware. So we can replace the `console.log()` by the following code:

```javascript
// Document middleware
tourSchema.pre('save', function (next) {
  this.slug = slugify(this.name, { lower: true });
  next();
});
```

`this` is the current document, and we can add a new property to it ("slug"), which is built using the `slugify()` method, which accepts the string we will use to build the slug (`this.name`) and an object with options. In this case, we want to be sure that everything is in lower case.

As in Express middleware, every Mongoose middleware function has access to "next", and we need to include `next()` at the end of it, in order to execute the next middleware function.

Now, in order to save the "slug" property to our database, we have to include the field in the schema, ading it for example after the "name":

```javascript
  {
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true,
    },
    slug: String,
    duration: {
      type: Number,
      required: [true, 'A tour must have a duration'],
    },
    ...
  }
```

We can test this making again the request `GET http://127.0.0.1:3000/api/v1/tours` in Postman, with the following payload:

```json
{
  "name": "Test tour 2",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 1,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg"
}
```

After doing it, we get the following response ("200 OK"), where we can see the slug property generated after the tour name:

```json
{
  "status": "success",
  "data": {
    "tour": {
      "ratingsAverage": 4.5,
      "ratingsQuantity": 0,
      "images": [],
      "createdAt": "2024-07-18T16:33:09.787Z",
      "startDates": [],
      "_id": "6699441a2db96f90708cdfa6",
      "name": "Test tour 2",
      "duration": 1,
      "maxGroupSize": 1,
      "difficulty": "difficult",
      "price": 1,
      "summary": "Test tour",
      "imageCover": "tour-3-cover.jpg",
      "slug": "test-tour-2",
      "__v": 0,
      "durationWeeks": 0.14285714285714285,
      "id": "6699441a2db96f90708cdfa6"
    }
  }
}
```

We can have multiple "pre" and "post" middleware functions for the same hook ("hook" is how we call the middleware type, "save" in this case).

```javascript
// Document middleware
tourSchema.pre('save', function (next) {
  this.slug = slugify(this.name, { lower: true });
  next();
});

tourSchema.pre('save', function (next) {
  console.log('Will save document...');
  next();
});
```

> [!NOTE] If we omit the `next()` statement after one of the middleware functions, the program will keep stuck in it, and will keep running forever.

Now, we can experiment a little bit with the "post" middleware, again using "save". Callback functions in "post" middleware for "save" have access not only to "next", but to the document which has already been created:

```javascript
// Document middleware
tourSchema.pre('save', function (next) {
  this.slug = slugify(this.name, { lower: true });
  next();
});

tourSchema.pre('save', function (next) {
  console.log('Will save document...');
  next();
});

tourSchema.post('save', function (doc, next) {});
```

"Post" middleware functions are executed after all the "pre" middleware functions have completed. We no longer have the "this" keyword, but can access to the newly created document ("doc" in our case). For example, we could simply log the newly created document to the console:

```javascript
// Document middleware
tourSchema.pre('save', function (next) {
  this.slug = slugify(this.name, { lower: true });
  next();
});

tourSchema.pre('save', function (next) {
  console.log('Will save document...');
  next();
});

tourSchema.post('save', function (doc, next) {
  console.log(doc);
  next();
});
```

In **summary**, we can have middleware running before and after a certain event. And in the case of **document middleware**, that event is usually the "that" event. In the middleware function itself we have access to the "this" keyword, which is going to point at the currently being saved document. The "save" middleware only runs for the `save()` and `create()` Mongoose methods.

# Lesson 106: Query Middleware

Query middleware allows us to run functions before or after a certain query is executed. As anexample, we are going to run a pre "find" hook, which is basically a middleware that will run before any query is executed.

It works in a very similar way than the document middleware, using the `pre()` method on "tourSchema", and then passing in the hook (`'find'`) and the callback function, which will have access to the `next` function:

```javascript
// Query Middleware
tourSchema.pre('find', function (next) {
  next();
});
```

The main difference with the "save" hook is that the "this" keyword now points to the current query, and not to the current document.

The use case we will implement is: let's imagine that we offer secret tours, for instance tours that are only offered internally or for a very small VIP group of people, and that the public should not know about. As they are secret, we do not want them to appear in our results output. So, what we are going to do is to create a "secret" propesrty for the tours, and then query only for the ours that are not secret.

First, we have to create the new property in the "tourSchema":

```javascript
    secretTour: {
      type: Boolean,
      default: false,
    },
```

The tours with "secretTour: true" are the secret ones. By default, tours will not be secret.

Now, we can create a secret tour, so that we can the use it. For that, we have to make the request `GET http://127.0.0.1:3000/api/v1/tours` in Postman, with the following payload:

```json
{
  "name": "Super Secret Tour",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 1,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg",
  "secretTour": true
}
```

Now we can add the query to the callback function. The first thing to bear in mind is that the "this" keyword will point to the query, so it is a query object, and we can chain all the methods that we have for queries. In this case, we can chain `find()`, specifying that we want the tours with "secretTour" is not equal to "true":

```javascript
// Query Middleware
tourSchema.pre('find', function (next) {
  this.find({ secretTour: { $ne: true } });
  next();
});
```

If we test this oout, making the request `GET http://127.0.0.1:3000/api/v1/tours`, we will only get the 9 original tours (not including the "Super Secret Tour").

> [!NOTE] We can see in the results that the original tours contain the property `secretTour: true` although it is not defined for them. This was artificially added by Mongoose because it is in our schema defined with a default value.

Summarising, as soon as we hit the `GET http://127.0.0.1:3000/api/v1/tours` route, we create a query using `Tour.find()`. This will chain the `filter()`, `sort()`, `limitFields()` and `paginate()` to it. Then, we execute that qwery using `await`. But before that, the pre "find" hook is executed. Since this is middleware, the "find" keyword points to the query. To that query we can then chain the `find()` method and in there we filter out the secret tours using the defined filter.

There still something we have to fix, because now this middleware works for "find", but not for "findOne": if we make the request to get the "Super Secret Tour" searching by its id (`GET http://127.0.0.1:3000/api/v1/tours/669adb14ffe9b2a0412b4a19`), we get the "Super Secret Tour" in the response body. So the filter we just defined is not working here. this is because the handler function for this route is using `findById()`, which behind the scenes is using `findOne()`.

In order to solve this we have to specify the same middleware also for `findOne()`. There are two ways of doing this: the first one could be to simply copy the middleare code for `find()` and replacing `find()` by `findOne()`:

```javascript
// Query Middleware
tourSchema.pre('find', function (next) {
  this.find({ secretTour: { $ne: true } });
  next();
});

tourSchema.pre('findOne', function (next) {
  this.find({ secretTour: { $ne: true } });
  next();
});
```

However, this is not really good and instead we can use a regular expression, which specifies that this middleware should work for all the commands that start with "find":

```javascript
// Query Middleware
tourSchema.pre(/^find/, function (next) {
  this.find({ secretTour: { $ne: true } });
  next();
});
```

> [!NOTE] This way, this middleware will run for all commands starting with "find": "find", "findOne", "findOneAndDelete", "findOneAndReplace" and "findOneAndUpdate".

If we now make the request ``GET http://127.0.0.1:3000/api/v1/tours/669adb14ffe9b2a0412b4a19` in Postman, it will return no results.

We can also specify a "post" middleware for "find". In the post middleware we have access to all the documents that were returned by the query (and also to the `next()` function). For instance, we can log the documents to the console and also build a "clock" that shows how long the query took to get the results.

For that, we can get the time the process started in the pre middleware, by adding the "start" property to "this", which will be the current time. Then, in the post middleware, we can substract the start time to the end time:

```javascript
// Query Middleware
tourSchema.pre(/^find/, function (next) {
  this.find({ secretTour: { $ne: true } });
  this.start = Date.now();

  next();
});

tourSchema.post(/^find/, function (docs, next) {
  console.log(`Query took ${Date.now() - this.start} miliseconds`);
  console.log(docs);

  next();
});
```

> [!NOTE] "this" is just a regular object, and that is why we can add properties like "start" to it.

# Lesson 107: Aggregation Middleware

Aggregation middleware allows us to add hooks before or after an aggregation happens.

We will continue with our feature of hiding secret tours from our queries, because in our aggregations the secret tours are still visible. In order to do that, we could simply add the condition to the `match()` part in the aggregation pipeline. But we would have to do so in all the aggregation handler functions. The right way to do it is at the model level.

In order to do that, we can add a pre hook on "aggregate" in the "tourModel.js" file. We can start by taking a look at "this". In aggregation middleware, "this" will point at the aggregation object, and in there we can apply the `pipeline()` method in order to get the defined aggregation pipeline:

```javascript
// Aggregation middleware
tourSchema.pre('aggregate', function (next) {
  console.log(this.pipeline());
  next();
});
```

We can test this by making the request `GET http://127.0.0.1:3000/api/v1/tours/monthly-plan/2021`, which will return the monthly plan for year 2021. Besides, we get the following in the console:

```zsh
[
  { '$unwind': '$startDates' },
  { '$match': { startDates: [Object] } },
  {
    '$group': { _id: [Object], numTourStarts: [Object], tours: [Object] }
  },
  { '$addFields': { month: '$_id' } },
  { '$project': { _id: 0 } },
  { '$sort': { numTourStarts: -1 } },
  { '$limit': 12 }
]
```

This is the defined pipeline for this aggregation. So now, in order to filter out the secret tours, all we have to do is to add a "match" stage at the beginning of the pipeline, using the `unshift()` array method:

```javascript
// Aggregation middleware
tourSchema.pre('aggregate', function (next) {
  this.pipeline().unshift({ $match: { secretTour: { $ne: true } } });

  console.log(this.pipeline());
  next();
});
```

By doing that, the "secret" tours will no longer be included in the results of aggregation pipelines. If we take a look at the aggregation pipeline logged to the consoloe, we will see:

```zsh
[
  { '$match': { secretTour: [Object] } },
  { '$unwind': '$startDates' },
  { '$match': { startDates: [Object] } },
  {
    '$group': { _id: [Object], numTourStarts: [Object], tours: [Object] }
  },
  { '$addFields': { month: '$_id' } },
  { '$project': { _id: 0 } },
  { '$sort': { numTourStarts: -1 } },
  { '$limit': 12 }
]
```

> [!NOTE] It is not a problem at all to repeat stages. We can have as many "match" stages as we need in an aggregation pipeline.

Middleware is some important and really cool stuff we can add to our model. There is other cool stuff we can do with models, for example implementing instance methods, which are methods that will be available in every document after being queried. We will use them in the authentication section.

# Lesson 108: Data Validation: Built-In Validators

Mongoose offers very powerful ways of validating data that is coming into our model. **Validation is checking if the entered values are in the right format for each filed in our document schema and also that values have been entered for all the required fields**.

On the other hand, we also have "sanitisation". **Sanitisation is to ensure that the input data is "clean", so that there is no malicious code injected in our database or into the application itself**. In this step, we will remove unwanted characters or even code from our data. This is a crucial step in backend development: **to never accept input data from a user as it is**.

We will leave data sanitisation for the security section of the course, and focus entirely on data validation now.

The data validation is done right in the model. This is because of the "fat model and thin controller philosophy", which makes the model the perfect place to perform validation. Mongoose comes with a buch of data validators out of the box.

In fact, we have already used some of those validators, when we added the "required" property to some of the fields. We have used "required" in the schema type options. And "required" is actually available for all data types. Other types we used, like "unique" are not technically data validators.

We can use other validators that are specific for strings: "maxlength" and "minlength". "maxlength": we use this one to specify the maximum length that a string can have. If the input string is longer than that, it will produce an error.

In order to use them, we have to create an array, in which we add the value adn the error message after that:

```javascript
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true,
      maxlength: [40, 'A tour name must have less or equal than 40 characters'],
      minlength: [10, 'A tour name must have more or equal than 10 characters'],
    },
```

In order to test that, we can create a new tour in Postman, making the request `GET http://127.0.0.1:3000/api/v1/tours` the following payload:

```json
{
  "name": "Test Tour",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 1,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg"
}
```

If we send the request, we get an error ("400 Bad Requst"), with the following data:

```json
{
  "status": "fail",
  "message": {
    "errors": {
      "name": {
        "name": "ValidatorError",
        "message": "A tour name must have more or equal than 10 characters",
        "properties": {
          "message": "A tour name must have more or equal than 10 characters",
          "type": "minlength",
          "minlength": 10,
          "path": "name",
          "value": "Test Tour"
        },
        "kind": "minlength",
        "path": "name",
        "value": "Test Tour"
      }
    },
    "_message": "Tour validation failed",
    "name": "ValidationError",
    "message": "Tour validation failed: name: A tour name must have more or equal than 10 characters"
  }
}
```

We would get the same error if we tried to update a tour. But this only works because of a setting we set way back when implementing the `updateTour()` handler function: `runValidators: true`. If we changed it to "false", then Mongoose would happily accept data that does not comply with the validators.

We can now set some validators for numbers: for example, we know that a rating should always be between 1 and 5. So very similar to "minlength" and "maxlength" for strings, in numbers we can use "min" and "max":

```javascript
    ratingsAverage: {
      type: Number,
      default: 4.5,
      min: [1, 'A rating must be above 1.0'],
      max: [5, 'A rating must be below 5.0'],
    },
```

> [!NOTE] This validator will work with numbers and also with dates.

We can also restrict the available values for the "difficulty", so that it can only be "easy", "medium" and "difficult". If the user puts something else, then we will not want to create or update the document. For that, we use the "enum" property, which will accept an object, which will include an array with the allowed values, and the error message we want to display:

```javascript
    difficulty: {
      type: String,
      required: [true, 'A tour must have a difficulty'],
      enum: {
        values: ['easy', 'medium', 'difficult'],
        message: 'Difficulty is either easy, medium or difficult',
      },
    },
```

> [!NOTE] This validator is only available for strings.

There are a bunch of other validators. For example in strings we have the "match" validator, which allows us to check if a string matches a certain regular expression.

# Lesson 109: Data Validation: Custom Validators

Some times the built-in validators are simply not enough. In that case, we can build our own custom validators. A validator is just a simple function which should return either "true" or "false". If it returns "false" it means there is an error. On the other hand, it the validator returns "true", then the validation is correct and the input can be accepted.

We can now build a custom validator that checks if the "priceDiscount" is actually lower than the "price" itself. This is something we cannot do with the built-in validators, so we need to build our own.

In order to do that, we now have to define an object for the schema type options for "priceDiscount", which was simply defined as `priceDiscount: Number`. Then, in order to add out validator, we specify the "validate" property, including a simple callback function (not an arrow function but a regular one, because we want to access to the "this" keyword, which will point to the current document).

> [!NOTE] If we do not need to access the "this" keyword, then we can of course use an arrow function.

The callback function has access to the value that was inputted. In this case, the "priceDiscount" that the user specified.

In this function, we want to return the result of evalauting the expression `val < this.price`, which will return either "true" or "false":

```javascript
    priceDiscount: {
      type: Number,
      validate: function (val) {
        return val < this.price;
      },
    },
```

In order to test this, we can try to create a new tour using the request `GET http://127.0.0.1:3000/api/v1/tours`, with the folllowing payoad:

```json
{
  "name": "Test Tour 23",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 200,
  "priceDiscount": 250,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg"
}
```

We get "400 BAd Request", with the following error message:

```json
{
  "status": "fail",
  "message": "Tour validation failed: priceDiscount: Validator failed for path `priceDiscount` with value `250`"
}
```

We do not have any custom message here. So let's fix that. we can do it in a very similar as we did for the "enum" validator: we need to create another object, and then include the "message" property in it. The function will live in a property called "validator":

> [!NOTE] The message has access to the value, as a Mongoose feature.

```javascript
    priceDiscount: {
      type: Number,
      validate: {
        validator: function (val) {
          return val < this.price;
        },
        message: 'Discount price ({VALUE}) should be below the regular price',
      },
    },
```

Then, if we test this again, we get the following message:

```json
{
  "status": "fail",
  "message": "Tour validation failed: priceDiscount: Discount price (250) should be below the regular price"
}
```

There is a very important caveat we need to notice here: it is that **inside a validator function the "this" keyword is only going to point to the current document when we are creating a new document. So this function is not going to work on update**.

There are also a couple of NPM libraries for data validation that we can simply plug in here as custom validators that we do not have to write ourselves. The most popular library is called "Validator".

We can take a look at it at https://github.com/validatorjs/validator.js. In there, we can see that "Validator" only works with strings, and can check things like if the input value contains only letters, only letters or numbers, it it is a credit card, a currency, or a ISBN code, if it is lowercase, etc. Many of these things are already built-in to Mongoose, but there is one very specifi that is not, and that we can use in our project: `isAlpha()`, because we want to check whether the tour name only contain letters.

For that, we have to start by installing the NPM package, by using `npm i validator`. Once it is installed, we will be able to see its dependency in the "package.json" file:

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

Then, we need to import it in the "tourModel.js" file:

```javascript
const mongoose = require('mongoose');
const slugify = require('slugify');
const validator = require('validator');
```

And now we are good to go to add the validation to the "name" field. Again, we use the "validate" property, and in there we plug in the function. We do not have to call the function, just specify that this is a function we want to use:

```javascript
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true,
      maxlength: [40, 'A tour name must have less or equal than 40 characters'],
      minlength: [10, 'A tour name must have more or equal than 10 characters'],
      validate: validator.isAlpha,
    },
```

If we want to specify an error message, we can do it like for "maxlength" and "minlength": we define an array, and include the error message as the second argument:

```javascript
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true,
      maxlength: [40, 'A tour name must have less or equal than 40 characters'],
      minlength: [10, 'A tour name must have more or equal than 10 characters'],
      validate: [validator.isAlpha, 'Tour name must only contain characters'],
    },
```

In order to test this, we can try to create a new tour in Postman, making th request `GET http://127.0.0.1:3000/api/v1/tours`, with the following payload:

```json
{
  "name": "Test Tour 2",
  "duration": 1,
  "maxGroupSize": 1,
  "difficulty": "difficult",
  "price": 200,
  "summary": "Test tour",
  "imageCover": "tour-3-cover.jpg"
}
```

Then, we get a "400 BAd Request" response, with the folllowing error message:

```json
{
  "status": "fail",
  "message": "Tour validation failed: name: Tour name must only contain characters"
}
```
