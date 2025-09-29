# Table of Contents

1. [Lesson 124: Section Intro](#lesson-124-section-intro)
2. [Lesson 125: Modelling Users](#lesson-125-modelling-users)
3. [Lesson 126: Creating New Users](#lesson-126-creating-new-users)
4. [Lesson 127: Managing Passwords](#lesson-127-managing-passwords)
5. [Lesson 128: How Authentication with JWT works](#lesson-128-how-authentication-with-jwt-works)
6. [Lesson 129: Signing Up Users](#lesson-129-signing-up-users)
7. [Lesson 130: Logging in Users](#lesson-130-logging-in-users)
8. [Lesson 131: Protecting Tour Routes - Part 1](#lesson-131-protecting-tour-routes---part-1)
9. [Lesson 132: Protecting Tour Routes - Part 2](#lesson-132-protecting-tour-routes---part-2)
10. [Lesson 133: Advanced Postman Setup](#lesson-133-advanced-postman-setup)
11. [Lesson 134: Authorization: User Roles and Permissions](#lesson-134-authorization-user-roles-and-permissions)
12. [Lesson 135: Password Reset Funtionality: Reset Token](#lesson-135-password-reset-funtionality-reset-token)
13. [Lesson 136: Sending Emails with Nodemailer](#lesson-136-sending-emails-with-nodemailer)
14. [Lesson 137: Password Reset Functionality: Setting New Password](#lesson-137-password-reset-functionality-setting-new-password)
15. [Lesson 138: Updating the Current user: Password](#lesson-138-updating-the-current-user-password)
16. [Lesson 139: Updating the Current User: Data](#lesson-139-updating-the-current-user-data)
17. [Lesson 140: Deleting the Current User](#lesson-140-deleting-the-current-user)
18. [Lesson 141: Security Best Practices](#lesson-141-security-best-practices)
19. [Lesson 142: Sending JWT via Cookie](#lesson-142-sending-jwt-via-cookie)
20. [Lesson 143: Implementing Rate Limiting](#lesson-143-implementing-rate-limiting)
21. [Lesson 144: Setting Security HTTP Headers](#lesson-144-setting-security-http-headers)
22. [Lesson 145: Data Sanitization](#lesson-145-data-sanitization)
23. [Lesson 146: Preventing Parameter Pollution](#lesson-146-preventing-parameter-pollution)

# Lesson 124: Section Intro

Authentication and authorisation is all about users signing up and logging into our application and allowing them to access certain protected parts of the app that are not accessible to non-logged in users. To implement authentication we are going to use a very modern technique called **JSON Web Tokens**, that fits perfectly for the API that we are building.

# Lesson 125: Modelling Users

Authentication and autorisation is all about users signing up, logging in and accessing pages, or routes, that we grant them permission to do so.

The first step to do this is to implement the "users" model. To do that, we will create a new file ("userModel.js") in the "models" folder. After creating it, we start by requiting the "mongoose" package:

```javascript
const mongoose = require('mongoose');
```

Then, all we have to do is to create the schema and the model out of it. The schema will contain the following fielsa: "name", "email", "photo" (which will be a string, like for the "tour" model), "password" and "passwordConfirm". Then, we will need to export the model.

- The "name" will be a string and needs to be required.
- The "email" will be user for the user to log in. It will also be a string, required, and should be unique. We will also add the schema type option "lowercase" (this is not a validator, it will just convert the email to lowercase). We will also want to validate that the input is a valid email address. We could build our own validator for that or use the "validator" package instead (we will have to require it first), using the `isEmail` built-in method.
- The "photo" will be stored in a string, which will be the path to the file. The photo is not required.
- The "password" should be a string as well, and of course need to be required. We will also impose a very simple password validation rule, that is that a password should contain at least 8 characters.
- "passwordConfirm" will be used so that the user has to input her password again, and we can check that both passwords are the same. So it should be of type string and required.

```javascript
const mongoose = require('mongoose');
const validator = require('validator');

// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
  },
});

// Define the "User" model:
const User = mongoose.model('User', userSchema);

// Export the "User" model:
module.exports = User;
```

This is the basic schema that will allow us to create users using our API.

# Lesson 126: Creating New Users

We can now create new users based on the model we have just created. We will do most of the user-related stuff like user creating, logging in or updating passwords in the "authentication controller" (not in the "userController.js" file). So we will create the "authController.js" in the "controllers" folder.

The first thing we have to do in this file is to import the "User" model:

```javascript
const User = require('../models/userModel');
```

Then, we can create and export our very first controller ("signup"). It will be an asynchronous function:

> [!NOTE] We have called this controller "signup" instead of "createUser", because the "sign up" name is more meaningful in the context of authentication.

```javascript
const User = require('../models/userModel');

exports.signup = async (req, res, next) {}
```

The process will be very similar to what we did to create a tour: we will use the "User" model, and on that we use the `create()` method. Then, all we have to do is to pass in an object with the data of the new user to be created. That data is in `req.body`. All of this will return a promise we have to await:

```javascript
const User = require('../models/userModel');

exports.signup = async (req, res, next) => {
  const newUser = await User.create(req.body);
};
```

In the next step, we will send the new user to the client, using status 201 for "created", and then our JSON object:

```javascript
const User = require('../models/userModel');

exports.signup = async (req, res, next) => {
  const newUser = await User.create(req.body);

  res.status(201).json({
    status: 'sucess',
    data: {
      user: newUser,
    },
  });
};
```

This is an asynchronous function, so we need to think about error handling. For that, we have to wrap this entire function into the `catchAsync()` function, so we do not have to write the "try/catch" blocks. First, we will have to import the "catchAsync" module:

```javascript
exports.signup = catchAsync(async (req, res, next) => {
  const newUser = await User.create(req.body);

  res.status(201).json({
    status: 'sucess',
    data: {
      user: newUser,
    },
  });
});
```

Now, all we have to do is to implement the route, so that the `signup()` function can be called out. for that, we have to go to the "userRoutes.js" file, and create the new rew route. first, we will have to require the "authController" module:

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router.post('/signup', authController.signup);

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

This "signup" is a special endpoint. It does not fit the rest of the REST architecture we defined before, where the URL has nothing to do with the action we perform while with "signup", it has. Beside, for "signup" we only need the "POST" verb. We will have several routes like this oone, for signing in, resetting the password, etc. We will also keep the "REST" routes, because there will be roles, like a system administrator, that may need to get all the users, or update their data.

We can try this now in Postman, making the request `POST http://127.0.0.1:3000/api/v1/users/signup`, with the following payload:

```json
{
  "name": "curro",
  "email": "fcopadilla@gmail.com",
  "password": "pass1234",
  "passwordConfirm": "pass1234"
}
```

We get a "201 Created" status, with the following response:

```json
{
  "status": "sucess",
  "data": {
    "user": {
      "_id": "66c60c8ecc1c2220d2168684",
      "name": "curro",
      "email": "fcopadilla@gmail.com",
      "password": "pass1234",
      "passwordConfirm": "pass1234",
      "__v": 0
    }
  }
}
```

And we can check that the new user was created in the DB.

# Lesson 127: Managing Passwords

Managing the user passwords in the database includes:

- To validate that the inputted password is equal to the confirm password.
- To encrypt the password in the database in order to secure it against attacks.

## Validate that the inputted passwords are equal

The first thing we are going to do is to validate that the two inputted passwords are the same. The bes place to to that is in the "passwordConfirm" property in the users schema. We can write our custom validator for that: we can use the `validate` property and then, since we want to create a function and also an error message, we can open a new object and in there add:

- The "validator" property, that will be the function: all we need to do here is to specify a callback function, which will then be called when the document is created. We cannnot use an arrow function, because we need to use the `this` keyword. From a validaror function we return either "true" or "false" (if the result is "false", it means we will get a validation error). The function will be as simple as returning the result of evaluating in the current element ("passwordConfirm") is equal to `this.password`:

```javascript
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
    },
  },
```

> [!NOTE] `this` is only going to be available on "CREATE" or "SAVE". For this reason, **whenever we want to update a user, we will have to use "SAVE" as well, in order to use the password validation**.

Then, we can add an error message to the "validate" object:

```javascript
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
```

We can try this out making a new request in Postman: `POST http://127.0.0.1:3000/api/v1/users/signup`, specifying a new user with different values for "password" and "passwordConfirm":

```json
{
  "name": "curro",
  "email": "test@jonas.io",
  "password": "pass1234",
  "passwordConfirm": "pass1234ZZZ"
}
```

Then, we get a "500 Internal Server Error", with the following response (because we are in DEV):

```json
{
  "status": "error",
  "error": {
    "errors": {
      "passwordConfirm": {
        "name": "ValidatorError",
        "message": "Passwords are not the same!",
        "properties": {
          "message": "Passwords are not the same!",
          "type": "user defined",
          "path": "passwordConfirm",
          "value": "pass1234ZZZ"
        },
        "kind": "user defined",
        "path": "passwordConfirm",
        "value": "pass1234ZZZ"
      }
    },
    "_message": "User validation failed",
    "statusCode": 500,
    "status": "error",
    "name": "ValidationError",
    "message": "User validation failed: passwordConfirm: Passwords are not the same!"
  },
  "message": "User validation failed: passwordConfirm: Passwords are not the same!",
  "stack": "ValidationError: User validation failed: passwordConfirm: Passwords are not the same!\n    at Document.invalidate (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/document.js:2788:32)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/document.js:2580:17\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/schematype.js:1273:9\n    at process.processTicksAndRejections (node:internal/process/task_queues:77:11)"
}
```

If we test this out in PROD, we get a "401 Bad Request" error, with the following response:

```json
{
  "status": "fail",
  "message": "Invalid input data. Passwords are not the same!"
}
```

If we now make both passwords equal, of course the validation is passed and the new user is created.

## Encrypt the password in the DB

The next step is to encrypt the plain passwords in the database. When we are talking about authentication, one of the most important principles is to never store plain passwords in the database. We should always encrypt user passwords.

The model is always the best place to do this kind of functionality, because it really has to do with the data itself, and also we want to follow the "fat models - thin controllers" approach.

And this is another perfect example for using Mongoose middleware. We are going to use a "pre" save (document) middleware. This kind of middleware is defined on the schema, and we will set a "pre" hook on "save". The reason for that is that the want encryption to happen between the moment that we receive the data and the moment when it is actually persisted in the database:

```javascript
// Encrypt the passwords:
userSchema.pre('save');
```

Then, we can specify a callback function (which will have access to the `next()` function in order to call the next middleware). We only want to update the password if the password field have been updated (when it was changed or created new). For that, we can use `this.isModified`, where `this`refers to the current document (user), and `isModified` is an available method in all documents that we can use if a certain field has been modified. Here, we have to pass in the name of the field ("password" in this case). What we want to do is: if the password has not been modified, just return and not execute the rest of the code, and then call the next middleware.

```javascript
// Encrypt the passwords:
userSchema.pre('save', function (next) {
  if (!this.isModified('password')) return next();
});
```

If the password has been modified, then we want to encrypt (hash) tha password. For that, we will use a well-known algorithm called **Bcrypt**. this algorithm will first "salt" and then hash our password in order to make it really strong against brute force attacks.

> [1NOTE] To salt consists in adding a random string to our password so that to equal passwords do not generate the same hash.

In order to do this, we need to import the "bcryptjs" NPM package (we can use `npm i bcryptjs` in the Terminal for this). "bcryptjs" is a Bcrypt implementation for Javascript.

Once it is installed, we will be able to see it in our "package.json" file:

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
    "bcryptjs": "^2.4.3",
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

And going back to our "userModel.js" document, we will have to import the package in order to be able to use it:

```javascript
const mongoose = require('mongoose');
const validator = require('validator');
const bcrypt = require('bcryptjs');
```

To effectively use Bcrypt, we will say that `this.password` (the current password in the document) should be equal to the result of applying the `bcrypt.hash()` method on the current password. Then, in there, we will have to include a "cost" parameter. We could do this in two ways:

- The first way would be to manually creating the "salt", and then use that "salt" in our `hash()` function.
- The second, and easier, way is to simply pass a "cost" parameter into the function. This "cost2 parameter is a measure of how CPU-intensive the hashing operation will be. The default value is **10**, but it is a good parctice to use at least **12**, since the computers are becoming more and more powerful. The higher this value is, the most CPU-intensive this process is, and the strongest the password will be.

```javascript
// Encrypt the passwords:
userSchema.pre('save', function (next) {
  if (!this.isModified('password')) return next();

  this.password = bcrypt.hash(this.password, 12);
});
```

> [!NOTE] We could have gone even higher than 12 for the "cost", but then the operation would take too long.

The `hash()` method we have used is actually the asynchronous version, but there is also a synchronous one. But we do not want to use the synchronous version, because that would block the event loop and prevent our users from using the application. Then, the `hash()` method we used will return a promise we need to await, and specify that the callback function is an async function:

```javascript
// Encrypt the passwords:
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();

  this.password = await bcrypt.hash(this.password, 12);
});
```

Recapping, we want to set our current password to an encrypted version of it, with a cost of 12 (not to make it too easy to break, but also not to make the application take too long to encrypt the password).

With this, we have encrypted the password, and the next step should be to delete the "passwordConfirm" field, because we only need it for the password validation we implemented before. So after this validation we no longer need this field. We want to delete it so that it is not persisted in the database. For that, what we can do is to set it to "undefined":

```javascript
// Encrypt the passwords:
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();

  this.password = await bcrypt.hash(this.password, 12);

  this.passwordConfirm = undefined;
});
```

We might wonder how does this work, because we set "passwordConfirm" to "required". But this only means that it is a required input, not that we really need to persist it to the database.

Just to finish, we only need to call `next()`:

```javascript
// Encrypt the passwords:
userSchema.pre('save', async function (next) {
  // Only run this function if the password was actually modified::
  if (!this.isModified('password')) return next();

  // Hash the password with cost of 12:
  this.password = await bcrypt.hash(this.password, 12);

  // Delete the "passwordConfirm" field:
  this.passwordConfirm = undefined;
  next();
});
```

We can now test this in Postman, making the request `POST http://127.0.0.1:3000/api/v1/users/signup`, with fon instance the following payload:

```json
{
  "name": "jonas",
  "email": "test@jonas.io",
  "password": "pass1234",
  "passwordConfirm": "pass1234"
}
```

If we execute it, we get a "201 Created" status with the following response:

```json
{
  "status": "sucess",
  "data": {
    "user": {
      "_id": "66ca0e717cf21637b3691d43",
      "name": "jonas",
      "email": "test@jonas.io",
      "password": "$2a$12$KJay5WY45bBEGNZKNUWtiOZaaW2NP/aa9o4FbTJ1rPdAFzLlrYqCC",
      "__v": 0
    }
  }
}
```

Indeed, we have got the encrypted version of the inputted password. And also "passwordConfirm" is not present in the document.

This process took 380ms to run. If we increase the cost to, for example 16, and repeat the test, it takes around 4.5 seconds to finish.

If we take a look at the documents in Compass, we will see that users created with the same password, have got a different hash value. That is the power of salting the password before hashing.

Just like this, we have actually stored users in a secure way in our database.

# Lesson 128: How Authentication with JWT works

Up until now, we have our users model set up, and ready to store users with secure passwords. The next step will be to implement user authentication and authorisation. Or, putting it in simple terms, the whole workflow of logging users in and allowing them to interact with certain protected resources that not logged-in users cannot access.

There are many authntication methods out there, but the one we are going to use is a very modern, simple and secure approach called "**JSON Web Tokens**" (JWT).

JWTs are a stateless solution for authentication, meaning that there is no need to store any session state on the server. This is perfect for RESTful APIs like the one we are implementing (because RESTful APIs should always be stateless/). The most widely used alternative to authentication with JWTs is to just store the user login state on the server using sessions, which of course does not follow the principle that says that RESTful APIs should be stateless.

Let's now take a look on how authentication works with JWT. Assuming we already have a registered user in our database, this is how the user logs into the application:

1. The user's client starts making a POST request (`/login`) with the username/email and the password.
2. The application then checks if the user exists and the password is correct. If so, a unique JWT token for only that user is created using a **secret** string which is stored in the server. The JWT is just a string with a specific format.
3. The server just send that JWT to the client, which will store it either in a cookie or localStorage. Just like this, the user is authenticated and logged into our application, without leaving any state on the server. **The server actually does not know which users are logged in**, but of course the user knows he is logged in, because he has a valid JWT, which is a bit like a passport to access protected parts of the application.
   > [!NOTE] The user is logged in as soon as he receives his valid JWT, which is not stored anywhere on the server. This process is therefore completely stateless.
4. Then , every time the user wants to access a protected route, like his user profile data for example, he sends his JWT along with the request (a bit like showing his passport to the request).
5. Once the request hits the server, the app will verify if the JWT is actually valid (if the user is really who he says he is).
6. If the token is valid, the requested data is sent to the client. If not, there will be an error telling the user that he is not allowed to access that resource. As long as the user is logged in, this is how it is going to work each time the user requests data from any protected route.

What is importatn to notice here is that al this commnunication must happen over HTTPS (secured, encrypted HTTP) in order to prevent that anyone can access the passwords or JWTs. Only then we have a really secure system.

Now, we can dive a little bit deeper into how really JWT itself works. A JSON web token looks like this:

```jwt
eyJhbgciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjNzY4NWF1NGRhNWQ1NmYxZmY3MzU2MSJ9.UDDSyCLKrn38DQ03QgkGVFfobPFbWDYmb0dgsc5Yd-Y
```

> [!NOTE] This was taken from the JWT debugger at jwt.io.

Essentially, a JWT is an encoding string made up of three parts: the **header**, the **payload** and the **signature**.

- The header is just metadata about the token itself.
- The payload is the data we can encode into the token. It can be any data that we want. The more data we add here, the bigger the JWT will be.
  These two first parts are just plain text that we get encoded, but not encrypted, so anyone could be able to decode and read them, so we cannot store any sensitive data here.
- The signature is created using the header, the payload and the secret that is saved on the server. This whole process is called "signing the JWT".

The signing algorithm takes the the header, the payload and the secret from the server to create a unique signature. Then, together with the header and the payload, the signature forms the JWT, which then gets sent to the client.

When the server receives a JWT to grant access to a protected route, it needs to verify it in order to determine if the user really is who he claims to be. This means checking that no one changed the header or the payload data of the token. This verification is quite straightforward: when the JWT is received, the verification will take its header and payload and together with the secret, that is still stored on the server, and will create a **test signature**. But the original signature that was generated when the JWT was first created is still in the token, so all we have to do is to compare the original signature with the test one:

- If both are equal, then it means that the header and the payload were not modified, so we can authenticate the user.
- If both signatures are different, it means that someone changed either the header or the payload and therefore the user will not be authenticated.

We can ensure this process works because the third party which manipulated the data had no access to the secret, so they could not sign the JWT. That is the key to make this whole system work.

Of course, we are not going to create these JWT algorithms ourselves, as they are quite complex.

# Lesson 129: Signing Up Users

We have already implemented a simple sign up functionality. But now we will also log the user in, making it a more real sign up process.

> [!WARNING] Authentication is very hard to get right. Many authentication in NodeJS tutorials out there tend to oversimplify things. We need to be extra-careful when writing this part of our application, because our users data is at stake here, so it is our trust as developers or company. There are many libraries, such as "passport" which help us with the authentication and authorisation, but even such libraries does not take all the work and responsibility away from us.

In this case we will implement the whole login, protecting and authorisation logic all by ourselves, except for the JWT implementation itself (we will use the "jwt" library for that).

Right now, we have a very simple signing up functionality, that just creates the user and sends back the response to the client. There is one serious flaw in this implementation, though: we are creating the new users using all the data that is coming in the body. the problem with this is that anybody could specify the role as an admin. The fix is actually quite simple: we simply need to replace the current line of code by a direct assignation of the user fields:

```javascript
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');

exports.signup = catchAsync(async (req, res, next) => {
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
  });

  res.status(201).json({
    status: 'sucess',
    data: {
      user: newUser,
    },
  });
});
```

With this new code we only allow the code that we actually need to be put into the new user. Now, even if the user tries to manually input a role, it would be ignored and not included in the database document.

Anyway, ussually when we signup for a web application, then you also get automatically logged in. In order to do that, we will need to implement the JWT process described in the previous lesson: we have to sign a new JWT and send it back to the user.

First, we have to install the NPM package we will use to manage everithing related to JWT: "jsonwebtoken". For that, we have to execute the command `npm i jsonwebtoken` in the console. Once it is installed, we will be able to see it in our "package.json" file:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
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

We can check the package's documentation on GitHub following this [link](https://github.com/auth0/node-jsonwebtoken): the first method we are going to use is `sign()`, which accepts the payload, the secret key (that is only stored on our server), and then we can pass in some options. Then, we also have the `verify()` method, which implements the verification process. It accepts a token, the secret key and options as well.

Before using the "jsonwebtoken" package, we have to import it to our "authController.js" file:

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
```

Now, we can create our token in the user create controller. For that, we will use the `sign()` method on "jwt". For that, we have to pass in the following:

- **Payload**: it is an object with all the data we want to store inside of the token. In this case we really only need the id of the user, which is `newUser._id`.

- **Key**: the key will be stored in the "config.env" configuration file, and we can call it for instance "JWT_SECRET". Using the SHA256 encryption standard for the signature, the secret should be at least 32 characters long (the longer the better, actually):

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
```

- **Options**: we can pass in an options object. The option we will specify is when the JWT should expire. This means that after the time we are going to specify here, the JWT will no longer be valid, even if otherwise it would be verified. This is a security measure, for logging out the user after a certain period of time. We can soecify the expiration time as a configuration time as well. For that, we can use special strings like "90d", and the signing algorithm will automatically figure put that it means "90 days", or just any number, which will be treated as miliseconds. Within the object, we will use the "expiresIn" property.

```javazcript
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
JWT_EXPIRES_IN=90d
```

> [1NOTE] The token **header** will be created automatically.

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');

// SIGN UP:
exports.signup = catchAsync(async (req, res, next) => {
  // Create the new user:
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
  });

  // Create and sign the JWT:
  const token = jwt.sign({ id: newUser._id }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN,
  });

  // Send back the response to the client:
  res.status(201).json({
    status: 'sucess',
    data: {
      user: newUser,
    },
  });
});
```

We just created the token, and we now have to send it to the client. So we can include it in the response:

```javascript
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');

// SIGN UP:
exports.signup = catchAsync(async (req, res, next) => {
  // Create the new user:
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
  });

  // Create and sign the JWT:
  const token = jwt.sign({ id: newUser._id }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN,
  });

  // Send back the response to the client (including the token):
  res.status(201).json({
    status: 'sucess',
    token: token,
    data: {
      user: newUser,
    },
  });
});
```

And that is all we need to do in order to log in a new user, because right now we are not checking if any password is correct or if the user really exists in the database because here the user was really just created. Right away after creating the user, we logged it in by sending the token. And the user's client should somehow store that token as we described in the previous lesson.

We can try this out making the request `POST http://127.0.0.1:3000/api/v1/users/signup` in Postman, with for instance the following payload:

```json
{
  "name": "jonas",
  "email": "hello@jonas.io",
  "password": "pass1234",
  "passwordConfirm": "pass1234"
}
```

When we send it, we will get the "201 Created" status, with the following response:

```json
{
    "status": "sucess",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2Y2I1M2MyZjRkZGY2NDE2M2E3YTRmMiIsImlhdCI6MTcyNDYwMTI4MiwiZXhwIjoxNzMyMzc3MjgyfQ.KWiPVTVyXsaK1fMU6m8WkSxeVg6aoQUywcyrSLa9WE8",
    "data": {
        "user": {
            "_id": "66cb53c2f4ddf64163a7a4f2",
            "name": "jonas",
            "email": "hello@jonas.io",
            "password": "$2a$12$o36DO4QkxcNWI5qx4QIci.YX7eml6AcXiv07Zs9KXpY6yypauGARC",
            "__v": 0
        }
    }
```

We indeed got our JWT!

As a check, we can use the JWT debugger at https://jwt.io. In there, we can copy-paste our token. At first, our signature will be "invalid", but it because our "options" object automatically added the "iat" (issued at) and "eat" (expires at) properties. If we delete them from the "payload" section, we will get that our signature is "verified". What is important to notice here is that the header is visible, and that we have our expected data (the "id" property), with its correct values (the same value we got in Postman).

Anyway, it is not a good practice (for security reasons) to return back the password, even though it is encrypted. We can fix this by adding the "select" property to the password in the "userSchema" schema, and setting it to "false". This way, the password will not be sent back to the client after request:

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
});
```

> [!NOTE] It is important to notice that this will only work for the routes that query users data, nor when we create new users.

# Lesson 130: Logging in Users

Now we are going to implement the functionality of logging users in, based on a given email address and a password. Just like before, the process of logging users in means to sign a JWT and send it back to the client. But in this case we will only issue the token if the user really exists and the password is correct.

For that, we will create a new controller function `login()`, in the "authController.js" file.

```javascript
// LOGIN:
exports.login = (req, res, next) => {};
```

The first thing we have to do is to read the email and password from the request body:

```javascript
// LOGIN:
exports.login = (req, res, next) => {
  // Get email and password from the body:
  const email = req.body.email;
  const password = req.body.password;
};
```

When doing so, ESLint will suggest us to use destructuring instead: since the name of the property in the body of the request is the same as the variable name, we can use destructuring and rewrite the code as follows:

```javascript
// LOGIN:
exports.login = (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;
};
```

This is how we can get the data from data inputted by the user. Now, we can implement the verification process, which will have a couple of steps:

1. Check if the email and password actually exist.
2. Check if the user exists and at the same time the password is correct.
3. If everything is OK, send a JWT to the client.

**Checking if the email and password actually exist** (if they were actually provided by the user) is very easy: we will add an "if" block. If either the email or the password (or both) are missing, then we want to send an error message back to the client. For that, we will use the "AppError" class: we will create a new AppError object, and then the global handling error middleware will then pick it up and send that error back to the client.

The first step for that is to import "AppError" into the "authController.js" file:

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

Then, we have to call the `next()` and pass in the new error, with the desired message and status "400", for "Bad Request":

```javascript
// LOGIN:
exports.login = (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:

  // If everything is OK, send JWT to client:
};
```

We can test this now. For that, we can create a fake token:

```javascript
// LOGIN:
exports.login = (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
};
```

> [!NOTE] Our response will only include the token, not even the user data (as it would be redundant).

Now, we need to implement the route, which we will do in our "userRoutes.js" file:

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router.post('/signup', authController.signup);
router.post('/login', authController.login);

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

> [1NOTE] Again, the "login" route is only valid for a POST request, because of course we want to send in the user credentials in the body.

With this, we can test this in Postman, requesting `POST http://127.0.0.1:3000/api/v1/users/login` with the following payload:

```json
{
  "email": "hello@jonas.io"
}
```

If we make the request as it is, we will get an error, with status "400 Bad Request" and the following response:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 400,
    "status": "fail",
    "isOperational": true
  },
  "message": "Please provide email and password!",
  "stack": "Error: Please provide email and password!\n    at exports.login (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:38:10)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at Function.handle (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:175:3)\n    at router (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:47:12)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at trim_prefix (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:328:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:286:9\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/app.js:21:3"
}
```

If we try the same specifying a password in the body:

```json
{
  "email": "hello@jonas.io",
  "password": "test1234"
}
```

We will get status "200 OK" with the expected response:

```json
{
  "status": "success",
  "token": ""
}
```

Next up, we will **check if there is actually a user for the email that was posted**. For that, we will use the `User.findOne()` method, where we will pass in a filter object where we can say `email: email` (in ES6 we can abbreviate this simply using `email` in the filter object).

Of course, we will have to await for that, and make the function an async one. We can also wrap it inside a `catchAsync()` function, so that any possible error is catched and handled:

```javascript
// LOGIN:
exports.login = cathAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email });

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
});
```

However, since we excluded the password from the results in the schema, we will have to explicitly include it. Because we need the password in order to compare it with the received one. For that, we can use the `select()` method. In there, in order to include a field that is explicitly excluded, we have to pass in a "+" before the name of the field:

```javascript
// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
});
```

Like this, we have included back the password into the "user" result. If we log "user" to the console and make the "login" request for a user that actually exists in our database, we will see that the password is infact included:

```shell
{
  _id: 66ca0e717cf21637b3691d43,
  name: 'jonas',
  email: 'test@jonas.io',
  password: '$2a$12$KJay5WY45bBEGNZKNUWtiOZaaW2NP/aa9o4FbTJ1rPdAFzLlrYqCC',
  __v: 0
}
```

Now it is the time to check if the provided password is the same that we have stored for the user. We cannot compare them directly, because the password that is stored in the database is hashed. We can use the "bcrypt" package instead. Of course, there is no way we can get the hashed password to its original value. So the only way of comparing both passwotds is for this package to encrypt the inputted password as well and then comapre both hashed values.

We can implement a function that does that, and we are going to do that in the user module ("userModel.js" file). That is because this action is very related to the data itself, and also we have already imported the packege there.

Going back to our "userModel.js" file, we are going to create an **instance method** there. An instance method is basically a method that will be available on all the documents in a certain collection. It works like this: it is defined on the "userSchema", and then we call `methods` and on them we want to call the function "correctPassword":

```javascript
// Instance method: check if an inputted password is correct:
userSchema.methods.correctPassword = function () {};
```

This function will accept a candidate password (the password the user passes in the body) and the user password:

```javascript
// Instance method: check if an inputted password is correct:
userSchema.methods.correctPassword = function (
  candidatePassword,
  userPassword
) {};
```

Inside of this instance method, since it will be availabñe in the document, the "this" keyword actually point to the current document. But in this case, since we have the password select set to "false", `this.password` will not be available. This is why we have to pass in the user password (ideally, if we had not set password select to "false", we would have only had to pass in the candidate password).

The goal of this function is to only return "true" (if the passwords are the same) or "false" (if the passwords are different). In order to compare both passwords, we will use the `compare()` method on the "bcrypt" package. In there, all we need to do is to pass in the candidate password and the user password:

```javascript
// Instance method: check if an inputted password is correct:
userSchema.methods.correctPassword = function (
  candidatePassword,
  userPassword
) {
  return bcrypt.compare(candidatePassword, userPassword);
};
```

Like the `hash()` function before, `compare()` is an asyncronous function, so we will have to await its result and make the "correctPassword" function asynchronous:

```javascript
// Instance method: check if an inputted password is correct:
userSchema.methods.correctPassword = async function (
  candidatePassword,
  userPassword
) {
  return await bcrypt.compare(candidatePassword, userPassword);
};
```

Now, all we have to do is to call this function in the login function in the "authController.js" file, and save it to the "correct" variable.

As an instance method, `correctPassword()` will be available on all the user documents. And "user" variable right now is a user document, because it is the result of querying the "User" module, so we can call the `correctPassword()` on it, passing in the candidate password (which is in the "password" variable) and the user password (which is in `user.password`):

```javascript
// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');
  const correct = user.correctPassword(password, user.password);

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
});
```

The value for "correct" will now be either "true" or "false". Now, we can use "user" and "correct" in order to figure out if the user exists and the password is correct: if there is no user, or the "correct" is "false", we want to go straignt to `next()`, with a new AppError (status "401", which means unauthorised):

```javascript
// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');
  const correct = user.correctPassword(password, user.password);

  if (!user || !correct)
    return next(new Error('Incorrect email or password', 401));

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
});
```

We could have done this separately, first checking for the email and then for the password, but then we could give a potential attacker information whether the email or the password is incorrect.

Just two things here:

- We have to await `user.correctPassword()`, because it is an asynchronous function.
- If the user does not exist, the the "correct" evaluation cannot be run, because `user.password` will not be available. In order to avoid this, we have to move all the code related to the "correct" evaluation to the "if" statement:

```javascript
// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');

  if (!user || !(await user.correctPassword(password, user.password)))
    return next(new Error('Incorrect email or password', 401));

  // If everything is OK, send JWT to client:
  const token = '';
  res.status(200).json({
    status: 'success',
    token,
  });
});
```

This way, if the user does not exist, the password evaluation code will not even be executed.

**Only when the user exists and the password is correct, the code in the last step will be executed, where we build the JWT and send it back to the client**. Creating the token will be the exact same process we followed in the `signup()` controller, so we can build a function for that (`signToken()`):

```javascript
// SIGN A JWT:
const signToken = (id) =>
  jwt.sign({ id }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN,
  });
```

Then, we only need to call this function in both `signup()` and `login()`:

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');

// SIGN A JWT:
const signToken = (id) =>
  jwt.sign({ id }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN,
  });

// SIGN UP:
exports.signup = catchAsync(async (req, res, next) => {
  // Create the new user:
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
  });

  // Create and sign the JWT:
  const token = signToken(newUser._id);

  // Send back the response to the client (including the token):
  res.status(201).json({
    status: 'sucess',
    token: token,
    data: {
      user: newUser,
    },
  });
});

// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');

  if (!user || !(await user.correctPassword(password, user.password)))
    return next(new AppError('Incorrect email or password', 401));

  // If everything is OK, send JWT to client:
  const token = signToken(user._id);

  res.status(200).json({
    status: 'success',
    token,
  });
});
```

Now, we can try this out, making the request `POST http://127.0.0.1:3000/api/v1/users/login`. We will see the results for diferent payloads:

**Case 1: Incorrect password**:

```json
{
  "email": "test@jonas.io",
  "password": "pass12"
}
```

After sending the request we will get a "401 Unathorized" error, with the following message:

```json
{
  "status": "error",
  "error": {
    "statusCode": 500,
    "status": "error"
  },
  "message": "Incorrect email or password",
  "stack": "Error: Incorrect email or password\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:49:17"
}
```

**Case 2: Correct password**:

```json
{
  "email": "test@jonas.io",
  "password": "pass1234"
}
```

If we send the request, we will get "200 OK", with the JWT in the body:

```json
{
  "status": "success",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2Y2EwZTcxN2NmMjE2MzdiMzY5MWQ0MyIsImlhdCI6MTcyNDk0NDgzNSwiZXhwIjoxNzMyNzIwODM1fQ.O2PVM2xnGv40ONXRXHtVLFNBmj298scIlo81pRZQ3Hk"
}
```

**Case 3: Incorrect email**:

```json
{
  "email": "test@jonas.i",
  "password": "pass1234"
}
```

After sending the request, we get the same error as in case 1 ("401 Unathorized"):

```json
{
  "status": "fail",
  "error": {
    "statusCode": 401,
    "status": "fail",
    "isOperational": true
  },
  "message": "Incorrect email or password",
  "stack": "Error: Incorrect email or password\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:49:17\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

# Lesson 131: Protecting Tour Routes - Part 1

So far, in our authentication implementation, we have logged users in with a correct email and password. Then, a JWT was created and sent back to the client. Now, we are going to use the created JWT to give the logged in users access to **protected routes**. This is the second step of authentication.

Let's say we want to protect the "getAllTours" route, only allowing logged in users to get access to the list of all our tours. This means that before running the `getAllTours` handler we will need to have a check in place to verify if the user is already logged in or not. The best way of doing that is to use a **middleware function**, which runs before all of the defined handlers. This function will either return an error, if the user is not authenticated, or it will call the next middleware, which in this case is the handler function. This effectively protect the route from unauthorised access.

We will write the middleware function (called "protect") in our "authController.js" file. Since it will be an asynchronous function, we need to wrap into `catchAsync()`. For now, we will just add a call to `next()` so that there is something in the function's body:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  next();
});
```

Now, we can go to our "tourRoutes.js" file and protect our routes. For that, we first need to require our "authController.js" module, and then plug-in the `authController.protect()` middleware function into our "getAllTours" route:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);

router.route('/tour-stats').get(tourController.getTourStats);

router.route('/monthly-plan/:year').get(tourController.getMonthlyPlan);

router
  .route('/')
  .get(authController.protect, tourController.getAllTours)
  .post(tourController.createTour);
router
  .route('/:id')
  .get(tourController.getTour)
  .patch(tourController.updateTour)
  .delete(tourController.deleteTour);

module.exports = router;
```

Right now, the `protect()` middleware function will run first and if the user is not authenticated, then there will be an error and the next middleware (the one that gets all the tours) will not be executed.

Now, going back to our "authController.js" file, we can start with the implementation of the `protect()` middleware function. For that, we will need to follow a couple of steps:

1. Get the token and check if it is there.
2. Verification of the token: in this step the JWT algorithm will validate if the token is valid or not.
3. If the verification is successfull, we need to check if the user still exists.
4. Check if the user changed his password after the token was issued.

Only if there are no problems in all of these steps, the `next()` function will be called, which will then get accesss to the route that we protected.

For the first step, **checking if we actually got a token**, it is a common practice to send a token using an HTTP header with the request. So first, we are going to see how we can set headers in Postman to send them along with the request, and then also how we can get access to these headers in Express.

In order to see how the request header is, we can add a `console.log(req.headers)` statement in the middleware function in the "app.js" file, so that we can see the headers the client sends along with the client:

```javascript
// Middleware:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}
app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  console.log(req.headers);

  next();
});
```

Now, we can set a header in Postman, for the "Get All Tours" route, for instance "test-header", and set it to "curro".

If we now make the request `GET http://127.0.0.1:3000/api/v1/tours`, we get an object with all the headers logged to the console, including our "test-header":

```shell
{
  'test-header': 'curro',
  'user-agent': 'PostmanRuntime/7.40.0',
  accept: '*/*',
  'cache-control': 'no-cache',
  'postman-token': 'f09aa68b-9688-4f8b-9176-1d95f4d76f19',
  host: '127.0.0.1:3000',
  'accept-encoding': 'gzip, deflate, br',
  connection: 'keep-alive'
}
Query took 428 miliseconds
GET /api/v1/tours 200 434.025 ms - 9705
```

There are a bunch of headers that Postman automatically sends allong with the request, such as the "user-agent", the "host" or "accept". But what does matter here is the header we included ourselves. There is a standard for sending a JWT as a header, which is to include a header called "Authorization", and the value of the header should always start with "Bearer" and then the value of the token.

If we create a header like that and send the request, we will get something like:

```shell
{
  authorization: 'Bearer kjkljfklsdjfkljsff',
  'user-agent': 'PostmanRuntime/7.40.0',
  accept: '*/*',
  'cache-control': 'no-cache',
  'postman-token': '5793f2ba-9cd7-4feb-9452-16dc188d1fcb',
  host: '127.0.0.1:3000',
  'accept-encoding': 'gzip, deflate, br',
  connection: 'keep-alive'
}
Query took 54 miliseconds
GET /api/v1/tours 200 62.838 ms - 9705
```

So we now know how to read the token value from the request header. We can start looking for the "authorization" header in the request headers, and checking if it starts by "Bearer". If both conditions are true, we can get the JWT value by splitting the header value by the space, and then keeping the second element of the resulting array.

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    const token = req.headers.authorization.split(' ')[1];
    console.log(token);
  }
  // 2. Verification of the token:

  // 3. Check if the user still exists:

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

Now, we cannot define a "token" variable to store this value inside an "if" block, because ES6 "let" and "const" are block-scoped. If we do like that, we will not be able to access it outside of the "if" block. The solution is to create the variable outside using "let", and the re-assign the value to it. We can also include a `console.log()` statement to log the token value to the console:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }
  console.log(token);
  // 2. Verification of the token:

  // 3. Check if the user still exists:

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

If we now send the request again, we will get the token logged to the console:

```shell
{
  authorization: 'Bearer kjkljfklsdjfkljsff',
  'user-agent': 'PostmanRuntime/7.40.0',
  accept: '*/*',
  'cache-control': 'no-cache',
  'postman-token': '60932eb9-2c5b-46f2-b737-b1f81716dba1',
  host: '127.0.0.1:3000',
  'accept-encoding': 'gzip, deflate, br',
  connection: 'keep-alive'
}
kjkljfklsdjfkljsff
Query took 86 miliseconds
GET /api/v1/tours 200 99.222 ms - 9705
```

The next step is to check if we actually received a token and, if not, create a new "AppError", so that we move on straight to our global error handling middleware. The status code for this error will be "401", which means "Unauthorized":

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:

  // 3. Check if the user still exists:

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

In order to test this, we can deactivate the "Authorization" header from the request in Postman. If we then send the request, we wil get a "401 Unauthorized" error, with the following response:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 401,
    "status": "fail",
    "isOperational": true
  },
  "message": "You are not logged in! Please log in to get access.",
  "stack": "Error: You are not logged in! Please log in to get access.\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:73:7\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/catchAsync.js:3:5\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at Function.handle (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:175:3)\n    at router (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:47:12)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at trim_prefix (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:328:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:286:9\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)"
}
```

Right now we are not sending any token along with the request. for that reason there is no token and thre fore we created the AppError which will then trigger the global error middleware to send that error back to the client. Of course, we will not get access to all the tours, because this middleware runs before the `getAllTours()` controller, so we can say that it is really "protected".

# Lesson 132: Protecting Tour Routes - Part 2

The next step is, provided we received a token along with the request, to **verify that the token is a valid one**. A token is valid if nobody manipulated its payload (user id) and it has not expired.

For that, we will use the `verify()` function from the "jsonwebtoken" package. In there, we pass in the token and the secret, which is at `process.env.JWT_SECRET`. As a third argument, this function requires a callback function, which is going to run as soon as the verification is completed.

Since `verify()` is an asynchronous function, we are going to "promisify" it, so we can follow the same pattern we have been following through the entire project. Promisifying a function means to make it return a promise. That way, we can use `async/await`just like any other asunchronous function. In order to do that, NodeJS has a built-in `promisify()` function. All we have to do in order to ise it is to require the built-in "util" module:

```javascript
const util = require('util');
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

On the "util" object, we are going to use the `promisify()` method. Since we are only going to use that one method, we can actually do it easier: we can just destructure the "util" object and take "promisify" directly from there:

```javascript
const { promisify } = require('util');
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

Now, we can simply call `promisify()` and then pass the function in there:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

Now, `promisify(jwt.verify)()` will return a promise, that we can await and save its resolved value to a variable. This resolved value will be the decoded value of the token payload. Just to see that it actually works, we can log the decoded payload to the console:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);
  console.log(decoded);

  // 3. Check if the user still exists:

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

We can test this sending the `GET http://127.0.0.1:3000/api/v1/tours` request, enabling again the "authorization" token, using a correct JWT. Then, we will get access to all the tours, and we will also get the decoded payload logged to the console:

```shell
{ id: '66ca0e717cf21637b3691d43', iat: 1725303559, exp: 1733079559 }
Query took 47 miliseconds
GET /api/v1/tours 200 54.353 ms - 9705
```

So "decoded" is an object, which contains the id of the user plus the "iat" (JWT creation date timestamp) and "exp" (JWT expiration date timestamp) attributes.

If we tried to manipulate the payload of the token, for instance going to the JWT debugger and changing some data in the payload and then using the resulting JWT as the value for the authorization, we will get a "500 Internal Server Error" in Postman, with the following response:

```json
{
  "status": "error",
  "error": {
    "name": "JsonWebTokenError",
    "message": "invalid signature",
    "statusCode": 500,
    "status": "error"
  },
  "message": "invalid signature",
  "stack": "JsonWebTokenError: invalid signature\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:171:19\n    at getSecret (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:97:14)\n    at module.exports (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:101:10)\n    at node:internal/util:442:7\n    at new Promise (<anonymous>)\n    at node:internal/util:428:12\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:78:46\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/catchAsync.js:3:5\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at Function.handle (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:175:3)"
}
```

We got a "JsonWebTokenError" error, with the message "invalid signature". This is one of the two errors that can occur: the other one is that the token already expired.

In order to handle these errors, we coud simply add a "try/catch" block in the function but instead, we can use our **global error handling middleware**.

So we can go to our "errorController.js" file and do the same thing we already did for the rest of specific operational errors, for example the "ValidationError" coming from Mongoose. Like that one, the error we want handle now is coming from an external library, and has its own name ("JsonWebTokenError").

First, we can add the error to the controller:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;
    error.message = err.message;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);
    if (err.name === 'ValidationError') error = handleValidationErrorDB(error);
    if (err.name === 'JsonWebTokenError') error = handleJWTError(error);

    sendErrorProd(error, res);
  }
};
```

And then we can create the `handleJWTError()` handler function. In this case, this function will be extremely simple: it will just take the error and return a new "AppError" with a fixed message and the status "401 Unathorized":

```javascript
const handleJWTError = (err) =>
  new AppError('Invalid token. Please sign in again!', 401);
```

This will only work in production. So if we test the request again in the production environment, now we will get a "401 Unauthorized" error, with the following response body:

```json
{
  "status": "fail",
  "message": "Invalid token. Please sign in again!"
}
```

This is one of the errors we could get, and the other one is when the user tries to access the resource with a token that has already expired. In order to reproduce this error, we will change the time it takes for the token to expire in our "config.env" file, from 90 days to 5 seconds:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
JWT_EXPIRES_IN=5s
```

If we now try to log in, we will get a new token, which will be valid only for 5 seconds. So if, after those 5 seconds have passed we try to request all the tours in development, we should get the "expired token error":

```json
{
  "status": "error",
  "error": {
    "name": "TokenExpiredError",
    "message": "jwt expired",
    "expiredAt": "2024-09-08T18:22:05.000Z",
    "statusCode": 500,
    "status": "error"
  },
  "message": "jwt expired",
  "stack": "TokenExpiredError: jwt expired\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:190:21\n    at getSecret (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:97:14)\n    at module.exports (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/jsonwebtoken/verify.js:101:10)\n    at node:internal/util:442:7\n    at new Promise (<anonymous>)\n    at node:internal/util:428:12\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:78:46\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/catchAsync.js:3:5\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at Function.handle (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:175:3)"
}
```

Indeed, we get an error named: "TokenExpiredError". We can handle this one in the "errorController.js" file as well:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;
    error.message = err.message;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);
    if (err.name === 'ValidationError') error = handleValidationErrorDB(error);
    if (err.name === 'JsonWebTokenError') error = handleJWTError(error);
    if (err.name === 'TokenExpiredError') error = handleJWTExpiredError(error);

    sendErrorProd(error, res);
  }
};
```

And then we can create the `handleJWTExpiredError()` handler function, which will be very similar to the previous one:

```javascript
const handleJWTExpiredError = (err) =>
  new AppError('Your token has expired! Please sign in again.', 401);
```

If we test the request again in the production environment, now we will get a "401 Unauthorized" error, with the following response body:

```json
{
  "status": "fail",
  "message": "Your token has expired! Please sign in again."
}
```

We do not use "err" in none of the `handleJWTError()` nor `handleJWTExpiredError()` functions, so we can just remove it from them:

```javascript
const handleJWTError = () =>
  new AppError('Invalid token. Please sign in again!', 401);

const handleJWTExpiredError = () =>
  new AppError('Your token has expired! Please sign in again.', 401);
```

And we do not need to pass it in the function call, either:

```javascript
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;
    error.message = err.message;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);
    if (err.name === 'ValidationError') error = handleValidationErrorDB(error);
    if (err.name === 'JsonWebTokenError') error = handleJWTError();
    if (err.name === 'TokenExpiredError') error = handleJWTExpiredError();

    sendErrorProd(error, res);
  }
};
```

Now, we can move to the next step, which is to check that the credentials are still valid. We need to do this because the user might have been deleted in the meantime, so the token may be correct, but if the user no longer exists, we do not want to log him in. Or, even worse, what if the user has changed his password after the token has been issued? In this case, we should not grant access to the resource, either.

In order to **check if the user still exists**, we can use the `findById()` method on "User". That is why we have the "id" in the JWT payload (`decoded.id`), because we can now use that id to query the user. This should find the user based on the decoded id. We can store the result in the "freshUser" variable:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const freshUser = await User.findById(decoded.id);

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

> [!NOTE] We can be 100% sure that the id is actually correct because if we made it until this point of the code, it means that the previous verification process was successful. Otherwise, we would have got an error which would have prevented the function from continuing. If the verification is OK, it means that nobody altered the id that is in the payload of the token, and then we can be sure that the user for whom the token was issued is in fact inside of the "decoded" payload. The verification process is really what makes all of this work.

Then, we can check if there actually is a "freshUser" and, if not, we are going to return a new error:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const freshUser = await User.findById(decoded.id);
  if (!freshUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:

  next();
});
```

We can test it by creating a new user, getting its token and then deleting the user in Compass. Then, if we make the request to get all the tours, we will get a "401 Unauthorized" error, with the following response:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 401,
    "status": "fail",
    "isOperational": true
  },
  "message": "The user belonging to this token does no longer exist\"",
  "stack": "Error: The user belonging to this token does no longer exist\"\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:84:7\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

Now, we can go to the last verification, which is **checking that the password did not change after the token was issued**. To implement this task, we will create another **instance method** (a method that is going to be available in all the documents), like we did before for checking the password. We will do like this because there is a lot of code needed for this verification, and this code belongs to the "users" model, not really to the controller.

In our "userModel.js" we can create a new instance method, called "changedPasswordAfter". Into this function we will pass in the JWT timestamp (the timestamp which says when the token was issued). By default, this method will return "false", mesning that the password did not change after the token was issued:

```javascript
// Instance method: check if the password has changed after a token was issued:
userSchema.methods.changedPasswordAfter = function (JWTTimestamp) {
  return false;
};
```

Then, we want to check the JWTTimestamp with the date of the last time the password was changed. But for that we will need a new field in our schema, to store that data (`passwordChangedAt`), which type will be a "Date" and will be updated every time someone changes the password:

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
  passwordChangedAt: Date,
});
```

Then, we have to add the logic to update the password every time a user changes the password. But before doing that, we can assume that a document may not have this property. So we need to test that in our `changedPasswordAfter()` method: only if the `passwordChangedAt` property exist, we want to do the comparison. If `passwordChangedAt` does not exist, it means that the user never changed his password, so therefore we can simply return "false".

As an argument to the "if" block, we can use `this.passwordChangedAt`, because in instance methods the "this" keyword always points to the current document, so we have access to its properties.

For now, we can just log `passwordChangedAt` and `JWTTimestamp` to the console:

```javascript
// Instance method: check if the password has changed after a token was issued:
userSchema.methods.changedPasswordAfter = function (JWTTimestamp) {
  if (this.passwordChangedAt) {
    console.log(this.passwordChangeAt, JWTTimestamp);
  }
  return false;
};
```

In order to test this, we need to create a user with the `passwordChangedAt` property on it. and we also have to call the instance method in the `protect()` function in the "authController.js" file, passing in the JWTTimestamp, which is on `decoded.iat`:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const freshUser = await User.findById(decoded.id);
  if (!freshUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  freshUser.changedPasswordAfter(decoded.iat);

  next();
});
```

Then, we have to login with the user we user we created, and use the token to request all the tours. Then, we get the following logged to the console:

```shell
2024-09-16T00:00:00.000Z 1726504428
Query took 44 miliseconds
GET /api/v1/tours 200 108.881 ms - 9705
```

We get the `passwordChangedAt` property in date for at, and `JWTTimestamp` in timestamp format (miliseconds). In order to compare both dates, we need to change the date format into a timestamp. For that, we can use the `getTime()` method on `this.passwordChangedAt` and store the result on a new variable ("changedTimestamp").

Then, we can log to the console `changedTimestamp` and `JWTTimestamp`:

```javascript
// Instance method: check if an inputted password is correct:
userSchema.methods.correctPassword = async function (
  candidatePassword,
  userPassword
) {
  return await bcrypt.compare(candidatePassword, userPassword);
};

// Instance method: check if the password has changed after a token was issued:
userSchema.methods.changedPasswordAfter = function (JWTTimestamp) {
  if (this.passwordChangedAt) {
    const changedTimestamp = this.passwordChangedAt.getTime();
    console.log(changedTimestamp, JWTTimestamp);
  }

  return false;
};
```

If we now request all the tours, we will get the following logged to the console:

```shell
1726444800000 1726504428
Query took 47 miliseconds
GET /api/v1/tours 200 100.997 ms - 9705
```

We can see now that `changedTimestamp` is in miliseconds, but `JWTTimestamp` is in seconds. So we need to divide `changedTimestamp` by a thousand, and also parse the whole thing as an integer, so that we get both figures in the same dimension:

```javascript
// Instance method: check if the password has changed after a token was issued:
userSchema.methods.changedPasswordAfter = function (JWTTimestamp) {
  if (this.passwordChangedAt) {
    const changedTimestamp = parseInt(
      this.passwordChangedAt.getTime() / 1000,
      10
    );
    console.log(changedTimestamp, JWTTimestamp);
  }

  return false;
};
```

If we do the request again, we will get something like:

```shell
1726444800 1726504428
Query took 49 miliseconds
GET /api/v1/tours 200 112.644 ms - 9705
```

And now we have two numbers we can actually compare, and use this in order to return the result:

```javascript
// Instance method: check if the password has changed after a token was issued:
userSchema.methods.changedPasswordAfter = function (JWTTimestamp) {
  if (this.passwordChangedAt) {
    const changedTimestamp = parseInt(
      this.passwordChangedAt.getTime() / 1000,
      10
    );
    console.log(changedTimestamp, JWTTimestamp);
    return JWTTimestamp < changedTimestamp;
  }

  // False means NOT changed:
  return false;
};
```

This will return "false" if the password has not been changed, or if it was changed before the token was issued, and "true" if the token was issued before the password changed (`JWTTimestamp < changedTimestamp`).

Now, going back to our controller, we can use this to check whether the password changed after the token was issued, and then return a new AppError:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const freshUser = await User.findById(decoded.id);
  if (!freshUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (freshUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  next();
});
```

And that was the last step. If the code can make up to the end of this code, only then `next()` will be executed. And with `next()` we go to the next route handler, which effectively means to grant access to the protected route.

One last thing that we want to do is to put the entire user data onto the request:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const freshUser = await User.findById(decoded.id);
  if (!freshUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (freshUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  // Grant access to protected route:
  req.user = freshUser;
  next();
});
```

> [!NOTE] We will be able to use the logged in user afterwards, because the request "travels" from middleware function to middleware function.

Now, let's test it one last time. For that, we can change the `passwordChangedAt` value to any time after the token was issued. If we then request all the tours, we will get a "401 Unauthorized" error, with the following response body:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 401,
    "status": "fail",
    "isOperational": true
  },
  "message": "User recently changed password! Please log in again",
  "stack": "Error: User recently changed password! Please log in again\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:94:7\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

If we now log in again (after the password last changed) and use the resulting token to request all the tours, we will successfully get the list of tours.

> [!IMPORTANT] With this, we have created a **very sophisticated and complete route protecting algorithm**.

# Lesson 133: Advanced Postman Setup

## Environments

In Postman, there are the **environments**. An environment is like a context in which an app is running and we can then specify variables for each of these environments.

The two environments that make more sense are the ones we have already created for our Express appication: "**development**" and "**production**".

So we can first create our development environment: "dev: natours". In it, the first variable we are going to create is "URL", because that is the most important thing that will change from one environment to another. We can set its value to "http://127.0.0.1:3000/". Just like that, we already have our development environment.

We can also create a "production" environment. In this case, since we do not have a URL yet, so we can just set "natours.io".

Now, we can go ahead and use those environment variables we have just created. For that, we will replace all the URL in the requests by the "URL" variables. For that, we just need to replace the URL by `{{URL}}`. This is basically now be replaced with the variable coming from our environment.

This will allow us to quickly switch between environments for testing.

## Creating variables programmatically

Now, we want to automate the process of getting the token when logging in and signing upa user and pasting it into the "Bearer" header in the protected routes.

For that, we have to go to the "Test" tab in the "Sign Up" resource. There, we will programmatically set an environment variable, for the JWT we receive in the request.

> [!NOTE] In the latest versions of Postman, this feature has been moved to "Post-response scripts".

All we need to do is to use the default "Set an Environment Variable" code snippet, available in the "Snippets" section to the right of the screen.

```javascript
pm.environment.set('variable_key', 'variable_value');
```

Then, we can set `'jwt'` as the `'variable_key'`. For the `'variable_value'` we need to get the token from the response, from `pm.response.json().token`:

```javascript
pm.environment.set('jwt', pm.response.json().token);
```

If test this out now, signing up with a new user. Then, we will see the new environment variable, set with the token we just received in the response.

The next step is to switch to the "Get all Tours" resource, and change the way we use the authorisation:

- First we have to delete the current "Authorization" header.
- Then, we can move to the "Authorization" tab and configure the following:
  - We need to set the "Auth Type" to "Bearer Token"
  - Then, we can use `{{jwt}}` as the value for "Token".

If we now make the request, we will successfuly get all the tours, meaning that the token was successfully sent. In fact, if we go the the "Headers" tab we will be able to see the right token pre-filled.

Now, we can also set the "Post-response script" for the "Login" resource to finish.

# Lesson 134: Authorization: User Roles and Permissions

Up until this point we have implemented **authentication** in our project. However, simply authenticating a user (allowing the user to log in) is not enough. We need **authorisation** as well.

Imagine the action of deleting a tour from our database: not every user should be allowed to do that, even if the user is logged in. **We need to authorise only certain types of users to perform certain actions**. That is exactly what authorisation is: **verifying if a certain user has the rights to interact with a certain resource**.

With a uthorisation what we do is to check if a certain user is allowed to access a certain resource, even if he is loggeed in. So not all the logged in users will be able to perform the same actions in our API. This is a very common scenario that we will have to implement in every app.

So we are going to build another middleware function, this time to restrict certain routes, for instance deleting tours, only for certain users.

It will look like this in our "tourRoutes.js" file, for the `deleteTour` route: First, we will always need to call the `protect()` middleware in order to check if the user is actually logged in. But then, we will also need to call the `restrictTo()` middleware. To this middleware, we will pass in some user roles which will be authorised to interact with this resource. In the case of deleting a tour, it would be the "admin" role:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);

router.route('/tour-stats').get(tourController.getTourStats);

router.route('/monthly-plan/:year').get(tourController.getMonthlyPlan);

router
  .route('/')
  .get(authController.protect, tourController.getAllTours)
  .post(tourController.createTour);
router
  .route('/:id')
  .get(tourController.getTour)
  .patch(tourController.updateTour)
  .delete(
    authController.protect,
    authController.restrictTo('admin'),
    tourController.deleteTour
  );

module.exports = router;
```

Now, we need to add the user roles to our "User" model. So we can move to our "userModel.js" file, and add the "role" property before the "password" in the "userSchema" schema.

The "role" should be of the "String" type, and we will use the "enum" validator in order to only allow ceratin values to be specified:

- "**user**", for general or regular users
- "**guide**", for tour guides
- "**lead-guide**", for lead tour guides
- "**admin**", for administrators

> [!NOTE] Those roles will of course be specific to the application domain. So every application should have their own.

Then, we will also define a "defaul", so we do not have to always specify the type of user we are creating. The "user" is the one we want to be created by default.

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  role: {
    type: String,
    enum: ['user', 'guide', 'lead-guide', 'admin'],
    default: 'user',
  },
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
  passwordChangedAt: Date,
});
```

Then, in our "authController.js" file, we need to include the "role" in ¡nto the "newUser" data in the `signup()` function:

```javascript
// SIGN UP:
exports.signup = catchAsync(async (req, res, next) => {
  // Create the new user:
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
    role: req.body.role,
  });
```

Now we can go ahead and delete all the existing users, because they do not have any role. Then, we can create some new ones.

> [!NOTE] If we want to use the API for this, we will need to comment out the call to the `restrictTo()` middleware, since it is not yet defined.

We can create the following users:

- "jonas", as a regular user (we will not need to specify any role).
- "admin", as an admin (for this one we will need to specify the "admin" role).

We can now uncomment the call to the `restrictTo()` middleware, and we can even pass in multiple roles to it: we want both the "admin" and the "lead-guide" to be able to delete tours:

```javascript
const express = require('express');
const tourController = require('../controllers/tourController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);

router.route('/tour-stats').get(tourController.getTourStats);

router.route('/monthly-plan/:year').get(tourController.getMonthlyPlan);

router
  .route('/')
  .get(authController.protect, tourController.getAllTours)
  .post(tourController.createTour);
router
  .route('/:id')
  .get(tourController.getTour)
  .patch(tourController.updateTour)
  .delete(
    authController.protect,
    authController.restrictTo('admin', 'lead-guide'),
    tourController.deleteTour
  );

module.exports = router;
```

Now, we can go ahead an implement the `restrictTo()` middleware in the "authController.js" file. The problem here is that usually we cannot pass arguments into a middleware function, but in this case we really need to. We can solve this by adding like a "wrapper" function that will then returns the middleware function that we actusally want to create.

We can user the **rest parameters syntax** here (which is new to ES6), and this will create an array of all the arguments that were specified:

```javascript
// RESTRICT ROUTES TO ROLES:
exports.restrictTo = (...roles) => {
  return (req, res, next) => {};
};
```

> [!NOTE] The returned function will get access to the parameters in the wrapper function, because there is a **closure**.

Then, "roles" is an array (in this case it would be `['admin', 'lead-guide']`). So we will grant a user access to a certain route when his role is in the "roles" array that we passed in.

We want to create a new `AppError` when the "roles" array does not include the user role. For that, we can use the `includes()` array method on "roles". The user role can be found in `req.user.role`. And that is because we set the current user to `req.user` by the end of the `protect()` middleware function. And the `protect()` middleware will always run before `restrictTo()`, so by the time `restrictTo()` runs `protect()` will be already completed and will have put the current user on the "request" object.

The new "AppError" will have the status code "403", which stands for "Forbidden".

If the "if" statement is not true (the "roles" array contains the user role)., then we will just call `next()` so we continue to the next step in the middleware stack, which is the `deleteTour()` route handler:

```javascript
// RESTRICT ROUTES TO ROLES:
exports.restrictTo =
  (...roles) =>
  (req, res, next) => {
    // If the received "roles" array does not include the user role, then return an error:
    if (!roles.includes(req.user.role)) {
      return next(
        new AppError('You do not have permission to perform this action', 403)
      );
    }

    // If the "roles" array contains the user role, just call "next":
    next();
  };
```

We can now test this out, first trying to delete a tour with a regular user. If we try to do so, we indeed get a "403 Forbidden" error, with the following error response:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 403,
    "status": "fail",
    "isOperational": true
  },
  "message": "You do not have permission to perform this action",
  "stack": "Error: You do not have permission to perform this action\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:111:9\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:101:3\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

If we now try to delete the tour with the "admin" user, we indeed get a "204 No Content" success message, which is the standard when we delete an item.

> [!NOTE] It is important to notice how important it is how we get the role from the current user (`req.user.role`), from the middleware that ran before. Storing the user into the request, as we did in the `protect()` middleware is crucial for the next step to work. The ID which is encoded in the JWT we receive is what makes our code know whether the user that is trying to perform the action is allowed to it.

# Lesson 135: Password Reset Funtionality: Reset Token

The password reset functionality is pretty standard in most web applications. It usually works like this:

- The user has to provide his email address.
- Then, he will receive a link he can click (provided the email address belongs to an actual user).
- Once the user clicks on the link, that is going to take him to a page where he can set the new password.

Basically, there are two steps:

- In the first one, the user sends a `POST` request to a "forgotPasword" route, only with his email address. This will then create a "reset" token and send it back to the email address that was provided. The "reset" token is just a random token, not a JWT.
- Then, in the second part, the user sends that token from his email along with the new password in order to update it.

So, in our "authController.js" file we will have:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = (req, res, next) => {};

// RESET THE PASSWORD:
exports.resetPassword = (req, res, next) => {};
```

We will also need to implement these two routes in "tourRoutes.js":

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router.post('/signup', authController.signup);
router.post('/login', authController.login);

router.post('/forgotPassword', authController.forgotPassword);
router.post('/resetPassword', authController.resetPassword);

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

We will start by implementing the `forgotPAssword()` controller. It will implement the following steps:

1. Get the user based on the "posted" email.
2. Generate the random "reset password" token.
3. Send the token to the user as an email.

In order to **get the user based on the email**, we will use the `findOne()` method on "User", looking for any match with the given email, which will be in `req.body.email`. Of course, we need to await that, because it is an asynchronous method. So we will also need to make the function "async" (and wrap it in `catchAsync()`):

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });

  // 2. Generate the random "reset password" token:
  //3. Send the token to the user as an email:
});
```

Next, we need to verify if the user exists and, if it does not, we will retun a "404 Not Found" error:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is no user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  //3. Send the token to the user as an email:
});
```

Then, if the user actually exists, we need to **generate the random token**. And for that we are going to create an instance method on the "User", because this has to do with the user data itself.

The password reset token should basically be a random string, but at the same time it does not have to be as cryptographycally strong as the password hash that we created before. So we can just user the `rabdomBytes()` function from the built-in "crypto" module. So first, we have to require this module:

```javascript
const crypto = require('crypto');
const mongoose = require('mongoose');
const validator = require('validator');
const bcrypt = require('bcryptjs');
```

Now, we can actually generate our token, using `crypto.randomBytes()` where we need to specify the number of characters (32), and then convert the result to a hexadecimal string, using the `toString()` method and then specifying the "hex" option:

```javascript
// Instance method: generate a random  password reset token:
userSchema.methods.createPasswordResetToken = function () {
  const resetToken = crypto.randomBytes(32).toString('hex');
};
```

This token is what we are going to send to the user. It is like a "resest" password that the user can then use to create a new real password. Of course, only the user will have access to this token. So, since it is essentially like a password, it means that if a hacker gets access to our database, then it will allow the hacker to gain access to the account by setting a new password. That is why we should avoid storing it in plain text in the database.

So now, we are going to encrypt it. It does not need such a cryptographically strong encryption method, because these reset passsword tokens are a way less dangerous attack vector, so we will use the built-in "crypto" module again. For that, we use the `crypto.createHash()` method, specifying the "sha256" algorithm. Then, we have to sue the `update()` method passing in the variable where the token is stored, sand then use the `digest()` method, again specifying "hex":

```javascript
// Instance method: generate a random  password reset token:
userSchema.methods.createPasswordResetToken = function () {
  // Create the token:
  const resetToken = crypto.randomBytes(32).toString('hex');

  // Encrypt the reset token:
  crypto.createHash('sha256').update(resetToken).digest('hex');
};
```

Then, we will create new fields in our database schema to store this reset token. We need to store the token so that we can then compare it to the token that the user provides. We will add 2 new fields: "passwordResetToken" (string), to store the token itself and "passwordResetExpires" (date), because we want the token to expire after a certain amounto of time, as a security measure:

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  role: {
    type: String,
    enum: ['user', 'guide', 'lead-guide', 'admin'],
    default: 'user',
  },
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
  passwordChangedAt: Date,
  passwordResetToken: String,
  passwordResetExpires: Date,
});
```

We can now user this in pur "createPasswordResetToken" instance method, assigning the result of the encryption to `this.passwordResetToken`, and the current date/time plus 10 minutes (in miliseconds) to `this.passwordResetExpires`:

```javascript
// Instance method: generate a random  password reset token:
userSchema.methods.createPasswordResetToken = function () {
  // Create the token:
  const resetToken = crypto.randomBytes(32).toString('hex');

  // Encrypt the reset token:
  this.passwordResetToken = crypto
    .createHash('sha256')
    .update(resetToken)
    .digest('hex');
  this.passwordResetExpires = Date.now() + 10 * 60 * 1000;
};
```

Then, we also want to return the plain text token, because that is the one we are going to return in the email:

```javascript
// Instance method: generate a random  password reset token:
userSchema.methods.createPasswordResetToken = function () {
  // Create the token:
  const resetToken = crypto.randomBytes(32).toString('hex');

  // Encrypt the reset token:
  this.passwordResetToken = crypto
    .createHash('sha256')
    .update(resetToken)
    .digest('hex');
  this.passwordResetExpires = Date.now() + 10 * 60 * 1000;

  // Return the plain text token:
  return resetToken;
};
```

> [!NOTE] We will send the plain text version by email, and keep the encrypted version in our database. That encrypted version itself is useless to change the password. It is like when we save only the encrypted version of the password to the database.

We can also log the values to the console, so that we can test this out:

```javascript
// Instance method: generate a random  password reset token:
userSchema.methods.createPasswordResetToken = function () {
  // Create the token:
  const resetToken = crypto.randomBytes(32).toString('hex');

  // Encrypt the reset token:
  this.passwordResetToken = crypto
    .createHash('sha256')
    .update(resetToken)
    .digest('hex');

  console.log({ resetToken }, this.passwordResetToken);

  this.passwordResetExpires = Date.now() + 10 * 60 * 1000;

  // Return the plain text token:
  return resetToken;
};
```

Now, we can move to the "authController.js" file and use this. We can store the returned reset token on a "resetToken" variable

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an use with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();

  //3. Send the token to the user as an email:
});
```

But we are not done yet, because what we did was just to modify the data: when we assigned the value to `this.passwordResetExpires` we did not save it to any document. We just modified it, but we now need to save it. For that, we just have to use `user.save()`:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an use with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  user.save();

  //3. Send the token to the user as an email:
});
```

If we now make the request `POST {{URL}}api/v1/users/forgotPassword`, we will get an error, because we are trying to save a document, without specifying all the mandatory data (the fields we marked as required). In order to fix this, we just need to pass in a special option into the `save()` method: `{ validateBeforeSave: false }`. this will deactivate all the validators we set on our schema:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  user.save({ validateBeforeSave: false });

  //3. Send the token to the user as an email:
});
```

If we now make the request `POST {{URL}}api/v1/users/forgotPassword` in Postman, without specifying any email, we will get the expected error ("404 Not Found"):

```json
{
  "status": "fail",
  "error": {
    "statusCode": 404,
    "status": "fail",
    "isOperational": true
  },
  "message": "There is not an user with that email",
  "stack": "Error: There is not an user with that email\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:124:17\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

If we make the request again, but this time adding a valid email in the body ( `{ "email": "hello@jonas.io" }` ), we will not see anything in Postman (because we are not sending back any response), but we will see the reset token logged to the console:

```shell
{
  resetToken: '418249f73feef2a0ce3d07ce8fa5966f9a05134d28b2aca2ad01bef5dee390ab'
} 791b1b77511ed190a720029310aed7b86021f9e4d2736c21fd1f5e4b256a439b
```

And if we take a look at the user in Compass, we will see the "passwordResetToken" and "passwordResetExpires" fields populated:

```json
{
  "_id": {
    "$oid": "66f04a80be936133128cb34f"
  },
  "role": "user",
  "name": "jonas",
  "email": "hello@jonas.io",
  "password": "$2a$12$nFDjFFSMjtcrc.cdj8iGBOGRPxVOEG3EivwplNiSRwNfcj1q7Zezq",
  "__v": 0,
  "passwordResetExpires": {
    "$date": "2024-09-30T17:49:50.948Z"
  },
  "passwordResetToken": "791b1b77511ed190a720029310aed7b86021f9e4d2736c21fd1f5e4b256a439b"
}
```

# Lesson 136: Sending Emails with Nodemailer

Now we need to send the reset token via email to the user. For that, we will use a very popular solution called "**Nodemailer**".

We are going to create an email handler function we can use throughout our application. For that, we will create the "email.js" file in the "utils" folder.

Before doing anything else, we have to install the Nodemailer package, using `npm i nodemailer`. After it is installed, we will be able to see "nodemailer" in the project dependencies:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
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

Now, we can require "nodemailer" in our "email.js" file:

```javascript
const nodemailer = require('nodemailer');
```

Now, we can create the `sendEmail()` function in there, adding some options, such as the recipient's email address, the subject line, the email content, etc.

```javascript
const sendEmail = (options) => {};
```

We have to follow three steps in order to send emails using Nodemailer:

- First up, we need to create a "**transporter**".
- Second, we need to define the options
- In the end, we have to send the email with Nodemailer.

The **transporter** is basically a service that will send the email (because it is not NodeJS which will send the email itself). Something like **GMail**, for example. For GMail, the transporter will be like this:

First we will have to create the transporter. this is the same no matter the service we are using. for that, we will use the `nodemailer.createTranspot()` method, passing in some options in there:

- Service ("Gmail").
- Auth, which is an authentication object, including the user and password. We will configure that stuff in our "config.env" file:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
JWT_EXPIRES_IN=90d

EMAIL_USERNAME=emailaccount
EMAIL_PASSWORD=password
```

> [!NOTE] There are a couple of well-known services that Nodemailer knows how to deal with, so we do not have to configure them manually. They are GMail, Hotmail, Yahoo, etc.

With that, we can set up the transporter:

```javascript
const sendEmail = (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    service: 'GMail',
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  // 3. Send the email
};
```

Then, in order for this to work, we will have to activate the "Less secure app" option in our GMail account.

However, using GMail is not a good idea for a production app, because we can only send 500 emails per day and also we could very quickly be marked as a "spammer". The best-known services to use are "SendMail" and "MailGun".

For now, we are going to use a special development service, which basically fakes to send emails to real addresses but in reality these emails end up trapped in a development inbox, so that we can then look at how they will look later in production. This service is called "Mailtrap". We need to sign up at https://mailtrap.io in order to use it.

Once we have signed up and created our inbox, we can use the data in our "credentials" section to update the username and password our "config.env" file, adding the "host" and "port" (because this is not a pre-defined service in Nodemailer):

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
JWT_EXPIRES_IN=90d

EMAIL_USERNAME=939e9ac1c98b7c
EMAIL_PASSWORD=db5b3ebfc1056f
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=25
```

Now, we have to change options in the transporter definition, in the "email.js" file:

```javascript
const sendEmail = (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  // 3. Send the email
};
```

With this, our transporter is already set up, and we can mov on to the second step, in which we are going to **define some options for the email**:

- "from": we can specify where the email is coming from (our name).
- "to": for the recipients list, we are going to specify one of the options that are passed in as parameters (`options.email`).
- "subject": the subject that will be displayed. We will also use a subject passed in from the "options" object (`options.subject`).
- "text": this will be the email body, and we will also use the text passed in from the "options" object (`options.message`).

```javascript
const sendEmail = (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  const mailOptions = {
    from: 'Curro Padilla <curro@sevilla.hockey>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  // 3. Send the email
};
```

We could also specify the "html" option, which will allow us to format the email body to HTML.

Finally, we can **send the email**. For that, we can use the `sebdMail()` object on the "transporter" element, passing in the "emailOptions" object:

```javascript
const sendEmail = (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  const mailOptions = {
    from: 'Curro Padilla <hola@sevilla.hockey>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  // 3. Send the email
  transporter.sendMail(mailOptions);
};
```

Then, this will return a promise, that we will have to await:

```javascript
const sendEmail = async (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  const mailOptions = {
    from: 'Curro Padilla <hola@sevilla.hockey>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  // 3. Send the email
  await transporter.sendMail(mailOptions);
};
```

Then, we can just export include this function as the default for this module:

```javascript
const nodemailer = require('nodemailer');

const sendEmail = async (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  const mailOptions = {
    from: 'Curro Padilla <hola@sevilla.hockey>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  // 3. Send the email
  await transporter.sendMail(mailOptions);
};

module.exports = sendEmail;
```

Now we can import this "email.js" module in the "authController.js" file:

```javascript
const { promisify } = require('util');
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const sendEmail = require('../utils/email');
```

Then, we can go back to our middleware function and start by defining the "reset URL". Ideally, the user should be able to click on this email and send the request from there. This is going to work later when we build our dynamic website, but we still want to add the URL so that the user can just copy it, to make it easier for him to do the request. For that, we basically have to re-create the same URL structure we write in Postman:`PATCH {{URL}}api/v1/users/resetPassword`, which will then take the token as a parameter: `PATCH {{URL}}api/v1/users/resetPassword/333333`.

We have to change this route, because the method will not be "POST", but "PATCH" (since in the end what we want is to modify the "password" property). We also want to add the parameter ("token"):

```javascript
router.post('/forgotPassword', authController.forgotPassword);
router.patch('/resetPassword/:token', authController.resetPassword);
```

In order to build the "reset URL" we need to start by the protocol (HTTP or HTTPS). we can get that data from our request (`req.protocol`). Then we need to get the host, which also comes from the request (`req.get('host')`). Then, we can add the constant values (`/api/v1/users/resetPassword/`), and then finally, the token, which is `resetToken`:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  user.save({ validateBeforeSave: false });

  //3. Send the token to the user as an email:
  const resetURL = `${req.protocol}//:${req.get(
    'host'
  )}/api/v1/users/resetPassword/${resetToken}`;
});
```

> [!NOTE] Here we are going to send the plain text reset token, and not the encrypted one. We will then, in a next step, compare this with the encrypted one, which is stored in the database.

Then, based on the reset URL, we can create the email message:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  user.save({ validateBeforeSave: false });

  //3. Send the token to the user as an email:
  const resetURL = `${req.protocol}//:${req.get(
    'host'
  )}/api/v1/users/resetPassword/${resetToken}`;

  const message = `Forgot your password? Submit a PATCH request with your password and passwordConfirm to ${resetURL}.\nIf you didn't forgot your password, please ignore this email!`;
});
```

Finally we can send the email, taking into account that `sendEmail()` is an asynchronous function, so we have to await this function. We have to pass in an object with some options ("email", "subject" and "message").

Then, we should as well include a response, so that the request-response cycle finishes:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  user.save({ validateBeforeSave: false });

  //3. Send the token to the user as an email:
  const resetURL = `${req.protocol}//:${req.get(
    'host'
  )}/api/v1/users/resetPassword/${resetToken}`;

  const message = `Forgot your password? Submit a PATCH request with your password and passwordConfirm to ${resetURL}.\nIf you didn't forgot your password, please ignore this email!`;

  await sendEmail({
    email: user.email,
    subject: 'Your password reset token (valid for 10min)',
    message,
  });
});
```

> [!NOTE] For security reasons, we cannot send the reset token in the response, because then everyone could use it to reset the password of any of the users, just knowing their email.

Now, we need to handle a possible error when trying to send the email. But in this case we need to do more than just sending an error message: we need to set back the "passwordResetToken" and "passwordResetExpires" properties. So we cannot just catch the error and send it back to our global error handling middleware. Instead, we will have to add a "try/catch" block:

```javascript
// REQUEST TOKEN FOR RESETTING THE PASSWORD:
exports.forgotPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the "posted" email:
  const user = await User.findOne({ email: req.body.email });
  if (!user) {
    return next(new AppError('There is not an user with that email', 404));
  }

  // 2. Generate the random "reset password" token:
  const resetToken = user.createPasswordResetToken();
  await user.save({ validateBeforeSave: false });

  //3. Send the token to the user as an email:
  const resetURL = `${req.protocol}//:${req.get(
    'host'
  )}/api/v1/users/resetPassword/${resetToken}`;

  const message = `Forgot your password? Submit a PATCH request with your password and passwordConfirm to ${resetURL}.\nIf you didn't forgot your password, please ignore this email!`;

  try {
    // Send the email:
    await sendEmail({
      email: user.email,
      subject: 'Your password reset token (valid for 10min)',
      message,
    });

    // Send back a "success" response:
    res.status(200).json({
      status: 'success',
      message: 'Token sent to email!',
    });
  } catch (err) {
    // Reset "passwordResetToken" and "passwordResetExpires":
    user.passwordResetToken = undefined;
    user.passwordResetExpires = undefined;
    await user.save({ validateBeforeSave: false });

    // Send a new AppError to the error handling middleware:
    return next(
      new AppError(
        'There was an error sending the email. Try again later!',
        500
      )
    );
  }
});
```

We can now try this out, sending the request `POST {{URL}}api/v1/users/forgotPassword`. Then, we get a "200 OK" status, with the following response:

```json
{
  "status": "success",
  "message": "Token sent to email!"
}
```

And we can also check that we received the email in our Mailtrap inbox. We can check that the plain text token in the email body is the same we got logged to the console, and also that the encrypted version stored in the database also matches the encrypted value loged to the console.

# Lesson 137: Password Reset Functionality: Setting New Password

In order to finally reset the user password we wiil follow these steps:

1. Get the user based on the token
2. If the token has not expired, and there is a user, set the new password
3. Update the "changedPasswordAt" property for the current user
4. Log the user in

So we are going to start by **getting the user based on the token**. For that, we need to take into account that what the reset token that is sent in the URL is actually the plain, non-encrypted token. But the one we have in the database is the encrypted one. So we will have to encrypt the received token, so we can then compare it to the one we have in the database.

First, we will need to require the "crypto" package in the "authController.js" file:

```javascript
const crypto = require('crypto');
const { promisify } = require('util');
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const sendEmail = require('../utils/email');
```

In order to encrypt the token, we will need to user `crypto.createHash()` method, passing in the algorithm to it, and then using the `update()` method, passing in the string we want to hash (the token in this case, which is in `req.params.token`). Then, we have to user `digest()` to the result, and specify the "hex" option:

```javascript
// RESET THE PASSWORD:
exports.resetPassword = (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  // 2. If the token has not expired, and there is a user, set the new password
  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
};
```

> [!NOTE] This is exactly the same as we did when we encrypted the origianl one, so we should get the same result.

Now, we have to get the user based on this token, which is the only information we have about him. We will query the database for this token, and it will finally find the user with it. We will use the `findOne()` method on the User model for this. Since `findOne()` is asynchronous, we will need to await its result, and make the `resetPassword()` function asynchronous (and wrap it into `catchAsync()`):

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({ passwordResetToken: hashedToken });

  // 2. If the token has not expired, and there is a user, set the new password
  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
});
```

This should find the suer who has the token we recived in the request URL. But right now we are not taking the token expiration date into consideration. For that, what we need is to check that the "passwordResetExpires" property value is greater than now. And there is a very easy way of doing it in the current database query:

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({
    passwordResetToken: hashedToken,
    passwordResetExpires: { $gt: Date.now() },
  });

  // 2. If the token has not expired, and there is a user, set the new password
  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
});
```

> [!NOTE] `Date.now()` will return a timestamp, but MongoDB will handle the different date formats for us, behind the scenes.

With this query we will at the same time find the user for the token and also check if the token has not expired.

Next up, we want to **send an error if there is no user, or if the token has expired**. In both cases, we will not get anything for the "user". This error will have a "400 Bad Request" status:

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({
    passwordResetToken: hashedToken,
    passwordResetExpires: { $gt: Date.now() },
  });

  // 2. If the token has not expired, and there is a user, set the new password
  if (!user) {
    return next(new AppError('The token is invalid or has expired', 400));
  }

  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
});
```

**If there is actually a user and the reset token has not expired, we will actually set the new password**. The password and also passwordConfirm will come in the request body, so we just need to update the value of the "password" property to `req.body.password`, and "passwordConfirm" to `req.body.passwordConfirm`.

Then, we will also need to delete the reset token and the token expiration date, marking them as "udenfined".

These changes only modify the document, so we need to save it. In this case we want to keep the validators, because we want to confirm that "password" and "passwordConfirm" are equal:

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({
    passwordResetToken: hashedToken,
    passwordResetExpires: { $gt: Date.now() },
  });

  // 2. If the token has not expired, and there is a user, set the new password
  if (!user) {
    return next(new AppError('The token is invalid or has expired', 400));
  }

  user.password = req.body.password;
  user.passwordConfirm = req.body.passwordConfirm;
  user.passwordResetToken = undefined;
  user.passwordResetExpires = undefined;
  await user.save();

  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
});
```

Now we will jump to the last step, which is **logging the user in** (sending the JWT). For that, we can grab the code from the sign in or sign up features (we will refactor that at some point in the future to its own function):

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({
    passwordResetToken: hashedToken,
    passwordResetExpires: { $gt: Date.now() },
  });

  // 2. If the token has not expired, and there is a user, set the new password
  if (!user) {
    return next(new AppError('The token is invalid or has expired', 400));
  }

  user.password = req.body.password;
  user.passwordConfirm = req.body.passwordConfirm;
  user.passwordResetToken = undefined;
  user.passwordResetExpires = undefined;
  await user.save();

  // 3. Update the "changedPasswordAt" property for the current user
  // 4. Log the user in
  const token = signToken(user._id);

  res.status(200).json({
    status: 'success',
    token,
  });
});
```

We can now test this. For that, we will need to request a new reset token, making the request `POST {{URL}}api/v1/users/forgotPassword`.

We will also save the script `pm.environment.set("jwt", pm.response.json().token);` from the Sign Up request in the `PATCH {{URL}}api/v1/users/resetPassword` request, because it needs to store the environment variable as well.

Once we have got the reset password token, we can use it in the `PATCH {{URL}}api/v1/users/resetPassword/XXXX` request, replacing the "XXXX" by the received token.

So, we make the request `PATCH {{URL}}api/v1/users/resetPassword/b29b94458ae63ea4dbb5e25521b95d0f16bc508457a135d41c6e9f2f11e78e58`, with the payload:

```json
{
  "password": "pass4321",
  "passwordConfirm": "pass4321"
}
```

And we get a "200 Success" status, with the following response:

```json
{
  "status": "success",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2ZjA0YTgwYmU5MzYxMzMxMjhjYjM0ZiIsImlhdCI6MTcyODE1MTQxNiwiZXhwIjoxNzM1OTI3NDE2fQ.cbd_BcfQUDkSs_RxrX0yQ2y4GmsignbB2m_bHSKbo0E"
}
```

If we now check the data in Compass, we will see the updated password and that the "passwordResetToken" and "passwordResetExpires" are gone. And we can also check that we can get all the tours using the brand new token.

Of course, if we specify different values for "password" and "passwordConfirm", or inform a password which do not have the minumum length, we will get a validation error. This is the reason we need to **use the `save()` method and not `update()`, because we want to run all the validators and, above all, the "save" middleware**, for example the ones where the passwords are encrypted.

Now, the only thing that is left to do is to **update the value of the "changedPasswordAt" property for the user**. For that, we are going to use middleware in our "userModel.js" file, creating a "pre" hook on "save".

> [!NOTE] We could also include this in the controller, but there will be another place in which we will want to update this date later on, so it is better that it happens automatically.

We want the "passwordChangedAt" property to change only when we change the "password" property. For that we can use the `this.isModified()` method, passing in the name of the property (`'password'`). We can say that if we are not updatint the "password" property, then we want to run the "next" middleware:

```javascript
// Update the "passwordChangedAt" property when we change the password:
userSchema.pre('save', function (next) {
  // Only run this function if we are updating the "password" property:
  if (!this.isModified('password')) return next();
});
```

But what if we are creating a new document? In that case we are setting the password, so we will also set the "paswordChangedAt" property to that moment. We do not want to do that, so we can use the `isNew` method to set a new condition and skip this middleware if we are creating a new document:

```javascript
// Update the "passwordChangedAt" property when we change the password:
userSchema.pre('save', function (next) {
  // Only run this function if we are updating the "password" property or creating a new document:
  if (!this.isModified('password') || this.isNew) return next();
});
```

Then, if we are updating the password, or we are creating a new document, we will just have to set the value of the "passwordChangedAt" property to the current time, and then we call `next()`:

```javascript
// Update the "passwordChangedAt" property when we change the password:
userSchema.pre('save', function (next) {
  // Only run this function if we are updating the "password" property or creating a new document:
  if (!this.isModified('password') || this.isNew) return next();

  // Set the "passwordChangedAt" value:
  this.passwordChangedAt = Date.now();
  next();
});
```

In theory, this should work fine. But in practice sometimes a small problem happens: sometimes, saving to the database is a bit slower than issuing a JWT, making it so that the changed password timestamp is set a little bit after the JWT is created. In those cases, the user will not be able to log in using the token. In order to fix that, we can just substract one second to this timestamp, putting the "passwordChangedAt" one second to the past, which will not be 100% accurate, but will do the trick:

```javascript
// Update the "passwordChangedAt" property when we change the password:
userSchema.pre('save', function (next) {
  // Only run this function if we are updating the "password" property or creating a new document:
  if (!this.isModified('password') || this.isNew) return next();

  // Set the "passwordChangedAt" value:
  this.passwordChangedAt = Date.now() - 1000;
  next();
});
```

Now we can test this in Postman, making both the "/forgotPassword" and "/resetToken" requests. Then, we will get the document updated in Compass:

```json
{
  "role": "user",
  "name": "jonas",
  "email": "hello@jonas.io",
  "password": "$2a$12$BChv0QfSb1YMvVM.An69pO9fpzSWWO/9E/.RPzyH4eIPN24.lkSm6",
  "__v": 0,
  "passwordChangedAt": {
    "$date": "2024-10-07T21:29:54.797Z"
  }
}
```

If we now want to use this token to access a protected route (for instance to get all the tours), it would work because of the "- 1 second" hack we used before.

Like this, we finished our **password reset** functonality, which finishes the authentication and authorisation part of this section.

# Lesson 138: Updating the Current user: Password

Once we have implemented the feature of resetting a password, now we want to allow a logged in user to change his password without having to go though all the password reset process. Like before, we will do this in our authentication controller ("authController.js"):

```javascript
// UPDATE THE PASSWORD
exports.updatePassword = (req, res, next) => {};
```

This password update feature is only for logged in users, but still we need the user to pass in his current password, in order to confirm that the user is who he claims to be.

With that in mind, we can lay out all the steps we will need to follow in order to implement this feature:

1. Get the user from the collection
2. Check if the posted current password is correct
3. If the password is correct, update the password
4. Log the user in (send the JWT)

In order to **get the user from the collection**, we are going to create a new "user" variable, and in there we await the result of `User.findById()`, passing in the id. For that, we need to remember that this `updatePassword` function is for authenticated users, so we will have to go through the "protect" middleware, which already stores the user data into `req.user`. So we can get the id from there.

Besides, we will need to declare the `updatePassword()` function as "async", and wrap it into a "CatchAsync" block.

We will also have to explicitly ask for the "password", because it is excluded from the response (as we defined that in the schema) by default:

```javascript
// UPDATE THE PASSWORD
exports.updatePassword = catchAsync(async (req, res, next) => {
  // 1. Get the user from the collection
  const user = await User.findById(req.user.id).select('+password');

  // 2. Check if the posted current password is correct
  // 3. If the password is correct, update the password
  // 4. Log the user in (send the JWT)
});
```

We need that password, because now we want to compare the one coming in the request with the password stored in the database. For that, we are going to use the instance method `correctPassword()`, which is available on all the documents. It takes in the candidate password first, and then the actual user password.

So, just like before, we want to **raise an error if the current password sent in by the client is not correct**. We have to take into account that the `correctPassword()` instance method is an async function, so we will need to await it:

```javascript
// UPDATE THE PASSWORD
exports.updatePassword = catchAsync(async (req, res, next) => {
  // 1. Get the user from the collection
  const user = await User.findById(req.user.id).select('+password');

  // 2. Check if the posted current password is correct
  if (!(await user.correctPassword(req.body.passwordCurrent, user.password))) {
    return next(new AppError('Your current password is wrong', 401));
  }

  // 3. If the password is correct, update the password

  // 4. Log the user in (send the JWT)
});
```

Then, if the current password is correct, we can actually **change the password**, using the `save()` method so that the validations run, to check that "password" and "passwordConfirm" are equal:

```javascript
// UPDATE THE PASSWORD
exports.updatePassword = catchAsync(async (req, res, next) => {
  // 1. Get the user from the collection
  const user = await User.findById(req.user.id).select('+password');

  // 2. Check if the posted current password is correct
  if (!(await user.correctPassword(req.body.passwordCurrent, user.password))) {
    return next(new AppError('Your current password is wrong', 401));
  }

  // 3. If the password is correct, update the password
  user.password = req.body.password;
  user.passwordConfirm = req.body.passwordConfirm;
  await user.save();

  // 4. Log the user in (send the JWT)
});
```

> [!NOTE] We should not use `findByIdAndUpdate()` instead of `findById()`for two reasons: first, the validation set for "passwordConfirm" will not work, because (refer to the model) `this.password` will not be defined (because behind the scenes Mongoose will not keep the current user in memory). Second, the "pre save" middlewares will not work either (so the password will not be encrypted and also the "passwordChangedAt" timestamp will not be set).

In the last step, we want to log in the user and send the JWT back to the client. This is the fourth time in the entire project that we need to do this, so we can refactor it to its own function.

But the code is not exactly the same everywhere, because sometimes we send the status "200" and then send back the user and in the `signup()`handler we send status "201". So we need our function to keep that in mind: we will create the `createSendToken()` function, which will take in the user (which is where the id lies), the status code and the response (to send the response back to the client). This funcion will be included in the "authController.js" module:

```javascript
// CREATE AND SEND A JWT:
exports.createSendToken = (user, statusCode, res) => {};
```

We can start by grabbing the code from (for example) from the `signup()` function and then replace all the relevant variables:

```javascript
// CREATE AND SEND A JWT:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Send back the response to the client (including the token):
  res.status(statusCode).json({
    status: 'sucess',
    token: token,
    data: {
      user: user,
    },
  });
};
```

We can now replace it everywhere we want to create and send back a token:

**`signup()` function**:

```javascript
// SIGN UP:
exports.signup = catchAsync(async (req, res, next) => {
  // Create the new user:
  const newUser = await User.create({
    name: req.body.name,
    email: req.body.email,
    password: req.body.password,
    passwordConfirm: req.body.passwordConfirm,
    role: req.body.role,
  });

  // Create and send back the token to the client:
  this.createSendToken(newUser, 201, res);
});
```

**`login()` function**:

```javascript
// LOGIN:
exports.login = catchAsync(async (req, res, next) => {
  // Get email and password from the body:
  const { email, password } = req.body;

  // Check that email and password actually exist:
  if (!email || !password) {
    return next(new AppError('Please provide email and password!', 400));
  }

  // Check that the user exists && password is correct:
  const user = await User.findOne({ email }).select('+password');

  if (!user || !(await user.correctPassword(password, user.password)))
    return next(new AppError('Incorrect email or password', 401));

  // If everything is OK, send JWT to client:
  this.createSendToken(user, 200, res);
});
```

**`resetPAssword()` function**:

```javascript
// RESET THE PASSWORD:
exports.resetPassword = catchAsync(async (req, res, next) => {
  // 1. Get the user based on the token
  const hashedToken = crypto
    .createHash('sha256')
    .update(req.params.token)
    .digest('hex');

  const user = await User.findOne({
    passwordResetToken: hashedToken,
    passwordResetExpires: { $gt: Date.now() },
  });

  // 2. If the token has not expired, and there is a user, set the new password
  if (!user) {
    return next(new AppError('The token is invalid or has expired', 400));
  }

  user.password = req.body.password;
  user.passwordConfirm = req.body.passwordConfirm;
  user.passwordResetToken = undefined;
  user.passwordResetExpires = undefined;
  await user.save();

  // 3. Update the "changedPasswordAt" property for the current user -> "pre" hook on "save"

  // 4. Log the user in:
  this.createSendToken(user, 200, res);
});
```

And, finally, the **`updatePassword()` function**:

```javascript
// UPDATE THE PASSWORD
exports.updatePassword = catchAsync(async (req, res, next) => {
  // 1. Get the user from the collection:
  const user = await User.findById(req.user.id).select('+password');

  // 2. Check if the posted current password is correct:
  if (!(await user.correctPassword(req.body.passwordCurrent, user.password))) {
    return next(new AppError('Your current password is wrong', 401));
  }

  // 3. If the password is correct, update the password:
  user.password = req.body.password;
  user.passwordConfirm = req.body.passwordConfirm;
  await user.save();

  // 4. Log the user in (send the JWT):
  this.createSendToken(user, 200, res);
});
```

This finishes our `updatePassword()` function. In order to make it work, we need to implement our route in the user router ("userRoutes.js" file). For that, we will use the `PATCH` method. The route will be called "updateMyPassword" (because it is for the currelntly logged in user), and we will have to use `authController.protect`, to ensure the user is actually logged in (and which will also put the "user" object on our "request" object), and then `authController.updatePassword`:

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router.post('/signup', authController.signup);
router.post('/login', authController.login);

router.post('/forgotPassword', authController.forgotPassword);
router.patch('/resetPassword/:token', authController.resetPassword);

router.patch(
  '/updateMyPassword',
  authController.protect,
  authController.updatePassword
);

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

We can now test this in Postman. First, we have to create the request, and configure:

- The authentication, setting it to "Bearer Token" (then the {{jwt}} opton will be pre-filled automatically).
- The scripts, setting the post-response script in order to update the {{jwt}} environment variable (`pm.environment.set("jwt", pm.response.json().token);`) once we have logged in the user after updating the password.

Once that is done, we first have to log in as a user, making the request `POST {{URL}}api/v1/users/login`, and sending in the email and password in the body. Then, we can make the request to update the password: `PATCH {{URL}}api/v1/users/updateMyPassword`, including the current password, the new password and the password confirm in the body:

```json
{
  "passwordCurrent": "pass1234",
  "password": "pass432102",
  "passwordConfirm": "pass432102"
}
```

If we send it, we will get a "200 OK" status, with the following response:

```json
{
    "status": "sucess",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY3MDUyOWU3Y2ZmYjhmMWI5M2ExMjVmMSIsImlhdCI6MTcyODc1Mjk1MiwiZXhwIjoxNzM2NTI4OTUyfQ.vt4uFynUAEhiF3Xu-1jW3UZHFj1m8x-G9gJFz0CXdl4",
    "data": {
        "user": {
            "role": "admin",
            "_id": "670529e7cffb8f1b93a125f1",
            "name": "curro2",
            "email": "curro2@jonas.io",
            "password": "$2a$12$FDtptHTWC1VFvUgaG51B1e8rmvxJzrQufISqs1NjWfc.FTGyoOVxC",
            "__v": 0,
            "passwordChangedAt": "2024-10-12T17:09:11.341Z"
        }
    }
```

We can check in Compass that the password has actually been updated, and also the "passwordChangedAt" property.

If we now try to use different values for "password" and "passwordConfirm", we get the expected validation error:

```json
{
  "status": "error",
  "error": {
    "errors": {
      "passwordConfirm": {
        "name": "ValidatorError",
        "message": "Passwords are not the same!",
        "properties": {
          "message": "Passwords are not the same!",
          "type": "user defined",
          "path": "passwordConfirm",
          "value": "pass4321023"
        },
        "kind": "user defined",
        "path": "passwordConfirm",
        "value": "pass4321023"
      }
    },
    "_message": "User validation failed",
    "statusCode": 500,
    "status": "error",
    "name": "ValidationError",
    "message": "User validation failed: passwordConfirm: Passwords are not the same!"
  },
  "message": "User validation failed: passwordConfirm: Passwords are not the same!",
  "stack": "ValidationError: User validation failed: passwordConfirm: Passwords are not the same!\n    at Document.invalidate (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/document.js:2788:32)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/document.js:2580:17\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/schematype.js:1273:9\n    at process.processTicksAndRejections (node:internal/process/task_queues:77:11)"
}
```

# Lesson 139: Updating the Current User: Data

Now, we want to allow the currently logged in user to manupulate his user data. We are leaving the domain of authentication and we are moving more to user-related stuff. So, instead of adding this functionality in the authentication controller ("authController.js" file), we will do it in the user one ("userController.js").

In there, we will create the `updateMe()` handler function:

```javascript
// UPDATE MY USER DATA:
exports.updateMe = (req, res, next) => {};
```

> [!NOTE] Later on we will implement the `updateUser()` handler function, but that will be for administrator users to update the data about other users.

We will implement updating the user data in a different route than updating the user password because usually, in a typical web application, this is how it is done.

In order to update the user's data, we will have to:

1. Create an error if the user tries to update the password.
2. Update the user document.

For the fisrt step (**creating an error if the user passes in any data about the password**). For that, first we will need to require "AppError" in the "userController.js" module:

```javascript
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

Then, in our `updateMe()` function, we will have to check if the request body contains data on the "password" or "passwordConfirm" properties, and immediately return with a new "AppError" (status code "400 Bad Request"):

```javascript
// UPDATE MY USER DATA:
exports.updateMe = (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Update the user document:
};
```

We can try this right away. For that, we need two things: first, we need to send back a response (a basic one for the moment):

```javascript
// UPDATE MY USER DATA:
exports.updateMe = (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Update the user document:
  res.status(200).json({
    status: 'success',
  });
};
```

Second, we need to define the route in the user router ("userRoutes.js" document). For this we will also use the `PATCH` verb, and it will have to use `authController.protect` to ensure the user is actually logged in (and which will also put the "user" object on our "request" object), and then `authController.updateMe`:

```javascript
router.patch('/updateMe', authController.protect, userController.updateMe);
```

> [1NOTE] Of course, only authenticated users will be able to update their own data. The user info comes from the "request" object, where it was set by the `protect()` function, which got the id from the JWT (since no one can change the id without knowing the secret, we know that the entire process is secure).

Now we can test this in Postman, for which we will create a new request: `PATCH {{URL}}api/v1/users/updateMe`, for which we will configure the authorization to "Bearer" (and it will get the {{jwt}} environment variable by default).

Then, in the body of the request we could include some value for the "password", so that we force the error we have just created:

```json
{
  "password": "pass1234",
  "name": "Jonas Schmedtmann"
}
```

If we sign up or log in a user and send this request, including the "password", we will get a "400 Bad Request" error, with the expected response body:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 400,
    "status": "fail",
    "isOperational": true
  },
  "message": "This route is not for password updates. Please use \"/updateMyPassword\" instead",
  "stack": "Error: This route is not for password updates. Please use \"/updateMyPassword\" instead\n    at exports.updateMe (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/userController.js:25:7)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:104:3\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

So this part is already tested. We can also test that we need to be authenticated. For that, we can remove the option in the "Authentication" tab of the request in Postman, selecting "No Auth". If we now make the request, we will get a
"401 Unauthorized" error, with the following response body:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 401,
    "status": "fail",
    "isOperational": true
  },
  "message": "You are not logged in! Please log in to get access.",
  "stack": "Error: You are not logged in! Please log in to get access.\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:78:7\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/catchAsync.js:3:5\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)\n    at Function.handle (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:175:3)\n    at router (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:47:12)\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at trim_prefix (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:328:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:286:9\n    at Function.process_params (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:346:12)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/index.js:280:10)"
}
```

We can now continue updating the user document. We could do it with `user.save()` just like before, getting the user, updating the properties and by the end saving the document. The problem with that is that there are some fields that are required and we are not updating and then because of that we can get some errors.

We will force those errors by implementing this solution (this involves making the `updateMe()` function async and wrapping it into a `catchAsync()` block:

```javascript
// UPDATE MY USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Update the user document:
  const user = await User.findById(req.user.id);
  user.name = 'Jonas';
  user.save();

  res.status(200).json({
    status: 'success',
  });
});
```

We can make the request now (requesting to update just the "name" property), but we will get a validation error, because "passwordConfirm" is a required value we are not passing in.

So the `save()` method is not really the correct option in this case. Instead, what we should use is `findByIdAndUpdate()`, since now we are not dealing with passwords but with non-sensitive data such as names and emails.

Into `findByIdAndUpdate()` we will have to pass in not only the id (`req.user.id`), but also the data that should be updated and some options:

- `new: true`, so that we return the new object,
- `runValidators: true`, because we want Mongoose to validate our document, for example if we specified an invalid email address.

For the data we want to update, we could simply have put `req.body`, but we actually do not want to change everything that comes in the body (for instance we do not want the user to change his own "role", or his "resetToken"). So we need to be sure that the object that is passed in only contains "name" and "email" (those are the only fields we are allowing the user to update for now).

> [!NOTE] Later on we might add some more fields that are editable from the user, such as his profile image.

So we need to filter the body so that in the end it only contains "name" and "email" and nothing else. For that, we will create a new variable ("filteredBody") and then we will create the `filterObj()` function to which we will pass in the `req.body` and an argument for each of the fields we want to keep in the object.

The `updateMe()` function would look like this:

```javascript
// UPDATE MY USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Update the user document:
  const filteredBody = filterObj(req.body, 'name', 'email');
  const updatedUser = await User.findByIdAndUpdate(req.user.id, filteredBody, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
  });
});
```

Now, it is time to implement the `filterObj()` function in the user controller ("userController.js" file). This function will get the object and rest parameters for all the required fields (this will return an array with all the parameters we pass in after the first one).

What we need to do now is to loop through the object, and for all of the properties, check if it is one of the allowed fields and, if it is, simply add it to a new object that we will then return in the end.

We will use `Object.keys()` for the object we passed in in order to loop though the objects's properties. This will return an array containing all the key names and, on it, we can use a `forEach()` loop.

```javascript
// Filter Object function:
const filterObj = (obj, ...allowedFields) => {
  const newObj = {};
  Object.keys(obj).forEach((el) => {
    if (allowedFields.includes(el)) newObj[el] = obj[el];
  });

  return newObj;
};
```

This should now work. All we need to do now is to send the updated user back in the response:

```javascript
// UPDATE MY USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Filter out unwanted field names:
  const filteredBody = filterObj(req.body, 'name', 'email');

  // 3. Update the user document:
  const updatedUser = await User.findByIdAndUpdate(req.user.id, filteredBody, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
    data: {
      user: updatedUser,
    },
  });
});
```

We cannow test this, making the request `PATCH {{URL}}api/v1/users/updateMe`, and trying to update the "name" and "role" of the logged in user:

```json
{
  "name": "Jonas S.",
  "email": "test2@jonas.io",
  "role": "admin"
}
```

When we send the request, we get a "200 OK" status, with the following response:

```json
{
  "status": "success",
  "data": {
    "user": {
      "role": "user",
      "_id": "670bf7f35e06634434eec9dd",
      "name": "Jonas S.",
      "email": "test2@jonas.io",
      "__v": 0
    }
  }
}
```

Meaning that the "role" was actually filtered out, and only the "name" and "email" were updated.

# Lesson 140: Deleting the Current User

After updating, we are now allowing the user to delete his account. When a user decides to delete his account, we actually do not delete his document from the database, but instead we just set the account as "inactive". So that the user may at dome point in the future re-activate his account and so we also can access the account in the future even if, officially, it has been deleted.

So in order to implement this, first we have to create a new property in our user schema (in the "userModel.js" file). It will be called "active", which should be of the type "Boolean", ant "true" by default (any user that is created new is of course active).

We do not want to show this in the output, because we want to hide this implementation detail from the user, so we will add the "select" property and set it to "false":

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: String,
  role: {
    type: String,
    enum: ['user', 'guide', 'lead-guide', 'admin'],
    default: 'user',
  },
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
  passwordChangedAt: Date,
  passwordResetToken: String,
  passwordResetExpires: Date,
  active: {
    type: Boolean,
    default: true,
    select: false,
  },
});
```

So, in order to delete a user, all we need to do is to set this "active" flag to "false". So we will create a function in the user controller ("userController.js" file) for that. This function will be an asynchronous one, because we already know that we are going to update the user.

The first step will be to use `User.findByIdAndUpdate()`. This function will only work for logged in users, so the user id will be conveniently stored at `req.user.id`. The data we want to update is "active", and we want to set it to "false":

```javascript
// DELETE THE CURRENT USER:
exports.deleteMe = catchAsync(async (req, res, next) => {
  // Update the "active" property for the current user:
  await User.findByIdAndUpdate(req.user.id, { active: false });
});
```

Then, we will need to send back a response, using the "204 No Content" status code, making it so that we will not see the response in Postman. But we will still send it, as a good practice. The response status will be "success", and we will not send any data:

```javascript
// DELETE THE CURRENT USER:
exports.deleteMe = catchAsync(async (req, res, next) => {
  // Update the "active" property for the current user:
  await User.findByIdAndUpdate(req.user.id, { active: false });

  res.status(204).json({
    status: 'success',
    data: null,
  });
});
```

Now, we have to add this to the user router, in the "userRoutes.js" file. This route will be pretty similar to the one for updating the current user, but using the "DELETE" HTTP method instead of "PATCH":

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// Routes:
const router = express.Router();

router.post('/signup', authController.signup);
router.post('/login', authController.login);

router.post('/forgotPassword', authController.forgotPassword);
router.patch('/resetPassword/:token', authController.resetPassword);

router.patch(
  '/updateMyPassword',
  authController.protect,
  authController.updatePassword
);

router.patch('/updateMe', authController.protect, userController.updateMe);
router.delete('/deleteMe', authController.protect, userController.deleteMe);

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

> [!NOTE] We are not going to delete the user to the database but, as long as the user is not accessible anywhere, then it is still OK to use the "DELETE" HTTP method.

We can try this out. For that, we have to create the request on Postman: `DELETE {{URL}}api/v1/users/deleteMe`, and setting the "Auth type" to "Bearer token" (which will automatically get the token from the `{{jwt}}` environment variable).

In order to test this, we just need to make the `DELETE {{URL}}api/v1/users/deleteMe` request, without having to pass in anything in the body. If we send the request, we will get a "204 No Content" status, with an empty response body. If we now request all the users, or query them in Compass, we will see that the logged in user (test@jonas.io) is already deactivated:

```json
{
  "_id": {
    "$oid": "670bf7f35e06634434eec9dd"
  },
  "role": "user",
  "name": "Jonas S.",
  "email": "test2@jonas.io",
  "password": "$2a$12$Qd8JuWq0H37QyFU.8yWv8e2pn8VZAUWMIOT409rLKesKeXXQJNmvi",
  "__v": 0,
  "active": false
}
```

As a last step, we do not want to show the inactive users when wet the list of all the users (request `GET {{URL}}api/v1/users`). For that, we are going to use **query middleware**. Query middleware fits perfectly here because here we can add a step before any other query we are doing then somewhere in our application.

For that, we have to move to our user model ("userModel.js" file) and add that middleware there. We need a "pre" hook that will be executed before every query (we will use "find" for that).

This "pre" hook will run a regular function (because otherwise we will not have access to the `this` keyword, or it will not have the expected value, which is the current query):

```javascript
// Filter out the inactive users:
userSchema.pre('find', function (next) {});
```

In fact, we really want this to apply to every query that starts with "find", "findAndUpdate", "findAndDelete", etc... So we need to pass in a regular expression to the middleware: `/^find/` instead of `'find`:

```javascript
// Filter out the inactive users:
userSchema.pre(/^find/, function (next) {});
```

Now, what we want to do is to add something to every "find%" query, which is that we only want to find documents that have the "active" property set to "true":

```javascript
// Filter out the inactive users:
userSchema.pre(/^find/, function (next) {
  // Only find documents with the "active" property set to "true":
  this.find({ active: true });
  next();
});
```

Actually, it is better to change this a bit, saying that we want to find the documents that do not have the "active" property set to "false". Otherwise, those documents that do not have a value for "active" (although they are active by default) will not be returned:

```javascript
// Filter out the inactive users:
userSchema.pre(/^find/, function (next) {
  // Only find documents with the "active" property set to "true":
  this.find({ active: { $ne: false } });
  next();
});
```

So if we now make the `GET {{URL}}api/v1/users` request in Postman, we will no longer get the inactive user (test@jonas.io).

# Lesson 141: Security Best Practices

What we have done so far is to secure our application and our users's data as good as possible. Now we are going to summarise all the good practices we have already implemented and other still pending.

For that, we are going to look at some common attacks and will review some ways to prevent them:

## Compromised database

First, we have the event of a **compromised database**, meaning that **an attacker gained access to our database**. Of course, this is an extremely severe problem but, in order to prevent even more severe problems, **we must always encrypt passwords and password reset tokens**, just as we have already done. This way, the attacker cannot steal our user passwords and also cannot reset them.

Solution:

- We have used "bcrypt" to encrypt our user passwords, and "crypto" (SHA 256) to encrypt the password reset tokens.

## Brute Force Attacks

In **brute force attacks**, the **attacker tries to guess the password by trying millions and millions of random passwords until they find the right one**.

Solutions:

- First, we can make the login really slow. The "bcrypt" package that we are using actually does that.
- The second strategy is to implement **rate limiting**, which limits the number of requests coming from one single IP. We will implement this later on.
- We can also implement a **maximum number of login attempts for aeach user**.

## Cross-site Scripting Attacks (XSS)

Here, **the attacker tries to inject scripts into our page to run his malicious code**. On the client side, this is specially dangerous because it allows the attacker to read the local storage, which is the reason we should never store the JWT in there.

Solutions:

- Store the JWT in an HTTPOnly cookie. That makes it so that the browser can only receive and send the cookie, but not access to its content or modify it in any way.
- On the backend side, in order to prevent XSS attacks, we should **sanitize user input data**.
- We can also **set some special headers** which make these attacks a way more difficult to happen. Express does not come with these best practices out of the box, so we are going to use middleware to set all these special headers.

## Denial-of-Service (DOS) Attcks

In DOS attacks, **the attacker sends so many requests to a server that it breaks down and the application becomes unavailable**.

Solutions:

- Again, implementing **rate-limiting** is a good solution for this.
- We can also limit the amount of data that can be sent in the body of a `POST` or `PATCH` request.
- We should avoid using the so called "evil regular expressions" in our code. These are just regular expressions that take in exponential time to run for non-matching inputs. They can be exploited to bring our entire application down.

## NoSQL Query Injection Attacks

Query injection happens when **an attacker, instead of inputting valid data, injects some query in order to create query expressions that are going to translate to "true" for example to be logged in even without providing a valid username or password**.

Solutions:

- It is a good strategy to use **Mongoose**, because a good schema forces each value to have a well defined data type, which then effectively makes this type of attack more difficult to execute.
- However, it is still a good idea to **sanitize input data** just to be sure.

## Best Practices and Suggestions

There are some best practices and suggestions on how to improve the authorisation and authentication mechanisms that we implemented:

- **Always use HTTPS**: in a production application, all communication between the server and client need to happen over HTTPS. Otherwise, anyone can listen to the conversation and steal our JWT.
- **Always create random password reset tokens**, not generated after dates or something like that, because they are effectively passwords and they should be treated as that. Besides, we should always give them expiry dates.
- **Deny JWT after the user password changes**: we basically revoke the token as soon as the user changes his password.
- **Never commit a configuration file to a version control like Git**. For example, the "config.env" file in our project. In fact, we should even upload it anywhere, because this kiinfd of files contain the most sensitive data of the entire application.
  For example, if someone gets access to our JWT secret, our entire authentication process is compromised.
- Whenever there is an error, **do not send the entire error trace to the client**. The stack trace could give the attacker some valuable insights into our system.
- **We can use the `csurf` package to prevent Cross-Site Request Forgery attacks**. This is an attack that forces the user to execute unwanted actions on a web application in which they are currently logged in.
- We can **request the user to re-authenticate before performing a high-value action**, like for example making a payment or deleting something.
- **Implement a blacklist of untrusted JWT**. We do not have a way of logging users out of the application if they show some malicious activity, but what we can do is to create a list of untrusted tokens that are then validated after each request.
- **Confirm the user email address after an account is first created**. Basically by sending a link to the user's email, like any real apps actually do.
- A cool feature that many web applications have is the concept of **refresh tokens**, which is basically to "remember" users or to keep them logged forever or until they log out. Our current implementation makes it so that the user has to log in again after the JWT expires but, with refresh tokens that is no longer necessary.
- **Implement two-factor authentication (2FA)**. With 2FA, after logging into the application, the user needs to follow a second action to really get authenticated. Typically it is to insert a code sent via text message to the user's mobile phone.
- **Prevent "parameter pollution"**. For example, try to insert two field parameters into the query string that searches for all tours. If we do that, we will find that we get an error because our application is not prepared for that. The atackers try to exploit these kind of weaknesses to crash applications.

# Lesson 142: Sending JWT via Cookie

The JWT should be stored in a secure HTTPOnly cookie. But right now we are just sending the token as a plain string in the JSON response.

In our code we are sending the token to the client in the `createSendToken()` function in the "authController.js" file, where we refactored the code for creating, signing and sending the token in the response body:

```javascript
// CREATE AND SEND A JWT:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Send back the response to the client (including the token):
  res.status(statusCode).json({
    status: 'sucess',
    token: token,
    data: {
      user: user,
    },
  });
};
```

A cookie is just a small piece of text that a server can send to clients. Then, when the client receives a cookie, it will automatically store it and send it back along with all future requests to the same server.

> [!NOTE] A browser automaticaly stores a cookie that it receives and sends it back with all future requests to the server where it came from.

In order to send a cookie, all we have to do is to attach it to the response object, using `res.cookie()`. Then, all we have to do is to specify the name of the cookie, its value and a couple of options for the cookie:

```javascript
// CREATE AND SEND A JWT:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Send a cookie with the token:
  res.cookie('jwt', token, {});

  // Send back the response to the client (including the token):
  res.status(statusCode).json({
    status: 'sucess',
    token: token,
    data: {
      user: user,
    },
  });
};
```

- The first option we are going to specify is "**expires**": this "expires" property will make it so that the client will delete the cookie after it has expired. So we can set the expiration date just as we set in the JWT.

  We can create a new variable for that, because the "jsonwebtoken" package can work with the already specified format (`JWT_EXPIRES_IN=90d`), but JS needs a real number. So in the "config.env" file we can specify something like: `JWT_COOKIE_EXPIRES_IN=90`:

  ```javascript
  NODE_ENV=development
  PORT=3000
  DATABASE=mongodb+srv://fcopadilla:<PASSWORD>@cluster0.y46cjve.mongodb.net/natours?retryWrites=true&w=majority&appName=Cluster0
  DATABASE_LOCAL=mongodb://localhost:27017/natours
  DATABASE_PASSWORD=kXJr24hVuU8SH8UJ

  JWT_SECRET=nEMGzCB1koa6u69yYuTBHWnj8rwnpn6T
  JWT_EXPIRES_IN=90d
  JWT_COOKIE_EXPIRES_IN=90

  EMAIL_USERNAME=939e9ac1c98b7c
  EMAIL_PASSWORD=db5b3ebfc1056f
  EMAIL_HOST=sandbox.smtp.mailtrap.io
  EMAIL_PORT=25
  ```

  This way, we will be able to make calculations to it, because we will need to conver it into miliseconds (the cookie should expire 90 days after being created):

  ```javascript
  // CREATE AND SEND A JWT:
  exports.createSendToken = (user, statusCode, res) => {
    // Create and sign the JWT:
    const token = signToken(user._id);

    // Send a cookie with the token:
    res.cookie('jwt', token, {
      expires: new Date(
        Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000
      ),
    });

    // Send back the response to the client (including the token):
    res.status(statusCode).json({
      status: 'sucess',
      token: token,
      data: {
        user: user,
      },
    });
  };
  ```

- The next option will be the "**secure**" option: we will set it to "true" and like this, the cookie will only be sent on an encrypted connection (when we are using "HTTPS").

  ```javascript
  // CREATE AND SEND A JWT:
  exports.createSendToken = (user, statusCode, res) => {
    // Create and sign the JWT:
    const token = signToken(user._id);

    // Send a cookie with the token:
    res.cookie('jwt', token, {
      expires: new Date(
        Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000
      ),
      secure: true,
    });

    // Send back the response to the client (including the token):
    res.status(statusCode).json({
      status: 'sucess',
      token: token,
      data: {
        user: user,
      },
    });
  };
  ```

- Finally, we will set the "**httpOnly**" variable to "true", meaning that the cookie could not be accessed or modified in any way by the browser. This is important in order to prevent the XSS aatacks.

  ```javascript
  // CREATE AND SEND A JWT:
  exports.createSendToken = (user, statusCode, res) => {
    // Create and sign the JWT:
    const token = signToken(user._id);

    // Send a cookie with the token:
    res.cookie('jwt', token, {
      expires: new Date(
        Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000
      ),
      secure: true,
      httpOnly: true,
    });

    // Send back the response to the client (including the token):
    res.status(statusCode).json({
      status: 'sucess',
      token: token,
      data: {
        user: user,
      },
    });
  };
  ```

With `res.cookie()`, the cookie will be sent along with the response. If we tried to send this back, it would not work, because we are not using HTTPS. Because of the `secure: true` property, the cookie will not be created and sent to the client. We will only want to activate this part in production. For that, can separate the entire options object into a separate variable ("cookieOptions"). Then, we can set the "secure" property only if we are in the production environment:

```javascript
// CREATE AND SEND A JWT VIA COOKIE:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Create an object for the cookie options:
  const cookieOptions = {
    expires: new Date(
      Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000
    ),
    httpOnly: true,
  };

  // If we are in production, add the "secure" property:
  if (process.env.NODE_ENV === 'production') cookieOptions.secure = true;

  // Send a cookie with the token:
  res.cookie('jwt', token, cookieOptions);

  // Send back the response to the client (including the token):
  res.status(statusCode).json({
    status: 'sucess',
    token: token,
    data: {
      user: user,
    },
  });
};
```

Now, only when we are in production we will get the "secure" option set to `true`.

We can now test this in Postman, by signing up a new user. If we do so, we get the expected result ("201 Created"), with the expected response body. But this time we get the "jwt" cookie in the "Cookies" tab as well, in which we can see the JWT value, the domain and path, the expiration date set to 90 days after the sign up, the "HttpOnly" attribute set to `true`, and the "Secure" attribute set to `false`.

One last thing we can do to the `createSendToken()` function is to get rid of the password we are sending back in the response body. In our schema, we have already defined it as `select: false` so that it will not show up when we query all the users. But in this case it comes from creating a new document and that is why we see it in the response.

In order to fix this, all we have to do is to set `user.password` to "undefined" after the cookie is created and before the response is sent back to the client:

```javascript
// CREATE AND SEND A JWT VIA COOKIE:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Create an object for the cookie options:
  const cookieOptions = {
    expires: new Date(
      Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000
    ),
    httpOnly: true,
  };

  // If we are in production, add the "secure" property:
  if (process.env.NODE_ENV === 'production') cookieOptions.secure = true;

  // Send a cookie with the token:
  res.cookie('jwt', token, cookieOptions);

  // Set "user.password" to "undefineed" so that the password is not sent along with the response:
  user.password = undefined;

  // Send back the response to the client (including the token):
  res.status(statusCode).json({
    status: 'sucess',
    token: token,
    data: {
      user: user,
    },
  });
};
```

If we now sign up a new user in Postman, we will get a response body without the user password on it. And the cookie is still of course there.

> [!NOTE] The name is the unique identifier of the cookie. This way, if we try to sign up or log in several users, the newer cookies will overwrite the older ones and only the latest cookie will be kept by the client.

# Lesson 143: Implementing Rate Limiting

With rate limiting we want to prevent the same IP from making too many requests to our API. This will help us preventing attacks like DoS or "Brute Force Attacks".

The rate limiting will be implemented as a **global middleware function**. What the rate limiter will do is to count the number of requests coming from one IP and then, when there are too many requests, block these requests.

As global middleware, we will implement this in the "app.js" file. The rate limiter we will use is a NPM package called "express-rate-limit". In order to install it, we need to write the following command in the Terminal:

```shell
npm i express-rate-limit
```

Once it is installed, we will be able to see the dependencies in the "package.json" file:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-rate-limit": "^7.4.1",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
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

After installing the package, we can require it in our "app.js" file:

```javascript
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
```

In order to implement the rate limiting feature, we will start by creating a **limiter**. We do that by calling the `rateLimit()` function we have just created. `rateLimit()` is a function that receives an object of options, in which we can define how many requests per IP we are going to allow in a certain amount of time. For that, we can specify the "max" and (time) "windowMs" properties:

- The "max" property defines the maximim number of requests we want to allow in the specified time window.
- The "windowMs" property defines the amount of time in miliseconds for the time window.

If, for example, we wanted to define a rate limit of 100 requests from the same IP per hour, we would need to use define the limiter as follows:

```javascript
// GLOBAL MIDDLEWARE:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

const limiter = rateLimit({
  max: 100,
  window: 3600000; // 1 hour in miliseconds
})

app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

If that limit is crossed by a certain IP, they will get back an error message, which we can specify in the options object as well:

```javascript
// GLOBAL MIDDLEWARE:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});

app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

> [!NOTE] We will have to find a balance between safety and functionality, when it comes to find the right limiter for our application.

This limiter we have created is basically a middleware function. So `rateLimit()` is a function which will, based on our object, create a middleware function which we now can use using `app.use` as we have already done before. We could simply use `app.use(limiter)`, but what we actually want is to basically limit access to our API route. For that, we can write `app.use('/api', limiter)`. This will affect all the routes that start with "/api":

```javascript
// GLOBAL MIDDLEWARE:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

app.use(express.json());
app.use(express.static(`${__dirname}/public`));

app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

We can test this, for example requesting to get all tours. When we complete the request and get the result in Postman, we can notice three new headers:

- "**X-RateLimit-Limit**": the defined rate limit.
- "**X-RateLimit-Remaining**": the number of requests from the client IP that are still left from the rate limit.
- "**X-RateLimit-Reset**": the timestamp of the time when the rate limit "counter" will be reset.

If in between this our app is restarted, we will start counting from the beginning again.

We can force the app to show the error message, for instance reducing the "max" attribute value to 3, and making 4 requests in a row (within 1 hour). Then, on the fourth request, we will get a "429 Too many requests" status error, with the defined message in the response body.

# Lesson 144: Setting Security HTTP Headers

We are going another NPM package in order to set a couple of really important HTTP security headers. To set these headers we will use a **middleware function**, which will come again from an NPM package called "Helmet".

In order to install it, we have to execute the following command in the Terminal:

```shell
npm i helmet
```

Once it has been installed, we will be able to see the dependencies in the "package.json" file:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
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

> [1NOTE] "Helmet" is kind of an standard in Express development, because Express do not come with all these security best practices out of the box.

Once the package is installed, we have to require it in the "app.js" file:

```javascript
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
```

In order to use Helmet, we just need to add `app.use(helmet())`. This will produce the middleware function.

> [!NOTE] In `app.use()` we always need to use a function, not a function call. And this will then return a function, that is going to be sitting there until it is called.

It is best to use Helmet early in the middleware stack, so the security headers are sure to be set.

```javascript
// GLOBAL MIDDLEWARE:

// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json());

// Seerving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

We can also limit the amount of data that comes in in the body. For that, we can pass in an options object to `json()`, specifying a "limit" (in kb, Mb, ...). If we get something larger that, it will be rejected.

```javascript
// GLOBAL MIDDLEWARE:

// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Seerving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

We can now see the headers added bu Helmet, making a request in Postman. There are new headers, that the browser will understand and can act on them.

Helmet is actually a collection of middlewares. Some of them are active by default, but we can turn the rest of them if we need them.

# Lesson 145: Data Sanitization

We are going to use two more packages in order to improve the security of our application, performing data sanitization. Data sanitization means to clean all the data that comes into our application from malicious code (code that is trying to attack our application).

This time, we are trying to defend from two types of attacks:

- NoSQL query injection.
- Cross-site scripting (XSS) attacks.

We are going to do this after the body parser, which is were we read our data. So first we read the data, and then we will clean it.

In order to illustrate how important it is to defend ourselves from these types of attacks, we will simulate a NoSQL query injection attack. For that, we will try to login as someone even without knowing his email address in Postman, only knowing his password. We will do the request `POST {{URL}}api/v1/users/login`, with the following body:

```json
{
  "email": { "$gt": "" },
  "password": "pass1234"
}
```

When sending the request, **we will be logged in as the "admin" user**:

```json
{
  "status": "sucess",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2ZjA0ZDI0YTg5NTA3MzM4ZDBjM2RhYSIsImlhdCI6MTczMTg2ODcxMiwiZXhwIjoxNzM5NjQ0NzEyfQ.4YFhyY-X9htpgDXsZn3FVDcSAkYVXs8wZwTTzF9HPAQ",
  "data": {
    "user": {
      "role": "admin",
      "_id": "66f04d24a89507338d0c3daa",
      "name": "admin",
      "email": "admin@jonas.io",
      "__v": 0
    }
  }
}
```

> [!NOTE] This way we can log in into the application only knowing the password of one user. And it is not that difficult to access a bank of common passwords used on most applications.

The request works because `{ "$gt": "" }` is always true. Indeed, if we filter by this in Compass, it will return all the users.

To protect us against this attack, we can install yet another package: "express-mongo-sanitize". We do so by executing the following command on the Terminal:

```shell
npm i express-mongo-sanitize
```

In order to protect against XSS attacks, we will need to install a package called "xss-clean":

```shell
npm i xss-clean
```

Once installed, we will be able to see them in our "package.json" file:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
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

Then, we will have to require both packages:

```javascript
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const expressSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
```

First, we are going to implement the middleware for protection against NoSQL query injection. For that, we will use the `app.use(mongoSanitize())` function which then will return a middleware we can use. And this is enough to prevent us from the type of attack we saw before. What this middleware does is to look at the request body, the request query string and also at `request.params` and it will filter out all the "$" and dots (because that is how MongoDB operators are written):

```javascript
// GLOBAL MIDDLEWARE:

// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Data sanitization against NoSQL query injection:
app.use(mongoSanitize());

// Data sanitization against cross-site scripting (XSS) attacks:

// Seerving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

If we now try to make the request we did before again, we will get a "500 Internal Server Error" error because it cannot cast the value "{}":

```json

    "status": "error",
    "error": {
        "stringValue": "\"{}\"",
        "valueType": "Object",
        "kind": "string",
        "value": {},
        "path": "email",
        "reason": null,
        "name": "CastError",
        "message": "Cast to string failed for value \"{}\" (type Object) at path \"email\" for model \"User\""
    },
    "message": "Cast to string failed for value \"{}\" (type Object) at path \"email\" for model \"User\"",
    "stack": "CastError: Cast to string failed for value \"{}\" (type Object) at path \"email\" for model \"User\"\n    at model.Query.exec (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/query.js:4498:21)\n    at Query.then (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/mongoose/lib/query.js:4592:15)\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

Now we can create the middleware for protecting us against XSS attacks. For that, we have to use `app.use(xss())`. This will clean any user input from malicious HTML code:

```javascript
// GLOBAL MIDDLEWARE:

// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Data sanitization against NoSQL query injection:
app.use(mongoSanitize());

// Data sanitization against cross-site scripting (XSS) attacks:
app.use(xss());

// Serving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

Let's imagine an attacker tries to insert some malicious HTML code with JS code attached to it. That will then later be injected into our HTML site and create some damage. Whit this middleware we prevent that by converting all these HTML symbols. The MongoDB validation itsel is already a very good protection against XSS because it will not allow any "crazy" stuff to go into our database as long as we use it correctly.

We can test this middleware by trying to sign up a new user with some HTML code in the request body. For that, we will make the request `POST {{URL}}api/v1/users/signup`, with the following body:

```json
{
  "email": "tester@jonas.io",
  "password": "pass1234",
  "passwordConfirm": "pass1234",
  "name": "<div id= 'bad-code'>Name</div>"
}
```

If we send the request, we will get "200 Success", but all the HTML symbols have been converted to plain text:

```json
{
  "status": "sucess",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY3M2E0MTFiNTA5Zjk4ZDNjMWE1MDZjZiIsImlhdCI6MTczMTg3MTAwMywiZXhwIjoxNzM5NjQ3MDAzfQ.pW7RIGVzkftZ0lL28Mwk_aU911GE0KljBLqMNJx70Xo",
  "data": {
    "user": {
      "role": "user",
      "active": true,
      "_id": "673a411b509f98d3c1a506cf",
      "name": "&lt;div id= 'bad-code'>Name&lt;/div>",
      "email": "tester@jonas.io",
      "__v": 0
    }
  }
}
```

# Lesson 146: Preventing Parameter Pollution

In order to prevent parameter pollution, we will use yet another NPM package. Before installing the package, we can take a look at the error.

For that, we can go to Postman, login with the "admin" user for instance and then get all tours. Then, we can try to add some parameters to the query string, for instance sorting by duration and again by price (that does not make much sense, because we are prepared to accept just one "sort" parameter): `GET {{URL}}api/v1/tours?sort=duration&sort=price`. If we send the request, we will get a "500 Internal Server Error" error, with the following response body:

```json
{
  "status": "error",
  "error": {
    "statusCode": 500,
    "status": "error"
  },
  "message": "this.queryString.sort.split is not a function",
  "stack": "TypeError: this.queryString.sort.split is not a function\n    at APIFeatures.sort (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/apiFeatures.js:24:44)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/tourController.js:19:6\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/utils/catchAsync.js:3:5\n    at Layer.handle [as handle_request] (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/layer.js:95:5)\n    at next (/Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/node_modules/express/lib/router/route.js:149:13)\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:121:3\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

The error comes because in the `sort()` function in the "apiFeatures.js" file, Express expects a string that it will then "split" but, since we requested 2 different "sorts", it parsed it as an array with the 2 values: "duration" and "price" (and `split()` only works for strings).

This is a typical problem that attackers may make use of. In order to avoid this, we are going to use a midleware which will simply remove these duplicates.

For that, we will install the "hpp" NPM package ("hpp" stands for HTTP Parameter Pollution):

```shell
npm i hpp
```

Once it is installed, we can check it out in our "package.json" file:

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
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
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

Then, we need to require it in our "app.js file":

```javascript
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
```

In order to use it, we just need to add `app.use(hpp())`:

```javascript
// GLOBAL MIDDLEWARE:
// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Data sanitization against NoSQL query injection:
app.use(mongoSanitize());

// Data sanitization against cross-site scripting (XSS) attacks:
app.use(xss());

// Prevent parameter pollution:
app.use(hpp());

// Serving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

The middleware it creates will clear up the query string.

If we make the same request again, we will get "200 OK", and the list of tours in the response body, sorted by the last parameter we entered ("price").

This fixes this specific situation, but we still want some duplicate properties in some cases, for example, we might want to look for tours with a duretion of 5 and 9, using `GET {{URL}}api/v1/tours?duration5&duration=9`. If we send the request, it will only return one tour with "duration = 9" (when we expected 3 results, 2 with a duration of 5, and one with a duration of 9).

In order to use "hpp" but still get the expected results when filtering, we can **whitelist some parameters**. For that, we can pass in an object to the `hpp()` function and in there specify the whitelist, which will be an array of properties for which we allow duplicates in the query string:

```javascript
// GLOBAL MIDDLEWARE:
// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Data sanitization against NoSQL query injection:
app.use(mongoSanitize());

// Data sanitization against cross-site scripting (XSS) attacks:
app.use(xss());

// Prevent parameter pollution:
app.use(
  hpp({
    whitelist: ['duration'],
  })
);

// Serving static files:
app.use(express.static(`${__dirname}/public`));

// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();

  next();
});
```

If we make the same request again, we will get the 3 expected results. But if we try with a double "sort" then we will get only the results for the last entered parameter.

We want to add more parameters to the whitelist: "ratingsAverage", "ratingsQuantity", "maxGroupSize", "difficulty" and also the "price":

```javascript
// GLOBAL MIDDLEWARE:
// Set security HTTP headers:
app.use(helmet());

// Development logging:
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}

// Limit requests for same IP:
const limiter = rateLimit({
  max: 100,
  window: 3600000, // 1 hour in miliseconds
  message: 'Too many requests from this IP. Please try again in one hour!',
});
app.use('/api', limiter);

// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));

// Data sanitization against NoSQL query injection:
app.use(mongoSanitize());

// Data sanitization against cross-site scripting (XSS) attacks:
app.use(xss());

// Prevent parameter pollution:
app.use(
  hpp({
    whitelist: [
      'duration',
      'ratingsAverage',
      'ratingsQuantity',
      'maxGroupSize',
      'difficulty',
      'price',
    ],
  })
);
```

It seems a bit weird to specify all the parameters in the whitelist, but later we will might have to do the same thing for all the other resources and that will make this whitelist even bigger.

> [!NOTE] We could improve this by ading some code in order to get this stuff from the model itself.
